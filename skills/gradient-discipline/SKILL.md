---
name: gradient-discipline
description: Colour without the purple-blue AI wash. Use when: backgrounds, heroes, text accents.
category: Anti-Slop
---

# Gradient Discipline

> Colour without the purple-blue AI wash

## When to use
Backgrounds, heroes, text accents. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Pick gradients from the brand palette and keep them directional and subtle, or use flat colour with confidence.
2. One gradient moment per page maximum; the rest is solid, textured or photographic.
3. Test text contrast on the lightest stop, not the average.

## Don't
- ❌ No purple-to-blue gradient hero, text or button.
- ❌ No mesh/aurora blobs behind centred text.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "gradient-discipline" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
