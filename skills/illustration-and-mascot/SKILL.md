---
name: illustration-and-mascot
description: Characters and illustration with a job. Use when: onboarding, empty states, brand moments.
category: Brand
---

# Illustration & Mascot

> Characters and illustration with a job

## When to use
Onboarding, empty states, brand moments. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Mascot has a role: guide, celebrate, explain — appears at those moments, not everywhere.
2. One illustration style, drawn for the brand palette.
3. Seasonal/rotating variants keep it fresh without redesign.

## Don't
- ❌ No generic 3D blob character from a pack.
- ❌ No mascot covering content or buttons.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "illustration-and-mascot" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
