---
name: accessibility-basics
description: The non-negotiables every AI build must include. Use when: every website and app, always.
category: Accessibility
---

# Accessibility Basics

> The non-negotiables every AI build must include

## When to use
Every website and app, always. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Semantic HTML first: buttons are <button>, links are <a>, headings in order.
2. Alt text for meaningful images, empty alt for decoration, labels for every input.
3. Full keyboard path with visible focus; skip link on long pages.

## Don't
- ❌ No div-onClick buttons.
- ❌ No colour-only meaning, no tiny tap targets.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "accessibility-basics" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
