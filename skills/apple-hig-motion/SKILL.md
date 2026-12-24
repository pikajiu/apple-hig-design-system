---
name: apple-hig-motion
description: Specifies purposeful animation, transitions, feedback, and reduced-motion behavior for Apple-platform apps. Use when designing motion, gesture feedback, loading transitions, or spatial continuity.
---

# Apple HIG Motion

## Goal

Use motion to explain change, preserve spatial context, and provide feedback without delaying or distracting users.

## Workflow

1. Identify what changed and what motion should help users understand.
2. Choose the smallest motion that communicates cause, direction, hierarchy, or state.
3. Keep timing and easing coherent with the platform and interaction.
4. Ensure animation does not block the task or hide important content.
5. Provide reduced-motion alternatives and avoid unnecessary persistent movement.
6. Test performance under load and on lower-powered supported devices.

## Good uses

- Connect a source item to its detail view.
- Show insertion, removal, expansion, or state transition.
- Confirm direct manipulation and gesture progress.
- Communicate progress when paired with meaningful status information.

## Avoid

- Decorative animation that repeats without purpose.
- Motion that implies a false spatial or causal relationship.
- Large unexpected zooms, parallax, flashing, or rapid movement.
- Delaying a user's next action for a nonessential animation.
- Conveying essential information only through motion.

## Accessibility and implementation

Respect system accessibility settings, including reduced motion where available. Offer simpler transitions or static state changes. Avoid flashing content and provide controls for motion-heavy experiences. Use platform animation APIs and current platform documentation rather than assuming timing values are universal.

## Review

Can users understand the state without seeing the animation? Is the transition interruptible? Does it remain smooth? Is there a reduced-motion path?
