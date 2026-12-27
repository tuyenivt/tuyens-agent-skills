---
name: flutter-performance
description: "Diagnose Flutter jank: frame budget, rebuild scoping, RepaintBoundary, list virtualization, image cache, isolates, startup, app size, leaks."
metadata:
  category: mobile
  tags: [flutter, dart, performance, jank, frame-budget, rebuild, images, isolates, app-size, memory-leak]
user-invocable: false
---

# Flutter Performance

> Confirm the project's target platforms first - they decide which of the app-size and rendering guidance applies. Widget composition and lifecycle mechanics live in `flutter-widget-patterns`; provider scope and disposal in `flutter-riverpod-patterns`. This skill owns **cost**: what a frame, a cold start, an installed byte, and a retained object cost the user.

## When to Use

- Investigating dropped frames, scroll stutter, or slow screen transitions
- Reviewing a diff for rebuild cost, list construction, image loading, or UI-isolate blocking
- Cutting cold-start time or installed app size
- Chasing memory that grows across repeated navigation

## Rules

- Measure in **profile mode on a physical device**. Debug-mode timings are meaningless (no AOT, assertions on, extra checks), and emulator GPU behaviour is not the user's
- Two threads share each frame: **UI** (build, layout, paint) and **raster** (turns the layer tree into GPU commands). Roughly 16ms at 60Hz, 8ms at 120Hz, per thread. Attribute the overrun to a thread before changing anything
- `build()` is a hot path - it can run every frame. No sorting, filtering, parsing, regex construction, or object-graph building inside it
- Rebuild the smallest subtree that changed; keep state as close to the widget that reads it as possible
- Any list or grid that can exceed one screen uses a `builder` constructor
- Images decode at display resolution, not source resolution. Decoded bytes, not file bytes, are what memory holds
- CPU-bound work beyond a few milliseconds moves off the UI isolate on native targets; on web it is reduced, since `Isolate` and `compute` cannot move it there
- Every controller, subscription, ticker, timer, and listener has a matching release on the same lifecycle
- A fix without a before/after number is a guess. Report the number or report that you have none

## Patterns

### Frame budget and thread attribution

| Symptom | Likely thread | Typical cause |
| --- | --- | --- |
| Stutter scrolling a data list | UI | expensive per-item build or layout |
| Stutter on a blur / shadow / gradient screen | Raster | `saveLayer` from `Opacity`, `ShaderMask`, `BackdropFilter`, `Clip.antiAliasWithSaveLayer` |
| Freeze on a tap, then a jump | UI (blocked) | sync JSON, crypto, or image work on the UI isolate |
| First-run-only hitch on an animation | Raster | shader compilation (engine-dependent, see below) |
| Fine at 60Hz, janky at 120Hz | either | budget halves to ~8ms; the same work no longer fits |

A frame is dropped when **either** thread misses the budget. The DevTools frame chart shows both bars per frame - fix the one that is over, not the one you assumed.

**Rendering engine caveat.** Which engine renders (Impeller or Skia) depends on platform and Flutter version, and it changes the first-run shader-jank picture: Impeller precompiles, and Skia-era warm-up workarounds do not transfer to it. Confirm what the project actually runs before prescribing an engine-specific fix. Report the symptom (a first-run-only raster spike on one animation) rather than a number tied to an engine version.

### `const` and rebuild scoping

```dart
// Every name these fragments leave undefined (widgets such as ExpensiveHeader, data such as items, State fields such as _sub) is the project's
// Bad - setState rebuilds the whole subtree, static header included
return Column(children: [ExpensiveHeader(), Text('$_count')]);

// Good - the const instance is identical across rebuilds, so the framework skips it
return Column(children: [const ExpensiveHeader(), Text('$_count')]);
```

Element update short-circuits when the new widget is *identical* to the old one. `const` gives that identity for free; a `const` constructor that cannot be used is a missed skip on every rebuild.

```dart
// Bad - one counter change rebuilds the chart too
Widget build(_) => Column(children: [Chart(data), Text('$count')]);

// Good - the child is built once and hoisted out of the rebuild closure
ValueListenableBuilder<int>(
  valueListenable: counter,
  child: Chart(data),
  builder: (_, v, child) => Column(children: [child!, Text('$v')]),
)
```

