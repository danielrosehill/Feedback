---
name: image-review
description: Let the user review images in the browser, including AI-generated ones - a grid of variants with prompt, model and seed, Pick / Maybe / No, enlarge and zoom, drag a box or click a spot and talk or type, tags such as Composition, Lighting or Artefacts - and turn the answers into the next prompt or an in-painting mask. Use after generating two or more images, when the user must approve artwork, photos, thumbnails, banners or covers, or says "let me give feedback on the image", "which one do you like".
---

# Image review

Follows `FRAMEWORK.md` at the plugin root. Uses `feedback proof`; spec format in `SCHEMA.md` › Visual proof.
For logos and icons use `logo-review`.

## 1. Open

```bash
feedback proof out/*.png --title "Cover art round 1"
feedback proof spec.json        # best for generated images: each variant with prompt, model, seed
```

Look at the images yourself first and drop the ones that plainly miss the brief. Tell the user in one line what to
do, then run `feedback wait` in the background.

## 2. Read and act

```bash
feedback transcribe
feedback result --json
```

- Each comment names its variant (with source file, prompt, model and seed). Areas come as `rect_px`
  `[x0, y0, x1, y1]` and spots as `point_px`, in the image's own pixels.
- A fault in one area → edit or in-paint that area, with a mask built from `rect_px`, starting from the picked
  image. A comment on the whole variant → change the prompt, keep the model and seed.
- "A's composition with C's colours" usually arrives in the overall note: use A as the reference image and C's
  palette in the prompt.
- Check the cost before generating another round. Record each outcome with the new file's name, then close the
  old session with `feedback done`.
