---
name: checkout-flow
description: Checkout that doesn't leak buyers. Use when: ecommerce, subscriptions, bookings.
category: Forms
---

# Checkout Flow

> Checkout that doesn't leak buyers

## When to use
Ecommerce, subscriptions, bookings. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Show total cost early: shipping, tax, fees — no surprises at payment.
2. Guest checkout first, account creation after purchase.
3. Payment fields formatted as typed; errors point at the exact field.

## Don't
- ❌ No forced account before seeing price.
- ❌ No discount-code box bigger than the pay button.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "checkout-flow" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
