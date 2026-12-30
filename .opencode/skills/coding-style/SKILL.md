---
name: coding-style
description: Apply the repo coding style to any file
---

# Coding Style

## Goal

Apply one consistent style to every file in this repo.
Detect the file format first, then follow its conventions.

## Rules

### Format

- Detect the format: JSON, YAML, TOML, shell, Markdown, etc.
- Follow the latest convention of that format.
- Match the existing local convention when one is clear.

### Language

- Use US English for docs, comments, and identifiers.

### Ordering

- Use ABC order for config lists, package lists, and plugin lists.
- Deviate only when the format requires a specific order.

### General

- One sentence per line in Markdown and comments.
- Max 200 characters per line.
- No curly quotes or em dashes.
- Respect the stow directory structure.
- Do not commit or stage changes.

## Steps

1. List the files to check.
2. Detect each file format.
3. Check every rule above.
4. Edit in place, fixing only violations.
5. Re-read edited files to confirm.
