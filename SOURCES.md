# Where these files come from

The repository holds everything SR5 Redesign 0.4.0 is built from; `npm install && npm run build` writes the module to
`dist/sr5-redesign`.

| Folder | Source |
|---|---|
| `fork/` | our fork of [SR5-FoundryVTT](https://github.com/SR5-FoundryVTT/SR5-FoundryVTT) (branch `lab/sheet-redesign`, commit `365bec6f21635dec389e91d7691c8e8928e1be8c`; the fork itself is not published): the sheet, its templates, stylesheets, fonts and strings, at their paths in that repository. Comments there sometimes name our own notes or tracker items (`notes/...`, `b066`); those are not part of this repository |
| `system-0.38.0/` | SR5-FoundryVTT, release tag `0.38.0` (`86bceefeb14fb944f34571529141fd6e2858c95a`): the system code the module bundles, so it matches the installed system; `system.json` carries the release's version number (the tag's file says 0.38.0: upstream stamps it when releasing) |
| `build/` | the build: `build.mjs` (esbuild and sass), `entry.ts`, `shims/` (stand-ins for the system pieces the running system provides), `module-extra.scss` |

Only the files the build reads are here; both source repositories are GPL-3.0, as is this one (`LICENSE`).
