---
name: glass-and-blur-restraint
description: Frosted glass only where it solves a layering problem. Use when: nav bars, overlays, modals, media captions.
category: Anti-Slop
---

# Glass & Blur Restraint

> Frosted glass only where it solves a layering problem

## When to use
Nav bars, overlays, modals, media captions. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Blur is for legibility over moving/photographic content, not a style layer on flat backgrounds.
2. One glass surface per viewport; stacked glass reads as generated.
3. Always provide a solid fallback colour with enough contrast.

## Don't
- ❌ No glass cards on gradient backgrounds.
- ❌ No backdrop-blur on every panel, chip and button.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "glass-and-blur-restraint" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
