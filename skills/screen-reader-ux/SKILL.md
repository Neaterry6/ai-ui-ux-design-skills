---
name: screen-reader-ux
description: Interfaces that make sense read aloud. Use when: apps, forms, dynamic content.
category: Accessibility
---

# Screen Reader UX

> Interfaces that make sense read aloud

## When to use
Apps, forms, dynamic content. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Live regions announce toasts, results counts and validation summaries.
2. Icon buttons have aria-labels naming the action, not the icon.
3. Order in DOM matches visual order; headings form an outline.

## Don't
- ❌ No 'click here' links.
- ❌ No aria-hidden on focusable elements.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "screen-reader-ux" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
