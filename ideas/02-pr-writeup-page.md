# Idea 2: PR Writeup Page

## Concept

A beautifully typeset single-page PR summary in the effective HTML style — like an engineering memo, not a raw GitHub diff. Sections: *What changed and why*, *Entity summary table* (from `sem diff --format markdown`), *Risk assessment* (from `sem impact`), *Before/after code blocks*. Dark mode included.

## How it works

1. Run `sem diff --format markdown` for the structured entity table.
2. Run `sem diff -v` for inline content diffs.
3. The agent writes narrative prose connecting the dots, wraps it all in the effective HTML style (referencing `03-code-review-pr.html` and `17-pr-writeup.html` from the example corpus).

## Sample prompt

> Using the html skill and the PR review example style from references/html-effectiveness/03-code-review-pr.html, create a PR writeup page for the current uncommitted changes. Include: a header with branch info, a "What changed" narrative section, a semantic entity table from `sem diff --format markdown`, inline before/after code for each changed function, and a risk assessment. Use the ivory/slate/clay/olive color scheme from the references.

## User experience

Instead of a raw GitHub diff, you get a designed document — like a brief engineering memo. You can share it with a teammate who hasn't seen the codebase and they immediately understand intent, not just lines.

## Skill used

`html` (with references to `03-code-review-pr.html` and `17-pr-writeup.html`)

## `sem` commands

`diff --format markdown` + `diff -v`

## Visual form

Typeset memo / single-page HTML with serif headings, mono code blocks, and the ivory/slate/clay palette.

## Best for

Communicating intent to humans — PR descriptions, design reviews, async handoffs where the reader needs context, not just a diff.