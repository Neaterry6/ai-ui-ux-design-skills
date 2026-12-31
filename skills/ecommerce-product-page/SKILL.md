---
name: ecommerce-product-page
description: Product pages that sell without shouting. Use when: shops, marketplaces, digital products.
category: Page Types
---

# Ecommerce Product Page

> Product pages that sell without shouting

## When to use
Shops, marketplaces, digital products. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Gallery first, price and variants unmissable, delivery/returns before the fold ends.
2. Reviews with distribution and recent dates, not five perfect stars.
3. Sticky buy bar on mobile with price + action.

## Don't
- ❌ No carousel hiding the product behind lifestyle shots.
- ❌ No fake countdown timers.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "ecommerce-product-page" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
