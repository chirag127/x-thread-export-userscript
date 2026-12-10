---
type: Reference
description: Design decisions evident in the x-thread-export code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no dependencies, no build. The `.user.js` file is the product.
- API first; DOM reading is only a fallback when the conversation endpoint fails.
- Read-only. The scan is a preview; the only outputs are local downloads and clipboard.
- Hard caps (40 ancestors, 25 pages, 2000 max posts) bound request volume. Requests are sequential with `jitter()` between calls.
- Uses the page's own session (bearer plus `ct0`); no separate login or token storage.
- `x-thread-export-userscript.user.js` is a byte-identical migration shim (verified 2026-12-10 from `git show 6f911e6` and `59f8c27`). Version 1.0.0 shipped with `@updateURL` on `.../raw/main/x-thread-export-userscript.user.js`. Commit `59f8c27` (2026-12-04) moved the canonical file to `x-thread-export.user.js` but kept `@version 1.0.0`, so older installs never picked up the new `@updateURL`. Version 1.0.1 (2026-12-10) bumps both files so those installs update once and switch to the canonical URL. [LIKELY] Tampermonkey and ScriptCat refresh stored metadata only when `@version` increases.
- Remove the shim after 2027-01-10, once old installs have had a month of update checks. Keep both files byte-identical until then.
- The umbrella checkout folder is `scripts/x-thread-export` while the repo is `x-thread-export-userscript`. That is the umbrella's short-folder convention (`docs/script-repositories.json`), not a fault in this repo.
