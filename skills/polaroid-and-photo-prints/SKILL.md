---
name: polaroid-and-photo-prints
description: Instant-photo frames with handwritten captions. Use when: galleries, memories, testimonials, products.
category: Paper & Print
---

# Polaroid & Photo Prints

> Instant-photo frames with handwritten captions

## When to use
Galleries, memories, testimonials, products. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Thick bottom border, thin sides, caption handwritten in the bottom strip with date/place.
2. Prints sit at slight angles on a surface, overlapping in small stacks; hover straightens and lifts one.
3. Photo inside is graded warm/faded like instant film, not full digital saturation.

## Don't
- ❌ No polaroid frame on screenshots/UI mockups.
- ❌ No identical rotation on every print — vary -3 to 3deg.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "polaroid-and-photo-prints" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
