---
name: update-docs
description: Sync documentation files with the actual repo layout and keep lists in ABC order
---

# Update Docs

## Goal

Keep the documentation in sync with the real repository layout.
Only update layout sections and stale path references.
Report the final order of each regenerated list.
Leave everything else untouched.

## Steps

1. Find all documentation files (Markdown `*.md` by default).
   Skip `.git`, hidden directories, `node_modules`, and generated output directories.
2. Inspect the actual layout the docs describe.
   Cover the root entries.
   Cover every directory the docs list, such as packages, modules, and build files.
3. In each doc, find the layout sections: structure listings, directory lists, and path bullets.
4. Regenerate them.
   - Structure: one bullet per visible root entry.
     Style: `- path - description`.
     Put folders first, then files, when a list mixes both.
   - Directory lists: one bullet per listed directory.
     Keep the link style already used in the doc.
     Example: `- [`Name`](./path/to/dir/) - Description`.
     Use the directory name and a short description.
   - Sorting: sort each regenerated list in ABC order by the visible bullet text (case-insensitive).
     A linked directory name does not decide the position.
     Example: `VSCode` sorts under V, not under its `code` directory.
     Sort each group in ABC order and keep folders before files when a list mixes both.
5. Fix stale path references so every mentioned path exists and points to the right target.
6. Edit each file in place.
   Change only what was found.

## Rules

- Follow the repo rules already provided in context.
- Write docs that are clear, simple, small, and concise.
- Match the existing style of each doc.
- Use short descriptions.
- Use US English.
- Put one sentence per line.
- Keep lines at max 200 characters.
- Do not use curly quotes or em dashes.
- Sort unordered lists in ABC order by visible bullet text (case-insensitive).
- Start mixed lists with the folders, then the files.
  Each group stays in ABC order by visible bullet text (case-insensitive).
- Keep ordered lists (dates, steps) in their natural order.
- Do not commit or stage.
