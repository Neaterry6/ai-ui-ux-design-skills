---
name: modals-and-sheets
description: Overlays with a job, dismissible with dignity. Use when: dialogs, drawers, bottom sheets, popovers.
category: Components
---

# Modals & Sheets

> Overlays with a job, dismissible with dignity

## When to use
Dialogs, drawers, bottom sheets, popovers. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Modal for decisions, sheet for tasks, popover for details, page for anything long.
2. Esc, backdrop click and a visible close all work; focus is trapped and returned.
3. Title states the outcome: 'Delete project?' not 'Confirm'.

## Don't
- ❌ No modal opening another modal.
- ❌ No newsletter popup in the first 5 seconds.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "modals-and-sheets" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
