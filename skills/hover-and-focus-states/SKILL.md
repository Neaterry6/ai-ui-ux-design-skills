---
name: hover-and-focus-states
description: Every interactive thing responds. Use when: links, cards, buttons, rows, inputs.
category: Motion
---

# Hover & Focus States

> Every interactive thing responds

## When to use
Links, cards, buttons, rows, inputs. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Hover, focus-visible, active and disabled are four designed states, not browser defaults.
2. Focus ring is visible and on-brand; never outline:none without replacement.
3. Touch devices get pressed states; hover-only actions need a touch equivalent.

## Don't
- ❌ No clickable cards with no hover/focus signal.
- ❌ No focus outline removed for aesthetics.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "hover-and-focus-states" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
