---
name: section-rhythm
description: Pages that breathe in patterns, not monotony. Use when: long marketing/product pages.
category: Layout
---

# Section Rhythm

> Pages that breathe in patterns, not monotony

## When to use
Long marketing/product pages. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Alternate density: dense proof section, open statement section, dense detail.
2. Change background or alignment to mark chapters, not just another heading.
3. End sections with a reason to continue: a question, a visual, a next step.

## Don't
- ❌ No six identical 'heading + 3 cards' sections.
- ❌ No divider line between every section by default.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "section-rhythm" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
