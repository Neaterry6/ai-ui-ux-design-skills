---
name: docs-design
description: Documentation developers trust. Use when: apis, sdks, product help, guides.
category: Page Types
---

# Docs Design

> Documentation developers trust

## When to use
APIs, SDKs, product help, guides. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Search first, sidebar with depth, code samples copyable and runnable.
2. Version switcher, last-updated date, edit-on-GitHub link.
3. Examples before reference tables; errors documented as carefully as success.

## Don't
- ❌ No docs that require reading three pages to make one call.
- ❌ No stale screenshots contradicting text.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "docs-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
