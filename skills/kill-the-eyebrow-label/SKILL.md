---
name: kill-the-eyebrow-label
description: Remove the tiny subtitle with a long dash above every heading. Use when: section headings all start with a small caps label.
category: Anti-Slop
---

# Kill the Eyebrow Label

> Remove the tiny subtitle with a long dash above every heading

## When to use
Section headings all start with a small caps label. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Let the heading carry the section alone; if context is needed, write a real sentence under it.
2. If a label is genuinely useful (docs, changelog, pricing tiers), make it specific: 'Pricing — updated March', not '— PRICING'.
3. Use numbering, rules/lines or marginal notes as alternative section markers.

## Don't
- ❌ No '— FEATURES', '— WHY US', '— GET STARTED' eyebrows.
- ❌ No letter-spaced uppercase 11px text as decoration.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "kill-the-eyebrow-label" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
