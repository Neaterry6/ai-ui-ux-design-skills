---
name: mobile-first-layout
description: Design the phone screen first, then expand. Use when: responsive sites and web apps.
category: Mobile
---

# Mobile-First Layout

> Design the phone screen first, then expand

## When to use
Responsive sites and web apps. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Core action reachable by thumb; bottom nav for primary destinations.
2. Tap targets 44px+, spacing between them, no hover-dependent actions.
3. Test with real content lengths and slow networks, not lorem on wifi.

## Don't
- ❌ No desktop layout shrunk with tiny text.
- ❌ No horizontal scroll except intentional carousels.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "mobile-first-layout" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
