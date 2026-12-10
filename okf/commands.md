---
type: Reference
description: Commands to check and run the userscript.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

No package.json, build or test suite exists.

## Syntax check (verified 2026-12-07, Node v26.14.0)

```bash
node --check x-thread-export.user.js && echo SYNTAX_OK
```

Healthy output:

```text
SYNTAX_OK
```

## Copies in sync (verified 2026-12-10)

The shim must stay byte-identical to the product until it is removed.

```bash
cmp x-thread-export.user.js x-thread-export-userscript.user.js && echo SAME
```

Healthy output:

```text
SAME
```

## Manual run

Install the raw `main` URL in ScriptCat or Tampermonkey, open a tweet on x.com, press Alt+Shift+E, then Scan thread. Healthy log ends with `Preview: <n> posts, <m> media URLs.` (string from `scan()`). Not run here; needs a signed-in browser.
