---
name: empty-states
description: First-run and zero-data screens that teach. Use when: lists, dashboards, search, inboxes.
category: Components
---

# Empty States

> First-run and zero-data screens that teach

## When to use
Lists, dashboards, search, inboxes. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Say what belongs here, show an example or template, give one action to create it.
2. Distinguish 'nothing yet' from 'nothing matched' from 'something broke'.
3. Keep the illustration on-brand or skip it; a clear sentence beats a cute blob.

## Don't
- ❌ No 'No data' alone in a grey box.
- ❌ No fake sample data pretending to be real.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "empty-states" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
