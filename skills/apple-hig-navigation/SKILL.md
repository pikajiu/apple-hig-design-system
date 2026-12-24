---
name: apple-hig-navigation
description: Designs information architecture and navigation for iOS, iPadOS, macOS, watchOS, tvOS, and visionOS. Use when choosing tabs, stacks, sidebars, split views, sheets, windows, or navigation flows.
---

# Apple HIG Navigation

## Goal

Help users understand where they are, what belongs together, and how to move between tasks without losing context.

## Workflow

1. List top-level destinations and recurring tasks.
2. Group destinations by user mental model, not internal organization chart.
3. Choose platform-appropriate navigation for device and window context.
4. Define hierarchy, back path, dismissal, deep links, and restoration.
5. Decide which actions are navigation and which are modal tasks.
6. Test compact/expanded layouts, multitasking, keyboard/pointer, and accessibility.

## Pattern selection

- Tabs: a small set of stable top-level destinations on platforms where tab navigation is appropriate.
- Navigation stack: progressive drill-down into related content.
- Sidebar/split view: broad navigation and parallel content on larger displays.
- Sheet: focused, temporary task or supplementary content with a clear completion/dismissal path.
- Window: independent workspaces or documents where the platform supports them.
- Modal dialog: a short, consequential decision requiring attention.

Do not apply these as universal rules; verify platform-specific guidance.

## Requirements

- Keep primary destinations stable and recognizable.
- Preserve context when opening detail.
- Make back, close, cancel, and done behavior predictable.
- Support deep links and restoration when relevant.
- Avoid duplicate or competing navigation controls.
- Ensure keyboard focus and screen-reader navigation follow a logical order.
- Define behavior when a destination is unavailable or content is removed.

## Deliverable

Provide a destination map, navigation pattern rationale, transition rules, state restoration behavior, and platform-specific adaptations.
