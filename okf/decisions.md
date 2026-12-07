---
type: Reference
description: Design decisions evident in the userscript source.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Menu command, not a hotkey: only `GM_registerMenuCommand` is granted. A global function is exposed for engines without the GM API.
- Confirm at 5 or more tabs: hardcoded `CONFIRM_THRESHOLD = 5` to prevent accidental tab floods.
- Staggered opens with `setTimeout(0)`: the comment says it dodges naive popup blockers.
- `noopener,noreferrer`: new tabs get no opener and no referrer.
- Textarea and text input skip the anchor scan, since anchors cannot exist there.
- Source of truth is the standalone repo chirag127/open-links-in-selection-userscript; the userscripts catalog links to it.
