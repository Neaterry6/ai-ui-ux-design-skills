---
name: landing-page-structure
description: A landing page argued like a case. Use when: product, app, service, campaign pages.
category: Page Types
---

# Landing Page Structure

> A landing page argued like a case

## When to use
Product, app, service, campaign pages. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Order: claim → proof → how it works → objections → price → final call.
2. Every section answers one visitor question; cut sections that answer none.
3. Social proof with names, faces, numbers — logos alone are wallpaper.

## Don't
- ❌ No feature list before the problem is named.
- ❌ No FAQ hiding pricing answers.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "landing-page-structure" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
