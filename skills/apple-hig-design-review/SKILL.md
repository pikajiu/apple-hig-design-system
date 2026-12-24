---
name: apple-hig-design-review
description: Performs evidence-based Apple-platform interface reviews against HIG principles, accessibility, adaptive layout, native behavior, and interaction quality. Use before handoff, release, or after a UI implementation.
---

# Apple HIG Design Review

## Review posture

Be specific, evidence-based, and constructive. Do not mark a preference as an HIG violation. Distinguish:
- **HIG mismatch**: conflicts with current documented platform guidance.
- **Usability issue**: creates friction or ambiguity.
- **Accessibility issue**: blocks or degrades access.
- **Consistency issue**: diverges from the product's own established patterns.
- **Optional refinement**: subjective improvement, not a defect.

## Inputs

Request screenshots or build access, target platform/OS, device/window size, user flow, intended behavior, and known constraints. If evidence is missing, state what cannot be verified.

## Review dimensions

1. Task clarity and information hierarchy.
2. Platform conventions and native component behavior.
3. Navigation, orientation, context, and recovery.
4. Layout adaptation, safe areas, keyboard, and window resizing.
5. Typography, Dynamic Type, localization, and truncation.
6. Color semantics, contrast, appearance modes, and materials.
7. Control states, hit areas, focus, and feedback.
8. Accessibility tree, VoiceOver, keyboard, switch, captions, and reduced motion.
9. Loading, empty, error, offline, permission, and destructive states.
10. Performance and motion quality.

## Severity

- **P0 — Blocker**: core task impossible, data loss risk, or severe accessibility barrier.
- **P1 — High**: major task friction, misleading interaction, or broad platform/accessibility failure.
- **P2 — Medium**: localized usability or consistency problem with a viable workaround.
- **P3 — Low**: polish or nonessential refinement.

Severity describes user impact, not how strongly the reviewer dislikes a design.

## Finding format

For each finding include:
- ID and severity
- Screen/element and reproducible context
- Observed behavior
- User impact
- Principle or official source (when claiming HIG mismatch)
- Recommended correction
- Validation method

## Report structure

1. Scope and evidence reviewed
2. Executive summary
3. Findings sorted by severity
4. Positive patterns worth preserving
5. Unverified areas and risks
6. Prioritized remediation plan
7. Retest checklist

Never claim App Review rejection is certain based on a design heuristic. Separate HIG review from App Store policy review.
