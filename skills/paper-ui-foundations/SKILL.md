---
name: paper-ui-foundations
description: Design interfaces that feel like real paper, not a texture filter. Use when: any paper/notebook/print-styled ui.
category: Paper & Print
---

# Paper UI Foundations

> Design interfaces that feel like real paper, not a texture filter

## When to use
Any paper/notebook/print-styled UI. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Choose one paper stock and stick to it: warm cream notebook, bright copier white, kraft, or aged newsprint — background, cards and modals all derive from it.
2. Paper has edges and weight: use 1px warm-grey borders, tiny offset shadows (2-4px, warm brown, low opacity) and slight rotation (max 1deg) on loose elements only.
3. Ink, not pure black: body text is soft ink (#2b2620 on cream), accents are pen colours — blue ballpoint, red pencil, highlighter yellow.
4. Layer like a desk: base sheet, taped photo, sticky note on top; each layer casts a smaller, tighter shadow than the one below.

## Don't
- ❌ No paper texture stretched over a generic SaaS layout — layout must change too (margins, rules, hand annotations).
- ❌ No pure #fff cards floating on beige; that is the AI card signature in a costume.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "paper-ui-foundations" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
