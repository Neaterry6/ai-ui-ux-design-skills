---
name: ink-stamps-and-seals
description: Rubber stamps, postmarks and wax seals for status. Use when: status, approval, dates, certificates, shipping.
category: Paper & Print
---

# Ink Stamps & Seals

> Rubber stamps, postmarks and wax seals for status

## When to use
Status, approval, dates, certificates, shipping. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Stamp = status: APPROVED, PAID, SHIPPED, date stamps — rotated 3-8deg, ink texture, double-strike imperfection.
2. Postmark circles with real place/date for travel/mail themes; wax seal for premium/closing moments only.
3. Stamp ink is one colour per meaning (red=urgent/rejected, blue=approved, black=date) and never body text.

## Don't
- ❌ No stamp decoration without status meaning.
- ❌ No perfect vector circles pretending to be stamps — add grain/uneven edges.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "ink-stamps-and-seals" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
