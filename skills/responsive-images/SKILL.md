---
name: responsive-images
description: Images sized for the screen that loads them. Use when: galleries, feeds, product, editorial.
category: Mobile
---

# Responsive Images

> Images sized for the screen that loads them

## When to use
Galleries, feeds, product, editorial. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. srcset/sizes with real breakpoints; modern formats with fallback.
2. Aspect-ratio reserved to prevent layout shift; lazy-load below fold only.
3. Art-direct crops per breakpoint for hero/product shots.

## Don't
- ❌ No 4K image in a 200px card.
- ❌ No layout jumping as images load.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "responsive-images" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
