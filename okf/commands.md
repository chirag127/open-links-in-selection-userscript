---
type: Reference
description: Commands to check the userscript locally.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package.json, build or tests exist.

## Syntax check

```sh
node --check open-links-in-selection.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Read the version

```sh
grep '@version' open-links-in-selection.user.js
```

Healthy output: `// @version      0.1.3` (current value on 2026-12-07).

## Install

Open the raw `@downloadURL` in a browser with Tampermonkey, Violentmonkey or ScriptCat. Bump `@version` on release so `@updateURL` clients update.
