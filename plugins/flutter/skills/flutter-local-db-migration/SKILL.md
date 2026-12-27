---
name: flutter-local-db-migration
description: "Migrate on-device Drift/SQLite schemas across app updates: stepped migrations, schema snapshots, migration tests, data preservation."
metadata:
  category: mobile
  tags: [flutter, dart, drift, sqlite, migration, schema-version, on-device]
user-invocable: false
---

# Flutter Local DB Migration

> Store selection lives in `flutter-data-persistence`; this skill owns schema versioning and the upgrade path. Old app versions stay installed on user devices for months, so the schema a shipped build understands is a compatibility surface: a newer build must read what an older one wrote, and an older build must refuse newer data rather than corrupt it.

**The user controls when they update.** That single fact separates this from server migration: there is no deploy window, no coordinated rollout, no operator on the other end. A device may sit on schema v3 for a year and jump straight to v9 on one launch, so every intermediate step must still compose. A migration that fails runs on a phone you cannot reach and leaves the app unable to open its database until the user installs a fixed release - or uninstalls, which destroys every row they own.

## When to Use

- Changing the shape of anything persisted: new or dropped table, added/removed/retyped column, changed constraint or index
- Writing or reviewing a migration step, or the `MigrationStrategy` as a whole
- Diagnosing crash-on-launch after an app update, or data missing once the user upgraded
- Deciding whether a change can preserve data at all, and what to do when it cannot

## Rules

- One released schema revision = one `schemaVersion` bump = one step; ops developed and shipped together belong in that one step. Never fold a new change into a version that has already shipped - that edits a frozen step. Emit one implementation-contract block per step
- **A step that has shipped is frozen** - shipped means installed on any device outside the team, an internal-test track included. Never edit, renumber, or reorder it (rewriting how steps are dispatched, a `switch` into `if (from < n)` or into `stepByStep`, leaves each body as shipped and is not an edit) - devices in the field have already run it, and their state is defined by what it did, not by what the file says now. A shipped step that is broken is repaired forward: the next step detects the state it left and fixes it. A step that throws on every device never completed anywhere, so it is not frozen: replace it
- Migration from **any shipped version** to current must work, not just from the previous one. Correctness is per-step and order-independent of the starting point
- A migration is offline, unattended, and forward-only. No network calls, no reads of app settings or other app state, no user prompts inside a step; writing the files a step moves data into is allowed. It completes on the device's own resources or the install is bricked
- Preserve data by default. Dropping user-authored rows is a product decision with a user-visible consequence, not an implementation shortcut
- Test every shipped version -> current against a committed schema snapshot, with data seeded at the old version. Schema equality is not data correctness
- Bundle SQLite with the app (`sqlite3_flutter_libs` on `package:sqlite3` 2.x; 3.x bundles it through build hooks) rather than relying on the system library - Android's system SQLite version varies by OS release and vendor, so feature availability (`DROP COLUMN`, `ALTER TABLE RENAME COLUMN`) is not uniform across the installed base
- `PRAGMA foreign_keys` has no effect inside a transaction: in drift turn it `OFF` at the top of `onUpgrade` before the step transaction, run `PRAGMA foreign_key_check` as the transaction's last statement so a violation rolls the steps back, and turn it `ON` in `beforeOpen`; `sqflite` runs its callbacks in a transaction, so there it goes in `onConfigure`. A table rebuild with foreign keys on cascades or blocks on the child rows. Where foreign keys were not enforced before, orphan rows already in the database fail that check on every launch: the step that adds the check first deletes or re-parents them
- Handle `from > to` explicitly: refuse to open with an update-required screen (default), or open read-only if the product needs it. Never auto-delete, and never continue silently - a user can end up on an older build over newer data (sideload, reinstall, TestFlight downgrade), and continuing corrupts

## Patterns

### Device migration is not server migration

| Server | Device |
| --- | --- |
| One database, you choose when it migrates | One database per install, the user chooses |
| Coordinated deploy window, staged rollout | No window; the store and the user decide |
| Failure -> restore backup, roll back the release | Failure -> app cannot open its DB; no backup, no rollback |
| Always version N-1 -> N | Any shipped version -> current, in one launch |
| Operator can intervene | Nobody can reach the device |
| Concurrency, locking, and downtime are the risks | Composition and data loss are the risks |

