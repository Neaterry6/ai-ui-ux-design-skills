---
name: typography-voice
description: Pick type like a brand decision, not a default. Use when: starting any design system or page.
category: Typography
---

# Typography Voice

> Pick type like a brand decision, not a default

## When to use
Starting any design system or page. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Choose a display face with character and a text face that disappears; Inter-for-everything is a choice, make it consciously.
2. Set a scale (e.g. 1.25 ratio) and use it; arbitrary sizes per section break rhythm.
3. Tighten display tracking, loosen small caps, set line-height by size: big type tighter, small type airier.

## Don't
- ❌ No default system font stack on a brand site.
- ❌ No five font weights used randomly.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "typography-voice" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
