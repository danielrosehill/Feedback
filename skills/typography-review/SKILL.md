---
name: typography-review
description: Let the user choose and comment on fonts in the browser - their own words set in many real fonts side by side, with live controls for text, case, size, spacing, weight, colours and a logo icon beside the lettering, Pick / Maybe / No on each, and voice or typed comments. Use when picking a font for a brand, logo, sign, title or page, when the user says "show me some fonts", "which typeface", "let me see it in different fonts", or whenever you would otherwise send a picture of font samples.
---

# Typography review

Follows `FRAMEWORK.md` at the plugin root. Uses `feedback proof`; spec format in `SCHEMA.md` › Visual proof.

## 1. Choose and fetch fonts

- If the user has recorded font preferences, read them first and leave out what they rejected.
- First round: 15-30 fonts across clearly different styles. Later rounds: 4-8 close to the picks.
- Google Fonts files: `https://raw.githubusercontent.com/google/fonts/main/ofl/<family>/<File>.ttf`
  (URL-encode the brackets in variable font names, e.g. `Jost%5Bwght%5D.ttf`). Check each download is a font.
- Check the font covers the script needed (Hebrew, Arabic, Cyrillic ...). The browser silently substitutes
  another font for missing letters, so a sample can look fine and be wrong.

## 2. Open

```bash
feedback proof fonts/*.ttf --text "The real name" --mark icon.svg --title "Acme: pick the font"
feedback proof spec.json        # labels, per-font text and weight, starting settings
```

`--mark` (repeatable) is an icon to try with the lettering; it must have a transparent background (SVG, or PNG
with alpha) because it is recoloured with the ink colour. Tell the user in one line: Pick / Maybe / No on each,
the bar at the top changes every sample at once, 🎙 to say why, then **Submit round**. Run `feedback wait` in
the background.

## 3. Read and act

```bash
feedback transcribe
feedback result            # or --json
```

- `picks` holds pick / maybe / no. `settings` is how the page looked when they submitted: text, case, tracking (em),
  weight (variable fonts only; 0 = each font's own), icon, ink and background. Treat it as part of the choice.
- "Go with my pick" → produce the final lettering with those settings. "Show me another round" → a new, smaller
  proof near the picks and notes.
- Record outcomes per comment, then `feedback done <session>` (skill `feedback-panel` › Where forms live). If a
  font-preferences record exists, add what was liked and rejected, with the reasons given.