Nothing about locks, index build strategy, or downtime transfers. The device DB is single-user local storage; the app's background isolates (a sync worker, a push handler) must not open it until the upgrade completes.

### Steps must compose across skipped versions

```dart
import 'package:drift/drift.dart';

// AppDatabase is the project's @DriftDatabase class over the Todos and Lists tables; the fences below are its members
// Bad - a v3 install upgrading to v9 never gets dueDate; the branch only fires from v8
onUpgrade: (m, from, to) async {
  if (from == 8) await m.addColumn(todos, todos.dueDate);
}
```

```dart
// Good - stepByStep and the versioned schemas come from the file written by
// `dart run drift_dev schema steps drift_schemas/ lib/schema_versions.dart`, imported here;
// every fromNToM callback is required, and 3 -> 9 replays 4, 5, ... 9 in order
static final _steps = stepByStep(
  from1To2: (m, schema) => m.addColumn(schema.todos, schema.todos.done),
  from2To3: (m, schema) => m.createTable(schema.lists),
  from3To4: (m, schema) => m.addColumn(schema.todos, schema.todos.dueDate),
  // ... every fromNToM the committed snapshots define is a required argument, through from8To9
);

onUpgrade: (m, from, to) async {
  if (from > to) throw StateError('database v$from is newer than this build'); // -> update-required screen
  await customStatement('PRAGMA foreign_keys = OFF');
  await transaction(() async {
    await _steps(m, from, to);
    final broken = await customSelect('PRAGMA foreign_key_check').get();
    if (broken.isNotEmpty) throw StateError('foreign key violations after upgrade');
  }); // a failed step or check rolls back to the old version
},
```

Each step receives the schema **as it existed at that version**, so `schema.todos` keeps meaning v4's shape even after v7 rebuilds the table. A hand-written `onUpgrade` that references the current table classes silently changes behavior for old installs every time the table is edited again.

### Adding a column

```dart
// Bad - non-nullable with no default; SQLite rejects the ALTER once the table holds a row (recent SQLite accepts it on an empty table, so a test on a fresh database can pass)
IntColumn get priority => integer()();
await m.addColumn(todos, todos.priority);
```

```dart
// Good - existing rows get a stored default
IntColumn get priority => integer().withDefault(const Constant(0))();
```

Nullable or defaulted; when old rows need a computed value, backfill it in the same step after the add. `clientDefault` is applied by Dart on insert and does nothing for rows already on disk.

### Changes SQLite cannot do in place

SQLite cannot retype a column in place, and only a recent release changes `NOT NULL` or a `CHECK` in place (it works on 3.53.4 and fails on 3.45.1). Retyping, changing any other constraint (`UNIQUE`, `FOREIGN KEY`), changing `NOT NULL` or a `CHECK` on an older SQLite, removing a column before 3.35, or removing on any version a column the rest of the table definition names (`PRIMARY KEY`, `UNIQUE`, a table-level `FOREIGN KEY` or `CHECK`) requires rebuilding the table: create the new shape, copy rows through a transformation, drop the old, rename. Drift wraps this:

```dart
// inside the fromNToM step that rebuilds the table to retype a column: (m, schema) async { ... }
await m.alterTable(TableMigration(
  schema.todos,
  columnTransformer: {schema.todos.priority: schema.todos.priority.cast<int>()}, // was text
));
```

The rebuild rewrites the whole table. On a large table on a cold device this is the slowest thing the app will ever do at launch - size it against real user data, not a test fixture with 20 rows.

### When data must go

| Situation | Option | Cost |
| --- | --- | --- |
| Column no longer read | Leave it, stop reading it | Zero risk; a dead column forever |
| Column must be removed | Drop any index, view, or trigger that names the column first. `DROP COLUMN` in place on bundled SQLite (3.35+) when nothing else in the table definition names the column; table rebuild on system SQLite, or when something does (`PRIMARY KEY`, `UNIQUE`, a table-level `FOREIGN KEY` or `CHECK`) | That column's data is gone; both rewrite the table, so both fill `Rebuild Cost` |
| Data is a rebuildable cache | Drop and refetch on next sync | User sees a loading state, and it needs network |
| Data is user-authored | Migrate it to a preserved form, or export it before dropping | The only acceptable path |

