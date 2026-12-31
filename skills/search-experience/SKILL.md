---
name: search-experience
description: Search that forgives and suggests. Use when: catalogues, docs, media, people.
category: Components
---

# Search Experience

> Search that forgives and suggests

## When to use
Catalogues, docs, media, people. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Suggestions as you type, recent searches, popular terms, typo tolerance.
2. Results show why they matched: highlight, category, thumbnail.
3. Zero results offers spelling fix, broader terms, and browse paths.

## Don't
- ❌ No search box that only works on exact titles.
- ❌ No results page losing the query.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "search-experience" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
