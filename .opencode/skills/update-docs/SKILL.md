---
name: update-docs
description: Sync all Markdown docs (README.md, AGENTS.md, others) with the actual repo layout and keep lists in ABC order
---

# Update Docs

## Goal

Keep Markdown docs in sync with the real repo layout.
Only update structure sections and stale path references.
Include the order of each regenerated list.
Leave everything else untouched.

## Steps

1. Read `AGENTS.md` for repo rules.
2. Find all `*.md` files (skip `.git`, hidden dirs, `node_modules`).
3. Inspect the layout: root entries, `build/` files, and each `src/<pkg>/` target.
4. In each doc, find layout sections: structure headings, `./src/` package lists, path bullets.
5. Regenerate them:
   - Structure: one bullet per visible root entry. Style: `- path - description`.
     When the list mixes folders and files, put the folders first, then the files.
   - Packages: one bullet per `src/` dir.
     Style: `- [`Name`](./src/<pkg>/<target>/) - Description`.
     Use the dir name and a short description.
   - Sort each regenerated list in ABC order by the visible text of the bullets (case-insensitive).
     The package dir name does not decide the position.
     Example: `VSCode` sorts under V, not under its `code` dir.
     For lists that mix folders and files, sort each group in ABC order and keep folders before files.
6. Fix stale path references.
7. Edit each file in place. Change only what you found.

## Rules

- Write docs that are clear, simple, small, and concise.
- Match the existing style of each doc.
- Short descriptions. US English. One sentence per line.
- Max 200 characters per line.
- No curly quotes or em dashes.
- Unordered lists must be in ABC order by visible bullet text (case-insensitive).
- Lists that mix folders and files start with the folders, then the files.
  Each group stays in ABC order by visible bullet text (case-insensitive).
- Ordered lists (dates, steps) keep their natural order.
- Do not commit or stage.