```dart
// Bad - the reset that "fixes" any migration problem, and deletes everything the user made
await m.drop(todos);
await m.createAll();
```

Silent loss of user-authored data is a defect, not a tradeoff. If a shape genuinely cannot be migrated, write the old rows to an archive table or a file first, and treat surfacing that to the user as part of the change.

### Test against real old versions

```dart
import 'package:drift_dev/api/migrations_native.dart'; // SchemaVerifier

import 'generated/schema.dart'; // GeneratedHelper, written by the schema generate command below

// Commit a snapshot per version: dart run drift_dev schema dump lib/database.dart drift_schemas/
// Generate helpers:      dart run drift_dev schema generate --data-classes --companions drift_schemas/ test/generated/
final verifier = SchemaVerifier(GeneratedHelper());
for (final from in [1, 2, 3, 4]) {
  final connection = await verifier.startAt(from);
  final db = AppDatabase(connection);
  await verifier.migrateAndValidate(db, 5);
  await db.close();
}
```

Without committed snapshots there is nothing left to test against once the code moves on - the old schema exists only on user devices. Beyond shape verification, insert rows through the generated old-version classes before migrating and assert their values afterwards; a migration can produce a structurally perfect table full of nulls. Where a real database file from an old install is obtainable, run against it too.

### Non-Drift stores

`sqflite` uses `openDatabase(version:, onCreate:, onUpgrade:, onDowngrade:)` - same discipline, raw SQL, no snapshot tooling, so the version ladder and its tests are hand-written. Key-value and object stores are still versioned data: a changed key meaning, a changed Hive `typeId`, or a changed serialized shape is a migration. Store a schema-version key alongside the data and convert on read - which requires the old form to stay readable: keep the old adapter registered and never reuse a `typeId`.

## Output Format

When invoked from an implementation workflow:

```
Schema Version: {<old> -> <new>}

Step: {from<N>To<M>}

Change Type: {additive | rebuild | destructive | index-only}

Data Impact: {preserved | backfilled: <rule> | LOST: <what>}

Oldest Shipped Version: {<n> | unknown}

SQLite Feature Floor: {none | requires SQLite >= <x>, bundled | system SQLite (risk)}

Snapshot Committed: {yes - <path> | yes - <path> (new) | NO | N/A (sqflite, key-value or object store)}

Migration Test: {every shipped version -> current (<a>..<b>), with seeded data | shape only | newest version only | none}

Rebuild Cost: {N/A | rewrites <table> - measured on <n> rows | unmeasured - <who measures before release>}

Downgrade Path: {explicit at file:line | unhandled}

Rollback: {none - forward-only by construction}
```

`Change Type` is the most severe operation in the step: `destructive` when the step drops any table or column (`Data Impact` says whether user data was lost), `rebuild` when a table is rewritten with its data preserved, `index-only` when it only creates or drops indexes, `additive` otherwise (schema added or renamed in place, values backfilled). `Data Impact` is comma-separated when the step mixes outcomes. Slots describe the state after the plan; what the plan adds to close a defect (a snapshot directory, a test, a downgrade guard) is also a `Fixed in plan` line, anchored on the existing code that lacked it (the `schemaVersion` getter, the `onUpgrade` body). `Oldest Shipped Version` is `unknown` unless release history names it - the lowest `from` in the ladder is not evidence; when it is unknown, `Migration Test` ranges `1..current`. A requested column that already exists is reported, not re-added: the step backfills or retypes it, and the plan says which. Every new column is nullable or defaulted, and the default states what old rows mean (`upload_status = 'pending'` for rows that predate the queue and were never sent). A shipped step found broken while planning is repaired forward in the new step, which every upgrading install runs, and listed on the `Fixed in plan` line; the repair tests for the broken state itself (a missing column, a null where a value belongs), never for `from` alone, and never goes inside a shipped step. When the broken step destroys data, or throws, on installs that have not completed it yet, their protection runs in `onUpgrade` before `_steps` (save what the step would destroy, or put the database in a state the step accepts) and the step stays as shipped. Resolving the app's own directories inside a step is not app state, and writing the files a step moves data into is allowed; relocating existing files is a separate task the app runs after the upgrade. A step "throws on every device" when no install can complete it (a rejected `ALTER`); a step that passes on some installs has completed somewhere and is repaired forward. When snapshots were never committed, dump the current schema now and rebuild older ones from each release tag. Without production data, size a rebuild on a synthetic table at the largest realistic row count; `unmeasured` is allowed in a plan when it names who measures before release.

