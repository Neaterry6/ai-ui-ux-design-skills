---
name: spacing-system
description: A spacing scale you actually obey. Use when: every screen, component and page.
category: Layout
---

# Spacing System

> A spacing scale you actually obey

## When to use
Every screen, component and page. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Use a 4/8pt scale; every margin is a step on it.
2. Related things closer, unrelated further — proximity is the first grouping signal.
3. Section padding scales with viewport; mobile gets tighter, not identical.

## Don't
- ❌ No magic numbers like 37px margins.
- ❌ No equal padding inside and outside cards.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "spacing-system" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
