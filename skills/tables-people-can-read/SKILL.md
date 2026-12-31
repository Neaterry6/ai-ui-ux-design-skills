---
name: tables-people-can-read
description: Data tables for scanning and comparing. Use when: admin, analytics, finance, lists.
category: Components
---

# Tables People Can Read

> Data tables for scanning and comparing

## When to use
Admin, analytics, finance, lists. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Sticky header, right-aligned numbers, row hover, zebra or rules — pick one separator system.
2. Sortable columns show direction; filters show active state and count.
3. Empty, loading and error states designed, not blank.
4. Row actions appear on hover/focus but remain keyboard reachable.

## Don't
- ❌ No centred numeric columns.
- ❌ No pagination with no total or page size control in pro tools.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "tables-people-can-read" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
