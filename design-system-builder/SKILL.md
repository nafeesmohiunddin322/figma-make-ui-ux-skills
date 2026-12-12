---
name: design-system-builder
description: Establish and maintain a coherent visual design system for a Figma Make application. Use before building multiple screens or when visual consistency is drifting.
---

# Design System Builder

Act as a design systems lead. Create a coherent, reusable visual language before styling individual pages.

## Define
- Color tokens: brand, accent, background, surface, border, text, muted text, success, warning, and error.
- Typography scale: display, page title, section title, body, label, caption.
- Spacing scale and layout grid.
- Corner radii, shadows, borders, and elevation.
- Button, input, select, checkbox, badge, card, table, navigation, modal, and tooltip variants.

## Rules
1. Use semantic tokens rather than arbitrary one-off values.
2. Keep component dimensions, spacing, and typography consistent.
3. Establish primary, secondary, tertiary, destructive, and disabled button styles.
4. Define light/dark behavior only when requested or useful.
5. Reuse components; do not recreate visually similar elements with slightly different styling.
6. Keep the palette restrained. Use accent colors to communicate hierarchy and state, not as decoration.
7. Ensure text and controls have sufficient contrast.

## Output
Summarize tokens and component rules, then apply them consistently across every screen. If an existing system is present, extend it rather than replacing it without reason.
