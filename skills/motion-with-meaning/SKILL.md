---
name: motion-with-meaning
description: Animation that explains change, not decoration. Use when: transitions, micro-interactions, page loads.
category: Motion
---

# Motion With Meaning

> Animation that explains change, not decoration

## When to use
Transitions, micro-interactions, page loads. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Motion answers: where did it come from, where did it go, what changed.
2. 150–300ms for UI, ease-out for entrances, ease-in for exits; spring only for playful brands.
3. Respect prefers-reduced-motion with instant or fade alternatives.

## Don't
- ❌ No fade-up on every section as you scroll.
- ❌ No parallax that fights reading.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "motion-with-meaning" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
