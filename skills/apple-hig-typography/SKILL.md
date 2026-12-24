---
name: apple-hig-typography
description: Establishes readable typography hierarchy for Apple-platform interfaces, including system text styles, Dynamic Type, localization, and text layout. Use when selecting type, sizing, line lengths, or reviewing text-heavy screens.
---

# Apple HIG Typography

## Goal

Make text readable, scannable, and adaptable while preserving semantic hierarchy.

## Workflow

1. Inventory text roles: page title, section title, body, label, supporting detail, metadata, and action.
2. Prefer platform system typography and semantic text styles where practical.
3. Assign hierarchy by meaning, not by arbitrary visual preference.
4. Use scalable text APIs and support user-selected text sizes.
5. Check line length, line spacing, truncation, wrapping, and alignment with realistic content.
6. Test localization, accessibility text sizes, bold text settings, and right-to-left scripts.

## Guidance

- Use a small, deliberate type hierarchy; too many sizes and weights weaken structure.
- Prefer semantic styles over hard-coded point sizes so platform scaling and accessibility behavior can work.
- Do not encode essential meaning solely through weight, size, or capitalization.
- Avoid truncating important names, instructions, prices, dates, or error messages. If truncation is necessary, preserve a way to inspect the full value.
- Design labels and buttons for translated text expansion.
- Use tabular numerals when aligned numeric comparison materially improves scanning and the platform supports it.
- Maintain sufficient contrast and avoid overly light weights at small sizes.
- Do not use all caps as a substitute for hierarchy.

## Validation

Test the largest accessibility text settings, narrow widths, long names, dates, plural forms, mixed scripts, and right-to-left layouts. Verify that controls grow or reflow rather than clipping.

## Token note

`tokens/typography.json` contains example starter metrics only. It does not define Apple's official type scale. Prefer native semantic styles and confirm current platform metrics.
