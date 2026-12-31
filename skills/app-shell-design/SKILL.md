---
name: app-shell-design
description: Native-feeling shells for web/APK apps. Use when: pwas, capacitor apps, mobile web.
category: Mobile
---

# App Shell Design

> Native-feeling shells for web/APK apps

## When to use
PWAs, Capacitor apps, mobile web. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Persistent header/dock, content scrolls beneath, safe-area insets respected.
2. Back behaviour predictable: sheets close, then pages, then exit.
3. Splash and loader carry brand; blank white flash is a defect.
4. Notification badges reflect real unread counts and clear on read.

## Don't
- ❌ No browser chrome look inside an installed app.
- ❌ No dock covering content or keyboard.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "app-shell-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
