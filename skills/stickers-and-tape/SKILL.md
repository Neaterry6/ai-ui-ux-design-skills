---
name: stickers-and-tape
description: Washi tape, sticker badges and labels as UI accents. Use when: cards, photos, badges, callouts, kids/creator ui.
category: Paper & Print
---

# Stickers & Tape

> Washi tape, sticker badges and labels as UI accents

## When to use
Cards, photos, badges, callouts, kids/creator UI. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Tape is translucent, slightly rotated, over a corner or edge — it must look like it holds something down.
2. Stickers have white die-cut borders and one job: NEW, SOLD OUT, price, rating — real information, not decoration.
3. Limit to 1-2 tape/sticker moments per viewport; scarcity makes it charming.

## Don't
- ❌ No tape on every card corner identically.
- ❌ No emoji stickers; draw or use real badge shapes with text.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "stickers-and-tape" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
