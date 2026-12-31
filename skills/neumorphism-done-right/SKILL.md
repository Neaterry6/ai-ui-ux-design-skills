---
name: neumorphism-done-right
description: Soft extruded surfaces with accessible contrast. Use when: controls, players, calculators, settings.
category: Style Systems
---

# Neumorphism Done Right

> Soft extruded surfaces with accessible contrast

## When to use
Controls, players, calculators, settings. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Extrude only interactive controls (toggles, sliders, pads) from a mid-tone surface; text areas stay flat.
2. Dual shadows (light top-left, dark bottom-right) subtle; pressed state inverts to inset.
3. Labels and values get real contrast colour, never embossed grey text.

## Don't
- ❌ No whole-app neumorphism where nothing looks clickable.
- ❌ No low-contrast grey-on-grey text for 'softness'.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "neumorphism-done-right" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
