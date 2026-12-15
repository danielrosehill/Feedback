# 007: Visual proofing (typography, logos, images)

Date: 2026-12-15. Status: built (v0.11.0). Covers ROADMAP mode 6.

**Need.** Choosing a font or logo from a numbered picture opened in an image viewer is clumsy: no way to mark
favourites, point at a detail, or see the chosen icon next to each font.

**Decision.** One mode, `feedback proof`, with one page (`panel/proof.html`) and three kinds. The kinds differ in
categories and controls, so each has its own skill, but picks, comments and rounds are the same.
- Fonts are real font files loaded in the page, not rendered pictures, so text, case, size, spacing, weight,
  colour and icon can change live. The settings are saved with the answers.
- Images: click to enlarge, drag = area, click = spot. Anchors are stored as fractions; `result` adds pixels.
- Picks are separate from comments: a pick needs no explanation.
- Verdicts differ from document review ("Go with my pick" ...), because approving a set means choosing one.

**Gotchas.**
- An icon recoloured with a CSS mask disappeared in Firefox while the URL went through a custom property
  (`mask: var(--m)`). Setting `mask-image` directly with an absolute URL fixed it.
- Fonts with an optical-size axis (Fraunces) change width with size, which broke the fit-to-box measurement;
  `font-optical-sizing: none` fixed it.
- The browser fills in missing letters from another font without saying so; check script coverage first.

**Verified 2026-12-15 in Firefox (Playwright):** 30 fonts loaded, icon shown beside them; on a 9-logo session, pick by
button, "no" by keyboard, an area comment with a typed note and Submit came back through `feedback result`.
Not tested: recording a voice comment on this page (it uses the same recorder as text and email review).
