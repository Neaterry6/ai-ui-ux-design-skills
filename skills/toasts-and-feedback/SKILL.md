---
name: toasts-and-feedback
description: Confirm actions without shouting. Use when: save, delete, copy, send, errors.
category: Components
---

# Toasts & Feedback

> Confirm actions without shouting

## When to use
Save, delete, copy, send, errors. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Success is quiet and near the action; errors are specific and stay until dismissed.
2. Offer undo for destructive actions instead of confirm dialogs where possible.
3. One toast at a time; queue or replace, never stack five.

## Don't
- ❌ No toast for every keystroke-level event.
- ❌ No 'Error: something went wrong' with no next step.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "toasts-and-feedback" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