```
Fixed in plan: {<file:line> - <defect> | none}

Pre-existing: {<file:line> - <defect> | none}

Not read: {<path> - <reason> | none}
```

Implement mode describes the state after the plan and ends with these lines, each on its own line with a blank line between: `Fixed in plan: <file:line> - <defect>` per defect in existing code the plan corrects, or `Fixed in plan: none`; `Pre-existing: <file:line> - <defect>` per defect left in place, or `Pre-existing: none`; `Not read: <path> - <reason>` per file the plan needs that is absent, could not be read, or was not read, or `Not read: none`. A defect the plan corrects is `Fixed in plan`, and the plan must correct a defect that sits on a line the change edits, that would make the new code misbehave on first run, or that breaks the build. A defect the plan leaves in place is `Pre-existing` when it sits in code the new code calls or reads (a widget it builds counts as called; code reached only through what it calls does not); anywhere else it is not listed, and that includes an untouched line of an edited file that the new code neither calls nor reads. Code not yet written is cited as `<path> (new)`. These lines carry only defects this skill's review mode reports as its own rather than on an `Also seen` line, plus any build break; another skill's defect is that skill's to list. When this plan must correct one that is not a build break, the correction is part of the plan and gets no line here.

When invoked from a review workflow, emit one finding block per issue:

```
### [{Critical | High | Medium | Low}] {file:line}

- Rule: {version-bump | step-composition | shipped-step-mutated | non-nullable-add | in-place-alter | system-sqlite | rebuild-cost | data-loss | test-coverage | snapshot-missing | downgrade-unhandled | foreign-keys | offline-safety | dead-column}
- Code: {one-line citation}
- Problem: {what happens on a user device on the next launch}
- Recommendation: {concrete edit}
```

The heading severity is one of Critical, High, Medium, Low. Critical = crash on launch after update, a step that needs the network or app state (`offline-safety`), a step unreachable from a shipped version, a shipped step edited (device state diverges by when each install migrated), or silent loss of user-authored data. High = will fail on part of the installed base or on realistic data (a shape change without a version bump that has not yet crashed, missing snapshot/tests, system-SQLite feature use, unhandled downgrade, unmeasured rebuild of a large or unknown-size table), or a column of unknown provenance dropped without an archive. Medium = fragile but currently working (newest-version-only tests, shape-only verification, a measured but slow rebuild, a fresh-install schema that diverges from the upgraded one). Low = a column still written but never read (`dead-column`; a column deliberately left and no longer read is not a finding). When a finding matches two bands, the higher band wins.

Review scope is the whole migration strategy of the file the change touches, not only the added lines: defects in its shipped steps are reported and fixed forward, never by editing a step that has completed on any device (a step that throws on every device is replaced). A missing guard or file anchors on the call that should carry it: `openDatabase` for a missing `onDowngrade` in `sqflite`, the `MigrationStrategy(` line for a missing `from > to` check, snapshot directory, or migration test in drift. A new op folded into a shipped step is `shipped-step-mutated`, not `version-bump`; a fresh-install schema (`onCreate`) that differs from the upgraded one is `step-composition`. When the review has a diff, a defect that predates it opens its Problem line with `Pre-existing:`; a whole-strategy review with no diff uses no prefix. A missing or ineffective `PRAGMA foreign_keys` toggle is Medium, Critical when a rebuild with foreign keys on would cascade into child rows (`data-loss`). `version-bump` and `shipped-step-mutated` are `Not checked` when the files read carry no release history. For `sqflite`, `snapshot-missing` is `Not checked` (no snapshot tooling), `system-sqlite` is clean unless a version-gated feature is used, and tests go under `test-coverage`. An absolute file path stored in a row is `Also seen` for `flutter-data-persistence`.

