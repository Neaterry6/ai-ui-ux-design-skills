---
name: blog-and-editorial
description: Reading experiences with editorial craft. Use when: blogs, magazines, newsletters, docs.
category: Page Types
---

# Blog & Editorial

> Reading experiences with editorial craft

## When to use
Blogs, magazines, newsletters, docs. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Strong headline typography, byline/date/read-time, generous margins.
2. Pull quotes, captions and footnotes styled as part of the system.
3. Related reading chosen by topic, not random latest posts.

## Don't
- ❌ No card grid of identical thumbnails for long-form writing.
- ❌ No popups interrupting mid-article.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "blog-and-editorial" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
