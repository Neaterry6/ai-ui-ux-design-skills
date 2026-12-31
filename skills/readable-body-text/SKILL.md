---
name: readable-body-text
description: Body copy people actually finish. Use when: articles, docs, product descriptions.
category: Typography
---

# Readable Body Text

> Body copy people actually finish

## When to use
Articles, docs, product descriptions. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. 45–75 characters per line, 1.5–1.7 line-height, real paragraph spacing instead of <br> stacks.
2. Left-align long text; centred paragraphs are for posters.
3. Break long copy with subheads that say something, lists, and pull quotes with attribution.

## Don't
- ❌ No 14px grey body text on white.
- ❌ No walls of text without a single visual break.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "readable-body-text" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
