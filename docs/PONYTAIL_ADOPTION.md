# Ponytail — AI coding guidance

Source: https://github.com/DietrichGebert/ponytail

Ponytail is an AI-agent coding workflow (not a runtime library). Install it into your local Claude Code or Codex environment using the author's official instructions, and apply only where it does not conflict with existing project instructions.

- Claude Code: `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail`.
- Codex: `codex plugin marketplace add DietrichGebert/ponytail`, then `codex plugin add ponytail@ponytail`.
- Other agents: consult [INSTALL.md](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md).

Principles: inspect existing code first; reuse existing dependencies and platform features; minimize unnecessary code; keep validation, security, error handling, performance and user-requested functionality; test nontrivial logic; do not silently change established project architecture or feature requirements.

This reference file documents the project's opt-in use of Ponytail; it does not by itself install or activate a plugin for agents on their computers. Review third-party instructions before activating hooks. License: MIT.
