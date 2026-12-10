# open-links-in-selection

A single-file userscript. It opens every link in the current text selection in new tabs.
It finds `<a href>` anchors that touch the selection and plain-text URLs (`http://`, `https://`, `www.`).

- Source of truth: `chirag127/open-links-in-selection-userscript` (this repo).
- The `chirag127/userscripts` collection links to it as the `scripts/open-links-in-selection` submodule.
- License: MIT.

## Layout

- `open-links-in-selection.user.js`: the whole script (metadata block plus code).
- `okf/`: knowledge bundle. Start at [okf/index.md](okf/index.md).
- `README.md`: user-facing install and use guide.

## Commands

There is no package.json, build step, test suite or CI here.

Syntax check (the only check):

```sh
node --check open-links-in-selection.user.js
```

Healthy output: nothing, exit code 0.

Read the version:

```sh
grep '@version' open-links-in-selection.user.js
```

Healthy output: `// @version      0.1.3`

The parent collection (`repos/own/public/userscripts`) runs `pnpm run validate`, `pnpm test`,
`pnpm run build` and `pnpm run lint` over all scripts. Run those there after a change here.

## Constraints

- Entry point is the userscript manager menu command "Open all links in selection" only.
  Do not inject floating buttons or panels into pages.
- Keep `@grant` to `GM_registerMenuCommand`. Keep the `window.__openLinksInSelection` fallback.
- Keep `noopener,noreferrer`, the 5-tab confirm (`CONFIRM_THRESHOLD`) and the `setTimeout(0)` stagger.
- Bump `@version` on every release so `@updateURL` clients update.
- Keep the feature free. No paid services or API keys.
- Commit here first, push, then update the gitlink in the parent collection.

## Knowledge

Read [okf/index.md](okf/index.md) for architecture, commands and design decisions.
