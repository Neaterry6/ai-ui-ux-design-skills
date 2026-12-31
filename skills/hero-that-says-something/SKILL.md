---
name: hero-that-says-something
description: Heroes with a point of view, not centred template. Use when: top of any landing/marketing page.
category: Anti-Slop
---

# Hero That Says Something

> Heroes with a point of view, not centred template

## When to use
Top of any landing/marketing page. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Lead with a specific claim only this product can make; if a competitor could paste the headline, rewrite it.
2. Show the product, the work or the person — a real visual beats an abstract mockup floating at an angle.
3. Asymmetry is allowed: left-aligned type, oversized words, cropped imagery, overlapping elements with intent.
4. One primary action. Secondary action is a quiet text link.

## Don't
- ❌ No centred H1 + grey subtext + two buttons + dashboard screenshot in a browser frame.
- ❌ No 'Revolutionize your workflow with AI-powered…' headlines.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "hero-that-says-something" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
