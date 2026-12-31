---
name: claymorphism
description: Soft inflated clay shapes, friendly and tactile. Use when: kids, wellness, casual apps, onboarding.
category: Style Systems
---

# Claymorphism

> Soft inflated clay shapes, friendly and tactile

## When to use
Kids, wellness, casual apps, onboarding. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Inflated shapes: large radius, inner highlight top-left, soft coloured shadow below, pastel matte fills.
2. Clay icons/illustrations share one light direction and matte finish.
3. Pair with rounded type and generous padding; clay needs air.

## Don't
- ❌ No clay buttons in finance/admin density.
- ❌ No glossy plastic highlights — clay is matte.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "claymorphism" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
