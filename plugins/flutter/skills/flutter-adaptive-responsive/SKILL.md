---
name: flutter-adaptive-responsive
description: "Build adaptive Flutter UI: platform tiers, Material vs Cupertino, LayoutBuilder/MediaQuery breakpoints, safe areas, input modality, desktop and web."
metadata:
  category: mobile
  tags: [flutter, dart, adaptive, responsive, layout, mediaquery, cupertino, desktop, web, platform-tiers]
user-invocable: false
---

# Flutter Adaptive and Responsive UI

> This skill owns the **platform tier convention** (first pattern below). `flutter-accessibility` and `flutter-i18n` reference it rather than restating it. Constraint mechanics (`Expanded`, unbounded-constraint errors, `const`) belong to `flutter-widget-patterns`; route-level web URL strategy belongs to `flutter-navigation-patterns`.

## When to Use

- Building or reviewing a screen that must work on more than one form factor, orientation, or platform
- Choosing between Material, Cupertino, and `.adaptive` widgets, or deciding whether a platform difference is worth branching on
- Deciding where a layout switches between one-pane and multi-pane, and whether the switch reads a constraint or the screen
- A platform target directory is added to the project, or a bug reproduces only on tablet, desktop, web, split-screen, or a folded device

## Rules

- Every pattern and every finding declares its tiers. Mobile is assumed unless the project says otherwise; desktop and web are addressed only when the project targets them (a target directory, or the project CLAUDE.md when no platform directory is visible)
- Layout switches on the constraints the parent granted (`LayoutBuilder`), not on the whole app window (`MediaQuery.sizeOf`). Window size is correct only for decisions that are genuinely about the window: system chrome, insets, orientation, and which full-window route to open (bottom sheet or dialog)
- Breakpoints live in one named place and are referenced by name. A magic `600` inline in a widget is a defect
- Platform branching reads `Theme.of(context).platform`, never `Platform.isX` from `dart:io`. `dart:io` throws on web and ignores the theme override that tests and previews rely on
- Prefer an `.adaptive` constructor over a hand-rolled `if (isIOS)` branch. Branch by hand only when the two platforms need genuinely different interaction, not different paint
- Pick one design language per app (Material by default) and stay in it. A Cupertino control inside an otherwise Material screen is an inconsistency, not an adaptation
- Insets are read, never assumed: `SafeArea` or `MediaQuery.paddingOf` for cutouts and system bars, `MediaQuery.viewInsetsOf` for the keyboard. No hardcoded status-bar or notch heights
- Any surface that can receive text input or a scroll must survive a keyboard, a rotation, and a window resize without clipping or losing scroll position
- Every interactive element is reachable and operable by keyboard once desktop or web is a target; pointer affordances (hover, cursor, right-click) are additive, never the only path to an action
- Web removes capabilities rather than adding them: no `dart:io`, no native host behind a `MethodChannel` (only a registered Dart web-plugin handler can answer), no secure-storage guarantee. Code paths that need them are behind a capability check with a defined web fallback

## Patterns

### Platform tiers

Coverage degrades predictably instead of expanding into a full platform matrix.

| Tier | Platforms | Detect | Coverage |
|------|-----------|--------|----------|
| **Primary** | Android, iOS | assumed unless stated otherwise | Full. Every pattern applies and is expected to be correct. |
| **Secondary** | Windows, macOS, Linux | `windows/` `macos/` `linux/` present | Covered as caveats. |
| **Tertiary** | Web | `web/` present | Covered as constraints. |

**Desktop caveats (secondary).** Window size and minimum size, mouse and keyboard input, focus traversal order, right-click and context menus, native file dialogs, `dart:io` available, packaging (MSIX / DMG / AppImage), and sandboxing that differs per OS: the macOS template enables App Sandbox, so network and file access need entitlements; snap and Flatpak confine Linux apps the same way; Windows MSIX runs full-trust.

**Web constraints (tertiary).** No `dart:io`, no native host for platform channels (JS interop instead), URL strategy and deep links, deferred loading and initial bundle size, renderer differences in text metrics and paint, PWA and service-worker caching, and **no secure-storage guarantee** - browser storage is not an OS keystore.

