
## 2024-10-26 - [Avoid Redundant Method Calls in Loops]
**Learning:** Calling methods like `.toLowerCase()` on invariant variables inside a tight loop results in unnecessary string allocations and computation overhead, leading to performance degradation. In Flutter/Dart, optimizing string operations in parsing layers is crucial.
**Action:** Always pre-compute invariant values before looping (e.g., caching `string.toLowerCase()`) when the value is compared repeatedly against dictionary/mapping entries.
## 2024-05-18 - Optimized String Formatting in Generator
**Learning:** Using `replaceAll` inside a `.forEach` loop over `kwargs` creates multiple intermediate strings, leading to performance bottlenecks during template formatting.
**Action:** Always prefer pre-compiling a static `RegExp` and using `replaceAllMapped` in Dart to perform multi-key string replacements in a single pass without unnecessary allocations.

## 2024-10-28 - [Fast-path optimization for String replacements before Map Lookups]
**Learning:** Performing expensive string normalizations (e.g., multiple `.replaceAll()` calls) before dictionary/map lookups creates unnecessary allocations when the provided string is already correctly normalized (e.g., passing "en" instead of "English (US/UK)"). This is especially problematic in hot paths like localization lookups during UI rebuilds.
**Action:** Implement a "fast-path" pattern: check if the map `containsKey()` the raw input first. Only run the expensive normalization logic and fallback if the initial check fails.

## 2024-11-20 - [Avoid Synchronous File I/O in Async Contexts]
**Learning:** Using synchronous file I/O operations (like `existsSync` and `readAsBytesSync`) inside an asynchronous function blocks the Dart main event loop and can cause UI jank, especially when reading large custom background images.
**Action:** Always prefer asynchronous file I/O equivalents (`await exists()`, `await readAsBytes()`) within async methods in Flutter to keep the main thread free.
## 2024-05-24 - Avoid O(N) lowercase lookup loops
**Learning:** Checking for an exact dictionary match first (O(1) fast-path) can skip O(N) iterative `toLowerCase()` evaluations for well-formatted user inputs.
**Action:** Always verify if a map exact lookup `containsKey()` can be used as a fast-path before performing iterative string normalizations in fallback loops.

## 2024-05-18 - Offload Heavy Image Processing
**Learning:** Performing heavy operations such as image decoding, scaling, drawing, and encoding on the main thread in Flutter blocks the event loop and can cause severe UI jank, especially for large assets or images.
**Action:** Use `compute()` from `package:flutter/foundation.dart` to offload these heavy synchronous tasks (like `img.decodeImage`, `img.encodePng` from the `image` package) to a background isolate.

## 2025-02-12 - [Avoid Repetitive String Operations in Widget Build Methods]
**Learning:** Performing multiple expensive string operations (like `.toLowerCase().contains()`) directly inline within a Flutter `build()` method creates redundant computations and object allocations every time the widget rebuilds. This is especially problematic in forms where `setState` runs frequently (e.g., on every keystroke).
**Action:** Extract repetitive string computations into cached local variables at the top of the `build()` method, or wrap the specific UI component in a `Builder` widget to cache the values locally and prevent redundant operations across the widget tree.
## 2024-05-20 - Prevent Full-Page Rebuilds
**Learning:** Rebuilding the entire page via setState inside onChanged for TextFields is a major performance bottleneck in Flutter forms.
**Action:** Use ValueListenableBuilder for single controllers (like conditional suffix icons) and AnimatedBuilder with Listenable.merge for dependent UI components (like live previews) to localize rebuilds to only the necessary widgets.

## 2025-02-13 - [Pre-compile RegExp and Cache Listenable.merge]
**Learning:** Re-instantiating `RegExp` patterns inside methods called frequently and passing inline `Listenable.merge` inside `build` blocks in Flutter (which instantiates a new listener proxy each time) causes unnecessary object allocations and GC churn, affecting runtime performance.
**Action:** Extract `RegExp` patterns to `static final` fields so they compile only once. Cache dynamic Listeners (like `Listenable.merge`) inside a `State`'s `initState` to reuse the instance during widget rebuilds.

## 2025-02-14 - [Avoid `compositeImage` for simple static masks]
**Learning:** Creating a new `img.Image` object just to act as an overlay (like a 50% opacity black mask) and applying it using `img.compositeImage` is extremely slow and memory intensive, as it performs full alpha blending computations across two large byte buffers.
**Action:** For simple overlays (like darkening an image by 50%), use an in-place manual iteration (e.g., `p.r = p.r ~/ 2`) to divide the pixel values directly. This avoids unnecessary allocations and skips the heavy alpha math, improving performance by >5x.

