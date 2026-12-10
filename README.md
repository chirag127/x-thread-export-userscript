> Maintained in [chirag127/x-thread-export-userscript](https://github.com/chirag127/x-thread-export-userscript). [Install](https://raw.githubusercontent.com/chirag127/x-thread-export-userscript/main/x-thread-export.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# X Thread Export

Export a whole X thread as Markdown and JSON - author, text, time and media URLs.

## What it does

Starts at any tweet, walks the parent chain to the thread root, collects the conversation, previews every post, then writes a Markdown file and a JSON file locally.

## Install

Read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)** once (ScriptCat / Tampermonkey setup), then install:

**[Install x-thread-export.user.js](https://raw.githubusercontent.com/chirag127/x-thread-export-userscript/main/x-thread-export.user.js)**

## Use

1. Open the tweet and press **Alt+Shift+E** (panel is on the top left).
2. The URL field is prefilled from the address bar; paste a different tweet if needed.
3. Press **Scan thread** and review the preview - the root post is highlighted.
4. Press **Export Markdown**, **Export JSON**, or **Copy list**.

Everything runs in a floating panel: drag it by the header, resize from the corner, collapse it to a chip. The scan is a read-only preview; nothing is written until you press an export button.

## Configuration

Panel options are saved in `localStorage` under `xte.settings.v1`:

- `ancestors` (default on): walk parents up to the root.
- `replies` (default on): fetch the conversation replies.
- `media` (default on): keep media URLs.
- `maxTweets` (default 400, clamped to 1-2000).

## Test

There is no test suite. Check syntax with `node --check x-thread-export.user.js`, then test manually on a short thread on x.com.

## Project layout

- `x-thread-export.user.js` - the product (single IIFE, no build).
- `x-thread-export-userscript.user.js` - migration shim, byte-identical to the product. Installs made before 2026-12-04 still check this old URL; version 1.0.1 moves them to `x-thread-export.user.js`. Do not edit it separately, and remove it only after the migration window (see [decisions](okf/decisions.md)).
- `AGENTS.md` - agent rules.
- `okf/` - knowledge bundle ([index](okf/index.md)).

## Limits

- Ancestors are capped at 40 and posts at the configured maximum (default 400).
- Replies come from the `2/timeline/conversation` endpoint; if it refuses, the script falls back to tweets currently rendered in the DOM.
- Deleted or protected parents stop the ancestor walk at that point.
- Media URLs point at `pbs.twimg.com` / `video.twimg.com` and can expire.

## Risk note

Read-only - nothing on X changes. The only risk is exporting someone else's thread without attribution; the Markdown keeps author handles and source URLs.

The script acts with your own signed-in session against your own account. It is not an anti-bot bypass - it uses the same endpoints the site's own page uses.

## Documentation

See the [migration documentation](https://github.com/chirag127/userscripts/blob/main/docs/migration.md) for source provenance, installation migration, and verification commands.

## License

[MIT](LICENSE) (c) 2026 chirag127