The `child` parameter exists on `AnimatedBuilder`, `ListenableBuilder`, `ValueListenableBuilder`, and `TweenAnimationBuilder` for exactly this - it is the cheapest available rebuild scoping. `FutureBuilder`, `StreamBuilder`, and `LayoutBuilder` have no `child`.

```dart
// Bad - subscribes to every MediaQuery change; opening the keyboard rebuilds this widget
final w = MediaQuery.of(context).size.width;

// Good - rebuilds only when size changes
final w = MediaQuery.sizeOf(context).width;
```

```dart
// Bad - re-sorts on every rebuild of this widget (setState, a parent rebuild, an ancestor animation)
Widget build(_) => ListView(children: (items..sort(byName)).map(tile).toList());

// Good - sort when the data changes, cache the result, build from it
```

### `RepaintBoundary`: when it helps and when it hurts

| Situation | Boundary? | Why |
| --- | --- | --- |
| Small animating widget over an expensive static background | Yes, around the animating part | confines the repaint to its own layer |
| Expensive static subtree beside a frequently repainting sibling | Yes, around the static part | stops it repainting for a neighbour's sake |
| Item inside a `ListView` / `GridView` builder | Already present | the child delegates add one per item by default |
| Whole-screen wrapper "just in case" | No | a layer with nothing isolated behind it |
| Widget that repaints on the same frames as its parent | No | extra layer, zero avoided work |

Each boundary is a composited layer with its own memory and compositing cost, so over-application moves cost from repaint to composite rather than removing it. Confirm with repaint highlighting in DevTools before and after - this is not a decision to reason your way to.

### List virtualization

```dart
// Bad - constructs all 5000 row widgets up front on every build (layout itself is still lazy)
ListView(children: items.map(RowTile.new).toList())

// Good - builds roughly a viewport at a time
ListView.builder(itemCount: items.length, itemBuilder: (_, i) => RowTile(items[i]))
```

- `itemExtent` (or `prototypeItem`) when every row is the same height: scroll geometry is then computable without laying out children, which makes long jumps and scrollbar drags cheap. Omit both when heights genuinely vary - a wrong extent clips or overlaps content
- `shrinkWrap: true` under an unbounded main axis (inside another scrollable, or a non-flex `Column` child) defeats virtualization by laying out every child to measure itself; under a bounded one the list stays lazy. A list inside another scrollable wants `CustomScrollView` plus slivers instead
- Item builders are multiplied by every item crossing the viewport per second; keep them cheap and `const`-heavy
- Automatic keep-alives trade memory for scroll-back state. Apply per item that needs it, not list-wide

### Image decode and cache

```dart
// Bad - a 4000x3000 photo decodes to ~48 MB of RGBA to fill a 120 logical-px slot
Image.network(url)

// Good - decode at the size actually painted: cacheWidth is in device pixels
Image.network(url, cacheWidth: (120 * MediaQuery.devicePixelRatioOf(context)).round())
```

- Decoded size is `width * height * 4` bytes and is independent of JPEG/PNG compression: a 300 KB file can be a 48 MB decode. `cacheWidth`/`cacheHeight` take device pixels (slot size times `MediaQuery.devicePixelRatioOf`); when the ratio is unknown, estimate Cost at 3.0
- The in-memory cache is `PaintingBinding.instance.imageCache`, bounded by `maximumSize` (entry count) and `maximumSizeBytes` (decoded bytes). Defaults are tuned for a general app; on an image-heavy screen the fix is decoding smaller, not raising the ceiling; the framework already clears this cache on a system memory-pressure signal
- That cache is per-process and dies with the app. Network images that should survive a restart need a disk-caching image package
- `precacheImage` removes a first-paint pop for an image you know is next; precaching a whole list undoes the virtualization win

### Moving work off the UI isolate

```dart
// Bad - a 2 MB parse on the UI isolate drops every frame it spans
final data = jsonDecode(body) as List;

// Good - runs on a worker isolate; the UI keeps rendering (native targets; use compute when web is a target)
final data = await Isolate.run(() => jsonDecode(body) as List);
```

