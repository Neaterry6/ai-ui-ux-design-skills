---
name: auth-screens
description: Login/signup that feel like the product. Use when: auth, onboarding, password reset.
category: Forms
---

# Auth Screens

> Login/signup that feel like the product

## When to use
Auth, onboarding, password reset. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Brand moment on one side, form on the other — or a focused centred card with real identity.
2. Social login only if your audience uses it; username/password must work flawlessly.
3. Password rules shown before typing, strength meter honest, show/hide toggle present.

## Don't
- ❌ No generic split screen with stock photo and logo.
- ❌ No password reset that dead-ends.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "auth-screens" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
