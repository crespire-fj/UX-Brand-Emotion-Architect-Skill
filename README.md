# UX Brand Emotion Architect Skill

`ux-brand-emotion-architect` is a context-aware Codex skill for reviewing digital products as lived experiences, not just visual layouts.

It helps Codex critique and improve interfaces, workflows, and visual systems through:

- UX and task-flow analysis
- emotional design and brand-fit evaluation
- standards-vs-real-user-behavior reasoning
- context-aware recommendations based on actual operating conditions
- implementation-oriented improvement guidance

## Repository Contents

- `ux-brand-emotion-architect/SKILL.md`: primary skill instructions
- `ux-brand-emotion-architect/agents/openai.yaml`: UI metadata
- `ux-brand-emotion-architect/references/`: supporting guidance, checklists, and worked examples

## Installation

Copy the `ux-brand-emotion-architect` folder into your Codex skills directory:

```bash
cp -R ux-brand-emotion-architect "${CODEX_HOME:-$HOME/.codex}/skills/"
```

## Invocation Example

```text
Use $ux-brand-emotion-architect to review this interface for context-aware UX fit, emotional tone, brand alignment, and real-user friction.
```

## License

MIT. See `LICENSE`.
