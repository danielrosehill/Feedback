---
name: logo-review
description: Let the user compare and comment on logo, icon or brand-mark options in the browser - a grid with Pick / Maybe / No, each shown at 64, 32 and 16 px too, on light, dark or transparent backgrounds, enlarge and drag a box or click a spot, voice or typed comments. Use whenever you have two or more logo, icon, badge or favicon options to show, or the user says "let me see the logos", "which logo", "show me the icons side by side".
---

# Logo review

Follows `FRAMEWORK.md` at the plugin root. Uses `feedback proof`; spec format in `SCHEMA.md` › Visual proof.

## 1. Open

```bash
feedback proof a.svg b.svg c.png --kind logo --title "Acme: logo round 1"
feedback proof spec.json        # "kind": "logo", with labels, details, prompts, suggested
```

- `--kind logo` is needed: image files default to `image`.
- First round in **black on white, no mockups or colour**, unless the user asked for them: shape first, then
  lettering (skill `typography-review`, with the chosen mark as `--mark`), then colour.
- Show different ideas first, variations on one idea later. Put your own favourite in `suggested` with a reason.

Tell the user in one line what to do, then run `feedback wait` in the background.

## 2. Read and act

```bash
feedback transcribe
feedback result            # picks, plus comments with rect_px / point_px in the image's own pixels
```

- More than one pick can be deliberate (one for general use, one for a sign). Read the notes before asking.
- If the chosen logo is a raster, trace or redraw it as a vector and compare the result with the original.
- Record outcomes, open the next round if asked, then `feedback done <session>` (skill `feedback-panel`).
