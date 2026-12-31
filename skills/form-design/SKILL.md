---
name: form-design
description: Forms people finish without swearing. Use when: signup, checkout, settings, surveys.
category: Forms
---

# Form Design

> Forms people finish without swearing

## When to use
Signup, checkout, settings, surveys. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. One column, labels above fields, help text before errors happen.
2. Ask only what you need now; split long forms into steps with progress.
3. Correct input types and autocomplete attributes for every field.
4. Errors inline, specific, and preserve entered values.

## Don't
- ❌ No placeholder-as-label.
- ❌ No 'Invalid input' without saying what's wrong.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "form-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
