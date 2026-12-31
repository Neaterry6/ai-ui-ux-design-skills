---
name: pricing-page
description: Pricing that helps people choose. Use when: saas, subscriptions, services.
category: Page Types
---

# Pricing Page

> Pricing that helps people choose

## When to use
SaaS, subscriptions, services. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Anchor with the plan most people should pick; make differences scannable in a table.
2. Monthly/annual toggle shows real saving; currency localised.
3. Answer 'what happens if I cancel/downgrade' on the page.

## Don't
- ❌ No three identical columns with the middle scaled 1.05x as the only idea.
- ❌ No 'Contact sales' hiding every price.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "pricing-page" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
