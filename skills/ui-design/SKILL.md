---
name: ui-design
description: Use when the users asks for a ui/frontend change or generation.
---

# UI design

Take the user's brief through implementation and verification. Preserve the requested scope, existing product conventions, stack, and explicit design direction. Inspect the relevant code, dependencies, and project instructions first; identify the audience, primary task, content, and constraints. Make reasonable decisions where the brief leaves room, and ask only when a missing decision blocks progress.

## Route to specialist skills

Load the relevant skill by name before applying it (they are installed next to this one, e.g. `../frontend-design/SKILL.md`). Pass the actual task and relevant files as context, rather than invoking a skill without a question.

- **Visual direction and build:** use `frontend-design` for new or substantially redesigned UI. Adapt its design process to the brief and existing design system.
- **Mobile web:** use `mobile-native` when mobile, touch, full-screen, or installed-web-app behavior matters. Apply relevant fixes and distinguish emulation from real-device verification.
- **Library selection:** consult `pick-ui-library` only when the user explicitly invokes it; otherwise inspect and reuse the project's existing dependencies and choose additions as needed. Respect its explicit-only setting.
- **Sonner:** use `ask-sonner` when implementing or troubleshooting Sonner notifications; do not introduce a toast library without a need.
- **Alternatives:** use `prototype` only when the user explicitly invokes it or explicitly requests multiple interactive variants. Follow its isolated exploration and selection workflow; do not hold up an ordinary implementation for a variant picker.
- **Stress testing:** when the user requests adversarial UI testing, use `break-ui` with the actual component. Follow its report-before-fix workflow. For ordinary builds, independently check realistic long text, missing data, empty states, and other relevant edge cases without adding a permanent toggle.
- **UI review:** use `web-design-guidelines` to review changed web UI; provide the changed files or patterns and fetch the current guidelines as directed. Fix relevant findings within the authorized implementation scope and report any unresolved issues.

## Deliver and verify

Implement the requested behavior, responsive layouts, meaningful content and interaction states. Use semantic controls, keyboard access, visible focus, accessible names, appropriate contrast, and reduced-motion support. Keep changes consistent with the product and avoid adding unrelated dependencies or flows.

Run the project's relevant checks and exercise the affected interactions and responsive states using the available verification tools and applicable tool policies. Where visual or device verification is unavailable, say what was and was not verified. Report the result, checks performed, and remaining issues succinctly.
