---
name: rails-db-locking-patterns
description: "MySQL locking for Rails: GET_LOCK advisory locks for leader election & per-tenant serialization, InnoDB isolation tiers, hold-time discipline."
metadata:
  category: backend
  tags: [ruby, rails, locking, mysql, innodb, concurrency, transactions]
user-invocable: false
---

> Load `Use skill: stack-detect` first to determine the project stack.

## When to Use

- De-duping cron rake tasks against double-runs across N pods
- Serializing per-tenant or per-resource work between web and workers
- Choosing between Redis locks, Kubernetes leases, and DB advisory locks
- Preventing deadlock cascades on MySQL `REPEATABLE READ`
- Choosing between RR default, per-transaction RC at the call site, or per-connection RC
- Reviewing lock code for hold-time and connection-accounting risk

## Rules

- DB advisory lock when guarding a DB write; Redis lock only for non-DB resources (rate limits, cache stampede). Hybrid work (DB write + external call): the DB is the consistency anchor - advisory lock for the DB side, idempotency key for the external call, and an external failure after commit routes to a reconciliation job (`rails-service-objects`); never a Redis lock for the pair.
- Locks prevent overlap, not duplicates - a crash-rerun or manual re-fire re-does the work. Pair every leader lock with idempotency: row-level (unique index + create-if-absent / upsert; create-if-absent is `create_or_find_by`, which rescues `RecordNotUnique` and reads the winner), or natural (a re-run recomputes from source or writes the same deterministic key). A MySQL unique index admits any number of NULLs, so an optional key column enforces nothing for rows without one - make the key NOT NULL, or scope the index to the pair that is always present (`[order_id, idempotency_key]`).
- Acquire lock, do DB work, release. Never wrap network calls in an open transaction or row lock. (A long-lived *leader* lock spanning a run that includes IO is legitimate - it serializes runs, holds no row locks - but it costs one connection for the duration; see Connection accounting.)
- Never `find_each` inside `Model.transaction { ... }`.
- Set `innodb_lock_wait_timeout` to 5-10s at the worker session.
- Default stays at the DB's default isolation; escalate per-transaction at the call site (Tier 2); per-connection (Tier 3) only with the audit and `ensure`-reset the tier table demands, never globally.
- Row-lock discipline (PK or unique-index equality only on MySQL RR, short critical section): see `rails-activerecord-patterns`.

## Patterns

### Which coordination primitive

| Coordination need                          | Pick                              |
| ------------------------------------------ | --------------------------------- |
| Lock serializes runs that write the database | DB advisory lock                |
| Check-then-change on one row's own columns (stock, balance) | Atomic conditional UPDATE (`UPDATE ... SET stock = stock - ? WHERE id = ? AND stock >= ?`; 0 rows affected = refused) - no `lock!`; its row lock still lasts until the enclosing transaction commits, so inside a caller's long transaction it holds as long as `lock!` would |
| Decision needs other rows or columns first | Row lock (`with_lock` / `lock`), not advisory - advisory and row locks are independent spaces; one never blocks the other |
| Lock guards a non-DB resource (API, cache) | Redis (Redlock, `redis-mutex`)    |
| Cluster-wide leader election decoupled from app | Kubernetes Lease             |
| Mutual exclusion within one process        | `Mutex` / `Monitor`               |

MySQL advisory locks (`GET_LOCK`) are session-scoped only - there is no transaction-scoped form. They survive both COMMIT and ROLLBACK and must be released explicitly (`RELEASE_LOCK`, or the `with_advisory_lock` block exit); they share the DB's failure domain, which is the reason to prefer them over Redis, but that is not atomicity. Redis without fencing tokens is not safe for "exactly once across N pods".

### `with_advisory_lock` (recommended abstraction)

Wraps MySQL `GET_LOCK` / `RELEASE_LOCK`. The gem holds the connection for the lock duration and releases the lock before checking the connection back in - safe under Sidekiq concurrency.

`GET_LOCK` names share one namespace per MySQL *server*, not per schema, and the gem passes the name through verbatim. Prefix every name with its owner and key: `"reconcile:account:#{id}"`, never `id.to_s` - two unrelated features on a bare id serialize against each other and neither team will know why. When several apps or environments share one server, set `WITH_ADVISORY_LOCK_PREFIX` per app and environment so their names cannot meet - it is an environment variable the gem reads in each process, so it goes in each deploy manifest (`orderdesk-production`, `orderdesk-staging`). Names, prefix included, are capped at 64 characters - a longer one raises instead of locking, so keep interpolated keys short. Re-entering the same name in a nested block is safe - the lock is re-entrant per session - but the inner block does not extend the outer hold.

