---
name: copy-that-sounds-human
description: Words without the AI accent. Use when: headlines, ui text, emails, empty states.
category: Brand
---

# Copy That Sounds Human

> Words without the AI accent

## When to use
Headlines, UI text, emails, empty states. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Write like a person in the industry talks; specific beats clever, plain beats buzzword.
2. Ban list: delve, elevate, seamless, revolutionize, unlock, journey, landscape, tapestry.
3. Read aloud; if you wouldn't say it, rewrite it.

## Don't
- ❌ No 'In today's fast-paced digital landscape…'
- ❌ No three-adjective stacks: 'powerful, intuitive, seamless'.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "copy-that-sounds-human" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
