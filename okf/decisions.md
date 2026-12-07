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
- `x-thread-export-userscript.user.js` is a byte-identical copy. [GUESS] It keeps the old install URL working after the rename seen in the AGENTS.md diff.
