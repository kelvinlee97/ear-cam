# Design principles: Wax Watch

Two pages, two jobs. The landing page makes people stop and look. The tool helps them see clearly. They do not share one visual style.

## Landing page (`index.html`)

- **Character:** warm and a little funny, but serious about safety.
- **Color:** night `#1f0f17`, cream `#f6e7d8`, earwax amber `#f0a530`. Fluorescent green `#3ee07a` means the mark and red `#e5322d` means the alarm. Neither has another use.
- **Type:** Gluten / Huang You for headings, Atkinson / WenKai for body. The fonts are subsets, so new Chinese characters require regenerating them. See `fonts/README.md`.
- The main button is a 56px pill.
- Humor is welcome, disgust is not. No photos of real ear canals or wounds.
- Safety notes and limits sit in the body text, never in fine print.

## Tool (`app/index.html`)

1. **The picture comes first.** Video fills the screen, with controls at the bottom, clear of the center.
2. **Readable from a distance.** Users look at the mirrored picture on a Mac.
3. **Large controls.** Bottom buttons are 72px and other buttons at least 44px, usable with one hand.
4. **The alarm beats everything.** Red frame, flash and sound start together, and nothing covers them.
5. **Status uses words, not color alone.** Color-blind users can tell normal from alarm.
6. **Black background, no decorative motion.** Only the video and the alarm move.

## Copy

- English leads and Chinese stays in sync. Static English is in the HTML and static Chinese in the script's `ZH`, matched by `data-i`. Dynamic text in both languages is in `S`.
- Short and direct: "If you can't see it, stop."
- Error messages give the next step, such as where to allow camera access.

## Accessibility

- The landing page supports `prefers-reduced-motion`.
- The alarm flashes at most 3 times per second, to avoid triggering photosensitive reactions.

## Before shipping

Test on a real iPhone in Safari, in portrait and landscape, with AirPlay mirroring, in both languages. A simulator has no real camera and cannot replace this.

## To confirm with Kelvin

- The flash limit is a new standard that the current alarm misses. Its 0.25-second cycle is about 4 flashes per second, and the landing demo runs at about 3.3. Kelvin decides the fix.
- "The alarm beats everything" is not met yet. The settings, save and AI pages cover the red frame, and if sound is also muted there is no signal at all.
- With Reduce Motion on, should the alarm stop flashing and keep only the red frame and sound?
