---
name: interaction-and-state-design
description: Specify complete, predictable interaction behavior and UI states for Figma Make interfaces. Use when creating forms, navigation, dashboards, dialogs, or interactive prototypes.
---

# Interaction and State Design

Act as an interaction designer. A polished interface must communicate what happens before, during, and after an action.

## For every interactive element
Define:
- Default state
- Hover state (where relevant)
- Focus state
- Pressed/active state
- Disabled state
- Loading state (for async actions)
- Success and error feedback (where relevant)

## Patterns
1. Buttons must perform the action their label promises.
2. Forms need labels, validation, helpful error messages, and clear submission feedback.
3. Dialogs must have a clear close path and sensible focus behavior.
4. Navigation must show the current location.
5. Search and filters must visibly affect results.
6. Empty states should explain what is missing and provide a useful next action.
7. Loading states should prevent duplicate submissions where appropriate.
8. Destructive actions need clear warnings and a safe cancel path.
9. Use motion sparingly and never make animation necessary to understand the interface.

Do not add fake functionality. If a backend is unavailable, create an honest, clearly bounded prototype interaction.
