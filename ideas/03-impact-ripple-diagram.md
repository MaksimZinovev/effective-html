# Idea 3: Impact Ripple Diagram

## Concept

A flowchart-style HTML diagram that starts from changed entities and traces their dependents outward in animated ripple layers. Shows *how deep* the change reaches — direct callers in ring 1, transitive callers in ring 2, tests in the outer ring.

## How it works

1. For each changed entity from `sem diff --format json`, run `sem impact` (or trace edges from `sem graph --format json`) to find dependents.
2. Layer them by distance: direct callers → transitive callers → tests.
3. Render as an animated SVG where you click a changed entity and the ripple highlights downstream, using the `html-diagram` skill and the `13-flowchart-diagram.html` reference for the flow/animation style.

## Sample prompt

> Using the html-diagram skill and the flowchart reference from references/html-effectiveness/13-flowchart-diagram.html, create an impact ripple diagram. Start from each entity in `sem diff --format json`, then trace dependents using `sem graph --format json`. Render as a full-screen SVG with the changed entity at the center, direct dependents in ring 1, transitive dependents in ring 2. Clicking a changed entity animates the ripple outward. Color: clay for the changed entity, olive for dependents.

## User experience

You open the diagram, click "calculateMetrics (added)", and watch the ripple fan out to `refreshDocumentMetrics` → `debouncedRender` → the DOM update cycle. You immediately see: *this new function is only 2 hops from rendering, so test the editor pane*.

## Skill used

`html-diagram` (with reference to `13-flowchart-diagram.html`)

## `sem` commands

`diff --format json` + `graph --format json` (or `impact`)

## Visual form

Animated ripple flowchart — changed entity at center, concentric rings of dependents, click-to-animate propagation.

## Best for

Risk assessment and blast radius — when you need to answer "what will this change break?" before merging.