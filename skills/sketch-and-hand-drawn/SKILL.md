---
name: sketch-and-hand-drawn
description: Hand-drawn lines, arrows and boxes with intent. Use when: wireframe-style, playful, education, kids, brainstorming.
category: Paper & Print
---

# Sketch & Hand-Drawn

> Hand-drawn lines, arrows and boxes with intent

## When to use
Wireframe-style, playful, education, kids, brainstorming. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Use wobbly borders (SVG path or border-image) for boxes and buttons, but keep hit areas rectangular and generous.
2. Hand-drawn arrows point at real things: annotate the actual feature, price or step — decoration arrows pointing nowhere are slop.
3. One pen: same stroke weight and ink colour for all sketch elements; highlight with one marker colour.

## Don't
- ❌ No Comic Sans as 'handwritten' — use a real hand font sparingly for annotations, never body text.
- ❌ No sketch filter over photos/screenshots; draw real elements.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "sketch-and-hand-drawn" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
