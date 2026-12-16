# skills

Personal agent skills for T3 Code and compatible coding harnesses.

## Install

```bash
npx skills add Vladkarok/skills -g
```

## Included skills

### `cross-review`

Multi-model code, plan, and blind-spot review for T3 Code (`orchestrator_capabilities` + `delegate_task`) with four effort tiers:

- `quick` (`light`): single fresh-context reviewer on Claude Opus (or GPT Astra if Opus wrote the code).
- `standard` (default): parallel pair of Claude Opus (architecture, platform contracts, UX, maintainer view) and highest-numbered GPT Astra (races, signals/PTY, permissions, runtime probes).
- `deep`: auto-selected for kernel/LKML, Wine/Proton, upstream PRs, releases, marketplace verification, and privileged code. Runs exactly two delegates in Round 1: Claude Opus (`ultracode`) + highest-numbered GPT Astra, then a ledger-scoped Round 2 without `ultracode` on Opus + GPT Astra. Falls back to GPT Sol only if Astra is unavailable.
- `audit`: read-only whole-repo audit across 5-6 non-overlapping angles on Claude Opus + GPT Astra.

Also enforces read-only runtime probes over guesses, defensive invariant framing on privileged code (plus re-covering any scope a delegate excludes), repo-native review scripts in `deep`, CLI `--dry-run`/`--help` verification on reviewer-suggested commands, visual screenshot checks on UI diffs, anti-scope-creep arbitration, and `unslop` on human-facing text.

## License

MIT
