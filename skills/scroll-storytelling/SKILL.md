---
name: scroll-storytelling
description: Scroll-driven pages with restraint. Use when: product stories, portfolios, campaigns.
category: Motion
---

# Scroll Storytelling

> Scroll-driven pages with restraint

## When to use
Product stories, portfolios, campaigns. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Each scroll step changes one thing: image, number, or statement.
2. Provide a static fallback that still tells the story.
3. Never hijack scroll speed or direction.

## Don't
- ❌ No scroll-jacking carousels.
- ❌ No pinned sections that trap mobile users.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "scroll-storytelling" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
