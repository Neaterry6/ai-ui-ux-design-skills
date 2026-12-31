---
name: retro-vintage-web
description: Era-specific retro: 70s, 80s, 90s done with research. Use when: music, food, games, nostalgia brands.
category: Style Systems
---

# Retro & Vintage Web

> Era-specific retro: 70s, 80s, 90s done with research

## When to use
Music, food, games, nostalgia brands. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Pick ONE era and its real artefacts: 70s sunset stripes + Cooper type; 80s grid + chrome; 90s tables + bevels.
2. Period colour palette from print/ads of the era, not 'vintage filter' over modern layout.
3. Modern performance/accessibility underneath the costume.

## Don't
- ❌ No mixing 70s type with Y2K chrome and 90s bevels.
- ❌ No sepia overlay as 'retro'.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "retro-vintage-web" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
