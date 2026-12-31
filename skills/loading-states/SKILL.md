---
name: loading-states
description: Skeletons, spinners and progress that respect time. Use when: fetching, uploading, generating, submitting.
category: Components
---

# Loading States

> Skeletons, spinners and progress that respect time

## When to use
Fetching, uploading, generating, submitting. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Under 1s: nothing. 1–10s: skeleton matching final layout. Over 10s: progress with what's happening.
2. Skeleton shapes mirror real content; giant white blocks in dark mode are a bug.
3. Disable the submit button and show inline progress; never lose user input on failure.

## Don't
- ❌ No full-page spinner for a small panel update.
- ❌ No 'Sending… 43%' fake precision.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "loading-states" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