```ruby
gem "with_advisory_lock"

ApplicationRecord.with_advisory_lock("reports:rebuild", timeout_seconds: 0) do
  # ... work ...
end
# Returns false when not acquired; the block doesn't run.
```

`GET_LOCK` is auto-released when the connection closes, so a crashed process whose socket closed frees it. A *hung* process holds it until killed, and so does a session orphaned by node loss or a partition - the server keeps it until it notices the dead socket or `wait_timeout` expires, and Rails sets that session value very high (`SELECT IS_USED_LOCK('name')` returns the holder's connection id for `KILL`). The lock wraps the transaction from outside. The gem's `transaction: true` and `shared: true` options raise `ArgumentError` on MySQL.

### Leader election for cron rake tasks

Cron triggers a task while the previous run is still going - two processes mutate the same rows. Kubernetes CronJobs default to `concurrencyPolicy: Allow`. A Kubernetes CronJob needs `concurrencyPolicy: Forbid` and `parallelism: 1` - `parallelism: N` starts N pods per run, all racing for the lock; keep the lock anyway, for manual re-fires and restarted pods. A task reachable from two schedulers (a CronJob and sidekiq-cron, cron plus a manual rake, or one crontab installed on N hosts) is one block, and the second schedule is a numbered finding - one scheduler owns it. Session locks live on the connection that took them - take them on the writer, never through a reader.

```ruby
namespace :reports do
  task rebuild: :environment do
    acquired = ApplicationRecord.with_advisory_lock("reports:rebuild", timeout_seconds: 0) do
      Order.where(needs_rebuild: true).in_batches(of: 1_000) do |batch|
        ApplicationRecord.transaction { batch.each(&:rebuild!) }   # all-or-nothing per batch by design
      end
      true
    end
    unless acquired
      puts "another reports:rebuild is running - skipping"
      next   # skip-if-held is expected, not a failure. `next` leaves this task only;
             # `exit 0` would end the process and silently skip the rest of a chain
    end
  end
end
```

A leader-locked loop over independent items (accounts, tenants) rescues per item, records the failure, continues, and raises a summary after the loop - one bad item must not stop the run, and the final raise keeps the cron exit status honest.

### Per-tenant serialization across web and worker

Reconciler and the web ledger-write endpoint share one lock name namespaced by tenant. They cannot run concurrently on the same tenant but run freely across tenants. Combine with chunked transactions and PK-only row locks inside the lock.

```ruby
class BalanceReconciler
  def self.call(tenant_id)
    # Bang form raises WithAdvisoryLock::FailedToAcquireLock when held - never a silent no-op
    ApplicationRecord.with_advisory_lock!("reconcile:tenant:#{tenant_id}", timeout_seconds: 10) do
      Account.where(tenant_id: tenant_id).in_batches(of: 200) do |batch|
        ApplicationRecord.transaction do
          Account.where(id: batch.pluck(:id)).order(:id).lock("FOR UPDATE").each(&:recompute_balance!)
        end
      end
    end
  end
end

# Controller takes the same lock around the write - and handles non-acquisition:
# with_advisory_lock returns false without running the block, silently dropping the write otherwise
class LedgerEntriesController < ApplicationController
  def create
    acquired = ApplicationRecord.with_advisory_lock("reconcile:tenant:#{current_tenant.id}", timeout_seconds: 3) do
      ApplicationRecord.transaction do
        # Parent first, tenant-scoped: inserting the child first would S-lock the parent
        # through the FK check, and the later FOR UPDATE upgrade deadlocks with other writers
        account = current_tenant.accounts.lock.find(ledger_params[:account_id])
        Ledger.create!(ledger_params.merge(account: account))
        account.increment!(:balance, Integer(ledger_params[:amount]))   # integer cents; params are Strings
      end
      true
    end
    acquired ? head(:created) : head(:conflict)   # conflict: the client retries; never swallow the miss
  end
end
```

Neither path escalates isolation: every read that matters is a locking read, and under InnoDB's `REPEATABLE READ` a locking read sees the latest committed row.

### Transaction isolation: three tiers

"RR for web, RC for jobs" silently changes shared-service behavior. Escalate per-transaction at the call site instead.

| Tier | Approach | Use when |
| ---- | -------- | -------- |
| 1 (default) | Keep InnoDB's RR; shorten transactions | Most "stale data"/deadlock complaints - chunked transactions + PK locks resolve at zero cost |
| 2 | Per-transaction `isolation: :read_committed` at the call site | `SKIP LOCKED` claim under contention; fresh reads of concurrent counters; hot-row re-reads. RC needs `binlog_format` ROW or MIXED - RDS MySQL defaults to MIXED and Aurora's default parameter group leaves binary logging off, so both are RC-safe |
| 3 | Per-connection RC around every job (Sidekiq server middleware, or `around_perform` in `ApplicationJob`) | Only when Tier 2 wrapping gets noisy. Audit shared services; the wrapper must `ensure` reset or isolation leaks to the next job |

Don't escalate for jobs that scan rows A and B expecting one snapshot - keep RR or fold into one SQL join.

```ruby
ApplicationRecord.transaction(isolation: :read_committed) do
  ids = WorkItem.where(state: "ready").order(:id).limit(200)
                .lock("FOR UPDATE SKIP LOCKED").pluck(:id)
  WorkItem.where(id: ids).update_all(state: "claimed")
end
```

### Nested `isolation:` raises

On 7.2 and 8.0, passing `isolation:` while any transaction is already open raises `ActiveRecord::TransactionIsolationError`, on every adapter, before Active Record reaches the connection; on 8.1+ a joining call passes only when the outer transaction carries the same level - its own `isolation:`, or an enclosing `ActiveRecord.with_transaction_isolation_level` block (8.1) - and an outer with neither has no level to match, so it still raises, and the fixture case below is ignored instead. The message names which case you hit: "cannot set isolation when joining a transaction" for a plain nested call, "cannot set transaction isolation in a nested transaction" on the savepoint path (`requires_new: true`, or a non-joinable outer transaction - which is what transactional fixtures give you on 7.2 and 8.0). So on 7.2 and 8.0 this error often first appears in specs around code that runs flat in production. Transactional test fixtures wrap each example in a non-joinable transaction, so on 7.2 and 8.0 even a flat `transaction(isolation:)` raises in specs, and on 8.1+ it is validated then silently ignored (the block never runs at that isolation); either way set `self.use_transactional_tests = false` on that spec - flattening does not help. Flattening fixes the nesting in production code, running each chunk in its own isolated transaction:

```ruby
Account.ids.each_slice(200) do |slice|
  ApplicationRecord.transaction(isolation: :read_committed) do
    Account.where(id: slice).order(:id).lock("FOR UPDATE").each(&:recompute_balance!)
  end
end
```

For `requires_new` / savepoint semantics around nested rescues, see `rails-transaction-patterns`.

### Lock-hold discipline

The single biggest failure mode is "held too long":

- A long `GET_LOCK` blocks every other holder - queue stalls, deploy hangs
- A long row lock under RR accumulates gap locks - deadlock cascade
- A long transaction holds *every* row it wrote, or matched with a locking read or an UPDATE / DELETE (under `REPEATABLE READ`, every row scanned), until commit; a plain `SELECT` takes no row lock, only a metadata lock that blocks DDL until the transaction ends
- Under `REPEATABLE READ`, a locking read on an unindexed predicate locks every row it scans (and the gaps), not just the matches - lock by PK or unique-index equality (a non-unique index still takes next-key and gap locks under RR; `READ COMMITTED` releases the non-matching rows after the WHERE check)
- `.lock` outside a transaction locks nothing useful: under autocommit the lock releases when the statement ends
- A claim followed by an external call (reserve, then charge) is the two-transaction shape in `rails-service-objects`: claim pending, release the lock, call, then finalize or compensate

Fail-fast lock-wait timeouts:

```yaml
# config/database.yml - variables: run as SET SESSION on every new connection,
# so no pooled connection misses them; the value differs per role (an env var the
# process manager sets), the web role tighter than the worker role
production:
  primary:
    # adapter, database, host, ... as usual
    variables:
      innodb_lock_wait_timeout: <%= ENV["PROCESS_ROLE"] == "worker" ? 5 : 2 %>   # row-lock waits
      lock_wait_timeout: 10         # metadata-lock waits (DDL, LOCK TABLES); default is a year
```

A one-off `SET SESSION innodb_lock_wait_timeout = 5` stays on the pooled connection after the job ends and bounds whatever runs on it next - set it at connect time per role, or reset it in an `ensure`.

Inside `SKIP LOCKED` claim workers, claim small batches (50-500 rows) per transaction.

### Connection accounting

Every advisory lock = one DB connection held for the lock duration. A 6-hour backfill lock holds a connection for 6 hours - usually acceptable for one coordinator, and it holds no *row* locks - but every other contender for that lock name waits behind it, and the connection must be budgeted. When that's too costly, release-and-reacquire between work batches:

```ruby
loop do
  done = ApplicationRecord.with_advisory_lock("billing:run", timeout_seconds: 0) do
    batch = next_unprocessed_batch or break :finished   # re-derive progress from row state
    process(batch)
    :more
  end
  break if done == :finished || done == false           # false = another holder; exit cleanly
end
```

The gap between iterations is a double-run window - safe only because progress lives in row state and row-level idempotency (Rules) makes re-processing a no-op. See `rails-connection-pool-sizing`.

### Failure modes

| Symptom                                                       | Likely root cause                                                       |
| ------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `Deadlock found when trying to get lock`                      | Non-unique-index `lock`, or a PK / unique-index `FOR UPDATE` that matches no row, under RR causing gap-lock cascade (worst on an unindexed predicate; a miss locks the gap, so two sessions doing lock-miss-then-INSERT deadlock); rows locked in different orders by concurrent jobs - sort by PK; or a child INSERT's FK check taking a shared lock on the parent row that a later `FOR UPDATE` upgrades - lock the parent before inserting children |
| `Lock wait timeout exceeded`                                  | Long-running transaction holding row locks; `SHOW ENGINE INNODB STATUS\G` (a contended `GET_LOCK` never raises this - it returns 0 on timeout) |
| Two cron runs of the same task overlapping                    | Missing leader lock around the rake task body                            |
| Every run skips: `GET_LOCK` held for hours                    | Holder hung, or its node lost with the session orphaned - the session is alive; `IS_USED_LOCK` for the connection id, then `KILL` |
| Sidekiq job sees stale data even after `reload`               | Long RR transaction; close+reopen or escalate to per-tx RC               |
| `StaleObjectError` storms on a hot row                        | Optimistic locking on hot rows; use pessimistic by PK                    |

## Output Format

One block per code path under review - three paths contending on one row emit three blocks, each naming its path; a Redis-lock wrapper around a DB path folds into that path's block. A question the request asks ("would READ COMMITTED fix it?") gets a one-line answer above the blocks.

In review or diagnosis mode, numbered findings precede the blocks, each citing the violated rule or pattern and `file:line`; the consuming workflow owns the finding envelope, and invoked standalone, order `[Must]` first and label each finding `[Must]` when it risks incorrect behaviour, data loss, or a security hole, `[Recommend]` otherwise.

Every block field holds the corrected value, except a field the reviewed code violates: it holds `<observed> - GAP -> <corrected>` (`none - GAP -> <corrected>` when the code has nothing there), and when the enum value that matches already carries a `GAP`, `FIX` or `BLOCKER` marker in any spelling (` - GAP`, `(GAP)`, `(FIX)`, `(BLOCKER)`, a trailing parenthetical included), that value is the observed half and ` -> <corrected>` follows it. The marker applies to every field, whether or not its enum lists a `GAP` value; a field whose value is several named or `+`-joined parts marks only the violated part.

A violation that belongs to no block - process or deploy config, a schema defect, a sibling skill's concern, a bug seen in passing - is a numbered finding with no block, naming the file and, for a sibling's concern, the owning skill. A violation whose block unit the code lacks (no client class, no transaction, no channel class) gets a block for the unit the fix introduces, its name suffixed `(proposed)`, every field the corrected value with no GAP marker (the finding carries the violation). When the request's premise or a document contradicts the code or schema, the code wins: say so in a finding and proceed on what the code shows.

A request to add code, or to change code the request does not ask you to judge, is build mode: every block field holds the corrected value and no GAP marker (an enum value's own marker is dropped), and a pre-existing violation the change touches is still a numbered finding, placed and labelled as in review mode. A request that names existing code to assess is review mode, and one that reports a symptom or incident in it is diagnosis mode, which follows the review-mode rules; both hold even when the request also asks for the fix.

A cross-path observation (two writers to one row under different lock names) is a numbered finding. `Lock kinds`, the `Engine` primitive, `Scope`, `Lock wait timeout`, `On non-acquisition`, `Idempotency backing the lock` and `Failure modes considered` list every value that applies, joined with ` + `; a design legitimately combining a leader lock and a per-resource lock says both rather than picking one.

The job backend comes from the Gemfile (`sidekiq` or `solid_queue`), not from stack-detect. An Active Job class (`ApplicationJob`, any backend) retries through `retry_on` / `discard_on` and enqueues with `perform_later`; a `Sidekiq::Job` retries through `sidekiq_options retry:` + `sidekiq_retry_in` and enqueues with `perform_async`. A `rescue` inside `perform` for a class the retry channel owns wins and silently disables that retry - one channel per class.

```
Path: {file:method, rake task or job class}

Lock kinds: {advisory leader | advisory per-resource | row pessimistic | optimistic | atomic UPDATE (no read-then-write window - `SET col = col + ?`, or a check folded into the WHERE; the row stays X-locked until the statement or its transaction ends) | Redis lock (non-DB resource only) | Kubernetes Lease | in-process Mutex | none - GAP (unguarded read-modify-write)}

Engine: {stack-detect's Database, verbatim (MySQL 8.0.42 (RDS)) | unknown - read config/database.yml} (primitive: {GET_LOCK | with_advisory_lock gem | SELECT ... FOR UPDATE | SELECT ... FOR UPDATE SKIP LOCKED | atomic UPDATE | lock_version | Redlock / redis-mutex | n/a})

Scope: {session (advisory) | transaction (row locks) | statement under autocommit, else transaction (atomic UPDATE holds the row's X lock until commit) | TTL (Redis) | lease duration (Kubernetes) | process (Mutex) | n/a (optimistic)}

Lock wait timeout: {innodb_lock_wait_timeout N s | default - GAP (50s) | advisory timeout_seconds N (advisory-only path) | lock_wait_timeout N s (the path runs DDL or LOCK TABLES) | n/a (optimistic, Redis, lease, Mutex) | n/a for the claim (SKIP LOCKED never waits) + N s for the follow-up writes on the claimed ids}

On non-acquisition: {raise (job retries) | 409 / retry to the client | LockWaitTimeout unrescued - web request 500s (GAP) | StaleObjectError -> retry or 409 (optimistic) | skip via next (cron leader) | clean break (release-and-reacquire loop) | skip locked rows (SKIP LOCKED claim) | 0 rows affected -> refused: the caller is told, or a claim loop moves to the next row (atomic UPDATE) | ignored - GAP (silent no-op)}

Hold time: {expected per lock kind, in ms or minutes (estimated from the statements inside when unmeasured - say so); a hold spanning an external call is `<N> s, or unbounded when the call has no timeout - GAP (HTTP inside the lock) -> <N> ms`; long leader holds stated in minutes and flagged with connection cost}

Lock target: {PK or unique-index equality lookup | ID list - ordered by PK to fix acquisition order | several tables - named in one fixed order (the order every path takes) | SKIP LOCKED claim on an indexed predicate under RC (legitimate) | non-unique or range scan under MySQL RR - GAP (in a corrected block, the PK form that replaces it) | n/a (advisory only)}

Isolation tier: {Tier 1 default | Tier 2 per-tx RC escalation at call site | Tier 3 connection-level RC, audited, ensure-reset | Tier 3 without ensure-reset - GAP | serializable - GAP (above every tier here; use a row lock instead)}

Deadlock retry: {bounded N with backoff | none needed (single lock, ordered acquisition) | none - GAP (several unordered row locks, or an FK upgrade) | unbounded - GAP}

Idempotency backing the lock: {unique index | upsert | state column | external idempotency key | natural (deterministic object key, recompute from source) | n/a (not a leader lock) | none - GAP}

Failure modes considered: {deadlock cascade | double run (crash re-run or manual re-fire) | leader-lock starvation | connection exhaustion | one long transaction over a scan | stale reads inside a long RR transaction | session lock held by a hung or orphaned process | lock-name collision (unprefixed name) | session variable leak on a pooled connection | Tier-3 isolation leak to the next job | StaleObjectError storm | lock held across an external call, backing up writers | lost update on an unlocked read-modify-write - list each one considered, with its verdict `prevented by <what>`; one the code leaves open takes the field marker}
```

## Avoid

- Unbounded `rescue ActiveRecord::Deadlocked; retry` - cap at 3 attempts and back off (as `rails-transaction-patterns` does), or the loser spins against a live winner
- Bare or unprefixed lock names on a MySQL server shared by several apps or environments
- Conflating advisory locks (mutual exclusion) with row locks (data consistency)
