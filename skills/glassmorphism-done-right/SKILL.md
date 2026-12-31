---
name: glassmorphism-done-right
description: Frosted layers over real imagery, with contrast. Use when: media apps, music, photo, os-like ui.
category: Style Systems
---

# Glassmorphism Done Right

> Frosted layers over real imagery, with contrast

## When to use
Media apps, music, photo, OS-like UI. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Glass only over photos/video/colour fields where blur shows something; tint + border-top highlight sell the material.
2. Text on glass gets a scrim or solid fallback; test contrast on brightest background frame.
3. One glass layer deep; nested glass is mud.

## Don't
- ❌ No glass cards on flat gradient (the AI signature).
- ❌ No blur without saturation boost — real frosted glass saturates.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "glassmorphism-done-right" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
