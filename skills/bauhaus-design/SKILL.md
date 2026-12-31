---
name: bauhaus-design
description: Primary colour, geometry, form follows function. Use when: art, education, playful brands, posters.
category: Style Systems
---

# Bauhaus Design

> Primary colour, geometry, form follows function

## When to use
Art, education, playful brands, posters. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Circle/square/triangle in red/yellow/blue/black on cream; geometry is the illustration.
2. Geometric sans type, lowercase where appropriate, diagonal compositions with balance.
3. Shapes interact with layout: a circle crops a photo, a bar underlines a headline.

## Don't
- ❌ No Bauhaus shapes sprinkled as confetti on a SaaS page.
- ❌ No gradients/shadows; flat print colours only.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "bauhaus-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
