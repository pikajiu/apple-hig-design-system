---
name: apple-hig-controls
description: Chooses and specifies Apple-native controls for actions, selection, data entry, forms, feedback, and destructive operations. Use when designing interactive components or control behavior.
---

# Apple HIG Controls

## Goal

Choose controls whose appearance and behavior match the user's task and established platform expectations.

## Selection workflow

1. Determine the action or data type.
2. Choose the simplest native control that communicates the operation.
3. Specify label, value, default, enabled/disabled state, focus, validation, and feedback.
4. Define keyboard, pointer, touch, VoiceOver, and switch behavior as relevant.
5. Cover loading, error, cancellation, and destructive outcomes.
6. Verify the control against current platform HIG and API docs.

## Control mapping

- Immediate command → button.
- Persistent binary preference → toggle/switch.
- Small mutually exclusive set → segmented control or native selection pattern.
- Larger option set → picker, menu, or selection list appropriate to context.
- Numeric bounded value → stepper or slider when direct manipulation is useful.
- Free-form content → text field or text editor with suitable keyboard/content type.
- Date/time → platform date/time picker.
- Secondary actions → context menu or overflow menu.
- Important interruption → alert or confirmation dialog only when warranted.

## Behavior requirements

- Labels must describe the action or field; placeholder text is not a label.
- Communicate current value and selected state.
- Keep hit targets usable and provide visible focus.
- Preserve form input after recoverable validation errors.
- Explain errors with a corrective next step.
- Prevent accidental repeated submissions.
- Confirm irreversible or high-consequence actions; provide undo for reversible changes where practical.
- Do not overload a single control with unrelated behaviors.

## Output

For each custom or native control, document purpose, states, accessibility semantics, interaction methods, and rationale for any departure from platform conventions.
