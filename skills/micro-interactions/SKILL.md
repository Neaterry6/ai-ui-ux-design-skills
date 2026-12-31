---
name: micro-interactions
description: Small moments that make products feel crafted. Use when: likes, toggles, copy, add-to-cart, onboarding.
category: Motion
---

# Micro-interactions

> Small moments that make products feel crafted

## When to use
Likes, toggles, copy, add-to-cart, onboarding. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. One delightful detail per flow, placed at the moment of success.
2. Sound/haptics optional, subtle, and mutable.
3. Keep it fast: delight that delays the next action becomes annoyance.

## Don't
- ❌ No confetti for routine saves.
- ❌ No animation longer than the task it celebrates.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "micro-interactions" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