- `Isolate.run` for one-shot work on native targets; it throws on web. `compute` runs `Isolate.run` on native and accepts closures, and on web runs the callback inline, so on web the fix is reducing the work. Repeated work is cheaper on one long-lived spawned isolate with ports than on a fresh spawn per call
- Arguments and captured state (lists, maps, records, typed data, model objects, also `@immutable` or unmodifiable ones) are **copied** in; strings, numbers, and `const` objects are shared. The result comes back through `Isolate.exit` without a copy. Heavy compute on a small or shared input wins; trivial compute on a huge copied input loses
- Isolates have no widgets and no `BuildContext`. Plugin and platform-channel use from a background isolate needs explicit setup - check the plugin supports it before designing around it
- `async`/`await` does **not** move work off the UI isolate. Two synchronous CPU chunks with an `await` between them both still run there

### Startup to first meaningful frame

- Before `runApp`, do only what the first frame needs. Analytics, remote config, and non-critical plugin init move to a post-frame callback or a background path
- No synchronous file, database, or network read on the launch path - a blocking read before `runApp` is a blank screen the user watches
- The first route renders its own loading state instead of the whole app waiting behind one future
- Measure with `--trace-startup` in profile mode and compare runs. Track two separate numbers: time to first frame, and time to a screen with real content. A spinner is not a meaningful frame

### Installed app size

| Lever | Applies to | Effect |
| --- | --- | --- |
| App bundle instead of a universal APK | Android via Play | store delivers per-device code; a universal APK ships every ABI to everyone |
| `--split-per-abi` | Android, direct APK distribution | one APK per architecture |
| `--obfuscate --split-debug-info=<dir>` | all native targets (not web) | symbols out of the binary; keep the directory to symbolize crashes |
| Asset audit | all | unused images, oversized source resolutions, duplicate densities, fonts with unneeded weights |
| Icon-font tree shaking | all | on by default in release; a non-`const` `IconData` fails the release build unless `--no-tree-shake-icons` is passed |
| Deferred loading (`deferred as` + `loadLibrary()`) | web, JavaScript output only (a `--wasm` build ships one module); Android through Play feature delivery | the initial download carries only the entry path |

Measure with `flutter build <apk|appbundle|ios|macos|linux|windows> --analyze-size` (Android needs one `--target-platform`, e.g. `android-arm64`) and read it in the DevTools app-size tool. It cannot be combined with `--split-debug-info` (so not with `--obfuscate` either): run it without those flags, and measure that lever by the built artifact's file size. It does not cover web, where the built `main.dart.js` size is the measure (`main.dart.wasm` plus `main.dart.mjs` on a `--wasm` build). Guessing which asset is heavy is usually wrong. Android deferred components use the same `deferred as` syntax with Play feature delivery configuration.

### Leaks

```dart
// Bad - created in initState, never released: both outlive the State
@override
void initState() {
  super.initState();
  _c = AnimationController(vsync: this, duration: d);
  _sub = stream.listen(_onData);
}

// Good - the same State also releases them
@override
void dispose() { _c.dispose(); _sub.cancel(); super.dispose(); }
```

| Created | Released by |
| --- | --- |
| `AnimationController`, `TabController`, `PageController`, `ScrollController`, `TextEditingController`, `FocusNode` | `dispose()` |
| `StreamSubscription` | `cancel()` |
| `Ticker` created directly | `dispose()` on the ticker |
| `addListener` on any `Listenable` / `ValueNotifier` | matching `removeListener` |
| `Timer` / `Timer.periodic` | `cancel()` |
| Platform-channel or native listener registration | explicit unregister |

The leak is rarely unfreed memory - it is a live object graph rooted in a still-registered callback, which also retains the dead widget's captured state and its data. Symptom: memory steps up with each navigation and never returns. Confirm by repeating one navigation cycle several times in the DevTools memory view and watching the retained count for that class, not by reading the code alone. Subscriptions and timers opened in a provider or notifier body belong to `flutter-riverpod-patterns`; one opened inside a plain class a provider constructs is this skill's `Leak`.

## Output Format

When invoked from a review workflow or directly for a jank/memory investigation, emit one block per finding:

```
### [{Critical | High | Medium | Low}] {file:line}

- Category: {Rebuild | Raster | ListBuild | ImageDecode | IsolateBlock | PlatformCall | Startup | AppSize | Leak}
- Thread: {UI | Raster | Both | N/A}
- Code: {one-line citation}
- Cost: {with units - "48 MB decode per tile", "sorts 5k items per frame", "~2 MB parse on the UI isolate"}
- Evidence: {measured (profile mode, device) | estimated (no profile) | estimated (profile confirms the symptom)}
- Fix: {concrete Dart or Flutter change}
- Verify: {what to re-measure - frame chart, --analyze-size delta, retained count}
```

