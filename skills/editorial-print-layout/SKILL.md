---
name: editorial-print-layout
description: Magazine/newspaper layout: columns, folios, pull quotes. Use when: blogs, magazines, portfolios, long-form.
category: Paper & Print
---

# Editorial Print Layout

> Magazine/newspaper layout: columns, folios, pull quotes

## When to use
Blogs, magazines, portfolios, long-form. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Multi-column text with column rules, drop caps, kickers that are real section names, folios (page numbers + running head).
2. Pull quotes and marginal notes break columns; images bleed to edge or sit in column with caption + credit line.
3. Headline type does the shouting: condensed serif or grotesque at huge sizes, tight leading, bylines in small caps.

## Don't
- ❌ No centred blog column with grey meta text — that is a template, not editorial.
- ❌ No fake 'Issue 01 — 2026' unless it is a real issue.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "editorial-print-layout" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
