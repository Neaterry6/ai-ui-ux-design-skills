---
name: cyberpunk-tasteful
description: Neon and tech grit without the gaming clichés. Use when: tech, music, security, sci-fi products.
category: Style Systems
---

# Cyberpunk, Tasteful

> Neon and tech grit without the gaming clichés

## When to use
Tech, music, security, sci-fi products. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Dark base, ONE neon (cyan or magenta) + warning yellow sparingly; mono type for data, grotesque for headlines.
2. HUD elements only where data is real: coordinates, status, scan lines on media.
3. Glitch on hover/transition only, never ambient; respect reduced motion.

## Don't
- ❌ No purple-blue gradient + neon glow cards (AI signature with spikes).
- ❌ No unreadable tiny mono body text.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "cyberpunk-tasteful" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
