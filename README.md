# 🔀 Text Diff

Compare two blocks of text line by line and see exactly what was added, removed, and left unchanged.

## What it does

Text Diff answers the question "what actually changed between these two
versions?" Paste an original text and a revised text, and it lines them
up against each other: lines that were added show in green with a `+`,
lines that were removed show in red with a `−`, and lines that stayed the
same show muted. A summary row counts all three, so you can see the size
of a change at a glance before reading it.

It is built on a real longest-common-subsequence (LCS) comparison, not a
naive line-by-line position check. That matters when lines are inserted
near the top: a naive tool marks every line after the insertion as
changed, while an LCS diff correctly shows one added line and the rest
unchanged.

Useful for config files, code snippets, documents, lists — anything
line-based where you need to spot the difference without eyeballing two
walls of text.

## Features

- **True LCS-based line diff** — insertions and deletions are matched
  intelligently, so unchanged lines stay marked unchanged even when text
  is added or removed around them.
- **Color-coded output** — added lines green with `+`, removed lines red
  with `−`, unchanged lines muted.
- **Summary chips** — `+ N added`, `− N removed`, `N unchanged` counts
  above the result.
- **Swap sides button** — flips original and new text and re-runs the
  comparison, turning additions into removals and vice versa.
- **Clear button** — resets both inputs and the result.
- **Safe rendering** — text is HTML-escaped before display, so comparing
  code or markup never injects it into the page.
- Handles empty sides gracefully (comparing against an empty box shows
  every line as added or removed).

## How to use

1. Paste the original text into the **Original text** box on the left.
2. Paste the revised text into the **New text** box on the right.
3. Click **Compare**.
4. Read the summary chips for the totals, then scan the result: green
   lines were added, red lines were removed.
5. Click **⇅ Swap sides** if you pasted the two versions in the wrong
   order — the diff re-runs automatically.

## Example

Original:

```
Server restart at 8pm
Bring your own vehicle
No weapons allowed
```

New:

```
Server restart at 9pm
Bring your own vehicle
No weapons allowed
Have fun
```

Result — summary: `+ 2 added`, `− 1 removed`, `2 unchanged`:

```
− Server restart at 8pm
+ Server restart at 9pm
  Bring your own vehicle
  No weapons allowed
+ Have fun
```

Note how "Bring your own vehicle" and "No weapons allowed" are correctly
reported as unchanged even though everything around them moved — that is
the LCS matching doing its job.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/text-diff/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers, and no diff library: the
comparison is a hand-written LCS dynamic-programming table walked back
into an ordered list of add / remove / keep operations.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
