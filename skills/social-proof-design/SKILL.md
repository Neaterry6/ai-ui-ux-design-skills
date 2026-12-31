---
name: social-proof-design
description: Proof that proves something. Use when: testimonials, logos, stats, reviews.
category: Brand
---

# Social Proof Design

> Proof that proves something

## When to use
Testimonials, logos, stats, reviews. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Named people, real roles, specific outcomes, dates.
2. Numbers with context: '12,000 creators' beats 'thousands of happy users'.
3. Place proof next to the claim it supports.

## Don't
- ❌ No anonymous five-star quotes.
- ❌ No logo wall of companies that aren't customers.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "social-proof-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
