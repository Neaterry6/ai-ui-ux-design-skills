---
name: icon-honesty
description: Icons that mean something, not emoji filler. Use when: feature lists, nav, empty states.
category: Anti-Slop
---

# Icon Honesty

> Icons that mean something, not emoji filler

## When to use
Feature lists, nav, empty states. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Use one icon family, one stroke weight, sized to the text it sits with.
2. If an icon needs a label to be understood, the label is doing the work — consider dropping the icon.
3. Custom or drawn marks beat stock icon packs for brand moments.

## Don't
- ❌ No emoji as UI icons (🚀 ⚡ 🎯) in professional interfaces.
- ❌ No icon-in-coloured-circle above every feature title.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "icon-honesty" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