Leak and AppSize take `Thread: N/A`; ImageDecode and PlatformCall take `N/A` unless the decode or call blocks the UI isolate; a remount forced by a new `Key` each build, and a request issued from `build`, are `Rebuild`.

The heading severity is one of Critical, High, Medium, Low. Critical = sustained dropped frames or unbounded growth on a primary path. High = a cost that misses the budget on a common path at realistic sizes, new or pre-existing, measured or evident from source; growth on a common path short of unbounded; a blocking read on the launch path; a universal APK or unmeasured size on a shipping release. Medium = cost on a rare path or only at unlikely data sizes. A cause whose link to a reported symptom is unconfirmed is graded by its own cost. Low = a cost small even at realistic sizes, whatever the fix costs. When a finding matches two bands, the higher band wins. A standalone size or startup task uses this shape with `Category: AppSize` or `Startup` and `Cost` in bytes or milliseconds. Sequential awaited I/O in a loop is `Startup` on the launch path and otherwise `Also seen` for `flutter-data-persistence`; a subscription or timer opened in a provider or notifier body is `Also seen` for `flutter-riverpod-patterns`; one opened inside a plain class a provider constructs stays `Leak`.

**No profile data:** emit `Evidence: estimated (no profile)` and cap severity at High. Never report a timing or memory reading you did not measure; arithmetic derivable from source (decoded bytes = width x height x 4, items-per-frame from `itemCount`) still belongs in `Cost:`, marked estimated. `Evidence: measured` is only a figure read from a profile; arithmetic from source stays `estimated` even when a profile confirms the symptom, a figure a report attributes to a release or debug build is not profile data and is `estimated`, and `Cost` names the `n` the source gives (`itemCount`, a page size) with the per-item work - a bare `O(n)` is not a cost, while `every ABI shipped to every install` is.

A cost figure written in a source comment is `estimated`, not measured.

Blocks are one per defect, ordered by severity, then file path (repository-relative, byte order), then line, then enum order. A file seen only as a diff is cited at its post-change line, counted from the hunk header. A defect is one rule at one fix site: the same rule broken at N sites that each need their own edit is N blocks; the same rule broken at N sites that one edit fixes (an existing declaration, shared helper, or config key) is one block anchored on the line to edit, naming the other sites as `also <file:line>` on its citation line (the block's `Code:` line); one line breaking two rules with two different fixes is two blocks, with one fix it is one block under the rule naming the worse failure (on a tie, the earlier enum value). Different rules on different lines, when no sentence here names the pairing as one defect, are separate blocks even when one rewrite would fix them all.

Review output is, in order: any opening lines this skill defines, the finding blocks, one `Also seen: <file:line> - <defect> (owner: <skill>)` line per defect in the files read that no value of this skill's enum covers - one per line, blank-separated, ordered by file path, then line (no block, no severity; the owner is whichever of dart-language-patterns, flutter-widget-patterns, flutter-riverpod-patterns, flutter-navigation-patterns, flutter-networking, flutter-data-persistence, flutter-local-db-migration, flutter-adaptive-responsive, flutter-accessibility, flutter-i18n, flutter-security-patterns, flutter-error-handling, flutter-platform-channels, flutter-testing-patterns, flutter-build-release, flutter-overengineering-review covers it, or `unowned`), one `Not checked: <names> - <reason>` line per reason (names are this skill's `Category` values, or the path of a file that could not be read) when any check could not be exercised, then `No performance findings.` when there are no blocks. A check is `Not checked` when the files read reference its subject but the code that decides it was not read (an imported file, a test or platform directory, release history); a check whose subject nothing in the files read references is clean; the sentinel is emitted only when there are no blocks, `Not checked` lines or not. A check with a finding is never `Not checked`. A file in scope that could not be read is its own `Not checked` line, `Not checked: <path> - not readable`; when the file that decides a finding is unknown, `<path>` in the unconfirmed suffix reads `unknown file`. A finding whose confirmation lies in a file not read is still emitted at the severity it would have if confirmed, with `(unconfirmed: depends on <path>)` appended to its `Cost:` line, and does not move its check to `Not checked`. The files read are every file opened, whatever it was opened for: the request's scope decides which files are opened, never which defects in an opened file are reported. Invoked directly, a request to write or change code takes the implement shape, a request to review or audit takes the review shape, and a supplied symptom or bug report takes diagnose mode, whatever else the request asks for.

