---
name: buttons-with-intent
description: Buttons that look designed, not defaulted. Use when: styling primary/secondary actions.
category: Anti-Slop
---

# Buttons With Intent

> Buttons that look designed, not defaulted

## When to use
Styling primary/secondary actions. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Decide button shape from brand: sharp, pill, or offset-shadow — then use it consistently; square-with-8px-radius is the AI default.
2. Primary button carries the brand colour at full strength; secondary is text or outline, never a second filled grey box.
3. Label with verb + outcome: 'Start free trial', 'See the work', not 'Get Started' / 'Learn More' everywhere.
4. Give hover a physical response: shift, underline sweep, arrow move — not just opacity.

## Don't
- ❌ No two identical buttons side by side differing only in colour.
- ❌ No '→' on every single button.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "buttons-with-intent" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
