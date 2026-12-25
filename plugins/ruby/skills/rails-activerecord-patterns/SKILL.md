---
name: rails-activerecord-patterns
description: "ActiveRecord patterns for Rails 8.1+ on MySQL 8.0: N+1 prevention, scopes, enum, locking, callbacks, async queries, JSON/fulltext, window functions."
metadata:
  category: backend
  tags: [ruby, rails, activerecord, mysql, performance]
user-invocable: false
---

> Load `Use skill: stack-detect` first to determine the project stack.

## When to Use

- Designing associations, scopes, enums
- Fixing N+1 queries (Bullet flags, slow index endpoints)
- Choosing dependent options, counter_cache placement
- Choosing optimistic vs pessimistic locking
- Placing callbacks: `after_save` vs `after_commit`
- Adding MySQL-specific columns and indexes (JSON, functional, multi-valued, fulltext)
- Per-group ranking and running totals (window functions); query shapes MySQL rejects

## Rules

- Lazy load by default; eager load explicitly per query.
- Never `default_scope` - infects every query including joins from unrelated models.
- `dependent:` is required on every `has_many` / `has_one` that owns its records. On a `has_many :through` it acts on the **join** records, not the target records (and the join model's source association must be a `belongs_to`), so a bare `through` is compliant as long as the direct `has_many` to the join model carries it.
- `enum` with explicit integer mapping - positional shorthand shifts when entries reorder.
- Parameterized queries only - never string interpolation.
- `find_each` / `in_batches` for large datasets - never `.all.each`.
- `first` / `last` carry an explicit `order` on any relation whose model has no order column to fall back on (no primary key, no `implicit_order_column`, no `query_constraints`) - under `load_defaults 8.1` (`raise_on_missing_required_finder_order_columns`) they raise `ActiveRecord::MissingRequiredOrderError` there instead of returning an arbitrary row.
- `find_by` / `take` emit no `ORDER BY` - with several matching rows the result follows the optimizer's index choice. Use `where(...).order(...).first`, or `sole` / `find_sole_by` when exactly one row is the invariant (a second raises `SoleRecordExceeded`).
- Filter, sort, aggregate and rank in SQL; Ruby receives only the rows it renders and the logic SQL cannot express. On an unloaded relation `present?`, `blank?`, `length` and every block or `&:sym` Enumerable call (`select { }`, `find { }`, `any? { }`, `sum(&:x)`, `sort_by`, `map(&:id)`) load every row first.
- Loaded state flips that choice: unloaded, blockless `any?` and `exists?` both issue `SELECT 1 LIMIT 1`; on a loaded or preloaded association `size`, `any?` and Ruby filtering are free, while `exists?`, `count` and any query method (`where`, `order(...).first`, `find_by`) re-query per parent.
- `update!` over `update_attribute` (latter skips validations).
- Pessimistic lock by PK only; keep the critical section short and free of network calls.
- A read-modify-write on a column another process also writes *requires* a lock (or an atomic `UPDATE ... SET col = col + ?`); it is not a style choice. Optimistic vs pessimistic is the choice: `lock_version` when conflicts are rare and a retry is cheap, `with_lock` when the row is hot enough that `StaleObjectError` would storm. The atomic UPDATE (`update_counters`) fits when the new value depends on no check; a check (`reserved + n <= on_hand`) needs the lock, or the check folded into the UPDATE's `WHERE` with the affected-row count read back.

## Patterns

### N+1 fix

```ruby
# Bad - one query per user
User.all.each { |u| u.orders.map(&:total_cents).sum }

# Good - eager load
User.includes(:orders)                                       # separate query (default)
User.preload(:orders)                                        # always separate (safe with scopes)
User.with_attached_avatar                                    # Active Storage: attachment, blob, variant-record and preview preloads (track_variants)
User.eager_load(:orders).merge(Order.active)                 # LEFT OUTER JOIN when WHERE on assoc
# ^ filters parents too: users with no active order drop out, and the loaded `orders`
#   holds only active rows. "All users, their active orders": has_many :active_orders,
#   -> { active }, class_name: "Order"; then User.preload(:active_orders)
```

A JOIN-based eager load (`eager_load`, or `includes` promoted by a `where` / `references`) of a `has_many` under `limit` first issues `SELECT DISTINCT <parent>.id ... LIMIT n`, and two `has_many` in one statement multiply rows (10 x 5 = 50 per parent) - paginated and multi-collection loads use `preload`.

`strict_loading` is the N+1 detector - a lazy association load raises `ActiveRecord::StrictLoadingViolationError`. Scope it as narrowly as the path allows: `Order.strict_loading` on the query a view or serializer walks, `has_many :line_items, strict_loading: true`, `self.strict_loading_by_default = true` on a model, `config.active_record.strict_loading_by_default = true` app-wide. Detection needs the default `:all` mode: `strict_loading_mode = :n_plus_one_only` raises only on records reached through a lazily loaded `has_many` and lets `orders.each { |o| o.customer }` through. `action_on_strict_loading_violation = :log` logs and publishes `strict_loading_violation.active_record` instead: `:raise` in test makes every request spec an N+1 test, `:log` in production shows what the suite missed. `gem "bullet"` adds unused-eager-load detection.

### Scopes and enum

```ruby
class Order < ApplicationRecord
  enum :status, { pending: 0, confirmed: 1, processing: 2, shipped: 3, delivered: 4, cancelled: 5 }

  scope :active,   -> { where.not(status: :cancelled) }
  scope :for_user, ->(id) { where(user_id: id) }
end
```

The keyword form (`enum status: { ... }`) is deprecated in 7.2 and removed in 8.0 - an `Enum` finding.

### Associations and `dependent:`

`belongs_to` is required by default; pass `optional: true` only for genuinely nullable parents.

| Option                 | Behavior                    | Use when                                        |
| ---------------------- | --------------------------- | ----------------------------------------------- |
| `:destroy`             | Runs callbacks per child    | Children have their own dependents or callbacks |
| `:delete_all` (`has_one`: `:delete`) | Direct SQL, skips callbacks and the child's own `dependent:` | Leaf children: no callbacks, no dependents |
| `:destroy_async`       | Job destroys the children after commit | Many children with callbacks and no DB foreign key - a restricting FK rejects the parent's DELETE |
| `:nullify`             | Sets FK to NULL             | Children can exist independently                |
| `:restrict_with_error` | Prevents parent deletion    | Children must not be orphaned                   |
| `:restrict_with_exception` | Raises `DeleteRestrictionError` | Same, where a silent `false` would be missed (jobs, APIs) |

Options chain: a `:destroy` cascade stops at a grandchild association using `:restrict_with_error` (deleting Customer destroys Subscriptions - which fails if any Subscription has Invoices). Either way the parent's `destroy` returns `false` and rolls back (a `has_many` child's `destroy!` failure is rescued in the parent's destroy callbacks; a `has_one` child aborts); only `destroy!` on the parent raises `ActiveRecord::RecordNotDestroyed`. Trace the full cascade before choosing; `:nullify` on the restricting level is the usual escape.

A DB `on_delete: :cascade` deletes children with no callbacks, attachment purge or counter update. A `before_destroy` guard declared below `has_many ..., dependent: :destroy` runs after the children are destroyed - `throw :abort` rolls the rows back, their destroy callbacks have already fired; declare it above the association or pass `prepend: true`.

```ruby
# Bad - on a persisted owner this writes now and removes every item not in the array
order.line_items = [new_item]          # same: order.line_item_ids = [...], order.shipment = Shipment.new

# Good - append; assign only to replace the whole set
order.line_items << new_item
```

Omitted rows follow `dependent:` (destroyed, deleted, otherwise the FK is nullified - which raises on a `NOT NULL` column); on `has_many :through` the omitted **join** rows are deleted with no destroy callbacks (`dependent: :destroy` on the `through` destroys them, callbacks included).

Removing an association is two deploys: `has_many :legacy_items, deprecated: true` (8.1, any association macro) reports every use through `config.active_record.deprecated_associations_options` (`mode: :warn` by default; `:notify` publishes `deprecated_association.active_record`, `:raise` for test; every report names the calling line, `backtrace: true` appends the full cleaned backtrace), the reports drain, then the association goes; a `belongs_to`'s foreign-key column follows through `ignored_columns` and a drop migration (`rails-migration-safety`). A `belongs_to ..., polymorphic: true` no longer accepts `:class_name` (8.1 raises).

`counter_cache` is declared on the `belongs_to` side (`belongs_to :user, counter_cache: true`) with an integer column on the parent (`users.orders_count`, `null: false, default: 0`). On an existing table, declare it `counter_cache: { active: false }` (7.2+) so reads keep counting rows, backfill with `User.reset_counters(ids, :orders)` in a data task (an array of ids per call, 8.1), then drop `active: false`; from then on `user.orders.size` reads the column with no query. Turning it on before the backfill makes `size` return the column's 0 default. The counter moves only through callbacks: a relation-level `delete_all`, an `update_all` of the foreign key, `insert_all` and a DB cascade leave it stale - follow them with `reset_counters`. Every child insert locks the one parent row, so a hot parent serialises its writers.

A state-scoped counter (`open_shipment_count`) is a Denormalized Counter: one writer - the state-change code - issues an atomic `UPDATE ... SET col = col + 1` (or `- 1`) in the same transaction, and a recompute task (`COUNT(*) ... WHERE state = ?`) corrects drift.

### Normalization (Rails 7.1+)

Replaces hand-rolled `before_validation` for trim/downcase; also applied to lookup values in `find_by` / `where`.

```ruby
normalizes :email, with: ->(e) { e.strip.downcase }
```

### Callbacks

Reserve callbacks for invariants tied to the row (normalization, derived columns, audit). For side effects (jobs, email, external sync), use `after_commit` so the worker sees a persisted row. An outbox row written in `after_save` / `after_create` is the one in-transaction side effect that is correct - it must commit with the record. Full hook table, `requires_new`, and the `with_lock` + callback + network deadlock pitfall live in `rails-transaction-patterns`.

### Query optimization

```ruby
Order.find_each(batch_size: 1000) { |o| process(o) }
Order.in_batches(of: 1000) { |b| b.update_all(synced: true) }

User.where(active: true).pluck(:email)        # skip AR object overhead
User.select(:id, :name, :email)
```

Index endpoints computing per-row aggregates (`sum`, `count` per parent) at scale: aggregate in SQL (`Order.group(:customer_id).sum(:total_cents)`, or a `counter_cache` column) and paginate - preloading every child row moves the N+1 into memory. A model method summing in Ruby over an association (`order_items.sum { |i| i.quantity * i.unit_price_cents }`) is the same defect one level down when the items are not loaded: `order_items.sum("quantity * unit_price_cents")`; on a preloaded list the Ruby sum is right and the SQL form would re-query per parent. A per-row lookup inside a helper or partial (`InventoryLevel.find_by(product_id: ...)` per item) is an N+1 whose fix is a preload in the controller plus a lookup hash passed down. A leading-wildcard `LIKE '%q%'` scans the table; a fulltext index (below) or a prefix search replaces it, and an `ORDER BY ... LIMIT` without an index on the sort key filesorts the whole filtered set.

`find_each` / `in_batches` discard a custom `ORDER BY` (a logged warning, or a raise under `error_on_ignored_order`) and batch on the primary key; `order: :asc | :desc` picks the direction. For any other order, `in_batches(cursor: [:shop_id, :id])` (8.0+) batches on arbitrary columns that are unique together, issuing the expanded composite keyset MySQL can range-scan - `where("shop_id > ? OR (shop_id = ? AND id > ?)", last_shop_id, last_shop_id, last_id).order(:shop_id, :id).limit(n)`. The same expanded keyset is request-path cursor pagination (`Pattern: Keyset Pagination`): the cursor is the last row's `(sort_col, id)`, encoded opaque (Base64 of the pair), over a composite index `(filter_cols..., sort_col, id)`; the sort column must be NOT NULL (backfill a default first) - wrapping it in `COALESCE` turns it into an expression the plain index cannot range-scan. No total count on keyset pages - offer `has_more` from fetching `limit + 1`.

### Query correctness on MySQL

```ruby
# Bad - `!=` never matches NULL: orders with no coupon drop out as well
Order.where.not(coupon_code: "STAFF")

# Good
Order.where.not(coupon_code: "STAFF").or(Order.where(coupon_code: nil))
```

Several keys in one `where.not` are NAND (`NOT (a = ? AND b = ?)`); chain one `where.not` per key for "neither".

Shapes MySQL 8.0 rejects at runtime:

| Shape | Error | Write instead |
| ----- | ----- | ------------- |
| `LIMIT` inside an `IN` subquery (`where(id: rel.limit(n).select(:id))`) | ER 1235 | `order` / `limit` on the relation itself - `update_all` / `delete_all` emit `UPDATE ... ORDER BY ... LIMIT n`; a read filtered by another relation's top n plucks those ids first |
| `update_all` / `delete_all` filtered by a subquery on the same table | ER 1093 | the condition on the relation, or pluck the ids and write by `where(id: ids)` in slices (`in_batches` keeps the subquery in every UPDATE) |
| `group` with an ungrouped, unaggregated column in `select` or `order` (often a scope's `order`) | ER 1055 | `unscope(:order)`, or aggregate it (`MAX(created_at)`); disabling `ONLY_FULL_GROUP_BY` returns an arbitrary row's value |
| `distinct` + `order` on a joined table's column | ER 3065 | subquery filter: `Customer.where(id: Order.paid.select(:customer_id))` |
| `select(:a, :b).count` | ER 1064 | `count(:all)` |
| PostgreSQL syntax: `ILIKE`, `DISTINCT ON`, `col->>'key'`, `::type` | ER 1064 / JSON-path error | `LIKE` (a `_ci` collation ignores case), `ROW_NUMBER()` (below), `col->>'$.key'`, `CAST(x AS type)` |

### Window functions (MySQL 8.0+)

```ruby
# Bad - loads every order to keep one per customer
Order.all.group_by(&:customer_id).transform_values { |orders| orders.max_by(&:created_at) }

# Good - ranked in SQL; the derived table aliased to the table name still yields chainable Order objects
ranked = Order.select("orders.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC, id DESC) AS rn")
Order.from(ranked, :orders).where(rn: 1).preload(:line_items)   # top 3 per customer: where(rn: ..3)
```

| Need | Window form | Replaces |
| ---- | ----------- | -------- |
| One row per group; top N per group | `ROW_NUMBER() ... AS rn` (`RANK()` / `DENSE_RANK()` keep ties), then `rn = 1` / `rn <= n` | `group_by` + `max_by`; a per-parent `order(...).limit(n)` (`preload` / `includes` applies an association's `limit` once across all parents, `eager_load` drops it) |
| Running total, moving average | `SUM(x) OVER (... ORDER BY ...)`, `AVG(x) OVER (... ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)` | accumulating in a loop |
| Previous / next row delta | `LAG(x)` / `LEAD(x)` | a self-join, `each_cons(2)` |

A window function is legal only in the select list and `ORDER BY` (ER 3593 in `where`), hence the derived table; the trailing `id DESC` makes the pick deterministic. The window sorts every row `ranked` selects, and no index removes that sort, so a filter that shapes the ranking or bounds it (the page's parent ids, a date range) goes inside `ranked` - one on the outer relation applies after numbering. Windows run after `GROUP BY`, so one select ranks or accumulates an aggregate - `ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY SUM(quantity) DESC, product_id)`, `SUM(SUM(total_cents)) OVER (ORDER BY DATE(placed_at))` - repeating the grouped expression, since a select alias is unknown inside `OVER` (ER 1054).

### Bulk inserts and upserts

`create!` in a loop fires one INSERT plus all callbacks per row. `insert_all` / `upsert_all` issue one multi-row statement and run 50-100x faster - but skip validations, callbacks, and model-level `attribute ... default:` values. Type casting and serialization still apply (values go through `type_for_attribute`, so `enum` and `serialize` behave), and timestamps are set: `record_timestamps` follows the model config, on by default. `update_all` skips validations and callbacks too but leaves `updated_at` untouched - set it in the SET list when anything reads it. Untrusted input (CSV, API payloads) must be validated/coerced before the call - instantiate-and-`validate` (or a form object) per row, then feed the clean `attributes` to the bulk call; DB constraints are the only remaining guard. Slice into batches of 1-5K rows to bound statement size and undo-log growth.

```ruby
rows.each_slice(2_000) { |batch| OrderRollup.insert_all(batch) }
rows.each_slice(2_000) { |batch| OrderRollup.upsert_all(batch, update_only: %i[total_cents]) }   # ON DUPLICATE KEY UPDATE; a changed row's updated_at moves on its own
```

MySQL rejects `unique_by:` and `returning:` (both raise `ArgumentError`): the upsert conflicts on *any* unique index of the table, the primary key included, so a table with two unique keys can update a row other than the one you meant - keep one unique key per upsert target, or split the write: `insert_all` the new rows (duplicates skipped) and `update_all` the existing ones by the intended key. With no `returning:`, re-read ids by the unique key after the insert. Every upsert row that hits a duplicate still consumes an `AUTO_INCREMENT` value, so a high-churn upsert table burns ids - `bigint` keys absorb it.

### Pessimistic locking

```ruby
# with_lock opens its own transaction - the default for single-record critical sections
order = Order.find(order_id)
order.with_lock { order.update!(status: :cancelled) }

# lock.find inside an explicit transaction - when the txn spans more than the locked row
Order.transaction do
  order = Order.lock.find(order_id)  # WHERE id = ? FOR UPDATE
  order.update!(status: :cancelled)
end
```

Retry on `ActiveRecord::Deadlocked` is the caller's job - pattern in `rails-transaction-patterns`.

**MySQL default `REPEATABLE READ`: row + gap (next-key) locks.** Non-unique-index range scans gap-lock the range and block inserts - the #1 source of MySQL deadlocks in Sidekiq workloads. Lock by PK; keep the critical section short.

For multiple rows, fetch IDs unlocked first, then lock in small PK batches - one transaction per slice, never one over the whole set:

```ruby
ids = Order.where(customer_id: id).order(:id).pluck(:id)   # one global lock order across workers
ids.each_slice(100) do |batch|
  Order.transaction { Order.where(id: batch).order(:id).lock.each(&:cancelled!) }
end
```

For high-contention nightly jobs, fan out from one orchestrator to N per-record Sidekiq workers - each locks one row by PK in its own short transaction (see `rails-work-splitter-patterns`).

### Optimistic locking

Add `lock_version` for low-contention concurrent updates. Rails bumps it on every update and raises `ActiveRecord::StaleObjectError` when another writer beat this one.

```ruby
add_column :orders, :lock_version, :integer, null: false, default: 0
```

Hot rows produce `StaleObjectError` storms - use pessimistic by PK instead.

### Implicit association loads on save

`update`/`save` can load associations the action body never references. Source is declarative, not in the controller. When `.includes` "fixes" an N+1 on an update action without you wanting those associations in scope, remove the source:

- `belongs_to :parent, touch: true` - saving the child touches the parent
- `has_many :children, autosave: true` (explicit or via `accepts_nested_attributes_for`) - parent save walks children *already loaded* and writes the dirty ones; it issues no load of its own, so it adds UPDATEs, not an N+1
- Callback reading `self.<association>` - forces a load at save time. Use `self.foo_id`, not `self.foo.id`, when only the FK is needed
- Missing `inverse_of` on a scoped association below `load_defaults 7.0` (7.0 turns on `automatic_scope_inversing`), or at any version where `foreign_key:` / `:through` defeats automatic inversion - simple unscoped pairs invert on their own

For an audit of implicit-config state, see `rails-implicit-config-audit`.

### Async queries (`load_async`)

For dashboards with several independent queries, wall clock becomes the slowest, not the sum - but only once an executor is configured. `config.active_record.async_query_executor` defaults to `nil` on every Rails version through 8.1 and no `load_defaults` sets it, so without this line every `load_async` runs inline and buys nothing:

```ruby
config.active_record.async_query_executor = :global_thread_pool   # required prerequisite

@recent_orders = Order.recent.limit(10).load_async
@top_products  = Product.top_sellers.limit(5).load_async
@order_count   = Order.recent.async_count                          # async calculations, 7.1+ (async_sum, async_pluck ...); plain count/sum run inline
@order_count.value                                                 # an ActiveRecord::Promise - .value blocks for the number
```

The executor is process-global and bounded by `global_executor_concurrency` (default 4), so N async queries in one request cost at most 4 extra connections, not N (see `rails-connection-pool-sizing`). Inside an open transaction `load_async` silently degrades to foreground execution - no win, no correctness risk.

### DB-specific columns and indexes

```ruby
# MySQL 8.0 (InnoDB) - JSON column, functional index (8.0.13+; JSON_VALUE form 8.0.21+)
add_column :orders, :metadata, :json   # no literal DEFAULT on JSON; 8.0.13+ takes an expression: default: -> { "(JSON_OBJECT())" }
add_index :orders, "(JSON_VALUE(metadata, '$.tier' RETURNING CHAR(50)))", name: "idx_orders_tier"
Order.where("JSON_VALUE(metadata, _utf8mb4'$.tier' RETURNING CHAR(50)) = CONVERT(? USING utf8mb4)", tier)   # repeat the indexed expression; the _utf8mb4 introducer keeps the index used under a non-default connection collation, CONVERT avoids ER 1267 under utf8mb4_bin

# Multi-valued index (8.0.17+) - the array-column substitute; serves MEMBER OF / JSON_CONTAINS / JSON_OVERLAPS
add_index :users, "(CAST(tags->'$' AS UNSIGNED ARRAY))", name: "idx_users_tags"
User.where("CAST(? AS UNSIGNED) MEMBER OF(tags->'$')", tag_id)   # a numeric bind is quoted as a string: uncast it matches no element and skips the index

# Fulltext - the default parser splits on spaces; Japanese / Chinese / Korean text needs ngram
add_index :products, :description, type: :fulltext
execute "CREATE FULLTEXT INDEX idx_products_name_ngram ON products (name) WITH PARSER ngram"
Product.where("MATCH(name) AGAINST(? IN BOOLEAN MODE)", query)              # ngram tokens: ngram_token_size, default 2
```

A `json` column is already cast by the adapter - `serialize ..., coder: JSON` on one raises `ColumnNotSerializableError` and any other coder double-encodes; drop it. `schema.rb` keeps `type: :fulltext` but drops `WITH PARSER ngram`, so a database built from it silently uses the default parser - an ngram index needs `schema_format = :sql`. The `MATCH` columns must be the same set as one FULLTEXT index's columns (order is free; a subset or superset fails) (two differently shaped searches need two indexes). `MATCH ... AGAINST` combines with ordinary predicates (`where(account_id:)`) and with keyset ordering only when the sort is not relevance - a relevance sort has no stable cursor, so paginate it by offset with a small cap. Building a fulltext index on tens of millions of rows is in-place but write-blocking DDL (`LOCK=SHARED` at best, and the first FULLTEXT index on a table without `FTS_DOC_ID` rebuilds it) - `rails-migration-safety` owns that migration, this skill the query.

No native array type and no partial index (`where:`) - use the multi-valued index above, and a composite or functional index for the partial-index case. Slow queries: the slow query log plus `performance_schema.events_statements_summary_by_digest` (`sys.statement_analysis` reads it ranked). Migration safety for these operations: `rails-migration-safety`.

## Output Format

One block per fix, named by its pattern - several findings resolved by one preload are one `N+1 Fix` block, a task spanning N+1 + Association emits two, three independent indexes are three DB Feature blocks; one fix applied to several models with differing `Change` or `Schema` values emits one block per model; the same mechanical rewrite on every model (the enum keyword form) is one block listing the models. A `default_scope` found in review is a `Scope` block whose `Change` names the observed scope.

In review or diagnosis mode, numbered findings precede the blocks, each citing the violated rule or pattern and `file:line`; the consuming workflow owns the finding envelope, and invoked standalone, order `[Must]` first and label each finding `[Must]` when it risks incorrect behaviour, data loss, or a security hole, `[Recommend]` otherwise.

Every block field holds the corrected value, except a field the reviewed code violates: it holds `<observed> - GAP -> <corrected>` (`none - GAP -> <corrected>` when the code has nothing there), and when the enum value that matches already carries a `GAP`, `FIX` or `BLOCKER` marker in any spelling (` - GAP`, `(GAP)`, `(FIX)`, `(BLOCKER)`, a trailing parenthetical included), that value is the observed half and ` -> <corrected>` follows it. The marker applies to every field, whether or not its enum lists a `GAP` value; a field whose value is several named or `+`-joined parts marks only the violated part.

A violation that belongs to no block - process or deploy config, a schema defect, a sibling skill's concern, a bug seen in passing - is a numbered finding with no block, naming the file and, for a sibling's concern, the owning skill. A violation whose block unit the code lacks (no client class, no transaction, no channel class) gets a block for the unit the fix introduces, its name suffixed `(proposed)`, every field the corrected value with no GAP marker (the finding carries the violation). When the request's premise or a document contradicts the code or schema, the code wins: say so in a finding and proceed on what the code shows.

A request to add code, or to change code the request does not ask you to judge, is build mode: every block field holds the corrected value and no GAP marker (an enum value's own marker is dropped), and a pre-existing violation the change touches is still a numbered finding, placed and labelled as in review mode. A request that names existing code to assess is review mode, and one that reports a symptom or incident in it is diagnosis mode, which follows the review-mode rules; both hold even when the request also asks for the fix.

`Queries` carries query counts or formulas (`1 + 4N -> 5`; nest fan-outs as `1 + N + NM`), counted for N+1 Fix, Batch, Bulk Write, Implicit Load and Keyset Pagination. Count only the queries the block's change touches (a pagination count, `policy_scope`, attachment loads stay out unless the change moves them); an unmeasured term is a letter with its meaning (`1 + N + M, M = matched payments`). A Counter Cache or Denormalized Counter states the read it removes (`1 + N -> 1`), Projection the payload change, Query Optimization the row or scan change (`full scan -> index range`), Async Query the wall-clock change. It is `n/a` for a query the change adds (no before to compare) and for changes whose point is correctness rather than query shape: Locking, Parameterization, DB Feature, Association, Scope, Enum, Normalization, Callback, Query Correctness. A non-MySQL engine is outside this plugin's scope - say so in a finding. `Denormalized Counter` covers a state-scoped or conditional counter (`open_shipment_count`), which `counter_cache:` cannot express - it counts every associated row (create, destroy, FK reassignment) with no condition.

```
Pattern: {N+1 Fix | Projection (pluck/select) | Query Optimization (SQL aggregation, window function, index use, LIKE rewrite) | Query Correctness (NULL or ordering semantics, MySQL-rejected SQL) | Keyset Pagination | Scope | Enum | Association | Counter Cache | Normalization | Callback | Batch (read batching) | Bulk Write (insert_all / upsert_all / update_all) | Locking | Implicit Load | Async Query | Parameterization | Denormalized Counter | DB Feature}

Model: {name, or the models a cross-model pattern spans}

Engine: {stack-detect's Database, verbatim (MySQL 8.0.42 (RDS)) | <engine the adapter names> (config/database.yml adapter; mysql2 / trilogy -> MySQL) | unknown - neither names it}

Change: {the fix as prose, never GAP-marked; a Denormalized Counter names the single writer and the recompute path}

Schema: {migration DDL, one statement per line | none}

Queries: {before} -> {after} | n/a
```

## Avoid

- N+1 in serializers - preload before serializing
- `.includes` papering over `touch:` / callback loads - remove the source or add `inverse_of`
- Callbacks for business logic - use service objects
