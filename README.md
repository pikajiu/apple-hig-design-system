# Apple HIG Design System

An agent-ready design knowledge base for planning, implementing, and reviewing Apple-platform interfaces using Apple's Human Interface Guidelines (HIG).

> This repository is an independent, community-maintained interpretation and workflow library. It is not affiliated with, endorsed by, or an official Apple design system.

## What is included

- **Orchestrator skill**: routes a design task to the relevant specialist guidance.
- **9 specialist skills**: foundations, layout, typography, color, controls, navigation, motion, accessibility, and design review.
- **Practical resources**: starter tokens, component notes, page-pattern templates, and official-source index.

## Repository structure

```text
skills/
  apple-hig-design-system/SKILL.md
  apple-hig-foundations/SKILL.md
  apple-hig-layout/SKILL.md
  apple-hig-typography/SKILL.md
  apple-hig-color/SKILL.md
  apple-hig-controls/SKILL.md
  apple-hig-navigation/SKILL.md
  apple-hig-motion/SKILL.md
  apple-hig-accessibility/SKILL.md
  apple-hig-design-review/SKILL.md
tokens/                 # illustrative project starter tokens, not Apple defaults
components/             # implementation-oriented component guidance
templates/              # reusable page-structure prompts
references/official-sources.md
```

## Use with coding agents

Use the skill folder relevant to your agent's supported skill-discovery mechanism. Copy or link the desired skill directory into the agent's configured skills location, then ask the agent to follow its `SKILL.md`. For a broad product task, load `apple-hig-design-system`; specialist skills can be loaded alongside it when needed.

Agent skill discovery conventions vary by product and version. Follow the current documentation for your agent rather than assuming a universal installation path.

## Core operating principles

1. Treat Apple's current HIG as the source of truth; this repository is a guide, not a replacement.
2. Distinguish **Apple guidance**, **engineering recommendation**, and **project decision**.
3. Prefer platform-native behavior and controls unless there is a clear product reason not to.
4. Design for accessibility, localization, dynamic text, and varied device sizes from the start.
5. Verify current platform APIs and behavior against official developer documentation before implementation.
6. Do not present the example tokens in this repository as Apple's official values.

## Suggested workflow

1. Identify platform, OS deployment target, device classes, and task.
2. Load the orchestrator and relevant specialist skills.
3. Map the user journey and information hierarchy before styling.
4. Choose native components and responsive layout behavior.
5. Define semantic design tokens for the project.
6. Implement accessibility and localization requirements.
7. Run the design-review checklist and validate on real devices.

## Scope

The library focuses on Apple-platform interface design principles and reusable agent workflows. It does not provide legal advice, guarantee App Review approval, or replace platform-specific API documentation.

## License

MIT for original repository materials. Apple's names, trademarks, documentation, and linked materials remain the property of their respective owners. See [LICENSE](LICENSE).
