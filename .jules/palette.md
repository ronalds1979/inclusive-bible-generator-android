## 2024-05-18 - Added Loading States to Async Buttons

**Learning:** Missing loading indicators for async operations (fetching verses, generating content) in this app causes confusion, as the user might click the buttons multiple times.

**Action:** Add visual loading feedback to buttons (like `CircularProgressIndicator` instead of text, and disable the button while loading) for all operations that involve networking or heavy local processing.

## 2026-10-28 - Dynamic Color Contrast for Color Pickers
**Learning:** Hardcoding text colors (like black) on dynamic colored backgrounds (like a color picker button) causes severe WCAG contrast violations when dark colors are selected.
**Action:** Use `.computeLuminance()` on the selected color to dynamically switch between black and white text, ensuring accessible contrast ratios regardless of user selection.

## 2024-05-24 - [Accessible Status Messages]
**Learning:** In Flutter, dynamically updated text elements (like status or error messages) aren't automatically announced by screen readers, and hardcoded colors (like `Colors.green`) for all statuses (including errors) create severe cognitive and visual accessibility barriers.
**Action:** Wrap dynamic status text in `Semantics(liveRegion: true)` for screen reader announcements, and dynamically assign context-aware theme colors (e.g., `Theme.of(context).colorScheme.error` for errors) to ensure WCAG color contrast compliance and logical feedback.
## 2024-05-13 - Clear Inputs on TextFields
**Learning:** For forms where users might paste or input long blocks of text (like verses), manual deletion is tedious and error-prone. Providing a "clear" suffix icon button dramatically improves the flow for corrections or new inputs.
**Action:** Always consider adding `suffixIcon` clear buttons to `TextField` widgets that handle multi-line or long content to improve keyboard efficiency and accessibility for screen readers.

## 2024-05-24 - Checkbox Accessibility & Tap Targets
**Learning:** In Flutter, the default `Checkbox` widget has a very small tap target (just the icon itself), which makes it difficult for users to interact with, especially on mobile devices or for those with motor impairments.
**Action:** When using a `Checkbox` next to a label (`Text`), wrap both inside an `InkWell` (and a `Row`) to massively expand the touch target, ensuring the entire label area can be tapped to toggle the checkbox.

## 2024-05-24 - Dynamic Loading States for `ElevatedButton.icon`
**Learning:** When using `ElevatedButton.icon`, completely replacing the button's content with a `CircularProgressIndicator` during async loading removes the label text, causing the button's width to violently collapse (layout jank) and creating a disorienting UX.
**Action:** When implementing loading states on `ElevatedButton.icon`, maintain the `label` text consistently, and conditionally swap only the `icon` parameter with a `SizedBox` (matching the icon size, e.g., 16x16) containing the `CircularProgressIndicator`.

## 2024-05-24 - Dynamic Disabled States to Prevent "Dead Clicks"
**Learning:** In forms where required data is missing (e.g., empty text fields or unselected dropdowns), leaving action buttons enabled results in "dead clicks"—where the user clicks and either nothing happens, or an unhelpful error is shown. This breaks the flow and increases user frustration.
**Action:** Always dynamically disable primary action buttons (like submit, fetch, or generate) when required input fields are empty or invalid, providing immediate visual feedback on the state of the form.

