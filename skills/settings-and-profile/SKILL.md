---
name: settings-and-profile
description: Settings like WhatsApp: clean rows, clear groups. Use when: account, preferences, privacy, profile.
category: Page Types
---

# Settings & Profile

> Settings like WhatsApp: clean rows, clear groups

## When to use
Account, preferences, privacy, profile. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Profile header with avatar/name/handle, then icon + title + subtitle rows grouped by theme.
2. Hamburger/menu opens a sheet; Settings opens a proper page with subpages per row.
3. Danger zone separated, labelled, and requiring confirmation with consequences stated.

## Don't
- ❌ No giant cards and checkboxes as settings.
- ❌ No settings buried three menus deep.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "settings-and-profile" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
