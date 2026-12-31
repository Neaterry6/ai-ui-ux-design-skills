---
name: dark-mode-done-right
description: Dark themes that aren't inverted light themes. Use when: apps, dashboards, media products.
category: Colour
---

# Dark Mode Done Right

> Dark themes that aren't inverted light themes

## When to use
Apps, dashboards, media products. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Raise surfaces with lightness, not shadows; shadows barely exist in dark mode.
2. Desaturate accents slightly; neon on black vibrates.
3. Check images, charts and code blocks in dark — they are where it breaks.

## Don't
- ❌ No #000 background with #fff text everywhere.
- ❌ No light-mode shadows copied into dark.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "dark-mode-done-right" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