When the platform targets cannot be determined, assume Mobile only and say so once rather than silently reviewing against all three tiers.

### Material vs Cupertino and adaptive widgets

*Tiers: All.*

```dart
// Bad - dart:io throws on web, and ignores the ThemeData.platform override tests set
if (Platform.isIOS) return CupertinoSwitch(value: v, onChanged: onChanged);
return Switch(value: v, onChanged: onChanged);

// Good - one constructor, correct on every tier
Switch.adaptive(value: v, onChanged: onChanged);
```

The `.adaptive` family (`Switch.adaptive`, `Slider.adaptive`, `CircularProgressIndicator.adaptive`, `AlertDialog.adaptive`, `showAdaptiveDialog`) renders Cupertino on iOS and macOS and Material elsewhere, with no branch to maintain for the controls. `AlertDialog.adaptive` adapts only the shell: its actions stay Material unless picked by `Theme.of(context).platform`, and content that needs a Material ancestor (a `TextField`) throws on iOS and macOS.

When you must branch, read the theme:

```dart
// Good - respects ThemeData.platform, so previews and widget tests can force either
final isApple = switch (Theme.of(context).platform) {
  TargetPlatform.iOS || TargetPlatform.macOS => true,
  _ => false,
};
```

`defaultTargetPlatform` is the fallback for code with no `BuildContext`; it does not see the theme override. Branch on *interaction* (a swipe-to-dismiss gesture iOS users expect, a menu bar desktop users expect), not on paint that `.adaptive` already handles.

### Breakpoints and where the number comes from

*Tiers: All.*

Material 3 window size classes give a default set. Name them once, in the app's own constants class (below it is `WindowSize`; `flutter_adaptive_scaffold` ships an unrelated `Breakpoints` class), and never inline the number.

| Class | Width (dp) | Typical layout |
|-------|-----------|----------------|
| Compact | < 600 | one pane, bottom `NavigationBar` |
| Medium | 600 - 839 | one pane wider, `NavigationRail` collapsed |
| Expanded | 840 - 1199 | two panes, `NavigationRail` |
| Large / Extra-large | >= 1200 | two or three panes, expanded `NavigationRail` (or `NavigationDrawer`) |

```dart
// Bad - reads the whole app window; wrong in a dialog, a side sheet, one pane of two, or beside a NavigationRail
if (MediaQuery.sizeOf(context).width > 840) return TwoPane();

// Good - the Expanded class boundary (inclusive, per Material 3), named, read from what this widget was actually granted
abstract final class WindowSize { static const medium = 600.0; static const expanded = 840.0; }

LayoutBuilder(
  builder: (context, c) => Row(children: [
    const Expanded(child: Pane()), // same position on both sides of the breakpoint, so its state survives
    if (c.maxWidth >= WindowSize.expanded) const Expanded(child: Detail()),
  ]),
);
```

`MediaQuery.sizeOf` describes the window, so it is right for system-level decisions and wrong for widget-level ones. A widget that reads the window renders correctly full-width and incorrectly inside a pane, a side sheet, or a dialog, where it is granted less than the window.

Use the scoped accessors (`MediaQuery.sizeOf`, `paddingOf`, `viewInsetsOf`, `orientationOf`) rather than `MediaQuery.of(context)`: the latter subscribes the widget to *every* media-query change, so a keyboard opening rebuilds widgets that only cared about width.

### Safe areas, cutouts, and the keyboard

*Tiers: Mobile primary; desktop and web have padding of zero but the code is identical.*

```dart
// Bad - invented constant; wrong on every device with a cutout or a gesture bar
Padding(padding: const EdgeInsets.only(top: 24), child: content)

// Good
SafeArea(child: content)
```

