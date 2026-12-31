---
name: prompting-ai-for-design
description: Brief AI like a designer, not a slot machine. Use when: using claude/chatgpt/cursor for ui work.
category: Process
---

# Prompting AI For Design

> Brief AI like a designer, not a slot machine

## When to use
Using Claude/ChatGPT/Cursor for UI work. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Give references with reasons: 'like Linear's density, like Apple's product pages' typography'.
2. Specify constraints: palette, type, density, banned patterns, real content.
3. Ask for one direction fully realised, critique it, iterate — not five shallow options.

## Don't
- ❌ No 'make it modern and clean' as the whole brief.
- ❌ No accepting purple gradient because 'it looks techy'.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "prompting-ai-for-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