## 2026-11-07 - Dynamic Contrast in ElevatedButtons
**Learning:** When styling an `ElevatedButton.icon` with a dynamic `backgroundColor`, applying dynamic contrast logic (like `computeLuminance() > 0.5 ? Colors.black : Colors.white`) directly to the `foregroundColor` inside `ElevatedButton.styleFrom()` ensures both the icon and the text remain accessible and readable. Hardcoding the text color directly on the `Text` widget fails to update the `Icon` color to match.
**Action:** Use `foregroundColor` within `ElevatedButton.styleFrom()` for consistent and accessible styling across both icons and text when the button has a dynamic or user-selected background color.
## 2024-11-09 - Fix dead button states for forms
**Learning:** Primary action buttons that depend on text inputs (like form fields) often appear in a "dead" disabled state when implemented directly in a stateless-like context, such as a large `build` method where text field typing doesn't trigger state rebuilds.
**Action:** Always wrap buttons that depend on dynamic input lengths in reactive builders (`ValueListenableBuilder` or `AnimatedBuilder` for multiple controllers) to ensure they instantly enable/disable and provide immediate, accurate visual feedback to the user.
## 2024-05-18 - Fix Multiline TextField Label Alignment
**Learning:** By default in Flutter, `TextField` labels are vertically centered. For multiline text fields (`maxLines` > 1), this causes the label to float awkwardly in the middle of the input area. Setting `alignLabelWithHint: true` forces the label to align with the top of the input.
**Action:** Always set `alignLabelWithHint: true` on `InputDecoration` when using multiline `TextField`s to ensure a proper visual hierarchy and a standard user experience.


## 2026-11-17 - Tactile Center-Snap, Custom Background Reflection & Clipboard Feedback
**Learning:** When a user chooses a custom photo or AI-generated image, leaving the built-in background dropdown displaying an unrelated preset and hiding all selection highlights in the thumbnail strip creates cognitive dissonance. Similarly, paste buttons without inline feedback leave users unsure whether the clipboard contained a valid key, and dragging text without center-snap feedback makes re-centering imprecise.
**Action:** Clear the preset dropdown selection with a contextual `hint` and prepend an active thumbnail badge when a custom/AI background is active, show live-region feedback banners for clipboard paste attempts, and provide gentle center-snap and boundary haptics on direct drag gestures.

## 2026-11-17 - Live Alt-Text/Caption Preview, Font Reset & Dialog Accessibility Parity
**Learning:** Waiting until the user triggers "Generate & Share" before displaying Alt-Text and Social Media Caption blocks copy-only accessibility workflows, and `GeminiAuthDialog` lacked empty-clipboard live-region feedback and 48dp minimum heights on its dialog actions. Additionally, the Font Size slider lacked a quick reset action analogous to the Vertical Position reset.
**Action:** Compute live Alt-Text and Caption synchronously inside Tab 4's `AnimatedBuilder` whenever verse and reference are populated, add a 48dp `Reset` button beside Font Size when modified from default `22`, and align `GeminiAuthDialog` with live-region empty-clipboard feedback and 48dp minimum action buttons.

## 2026-11-20 - Co-locate Contrast Warning with Background Dim Controls
**Learning:** Placing the low-contrast warning exclusively in the Style tab hides real-time readability feedback while users pick bright backgrounds or adjust Background Dim in the Background tab.
**Action:** Extract `_buildContrastWarningCard` into a shared helper and render it beneath Background Dim as well as below Text Color so `Auto-Dim` is immediately accessible where dim adjustments happen.

## 2026-11-23 - Same-Tab ActionChip Focus Jumps in Inclusivity Scorecard
**Learning:** An `ActionChip` `onFix` callback that only calls `_selectTab(3)` becomes a silent no-op when the user is already on Tab 3 (for example, when custom-photo Alt-Text needs a manual description).
**Action:** Pair `_selectTab(3)` with a post-frame `Scrollable.ensureVisible` and `FocusNode.requestFocus()` on the target input so fixing a scorecard item always scrolls to and focuses the exact control needed.

## 2026-12-25 - Sepia Reading Theme Accent Contrast Under OS Dark Mode
**Learning:** Sepia reading mode forces light cream surfaces (`sepiaSurface` `#F6EFE0`, `#EBE0CC`) while `Theme.of(context).colorScheme` still reflects the OS theme—so using `colors.primary` for version pills, book headings, active verse numbers, and selection/playback borders drops contrast below 1.5:1 whenever OS Dark Mode is enabled.
**Action:** Pair forced-light reading themes with a dedicated high-contrast accent constant (`sepiaAccent = Color(0xFF5D3A1A)`, >= 7:1 on `#EBE0CC`/`#F6EFE0`) instead of `colors.primary`.
