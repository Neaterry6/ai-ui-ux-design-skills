---
name: handwriting-and-annotations
description: Margin notes, underlines and circled words. Use when: reviews, teaching, portfolios, product highlights.
category: Paper & Print
---

# Handwriting & Annotations

> Margin notes, underlines and circled words

## When to use
Reviews, teaching, portfolios, product highlights. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Annotate like a human: circle the key number, underline with marker stroke, arrow + short note in hand font.
2. Annotations are short (2-5 words), specific ('this part!', 'took 3 weeks'), and placed in margins, not over text.
3. Marker highlight behind key phrases at 40% opacity, uneven ends.

## Don't
- ❌ No handwriting font for paragraphs, buttons or nav.
- ❌ No annotation on every section; real notes are selective.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "handwriting-and-annotations" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
