---
name: apple-hig-color
description: Applies semantic color, contrast, appearance adaptation, materials, and non-color status cues in Apple-platform interfaces. Use when defining palettes, themes, surfaces, or color accessibility.
---

# Apple HIG Color and Materials

## Goal

Use color to reinforce hierarchy and meaning while remaining legible across appearance modes, accessibility settings, and contexts.

## Workflow

1. Identify semantic roles: primary text, secondary text, grouped/background surfaces, separators, tint/action, destructive, success, and warning.
2. Prefer platform semantic/dynamic colors where appropriate instead of fixed RGB values.
3. Define light and dark appearance behavior and test actual compositing.
4. Check contrast for text, icons, controls, focus indicators, and meaningful boundaries.
5. Pair color with labels, icons, shape, or text for status and state.
6. Use materials/translucency only when they improve context, layering, or focus; test content beneath them.

## Guidance

- Choose color for meaning and hierarchy, not decoration alone.
- Do not rely on hue alone to distinguish status, selection, validation, or chart series.
- Avoid placing low-contrast text over busy imagery or variable backgrounds.
- Use system-provided semantic colors when they match the intended role and platform behavior.
- Ensure custom brand colors remain readable and provide accessible alternatives for states.
- Treat transparency and blur as compositing decisions; inspect them over light, dark, and high-contrast content.
- Respect increased-contrast and reduced-transparency settings where supported.

## Token note

`tokens/colors.json` is a sample palette, not Apple's official palette. Replace fixed values with semantic platform colors or tested project tokens.

## Review checklist

Test light/dark appearance, increased contrast, grayscale, color-vision differences, selected/disabled/focused states, and text over materials. Verify contrast with an appropriate measurement tool.
