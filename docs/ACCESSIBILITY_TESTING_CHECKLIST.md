# Real-Device Accessibility Testing Checklist

Automated Flutter tests verify touch targets (`>= 48×48dp`), semantic labels, WCAG contrast ratios, and 320px @ 200% text reflow. Use this checklist on a physical Android device before each release to verify real assistive-technology behavior.

## 1. TalkBack (Screen Reader)
- [ ] **Bible tab reading order**: Swipe right through the top reader bar (Book/Chapter → Version → Appearance → Save Offline → Voice → Play → Search) → Chapter heading → Verse 1..N → Previous/Next chapter → Bottom navigation bar.
- [ ] **No TalkBack + TTS overlap**: Start chapter audio while TalkBack is active. Confirm TalkBack does *not* repeatedly interrupt chapter narration on every verse advance.
- [ ] **Selection announcements**: Double-tap a verse to select it. Confirm TalkBack announces `"1 verse(s) selected, actions available"`, and swiping reaches the highlighters, Simplify, Copy, and Share buttons.
- [ ] **Highlight labels**: Apply Yellow, Green, Pink, or Blue highlight. Confirm TalkBack announces the highlight name along with the verse number and text.

## 2. Switch Access & Hardware Keyboard
- [ ] **Focus visibility**: Connect a Bluetooth keyboard or enable Switch Access. Confirm every control shows a clear focus indicator.
- [ ] **Keyboard shortcuts in Bible tab**:
  - `↓` / `↑`: Move verse focus
  - `Enter` / `Space`: Toggle selection on focused verse
  - `←` / `→`: Previous / Next chapter
  - `P`: Play / Pause chapter audio

## 3. Low Vision, Dyslexia & Daltonism (CVD)
- [ ] **System 200% Font Scale + Display Size Large**: Verify zero clipping or overflow in Bible tab, Reading Appearance sheet, and Verse generator.
- [ ] **Dyslexia-Friendly Reading**: Open `Aa` → toggle **Dyslexia-Friendly Reading**. Confirm Atkinson Hyperlegible font, `>= 18 pt` size, and wide letter/word/line spacing.
- [ ] **Reading Ruler & Sepia Theme**: Enable **Reading Ruler** and **Sepia** theme. Confirm non-focused verses dim cleanly and text contrast remains sharp.
- [ ] **Color-Blindness**: Enable **Color-Blind Friendly UI** in Advanced Features and verify every highlight shows both its geometric symbol and color label.

## 4. Deaf & Hard-of-Hearing
- [ ] **Shared MP4 Captions**: Select a verse, enable **Include Audio (TTS)**, tap **Generate & Share**, and play the resulting MP4 in WhatsApp/Gallery. Confirm the synced narration caption bar is clearly legible at the bottom of the video.
