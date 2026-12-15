# items.json schema

A form is answer options plus items. Answer options normally come from a template
(`--template`); an items file can also carry them itself.

```jsonc
{
  "title": "Installed software on my-desktop",      // page heading ({host}/{date} filled from templates)
  "instructions": "...",                               // shown under the heading

  // --- how items are answered (usually from the template) ---
  "input": "choice",                                   // choice | check | text
  "choices": [                                         // input=choice: one per item, click again to clear
    { "id": "remove", "label": "Remove", "tone": "danger", "hint": "tooltip" },
    { "id": "keep",   "label": "Keep for now", "tone": "ok" },
    { "id": "ask",    "label": "Ask me", "tone": "warn" }
  ],                                                   // tones: danger warn ok info neutral; order = number keys 1..n
  "mark_label": "Remove",                              // input=check: what a tick means
  "mark_tone": "ok",                                   // input=check: tick colour (default danger)
  "note_open": "when-chosen",                          // per-item note: omit = behind a ✎ button; "always" = always
                                                       // shown, big; "when-chosen" = big box opens once answered/ticked
  "note_placeholder": "Why I like it",                 // hint in the note box (items file wins over the template)
  "suggest_choice": "remove",                          // what a bare suggestion recommends (default: first choice)
  "layout": "stacked",                                 // stacked: question full width, choices wrap in a row below (auto when the
                                                       // choices' labels total over 70 characters); "inline" forces the old side-by-side row

  "groups": [
    {
      "name": "Flatpaks",
      "description": "optional sentence under the heading",
      "collapsed": false,
      "choices": [ ... ],                              // optional per-group override of the choices
      "items": [
        {
          "id": "flatpak:system:org.gimp.GIMP",        // required, unique; what Claude acts on
          "label": "GIMP",                             // required
          "detail": "org.gimp.GIMP",                   // optional second line (clamped to 2 lines)
          "image": "https://.../thumb.jpg",            // optional thumbnail left of the label (88px, hover enlarges)
          "link": "https://...",                       // optional: the label opens this in a new tab
          "size_bytes": 269000000,                     // optional; enables size sort
          "meta": { "version": "3.0.4", "_remove": "flatpak uninstall ..." },  // chips; _keys hidden
          "tags": ["duplicate"],
          "placeholder": "...",                        // input=text: hint in the answer box
          "suggested": "duplicate of the .deb",        // Claude's tag (usually via --suggest)
          "suggested_choice": "ask"                    // optional: which choice the tag recommends
        }
      ]
    }
  ]
}
```

`--suggest s.json` takes `{id: "reason"}` or `{id: {"choice": "ask", "reason": "..."}}`.

Precedence with `--template`: the template's `input`, `choices`, `mark_label` and
`suggest_choice` win. For `title`, `instructions` and `submit_hint`, the items file wins when it
sets them.

# Diagram items (written by `feedback-panel diagram`)

Same shape, plus a top-level `diagrams` list and diagram fields on each item. A session whose
items carry `diagrams` gets `panel/diagram.html` instead of the list page (unless its template
ships its own `page`).

```jsonc
{
  "diagrams": [ { "id": "home-canopy", "name": "Home Canopy", "source": "/abs/home-canopy.dot",
                  "svg": "<svg ...>" } ],            // Graphviz SVG; clickable <g> carry data-fp="<item id>"
  "groups": [ { "name": "Home Canopy: components", "items": [
    { "id": "home-canopy:node:gateway", "label": "gateway", "detail": "MCPJungle :8080 · ...",
      "kind": "node",                                 // node | edge | zone
      "diagram": "home-canopy", "ref": "gateway",     // ref: the name in the .dot source
      "zone": "home-canopy:zone:cluster_stack",       // innermost enclosing cluster (nodes, zones)
      "meta": { "diagram": "Home Canopy", "zone": "Canopy stack" } },
    { "id": "home-canopy:edge:api->gateway", "kind": "edge", "from": "home-canopy:node:api",
      "to": "home-canopy:node:gateway", "ref": "api->gateway", "detail": "admin REST", ... } ] } ]
}
```

# form.json (templates/<name>/, library/<name>/)

`name`, `description`, `use_for`, `title`, `instructions`, `input`, `choices`, `mark_label`,
`suggest_choice`, `submit_hint`, `note_open`, `note_placeholder`, `layout`, plus:

- `page`: a custom page file in the same folder.
- Library entries also have `generator` (a command that writes items.json to `$OUT`),
  `based_on` and `saved`.

# response.json (written by the page)

```jsonc
{
  "status": "submitted",            // "draft" after any edit since the last Submit
  "general_note": "...",
  "items": { "<id>": { "choice": "remove", "note": "...", "value": "free text (input=text)" } },
  "updated": "...", "created": "...", "submitted_at": "...",
  "rounds": 1
}
```

Sessions from v0.1 stored `{ "marked": true }`; `result` reads that as the check choice.

# outcomes.json (written by `feedback-panel outcome`)

```jsonc
{ "<id>": { "state": "done|skipped|failed", "text": "...", "at": "..." } }
```

# One question per group with its own options (template `decisions`)

Put each decision in its own group with a group-level `choices` list (ids `o1`, `o2`, ... and `other`) and one item whose `label` is the question; the template's generic `choices` only satisfy the validator. Single-item groups show no bulk controls. Recommendations go in `--suggest` as `{id: {"choice": "o1", "reason": "..."}}`.

# Visual proof spec (`feedback proof spec.json`)

```jsonc
{
  "title": "Acme: pick the font", "kind": "typography",      // typography | logo | image
  "instructions": "...", "categories": ["..."],              // optional; defaults per kind
  "text": "Acme",                                            // typography: the words to set
  "variants": [
    { "file": "fonts/Jost.ttf",                              // required; relative to the spec. All fonts or all images
      "id": "jost", "label": "Jost", "detail": "second line", "suggested": "why you would pick it",
      "text": "ACME", "weight": 500,                         // typography: this font's own text and weight
      "prompt": "...", "model": "...", "seed": 7 } ],        // images: shown under the variant and returned in results
  "marks": [ { "file": "icon.svg", "id": "icon", "label": "Icon" } ],   // typography: icons to try; transparent background
  "settings": { "mark": "icon", "mark_pos": "above", "cols": 3, "size": 48, "tracking": 0,
                "case": "", "fg": "#000000", "bg": "#ffffff" }           // starting state of the controls
}
```

Saved in `response.json`: `picks` `{variant id: pick|maybe|no}`, `settings`, `verdict`, `general_note`. Comments
have `scope` `variant | area | point | all`; `rect` and `x`/`y` are fractions of the image.
