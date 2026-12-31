---
name: navigation-that-orients
description: Nav that tells you where you are. Use when: sites, apps, docs, dashboards.
category: Components
---

# Navigation That Orients

> Nav that tells you where you are

## When to use
Sites, apps, docs, dashboards. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Current location is always visible: active state, breadcrumb, or title change.
2. Group by user task, not org chart; max ~7 top items before grouping.
3. Mobile nav keeps the 3–5 core destinations one thumb away.

## Don't
- ❌ No hamburger hiding primary actions on desktop.
- ❌ No nav labels like 'Solutions / Resources / Company' with no hint of contents.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "navigation-that-orients" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
