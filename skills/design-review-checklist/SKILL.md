---
name: design-review-checklist
description: Review AI output like a design director. Use when: before shipping any ai-built ui.
category: Process
---

# Design Review Checklist

> Review AI output like a design director

## When to use
Before shipping any AI-built UI. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Squint test: hierarchy visible blurred? Signature test: any AI tells from the mega skill?
2. Content test: real names/numbers/lengths? Edge test: empty, error, loading, long text, small screen?
3. Brand test: could this be any other product with logo swapped? If yes, redesign one element boldly.

## Don't
- ❌ No shipping first output unreviewed.
- ❌ No 'looks clean' as the only criterion.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "design-review-checklist" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
