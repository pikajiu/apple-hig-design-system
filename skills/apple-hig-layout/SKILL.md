---
name: apple-hig-layout
description: Designs adaptive Apple-platform layouts, safe-area behavior, spacing, alignment, content hierarchy, and responsive geometry. Use when creating or reviewing screen composition across device sizes.
---

# Apple HIG Layout

## Goal

Create layouts that preserve hierarchy and usability as content, text size, orientation, and available space change.

## Workflow

1. List supported devices, window sizes, orientations, split-screen modes, and minimum content widths.
2. Identify system-owned regions and safe areas; understand bars, keyboard, tab/navigation chrome, and edge-to-edge presentation for the target OS.
3. Establish a content hierarchy and reading order before choosing columns or cards.
4. Define adaptive rules: what reflows, wraps, scrolls, collapses, or moves into a sidebar.
5. Choose spacing and alignment based on grouping and scanability; use a consistent project scale.
6. Test with long localized strings, large text, empty states, and dynamic content.

## Layout rules of thumb

- Respect safe areas and system controls; do not place essential content beneath obstructing system UI.
- Use alignment and proximity to show relationships. Keep unrelated groups visually distinct.
- Prefer content-driven sizing and flexible constraints over fixed heights.
- Avoid horizontal scrolling for ordinary reading content unless the pattern clearly communicates a collection.
- Ensure primary actions remain discoverable without covering important content.
- Use scroll containers intentionally; avoid nested scrolling conflicts.
- On larger displays, use additional space to improve hierarchy and parallel work, not merely stretch a phone layout.
- For resizable windows, define sensible minimums and graceful transitions between compact and expanded arrangements.

## Adaptive specification

For each screen, document:
- Compact and regular width behavior
- Safe-area and system-bar relationship
- Column count and max content width
- Scroll direction and sticky elements
- Keyboard and focus behavior
- Large text behavior
- Landscape and split-view behavior
- Empty/loading/error states

## Token note

`tokens/spacing.json` is an illustrative project scale only. It is not an Apple spacing specification. Use platform conventions and validate actual measurements in context.

## Review checklist

- Does hierarchy survive at the smallest supported size?
- Can text expand without clipping or hiding actions?
- Are margins and gutters consistent but not mechanically uniform?
- Does content remain readable in split view and resizable windows?
- Are safe areas, keyboard, and system bars handled correctly?
- Does the layout work in right-to-left languages?
