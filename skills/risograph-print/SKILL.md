---
name: risograph-print
description: Riso inks: fluorescent spot colours, misregistration, grain. Use when: posters, indie brands, event pages.
category: Paper & Print
---

# Risograph Print

> Riso inks: fluorescent spot colours, misregistration, grain

## When to use
Posters, indie brands, event pages. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Two or three spot inks max (fluoro pink, teal, mustard, federal blue) overprinted with multiply blend.
2. Slight misregistration: offset colour layers 1-2px on headings/shapes, never on body text.
3. Grainy ink texture inside flat shapes; paper stays warm white so inks glow.

## Don't
- ❌ No full CMYK rainbow gradients — riso is spot colour discipline.
- ❌ No misregistered small text; legibility wins.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "risograph-print" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