The closing lines - `Also seen` and `Not checked` only when they have content, the sentinel only when there are no blocks:

```
Also seen: {<file:line> - <defect> (owner: <skill>)}

Not checked: {<names> - <reason>}

No performance findings.
```

Diagnose mode opens with one line per reported symptom, `Symptom <n>: <the symptom, in the report's words>`, one per distinct failure the report describes however it is laid out (a title naming two is two lines, a paragraph of three observations is three), naming on each any premise the files read contradict (a flag the report says is on, a version it names) - the diagnosis then proceeds on what the code shows - and stating when the files read cannot cause the symptom, when they neither show its cause nor rule one out (name what would decide it: a file, a log, a measurement), or when its cause is a defect another skill owns (the `Also seen` line names it; it gets no block). Blocks for the causes of the reported symptoms come first, grouped by symptom in reported order and within a group by severity, each such block's `Cost:` line opening with `Symptom <n>:`; a cause shared by two symptoms is one block opening `Symptom 1, 2:`, placed with the lower-numbered symptom; every other defect seen in the files read follows, ordered as in review mode. The sentinel is omitted in diagnose mode; `Also seen` and `Not checked` lines are kept.

When invoked from an implementation workflow, emit a budget table:

```
| Surface | Budget | Risk | Mitigation |
|---------|--------|------|------------|
| Feed list | 16ms UI / 60Hz | 5k items, network images | builder + itemExtent, cacheWidth = slot x DPR |
| Detail hero | 8ms raster / 120Hz | blur backdrop | drop BackdropFilter, precomposed asset |
```

Budget defaults to 16ms per thread (60Hz); use 8ms for surfaces the product ships to high-refresh devices (ProMotion, 120Hz Android) - take the target from the project's stated device tier, not aspiration, and apply it to every row of that surface. Budget names both threads when both are at risk (`8ms UI + 8ms raster / 120Hz`). A Mitigation may be a verification step (`measure on device before merge`); no profile line belongs in a plan. A data-loading step belongs in the table when it runs on the UI isolate during the surface's first frames. The in-memory image cache defaults to 1000 entries and 100 MB of decoded bytes.

```
Fixed in plan: {<file:line> - <defect> | none}

Pre-existing: {<file:line> - <defect> | none}

Not read: {<path> - <reason> | none}
```

Implement mode describes the state after the plan and ends with these lines, each on its own line with a blank line between: `Fixed in plan: <file:line> - <defect>` per defect in existing code the plan corrects, or `Fixed in plan: none`; `Pre-existing: <file:line> - <defect>` per defect left in place, or `Pre-existing: none`; `Not read: <path> - <reason>` per file the plan needs that is absent, could not be read, or was not read, or `Not read: none`. A defect the plan corrects is `Fixed in plan`, and the plan must correct a defect that sits on a line the change edits, that would make the new code misbehave on first run, or that breaks the build. A defect the plan leaves in place is `Pre-existing` when it sits in code the new code calls or reads (a widget it builds counts as called; code reached only through what it calls does not); anywhere else it is not listed, and that includes an untouched line of an edited file that the new code neither calls nor reads. Code not yet written is cited as `<path> (new)`. These lines carry only defects this skill's review mode reports as its own rather than on an `Also seen` line, plus any build break; another skill's defect is that skill's to list. When this plan must correct one that is not a build break, the correction is part of the plan and gets no line here.

## Avoid

- `MediaQuery.of(context)` where `sizeOf` / `paddingOf` / `viewInsetsOf` would scope the subscription
- `RepaintBoundary` sprinkled without a before/after repaint measurement
- `ListView(children: ...)` for a list that can exceed a screen; `shrinkWrap: true` to escape an unbounded-height error
- Full-resolution decodes into thumbnails, or raising the image-cache ceiling instead of decoding smaller
- Blocking work before `runApp`, or gating the first route behind a future that could be a loading state
- `await` treated as a way to get work off the UI isolate
- Copying a large payload into an isolate to do trivial work on it
- Shipping a universal APK where an app bundle is available
- Asserting shader-jank or engine behaviour without confirming which renderer the project uses
