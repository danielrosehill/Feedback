---
name: form-to-pdf
description: Save a feedback form as a PDF in the same layout as the page (e.g. shopping-recommendation product cards), with answers so far printed as text, then hand it on - email it, put it on the shared drive, or save it. Use on "save this as a PDF", "send me the shortlist as a PDF", "email Hannah the options", "put the form on the drive".
allowed-tools: Bash(form-to-pdf *), Bash(feedback *), Bash(pdfinfo *), Bash(pdftoppm *), Read
---

# Form to PDF

```bash
form-to-pdf <session|url> [out.pdf] [--sort rec|price-asc|price-desc|market]
```

`bin/form-to-pdf` in this plugin (on PATH via `~/.local/bin`; else `ln -sf <plugin root>/bin/form-to-pdf ~/.local/bin/`). It loads the form with `?print=1` in headless Chrome/Chromium and prints it: controls hidden, chosen answers and notes shown as text, page breaks between cards, not inside them. Output is JSON `{pdf, url, pages}`. The default file is `./<session>.pdf`; put it next to whatever the form is about (for example, a research run's folder).

- **Same format:** a page that sets `body.print` styles (the `shopping-recommendation` page does) prints compactly. Other pages print as they look on screen.
- **Sort:** `--sort` is passed to the page, so the PDF can be ordered by price or grouped by marketplace.
- **Check it:** `pdftoppm -png -r 50 -f 1 -l 1 out.pdf /tmp/p` and look at page 1 before sending.
- **Gotcha:** a session keeps its own copy of the template's `page.html`, made at `feedback new`. After changing a template page, copy it into `review/<session>/page.html` or reopen the form; otherwise the PDF shows the old layout.

## Hand it on

Do what was asked. "Send/email X" means send, with no draft for approval.

- **Email:** a Gmail send tool with the PDF attached (find it with `catalogue__search "send email with attachment"`). Subject = the form title, plus one line naming the pick.
- **Shared drive:** skill `send-to-drive` (agent-exchange).
- **Save:** commit it with the thing it belongs to (e.g. `runs/<date>/report.pdf`).
