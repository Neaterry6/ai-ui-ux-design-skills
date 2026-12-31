---
name: footer-design
description: Footers that close the page with intent. Use when: bottom of sites, apps, emails.
category: Components
---

# Footer Design

> Footers that close the page with intent

## When to use
Bottom of sites, apps, emails. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Footer is a sitemap + trust block: contact, legal, socials, one brand moment.
2. Group links by task, keep columns scannable, put the newsletter ask here not in a popup.
3. Big wordmark or statement can close a brand page memorably.

## Don't
- ❌ No dumping every link ever in 8 columns.
- ❌ No '© 2024' stale year or dead social icons.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "footer-design" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
