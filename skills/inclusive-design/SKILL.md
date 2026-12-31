---
name: inclusive-design
description: Design for the edges, benefit everyone. Use when: products for broad/public audiences.
category: Accessibility
---

# Inclusive Design

> Design for the edges, benefit everyone

## When to use
Products for broad/public audiences. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Test with large text, one hand, bright sunlight, slow connection, old device.
2. Language plain, instructions forgiving, errors recoverable.
3. Represent real users in imagery and examples.

## Don't
- ❌ No assuming flagship phone + fibre internet.
- ❌ No idioms/jargon in critical flows.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "inclusive-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
