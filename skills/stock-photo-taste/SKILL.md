---
name: stock-photo-taste
description: Imagery that looks chosen, not fetched. Use when: choosing photos, illustrations, avatars.
category: Anti-Slop
---

# Stock Photo Taste

> Imagery that looks chosen, not fetched

## When to use
Choosing photos, illustrations, avatars. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Prefer real product, real people, real place; crop tight and specific over wide and generic.
2. Grade images to one palette so mixed sources feel like one shoot.
3. Illustration style must be one system; mixing 3D blobs, flat vectors and line art screams generated.

## Don't
- ❌ No smiling-team-pointing-at-laptop stock.
- ❌ No abstract 3D shapes as hero filler.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "stock-photo-taste" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
