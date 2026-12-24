---
name: apple-hig-foundations
description: Applies Apple Human Interface Guidelines foundations, platform identity, user control, consistency, feedback, and system conventions. Use when defining product experience principles or choosing native interaction patterns.
---

# Apple HIG Foundations

## Goal

Translate platform-level principles into concrete product decisions without treating design conventions as rigid decoration rules.

## Workflow

1. Identify the platform, device, input methods, OS versions, and user context.
2. Define the user's primary intent and the shortest reliable path to it.
3. Identify system behaviors users already understand: navigation, selection, editing, sharing, permissions, window management, and undo.
4. Decide what should be native, what needs product-specific treatment, and why.
5. Specify feedback, user control, privacy, and recovery.
6. Validate the experience across expected device and accessibility contexts.

## Principles to operationalize

- **Clarity**: labels, hierarchy, and affordances should make purpose and next action understandable.
- **Deference**: interface chrome should support content and task rather than compete with them.
- **Depth and hierarchy**: use layering, transitions, and spatial relationships to communicate structure, not as ornament.
- **Consistency**: preserve familiar platform behavior while maintaining a coherent product language.
- **Direct manipulation**: where appropriate, let users act on visible content and see immediate results.
- **Feedback**: acknowledge actions and communicate progress, state changes, and errors.
- **User control**: provide predictable navigation, cancellation, undo/recovery, and meaningful choices.
- **Privacy and trust**: explain sensitive access at point of need and request only necessary permissions.

## Platform adaptation

Do not force one interface onto every Apple device. Consider:
- iPhone: focused tasks, touch ergonomics, compact space, one-handed reach.
- iPad: larger canvas, multitasking, keyboard/pointer, adaptable sidebars and split views.
- Mac: windows, menus, keyboard shortcuts, pointer precision, resizable layouts.
- Watch: glanceable, brief, action-oriented interactions.
- TV: distance viewing, focus navigation, large readable content.
- Vision: spatial context, comfort, depth, and interaction conventions specific to visionOS.

These are design considerations, not exhaustive platform rules. Verify current HIG guidance.

## Avoid

- Custom controls that imitate native controls but behave differently.
- Unexplained gestures as the only way to access an action.
- Modal interruption for routine information.
- Permission prompts before the user understands the feature's value.
- Decorative complexity that obscures content.

## Output

State the chosen platform conventions, deliberate deviations, user benefit, and relevant official source to verify.
