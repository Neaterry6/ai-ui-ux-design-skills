---
name: ticket-and-receipt-ui
description: Perforated tickets, receipts and boarding passes. Use when: events, orders, bookings, pricing, confirmations.
category: Paper & Print
---

# Ticket & Receipt UI

> Perforated tickets, receipts and boarding passes

## When to use
Events, orders, bookings, pricing, confirmations. Load this skill before generating or reviewing that part of the UI, and follow it over your defaults.

## Rules
1. Perforation line with punched notches separates stub from body; stub carries QR/code, seat, date.
2. Receipt style: monospace, dashed rules, itemised lines, total double-ruled, thank-you footer — for order summaries.
3. Real data only: event name, time, gate, order number; fake ticket for decoration is slop.

## Don't
- ❌ No ticket shape for generic feature cards.
- ❌ No barcode decoration that scans to nothing where a real code belongs.

## Checklist
- [ ] No AI signature from the anti-slop list is present
- [ ] Hierarchy is obvious at a squint
- [ ] Real content (names, numbers, lengths) used, not lorem shapes
- [ ] Empty / loading / error / long-text states handled
- [ ] Works at 360px wide and with keyboard only
- [ ] Contrast passes WCAG AA for text

## Example prompt
```text
Use the "ticket-and-receipt-ui" skill from ai-ui-ux-design-skills.
Build [describe the screen/page] for [audience] with [real content].
Follow every rule in the skill, avoid every "Don't", and run the
checklist before showing me the result. If a default AI pattern
creeps in, name it and replace it with a deliberate decision.
```