`SafeArea` consumes the intrusions; `MediaQuery.paddingOf(context)` reports them when you need the number (for example to pad a scroll view's content while letting it paint under the status bar). iOS draws behind the system bars, Android 15 enforces edge-to-edge for apps targeting SDK 35 (earlier Android only under a translucent status bar unless `SystemUiMode.edgeToEdge` is set), so reading the padding is never optional.

```dart
// Bad - a field pinned to the bottom of a full-screen Stack; the keyboard covers it
Stack(children: [content, Positioned(left: 0, right: 0, bottom: 0, child: TextField(controller: c))])

// Good - the bottom-anchored field lifts by exactly the keyboard height
Stack(children: [content, Positioned(left: 0, right: 0, bottom: MediaQuery.viewInsetsOf(context).bottom, child: TextField(controller: c))])
```

`viewInsets` is the keyboard (and other system overlays that obscure content); `padding` is the notch, status bar, and gesture area. `Scaffold` handles the common case via `resizeToAvoidBottomInset`: any body it resizes, a `Stack` with a `Positioned(bottom: 0)` child included, is not this defect; it breaks in a custom bottom sheet, an overlay or route outside a resizing `Scaffold`, or a `Scaffold` with `resizeToAvoidBottomInset: false`.

### Input modality

*Tiers: touch on all; hover, cursor, and right-click on Desktop and Web; keyboard on Desktop and Web, and on Mobile whenever a hardware keyboard is attached.*

```dart
// Bad - the only way to delete is a long-press; a mouse user cannot discover it and a keyboard user cannot perform it
GestureDetector(onLongPress: _delete, child: tile)

// Good - long-press, secondary click, and a focusable overflow button reach one intent
InkWell(
  onTap: _open,
  onLongPress: _showActions,
  onSecondaryTap: _showActions,
  child: Row(children: [
    Expanded(child: tile),
    IconButton(icon: const Icon(Icons.more_vert), tooltip: l10n.moreActions, onPressed: _showActions),
  ]),
)
```

Treat modalities as additive paths to the same intent. A hover-only affordance is invisible on touch; a long-press-only affordance is undiscoverable with a mouse; a gesture-only affordance is unreachable by keyboard. `InkWell` gives focus and Enter/Space activation; its default cursor is the click cursor at the 3.29 floor but, on current stable (3.44), only on web - native desktop shows the basic arrow unless `mouseCursor: SystemMouseCursors.click` is passed. The overflow button gives keyboard users the menu.

Keyboard shortcuts are declared, not hand-detected in a raw key listener:

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart'; // LogicalKeyboardKey

class SaveIntent extends Intent {
  const SaveIntent();
}

Shortcuts(
  shortcuts: {
    const SingleActivator(LogicalKeyboardKey.keyS, control: true): const SaveIntent(), // Windows, Linux, web
    const SingleActivator(LogicalKeyboardKey.keyS, meta: true): const SaveIntent(),    // macOS
  },
  child: Actions(
    actions: {SaveIntent: CallbackAction<SaveIntent>(onInvoke: (_) => _save())},   // _save is the screen's save action
    child: child,
  ),
)
```

`MenuAnchor` supplies desktop-style context and dropdown menus. Focus traversal order is shared with accessibility - see `flutter-accessibility`.

### Orientation, foldables, and large screens

*Tiers: Mobile primary; desktop resizing exercises the same code paths.*

```dart
// Bad - loses scroll position, controller state, and any in-progress input on rotate
if (MediaQuery.orientationOf(context) == Orientation.portrait) {
  return PortraitScreen(items: items);
}
return LandscapeScreen(items: items);

// Good - one tree, different arrangement; element identity and state survive the change
return Flex(
  direction: isWide ? Axis.horizontal : Axis.vertical,
  children: const [Pane(), Detail()],
);
```

Rotation and resize rebuild with new constraints; two disjoint trees mean the framework tears down one subtree and builds the other, discarding its state. Reuse the same widgets and change their arrangement.

Locking orientation with `SystemChrome.setPreferredOrientations` is a product decision, not a fix for a layout that overflows in landscape; it does nothing on desktop, on web it applies only where the browser supports orientation lock, and Android 16 (apps targeting API 36) and iPad multitasking ignore it on large screens.

Foldables and hinged devices report `MediaQuery.displayFeaturesOf(context)`, which also lists camera cutouts. Content must not be placed across a hinge or a half-opened fold: split the available area at a `hinge`, or at a `fold` whose state is `postureHalfOpened`; a `cutout` is `SafeArea`'s job, and a flat fold with zero-width bounds splits nothing. A hinge splits the panes at the hinge even when width alone would choose one pane. Width alone is not enough to detect this, because an unfolded device is simply wide.

### Desktop windowing

*Tiers: Desktop only.*

Flutter has no stable Dart API for window sizing (where windowing APIs exist they are experimental and flag-gated). The initial and minimum window size is set in the native runner sources (`windows/runner/`, `macos/Runner/MainFlutterWindow.swift`, `linux/runner/`), or through a window-management package. Two consequences:

- A desktop target with no minimum size ships a window the user can drag to 200px wide. Every layout must either survive that or the runner must set a floor.
- Layout that assumes a phone aspect ratio produces enormous line lengths at 2560px. Constrain reading-width content with `Center(child: ConstrainedBox(constraints: const BoxConstraints(maxWidth: 720), child: ...))` - the loosening parent is required, because a tight parent (a `ListView` child, a stretched `Column`) overrides the box on its own - rather than letting text stretch the full window. A floor of about 360 x 600 logical pixels keeps the compact layouts valid.

Desktop also expects: real focus traversal, context menus on right-click, native file pickers rather than an in-app browser, and macOS entitlements for anything the App Sandbox gates.

### Web constraints

*Tiers: Web only.*

```dart
// Bad - compiles for mobile, throws at runtime on web
final dir = await getApplicationDocumentsDirectory(); // dart:io path

// Good - the branch is explicit and the web path is defined, not accidental
if (kIsWeb) return _webCache.read(key);
return _fileCache.read(key);
```

| Constraint | Consequence |
|------------|-------------|
| No `dart:io` | file, socket, and `Platform.isX` code needs a web branch or a conditional import |
| No native host for `MethodChannel` | native integrations need JS interop; a plugin without web support fails at runtime, not compile time |
| Initial bundle size | large screens or heavy dependencies belong behind `deferred as` imports and `loadLibrary()` |
| Renderer differences | text metrics and paint differ from mobile; verify layout on the web build, not on a mobile emulator |
| URL strategy and deep links | see `flutter-navigation-patterns` |
| PWA and service worker | at the 3.29 floor the generated worker caches the shell and can serve a stale build after deploy; on current stable (checked on 3.44) it only unregisters itself, so offline support needs your own worker and staleness comes from HTTP cache headers |
| **No secure storage** | tokens in browser storage are readable; treat web as unable to hold a long-lived secret |

## Output Format

When invoked from an implementation workflow, emit the adaptive plan:

```
Tiers: {comma-separated from Mobile, Desktop, Web} (source: {platform directories | project CLAUDE.md | assumed})

Design language: {Material | Cupertino}

Breakpoints: {file:line of the named constants | <path> (new) | none defined}

Window floor: {size set in runner | window-management package | set by this plan in <file> | none - set one | N/A (no Desktop tier)}

| Surface | Tiers | Layout switch | Adaptive widgets | Insets | Input paths |
|---------|-------|---------------|------------------|--------|-------------|
| {surface} | {All \| subset} | {constraint @ breakpoint -> arrangement} | {.adaptive constructors or navigation component} | {SafeArea \| paddingOf \| viewInsets \| none, comma-separated} | {modalities} |
```

For example: `OrderList | All | LayoutBuilder @ expanded -> two pane | NavigationBar / NavigationRail | SafeArea | tap, keyboard` and `FilterSheet | Mobile | MediaQuery.sizeOf @ medium -> dialog, below -> bottom sheet | showAdaptiveDialog | viewInsets | tap, keyboard`. Platform directories win over CLAUDE.md when both exist. The `Tiers` cell is `All` or a comma-separated subset of the header's tiers; a tier may name its present platforms, as in `Desktop (macOS)`, and a row may name a form factor (tablet, foldable) inside a tier. A surface absent on a tier lists only the tiers it exists on; where it is read-only, Layout switch says so. `Window floor: set by this plan in <file>` is also a `Fixed in plan` line; new breakpoint constants live beside the theme (`lib/app/window_size.dart (new)`).

```
Fixed in plan: {<file:line> - <defect> | none}

Pre-existing: {<file:line> - <defect> | none}

Not read: {<path> - <reason> | none}
```

Implement mode describes the state after the plan and ends with these lines, each on its own line with a blank line between: `Fixed in plan: <file:line> - <defect>` per defect in existing code the plan corrects, or `Fixed in plan: none`; `Pre-existing: <file:line> - <defect>` per defect left in place, or `Pre-existing: none`; `Not read: <path> - <reason>` per file the plan needs that is absent, could not be read, or was not read, or `Not read: none`. A defect the plan corrects is `Fixed in plan`, and the plan must correct a defect that sits on a line the change edits, that would make the new code misbehave on first run, or that breaks the build. A defect the plan leaves in place is `Pre-existing` when it sits in code the new code calls or reads (a widget it builds counts as called; code reached only through what it calls does not); anywhere else it is not listed, and that includes an untouched line of an edited file that the new code neither calls nor reads. Code not yet written is cited as `<path> (new)`. These lines carry only defects this skill's review mode reports as its own rather than on an `Also seen` line, plus any build break; another skill's defect is that skill's to list. When this plan must correct one that is not a build break, the correction is part of the plan and gets no line here.

When invoked from a review workflow or directly to diagnose a form-factor bug, emit one block per finding:

```
### [{Blocker | High | Medium | Low}] {file:line}

- Area: Adaptive
- Check: {Platform-Tier | Adaptive-Widget | Breakpoint | Safe-Area | Input-Modality | Orientation | Desktop-Window | Web-Constraint}
- Tier: {Mobile | Desktop | Web | All}
- Code: {one-line citation}
- Impact: {what the user cannot see, reach, or do}
- Fix: {concrete edit}
```

Tier is comma-separated when more than one applies.

**Severity calibration.** `Blocker` = content unreachable or an action impossible on a declared target tier (clipped behind the keyboard, off-screen past a cutout, a runtime throw on web from `dart:io` or an unguarded platform channel). `High` = a declared tier is visibly broken but usable (including window-size branching that renders the wrong layout where the widget is granted less than the window - a pane, a side sheet, a dialog - or a desktop target with no minimum window size and no layout floor - `Desktop-Window`), or in-progress user state is discarded by a rotation, fold, or resize, or a long-lived secret is held in browser storage on a declared web tier, or an action reachable through one modality only on a tier where another modality is primary (`Input-Modality`), or a status bar or keyboard inset overlapping content that stays reachable (`Safe-Area` - the keyboard inset is always `Safe-Area`). `Medium` = correct output in every declared layout produced by fragile means (window-size branching that happens to hold, inline breakpoint), a hand-picked control from the other design language in an otherwise consistent screen (`.adaptive` output is not one), or unbounded reading width on a desktop tier. `Low` = naming and organization, or a `MediaQuery.of` read where a scoped accessor exists (extra rebuilds only). When a finding matches two bands, the higher band wins. A tier does not lower severity: a finding on a declared secondary or tertiary tier is graded as it would be on mobile. A dependency with no implementation for a declared tier, used on that tier, is `Web-Constraint` or `Desktop-Window`. `Platform-Tier` is clean when no file read branches on a tier the project does not target.

When one line fits two Checks, file it under the Check naming the failure on the worst affected tier: a `Platform.isX` read that throws on web is `Web-Constraint`. A Check whose violation was filed under another Check is not listed as clean.

**Label mapping for the umbrella review:** `Blocker`, `High` -> `[Must]`; `Medium`, `Low` -> `[Recommend]`.

Findings are raised only for tiers the project actually targets. Review and diagnose output opens with the `Tiers:` line alone (none of the other header lines; in diagnose mode it precedes the `Symptom` lines); platform directories win over CLAUDE.md when both exist, and when the tier set is unknown it reads `Tiers: Mobile (source: assumed)` and findings stay on mobile.

Blocks are one per defect, ordered by severity, then file path (repository-relative, byte order), then line, then enum order. A file seen only as a diff is cited at its post-change line, counted from the hunk header. A defect is one rule at one fix site: the same rule broken at N sites that each need their own edit is N blocks; the same rule broken at N sites that one edit fixes (an existing declaration, shared helper, or config key) is one block anchored on the line to edit, naming the other sites as `also <file:line>` on its citation line (the block's `Code:` line); one line breaking two rules with two different fixes is two blocks, with one fix it is one block under the rule naming the worse failure (on a tie, the earlier enum value). Different rules on different lines, when no sentence here names the pairing as one defect, are separate blocks even when one rewrite would fix them all.

Review output is, in order: any opening lines this skill defines, the finding blocks, one `Also seen: <file:line> - <defect> (owner: <skill>)` line per defect in the files read that no value of this skill's enum covers - one per line, blank-separated, ordered by file path, then line (no block, no severity; the owner is whichever of dart-language-patterns, flutter-widget-patterns, flutter-riverpod-patterns, flutter-navigation-patterns, flutter-networking, flutter-data-persistence, flutter-local-db-migration, flutter-accessibility, flutter-i18n, flutter-performance, flutter-security-patterns, flutter-error-handling, flutter-platform-channels, flutter-testing-patterns, flutter-build-release, flutter-overengineering-review covers it, or `unowned`), one `Not checked: <names> - <reason>` line per reason (names are this skill's `Check` values, or the path of a file that could not be read) when any check could not be exercised, then the `Checks clean:` line. A check is `Not checked` when the files read reference its subject but the code that decides it was not read (an imported file, a test or platform directory, release history); a check whose subject nothing in the files read references is clean and is listed on `Checks clean:`; a check on the `Not checked` line is not. A check with a finding is never `Not checked`. A file in scope that could not be read is its own `Not checked` line, `Not checked: <path> - not readable`; when the file that decides a finding is unknown, `<path>` in the unconfirmed suffix reads `unknown file`. A finding whose confirmation lies in a file not read is still emitted at the severity it would have if confirmed, with `(unconfirmed: depends on <path>)` appended to its `Impact:` line, and does not move its check to `Not checked`. The files read are every file opened, whatever it was opened for: the request's scope decides which files are opened, never which defects in an opened file are reported. Invoked directly, a request to write or change code takes the implement shape, a request to review or audit takes the review shape, and a supplied symptom or bug report takes diagnose mode, whatever else the request asks for.

The closing lines - `Also seen` and `Not checked` only when they have content, `Checks clean:` in review mode:

```
Also seen: {<file:line> - <defect> (owner: <skill>)}

Not checked: {<names> - <reason>}

Checks clean: {comma-separated Check values with zero findings | none}
```

Diagnose mode follows the `Tiers:` line with one line per reported symptom, `Symptom <n>: <the symptom, in the report's words>`, one per distinct failure the report describes however it is laid out (a title naming two is two lines, a paragraph of three observations is three), naming on each any premise the files read contradict (a flag the report says is on, a version it names) - the diagnosis then proceeds on what the code shows - and stating when the files read cannot cause the symptom, when they neither show its cause nor rule one out (name what would decide it: a file, a log, a measurement), or when its cause is a defect another skill owns (the `Also seen` line names it; it gets no block). Blocks for the causes of the reported symptoms come first, grouped by symptom in reported order and within a group by severity, each such block's `Impact:` line opening with `Symptom <n>:`; a cause shared by two symptoms is one block opening `Symptom 1, 2:`, placed with the lower-numbered symptom; every other defect seen in the files read follows, ordered as in review mode. The `Checks clean:` line is omitted in diagnose mode; `Also seen` and `Not checked` lines are kept.

## Avoid

- `MediaQuery.of(context)` where a scoped accessor exists - it subscribes to every media-query change
- Two separate widget trees for portrait and landscape - state does not survive the swap
- Hover-only or long-press-only affordances as the sole path to an action
- Locking orientation to hide a landscape overflow
- Width alone as a foldable check - read `displayFeatures`
- Shipping a desktop target with no minimum window size and no layout floor
- Reviewing or building for a tier the project does not target