## 2024-05-18 - [Avoid Multiple Inline Widget Builders for Static Checks]
**Learning:** In Flutter, wrapping components in multiple inline `Builder` widgets to compute derived state flags (like `.contains("error")`) based on a single `setState` variable creates unnecessary widget tree depth and redundant string allocations on every single frame rebuild. This pattern scales poorly as the UI complexity increases.
**Action:** Extract the derived boolean states directly to the State class, calculate them once during `setState`, and use them natively without intermediate `Builder` widgets to keep the widget tree shallow and fast.

## 2026-11-17 - ValueNotifier for Font Color, Cached Background Labels & Canvas Paint Reuse
**Learning:** Calling `setState` inside `ColorPicker.onColorChanged` triggers full-page rebuilds at pointer drag frequency, while rebuilding background dropdown items / `_formatBackgroundName` with an inline `RegExp` and calling `.toLowerCase()` across all 66 books per keystroke adds needless frame allocations. In `renderSceneToPng`, allocating new `Paint` and `ui.Gradient.radial` objects inside ray/wash/layer/bokeh loops wastes native Skia/shader allocations.
**Action:** Move `fontColor` to a `ValueNotifier<Color>` wired to `VersePreviewCard.fontColorListenable` and the contrast banner; cache formatted background labels and `DropdownMenuItem`s in `_MyHomePageState`; pre-index lowercase book names when opening `_showBookSearchSheet`; and hoist reusable `Paint` objects out of `renderSceneToPng` loops.

## 2026-11-20 - Cache FutureBuilder Futures Inside ListView Builders
**Learning:** Invoking `StockPhotoService.fetchThumbnailBytes()` directly inside `ListView.separated`'s `itemBuilder` -> `FutureBuilder` creates a brand new `Future` and fires duplicate HTTPS thumbnail requests (plus loading spinner flashes) on every selection `setState` or horizontal scroll.
**Action:** Memoize thumbnail `Future<Uint8List>` instances by URL in `_StockPhotoSearchCardState`, clearing on new searches and removing failed futures on error so retries remain possible.

## 2026-11-21 - Memoize Fitting Font Size Across Color Drags & Clamped Slider Overflow
**Learning:** `VersePreviewCard`'s `_textAnimation` merges `fontColorListenable` with layout-affecting listenables, causing 60Hz color drags and clamped font-size slider drags to re-run `resolveFittingFontSize`'s 12-iteration `TextPainter.layout()` binary search (up to 28 layouts/frame).
**Action:** Memoize `resolveFittingFontSize` in `_VersePreviewCardState` keyed by a Dart record of layout-affecting inputs plus `requestedFontSize` (and cache the `[8.0, 120.0]` overflow result above the first failing size) to skip redundant `TextPainter.layout()` calls.

## 2026-11-30 - Scope ValueListenableBuilder Away From ColorPicker During Drags
**Learning:** Wrapping flutter_colorpicker's ColorPicker inside ValueListenableBuilder<Color> causes 60Hz pointer drags to rebuild the entire picker tree and invoke ColorPicker.didUpdateWidget(), which recomputes HSVColor.fromColor(widget.pickerColor) on every tick.
**Action:** Keep ColorPicker (initialized with previousColor) outside ValueListenableBuilder<Color> and scope the listener strictly to the live-region color-name Text label.

