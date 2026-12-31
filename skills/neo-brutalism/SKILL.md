---
name: neo-brutalism
description: Bold borders, hard shadows, candy colour, confidence. Use when: startups, creator tools, landing pages.
category: Style Systems
---

# Neo-Brutalism

> Bold borders, hard shadows, candy colour, confidence

## When to use
Startups, creator tools, landing pages. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. 2-3px black borders, hard offset shadows (4-6px, no blur), flat saturated fills, big grotesque type.
2. Buttons press into their shadow on click (translate + shadow shrink) — physical and satisfying.
3. Colour blocks section the page; stickers/badges rotated for energy, max one per section.

## Don't
- ❌ No neo-brutalism with soft gradients/glass mixed in.
- ❌ No hard shadows on tiny text elements; keep body areas calm.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "neo-brutalism" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
