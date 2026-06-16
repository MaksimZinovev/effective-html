# Idea 1: Semantic Change Atlas

## Concept

An interactive HTML map of what changed in a PR — each changed entity is a clickable node in a full-screen SVG diagram, color-coded by change type (🟢 added, 🟡 modified, 🔴 deleted). Edges show dependency/call relationships so the reviewer instantly sees *blast radius*.

## How it works

1. Run `sem diff --format json` to get entities + change types.
2. Run `sem graph --format json` to get the dependency edges.
3. Feed both into `html-diagram` skill to render a full-screen interactive SVG.

## Sample prompt

> Using the html-diagram skill, create an interactive SVG architecture diagram showing the semantic diff of this PR. Each changed entity is a node, color-coded: green for added, amber for modified, red for deleted. Draw edges for dependencies. Clicking a node should highlight its dependents. Use `sem diff --format json` and `sem graph --format json` from ~/.plannotator/vendor/sem/v0.8.0/sem as the data source.

## User experience

You open a single HTML file and see the *shape* of the PR at a glance — not just "3 files changed" but a live map. You click `refreshDocumentMetrics` and immediately see it's called by `debouncedRender`, so you know the refactoring is safe. No reading 400 lines of diff to figure that out.

## Skill used

`html-diagram`

## `sem` commands

`diff --format json` + `graph --format json`

## Visual form

Interactive node graph with clickable nodes and dependency edges.

## Best for

Large PRs with many files where understanding the blast radius matters more than line-by-line review.