## 2026-12-07 - Lazy-Mount Creator Workspace Symmetrically to Bible Tab
**Learning:** Because `MyHomePage` opens on Tab 0 (`BibleReaderTab`) and wraps both primary workspaces in an `IndexedStack`, building `previewWidget` (`VersePreviewCard`), `creatorStepTabs`, and all 4 Creator tabs directly inside `build()` eagerly mounts the entire Creator tree (and runs `VersePreviewCard`'s `TextPainter` binary search and background `ResizeImage` decode) on cold launch and during every Bible-tab state change.
**Action:** Keep Creator workspace construction inside `_buildCreatorWorkspace` gated by `_creatorTabVisited` (mirroring `_bibleTabVisited` + `_buildBibleReaderWorkspace`) so neither hidden primary workspace is built until first visited.

## 2026-12-08 - Parallelize Bible Chapter Cache Probe and Cache Sorted Verse Keys
**Learning:** In `BibleReaderTab._loadChapter()`, awaiting `offlineCache.hasChapter()` sequentially before starting `GetBibleAPI.getChapterVerses()` forces `path_provider` + filesystem `exists()` latency onto the critical path before the network request begins. Meanwhile, calling `_verses.keys.toList()..sort()` inside `_buildChapterBody()` and 7 audio/keyboard handlers re-allocates and re-sorts all verse numbers (up to 176 in Psalm 119) on every verse tap, highlight, and TTS tick, alongside per-tile `makeKey()` string interpolation.
**Action:** Start `offlineCache.hasChapter()` concurrently with the chapter fetch in `_loadChapter()`, compute `_sortedVerseNums` and `_verseHighlightKeys` once per loaded chapter, and hoist inline `RegExp` patterns in `BibleReaderTabState` to `static final` fields.

## 2026-12-13 - Omit Reading-Ruler AnimatedOpacity & Hoist Verse Tile Styles in BibleReaderTab
**Learning:** Inside `BibleReaderTabState._buildChapterBody()`, wrapping every `ListView.builder` verse tile in `AnimatedOpacity` even when `readingRulerEnabled` is `false` mounts `AnimationController`/`FadeTransition` layers for every visible verse, while calling `MediaQuery.of(context)`, `TextStyle.copyWith()`, `_t()`, and `BoxDecoration()` inside `itemBuilder` repeats invariant allocations across all visible tiles on every verse tap or TTS tick.
**Action:** Hoist invariant verse/number `TextStyle`s, `BoxDecoration`s, `disableAnimations`, and semantic locale strings above `ListView.builder`, omit `BoxDecoration` on plain unhighlighted/unselected tiles, and wrap verse tiles in `AnimatedOpacity` only when `readingRulerEnabled` is `true` (preserving `_verseKeys[vNum]` on the outer `Padding` when omitted). Cut 100 verse-tap rebuilds by ~24% (`8389 ms` -> `6398 ms`).

## 2026-12-14 - Scope BibleReaderTab Selection, Highlight & TTS-Tick Rebuilds via ValueNotifier
**Learning:** Calling `setState()` on `BibleReaderTabState` for verse taps, highlight toggles, focus navigation, and per-verse TTS playback ticks forces `_buildTopReaderBar`, `ListView.builder`, and every visible verse tile to rebuild even though only 1–2 verses and the action/audio bar changed. Note that `readSlice()` inside `_BibleVerseTileHost` must read live `_playingVerse ?? _focusedVerse` (not a local captured in `_buildChapterBody()`) so Reading Ruler focus updates without a parent rebuild.
**Action:** Drive verse selection/highlight/TTS-tick updates through `_verseUiRevision` (`ValueNotifier<int>`) and scope `ListView.builder` items with `_BibleVerseTileHost` so only tiles whose `(isSelected, isPlaying, isRulerActive, highlight)` tuple changed rebuild. Cut 100-tap Psalm 119 widget benchmark time by ~36% (`2867 ms` -> `1841 ms`).

## 2026-12-15 - Do Not Reuse `TextPainter` Across Changing `fontSize` in `resolveFittingFontSize`
**Learning:** Reusing a single `TextPainter` and mutating `.text = TextSpan(...)` inside `VersePreviewCard.resolveFittingFontSize()`'s 12-iteration binary search made 500 overflowing resolutions ~52% slower (`466–484 ms` → `715–733 ms`) because Flutter's `TextPainter.text` setter performs deep `TextStyle` equality, `_text.compareTo(value)`, and `_layoutTemplate` disposal before `markNeedsLayout()`.
**Action:** Keep fresh short-lived `TextPainter` instances per size probe in `resolveFittingFontSize()` (already gated by `_VersePreviewCardState`'s memoization cache).

## 2026-12-15 - Memoize Offstage `BibleReaderTab` & Lazy-Mount Creator Step Tabs
**Learning:** Even with `_creatorTabVisited` gating the Creator workspace, opening Share eagerly built all 4 Creator step tabs (`Verse`, `Background`, `Style`, `Audio & Text`) inside `IndexedStack`, and every `_MyHomePageState.setState()` in Creator mode recreated `BibleReaderTab` with 4 inline closures—forcing `didUpdateWidget` and full offstage `BibleReaderTab` rebuilds across ~20 mounted verse tiles.
**Action:** Memoize `BibleReaderTab` in `_buildBibleReaderWorkspace()` keyed by its input record with method tear-offs so `Element.updateChild` short-circuits in O(1), and track `_visitedCreatorSteps` so unvisited Creator tabs render `const SizedBox.shrink()` until opened. Cut Share-open benchmark from `860 ms` to `626 ms` (-27.2%) and 20 Creator aspect-ratio toggles from `1777 ms` to `1406 ms` (-20.9%).

## 2026-12-23 - Use `MediaQuery.disableAnimationsOf(context)` in `BibleReaderTabState.build()`
**Learning:** Calling `MediaQuery.of(context).disableAnimations` inside `BibleReaderTabState.build()` subscribes `BibleReaderTabState` to the entire `MediaQueryData` (including `viewInsets`), causing 60–120Hz keyboard show/hide animations in Creator mode to rebuild the offstage `BibleReaderTab` and bypass `_buildBibleReaderWorkspace` memoization.
**Action:** Use `MediaQuery.disableAnimationsOf(context)` instead of `MediaQuery.of(context).disableAnimations` in `BibleReaderTabState` so `BibleReaderTab` never subscribes to `viewInsets`, `size`, or `padding` changes.

