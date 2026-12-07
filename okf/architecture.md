---
type: Architecture
description: How x-thread-export.user.js collects a thread and exports it.
tags: [userscript, x, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `x-thread-export.user.js`. It runs on `x.com` and `twitter.com` with `@grant none`, `@noframes` and `@run-at document-idle`.

## Flow

1. `scan()` reads a status id from the URL field or the address bar.
2. `ancestorsOf()` calls `GET /i/api/1.1/statuses/show.json` and follows `in_reply_to_status_id_str` up to `MAX_ANCESTORS` (40).
3. `repliesOf()` calls `GET /i/api/2/timeline/conversation/:rootId.json`, 20 per page, up to `MAX_PAGES` (25), following the `cursor-bottom` entry. It keeps only tweets with the root's `conversation_id_str`.
4. If the conversation call throws, `domPosts()` reads `article[data-testid="tweet"]` from the page.
5. Posts are deduplicated, sorted by time then id, and cut to `maxTweets`.
6. Buttons export Markdown (`markdown()`), JSON (`{source, exported, posts}`), or copy Markdown to the clipboard. Files are named `thread-<rootId>-<timestamp>.md|.json`.

## Auth

`api()` sends the page bearer (from `window.__INITIAL_STATE__`, a scanned `Bearer AAAA...` string, or the public web-client fallback) and the `ct0` cookie as `x-csrf-token`. It fails early with no `ct0`, and reports 429 as rate limited.

## UI and navigation

`makeUI()` builds a draggable, resizable panel that collapses to a chip. Settings live in `localStorage` key `xte.settings.v1`. Alt+Shift+E toggles the panel, except while typing. An 800 ms `setInterval` watches `location.href`, re-mounts the panel if missing, and refills the URL field when not scanning.
