---
name: apple-hig-accessibility
description: Builds accessibility into Apple-platform product design, including VoiceOver, Dynamic Type, contrast, motor access, keyboard, captions, and reduced motion. Use for any feature specification or accessibility audit.
---

# Apple HIG Accessibility

## Goal

Make core tasks perceivable, operable, understandable, and robust for people with varied abilities and contexts.

## Required review dimensions

### Vision
- VoiceOver names, roles, values, hints, and logical reading order.
- Dynamic Type and large accessibility text.
- Sufficient contrast and non-color state cues.
- Support for increased contrast and relevant display accommodations.
- Meaningful alternatives for images, charts, and visual-only instructions.

### Hearing
- Captions and transcripts for meaningful audio/video.
- Visual or haptic alternatives for important audio cues.
- Do not rely on sound alone for status or alerts.

### Motor and interaction
- Comfortable hit areas and spacing.
- Alternatives to complex gestures.
- Keyboard and switch access where supported.
- Predictable focus order and visible focus.
- Avoid time limits or provide extension/adjustment where possible.

### Cognitive and language
- Plain, concise instructions.
- Consistent terminology and predictable flows.
- Clear error recovery and progress.
- Avoid unnecessary memory burden and simultaneous demands.
- Localization and right-to-left support.

### Motion and vestibular
- Respect reduced-motion preferences.
- Avoid flashing and disorienting movement.
- Provide static or simplified alternatives when motion is not essential.

## Workflow

1. Identify the core tasks and barriers.
2. Inspect semantic structure and accessibility tree.
3. Test with VoiceOver and relevant platform assistive technologies.
4. Test large text, contrast settings, keyboard, switch, captions, and reduced motion.
5. Record issues with impact, affected users/tasks, and remediation.
6. Retest the complete task after fixes.

## Rule

Accessibility is not a final polish phase. Include requirements in product definition, component selection, content, implementation, and QA. Verify current Apple accessibility documentation for platform-specific details.
