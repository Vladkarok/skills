# skills

Personal agent skills for T3 Code and compatible coding harnesses.

## Install

```bash
npx skills add Vladkarok/skills -g
```

## Included skills

### `cross-review`

Multi-model code, plan, and blind-spot review for T3 Code (`orchestrator_capabilities` + `delegate_task`) with four effort tiers:

- `quick` (`light`): single fresh-context reviewer on Claude Opus (or another family if Opus wrote the code).
- `standard` (default): parallel pair of Claude Opus (architecture, platform contracts, UX, maintainer view) and GPT Sol (races, signals/PTY, permissions, runtime probes).
- `deep`: auto-selected for kernel/LKML, Wine/Proton, upstream PRs, releases, and privileged code. Runs exactly two delegates in Round 1: Claude Opus (`ultracode`) + highest-numbered GPT Astra (replacing GPT Sol, not alongside it), then a ledger-scoped Round 2 without `ultracode` on Opus + GPT Sol.
- `audit`: read-only whole-repo audit across 5-6 non-overlapping angles.

Also enforces read-only runtime probes over guesses, CLI `--dry-run`/`--help` verification on reviewer-suggested commands, visual screenshot checks on UI diffs, anti-scope-creep arbitration, and `unslop` on human-facing text.

## License

MIT