Blocks are one per defect, ordered by severity, then file path (repository-relative, byte order), then line, then enum order. A file seen only as a diff is cited at its post-change line, counted from the hunk header. A defect is one rule at one fix site: the same rule broken at N sites that each need their own edit is N blocks; the same rule broken at N sites that one edit fixes (an existing declaration, shared helper, or config key) is one block anchored on the line to edit, naming the other sites as `also <file:line>` on its citation line (the block's `Code:` line); one line breaking two rules with two different fixes is two blocks, with one fix it is one block under the rule naming the worse failure (on a tie, the earlier enum value). Different rules on different lines, when no sentence here names the pairing as one defect, are separate blocks even when one rewrite would fix them all.

Review output is, in order: any opening lines this skill defines, the finding blocks, one `Also seen: <file:line> - <defect> (owner: <skill>)` line per defect in the files read that no value of this skill's enum covers - one per line, blank-separated, ordered by file path, then line (no block, no severity; the owner is whichever of dart-language-patterns, flutter-widget-patterns, flutter-riverpod-patterns, flutter-navigation-patterns, flutter-networking, flutter-data-persistence, flutter-adaptive-responsive, flutter-accessibility, flutter-i18n, flutter-performance, flutter-security-patterns, flutter-error-handling, flutter-platform-channels, flutter-testing-patterns, flutter-build-release, flutter-overengineering-review covers it, or `unowned`), one `Not checked: <names> - <reason>` line per reason (names are this skill's `Rule` values, or the path of a file that could not be read) when any check could not be exercised, then the `No <rule> findings.` lines. A check is `Not checked` when the files read reference its subject but the code that decides it was not read (an imported file, a test or platform directory, release history); a check whose subject nothing in the files read references is clean and gets its `No <rule> findings.` line; a check on the `Not checked` line does not. A check with a finding is never `Not checked`. A file in scope that could not be read is its own `Not checked` line, `Not checked: <path> - not readable`; when the file that decides a finding is unknown, `<path>` in the unconfirmed suffix reads `unknown file`. A finding whose confirmation lies in a file not read is still emitted at the severity it would have if confirmed, with `(unconfirmed: depends on <path>)` appended to its `Problem:` line, and does not move its check to `Not checked`. The files read are every file opened, whatever it was opened for: the request's scope decides which files are opened, never which defects in an opened file are reported. Invoked directly, a request to write or change code takes the implement shape, a request to review or audit takes the review shape, and a supplied symptom or bug report takes diagnose mode, whatever else the request asks for.

The closing lines - `Also seen` and `Not checked` only when they have content, then one `No <rule> findings.` line per clean check (no block, not on the `Not checked` line), blank-separated:

```
Also seen: {<file:line> - <defect> (owner: <skill>)}

Not checked: {<names> - <reason>}

{No <rule> findings.}
```

Diagnose mode opens with one line per reported symptom, `Symptom <n>: <the symptom, in the report's words>`, one per distinct failure the report describes however it is laid out (a title naming two is two lines, a paragraph of three observations is three), naming on each any premise the files read contradict (a flag the report says is on, a version it names) - the diagnosis then proceeds on what the code shows - and stating when the files read cannot cause the symptom, when they neither show its cause nor rule one out (name what would decide it: a file, a log, a measurement), or when its cause is a defect another skill owns (the `Also seen` line names it; it gets no block). Blocks for the causes of the reported symptoms come first, grouped by symptom in reported order and within a group by severity, each such block's `Problem:` line opening with `Symptom <n>:`; a cause shared by two symptoms is one block opening `Symptom 1, 2:`, placed with the lower-numbered symptom; every other defect seen in the files read follows, ordered as in review mode. The zero-finding lines named above are omitted in diagnose mode; `Also seen` and `Not checked` lines are kept.

## Avoid

- Adding a non-nullable column with no stored default
- Reaching for `ALTER COLUMN` to retype a column (SQLite cannot) instead of a table rebuild
- Wiping and recreating the database as a migration strategy
- Dropping user-authored data without an archive or an explicit product decision
- Server framing: there is no deploy window, no rollback, no concurrent writer, and no operator on the device
