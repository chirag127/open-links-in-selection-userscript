---
type: Architecture
description: Structure of the single-file userscript that opens links in the selection.
tags: [userscript, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file: `open-links-in-selection.user.js`, an IIFE in strict mode.

- Metadata: matches `*://*/*`, runs at `document-end`, grants only `GM_registerMenuCommand`.
- `collectLinksFromSelection()` reads `window.getSelection()`. It returns an empty list if the selection is collapsed.
- Step 1: `URL_RE` finds http, https and bare `www.` URLs in the selection text. `www.` gets an `https://` prefix.
- Step 2: unless focus is in a textarea or text input, it scans `a[href]` under each range's common ancestor and keeps anchors the range intersects. It also walks up from both range endpoints to catch a selection inside one anchor.
- `javascript:`, `mailto:`, `tel:` and `#` hrefs are skipped. A `Set` removes duplicates.
- `openAll(urls)` alerts when nothing is found, asks for confirmation at 5 or more links (`CONFIRM_THRESHOLD`), then calls `window.open(url, '_blank', 'noopener,noreferrer')` once per `setTimeout(0)` tick.
- Entry points: menu command "Open all links in selection" (access key `o`) and the global `window.__openLinksInSelection`.
