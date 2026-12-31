---
name: no-pulsing-dots
description: Status dots only for real live status. Use when: adding badges, availability or 'live' indicators.
category: Anti-Slop
---

# No Pulsing Dots

> Status dots only for real live status

## When to use
Adding badges, availability or 'live' indicators. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. A dot means a real state that changes: online, recording, deploying. Static marketing copy gets no dot.
2. If status matters, show the actual value and time: 'Deployed 4 min ago'.
3. Animate only state changes, never ambient decoration.

## Don't
- ❌ No pulsing green dot next to 'Available for work' on a static page.
- ❌ No blinking cursor, typing dots or shimmer that never resolves.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "no-pulsing-dots" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
