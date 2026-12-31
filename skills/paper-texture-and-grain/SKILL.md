---
name: paper-texture-and-grain
description: Grain that reads as material, not noise overlay. Use when: backgrounds, cards, hero surfaces.
category: Paper & Print
---

# Paper Texture & Grain

> Grain that reads as material, not noise overlay

## When to use
Backgrounds, cards, hero surfaces. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Use a subtle repeating grain (SVG feTurbulence or tiny tile) at 3-6% opacity, multiplied over the paper colour, never over text.
2. Vary grain by surface: rough for kraft/cover, fine for inner pages, none for photos.
3. Add fibre direction: faint horizontal streaks on notebook paper, vertical on letterhead.

## Don't
- ❌ No heavy noise that hurts text contrast or looks like TV static.
- ❌ No same texture file at same scale on every surface.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "paper-texture-and-grain" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
