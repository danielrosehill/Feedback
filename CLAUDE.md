# Feedback: agent notes

Public plugin `feedback` (repo `danielrosehill/Feedback`, renamed from Feedback-Panel 2026-11-19).
Voice-first feedback from a person to an agent on anything the agent made. **Read `FRAMEWORK.md`
first**; every mode follows it.

- CLI `bin/feedback` (stdlib Python, one file). `bin/feedback-panel` is a compat symlink. Modes:
  `new` (list forms), `diagram` (Graphviz), `document` (PDF, voice comments), `proof` (fonts, logos, images). Pages in `panel/`.
- One shared server (`feedback server`, port 8790 default) serves every form at `/f/<session>/`;
  pages must use relative URLs. Forms move `review/` → `done/` in the forms repo (decision 006).
- Decisions in `planning/decisions/` (001-007). Item format: `SCHEMA.md`.
- Generic only: no personal names, hosts, IPs or private repo names in code or skills. A user's
  own settings (ASR endpoint, templates repo) live outside the repo:
  `$FEEDBACK_PANEL_HOME/config.json` (`port`, `forms_repo`, `asr`), `FEEDBACK_FORMS`, `FEEDBACK_PORT`.
- Keep old names working (session dir `~/.local/share/feedback-panel`, `FEEDBACK_PANEL_*` env vars,
  the `feedback-panel` command): other plugins call them.
- Bump `version` in `.claude-plugin/plugin.json` when behaviour or skills change.
- Planned modes: audio and video (comments pinned to timestamps), per FRAMEWORK.md rule 2.
