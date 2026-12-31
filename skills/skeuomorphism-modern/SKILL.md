---
name: skeuomorphism-modern
description: Real materials where they teach the interface. Use when: music tools, cameras, notebooks, calculators.
category: Style Systems
---

# Modern Skeuomorphism

> Real materials where they teach the interface

## When to use
Music tools, cameras, notebooks, calculators. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Material metaphors that instruct: knobs rotate, switches flip, paper tears, tape holds.
2. One material system per app (leather+brass, paper+ink, plastic+LED) rendered consistently.
3. Flat fallback for dense areas; skeuomorphism for hero controls.

## Don't
- ❌ No linen texture + stitched leather + wood shelf in one screen (2011 called).
- ❌ No fake gloss on every button.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "skeuomorphism-modern" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
