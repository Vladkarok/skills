---
name: cross-review
description: Multi-model code, plan, and blind-spot review for T3 Code with effort tiers (quick/light, standard, deep, audit). Pairs Claude Opus with GPT Sol (and GPT Astra + ultracode on deep Round 1) via orchestrator_capabilities, requires read-only probes and UI screenshot checks, and runs unslop on human-facing text.
---

# cross-review

Review a diff, PR, patch series, full repository, plan, strategy, or upstream
reply for real bugs, regressions, platform mismatches, UX dead ends, security
flaws, and AI tells in prose. Ignore style and formatting unless they hide a
bug.

## Effort tiers

Pick the tier from the request, or default by change type:

- `quick` (alias: `light`): small local fix, mid-flight check, or short
  reply/plan review. One fresh reviewer: latest Claude Opus (`effort: high`,
  `ultracode: false`), or a fresh reviewer from a different provider if Opus
  wrote the code. Do not spend Codex quota on `quick`/`light`.
- `standard` (default): feature branch or PR before merge. Parallel pair:
  latest Claude Opus (`effort: high`, `ultracode: false`) + latest GPT Sol
  (`reasoningEffort: high`).
- `deep` (auto-default for Linux kernel/LKML, Wine/Proton, upstream PRs,
  releases, marketplace verification, or privileged/root code):
  - Round 1: latest Claude Opus (`effort: high`, `ultracode: true`) + latest
    GPT Astra (`reasoningEffort: high`, or `xhigh` for C/kernel/Wine/security;
    fall back to latest GPT Sol if Astra is unavailable or quota-limited).
  - Round 2 (after fixes): fresh latest Claude Opus (`effort: high`,
    `ultracode: false`); re-run latest GPT Sol (`high`) only if fixes touched
    backend, C, concurrency, or security code.
- `audit`: read-only whole-repo audit split into 5-6 non-overlapping angles.
  Latest Claude Opus (`ultracode: false`) takes UX, themes, scaling, i18n, and
  architecture; latest GPT Sol (`high`) takes reliability, degraded UX,
  security, and races; an optional third model (Claude Fable or GLM) takes
  environment, input modes, and doc drift.

## Model and quota rules

- Call `orchestrator_capabilities` once before the first `delegate_task`. Never
  hardcode model version IDs; resolve the latest model of each requested class
  from the capabilities list and pass only exposed options.
- Keep routine Codex runs (`standard`, `audit`, and `deep` Round 2) on latest
  GPT Sol. Reserve GPT Astra for `deep` Round 1 or explicit user requests. Do
  not auto-select `max` or `ultra` reasoning tiers unless asked.
- Start a new `delegate_task` (`role: "review"`, `mode: "async"`) for every
  round. Never send a re-check through `t3_thread_send`.
- If Codex hits quota or fails: fall back to latest Claude Fable (`effort: high`)
  for POSIX/CLI/FS/security angles, or a fresh reviewer from a family other than
  the author's. Do not substitute GLM into code review (`quick`, `standard`,
  `deep`). State any fallback in the final report.

## Non-overlapping briefs

When running two reviewers in parallel, split their scope:

- **Codex (GPT Sol / GPT Astra):** races, signals, PTY/subprocesses, filesystem
  and permission checks, TOCTOU, buffer/integer/ABI edges, degraded error paths,
  upstream or platform source checks (installed shell/compositor/library
  sources, `lore`), and read-only runtime probes.
- **Claude Opus:** architecture seams, platform contracts, UX dead ends,
  theme/contrast/i18n math, doc/code drift, and maintainer acceptance (patch
  splitting, backports, contract breaks).

## Required checks by diff type

- **Human-facing text (always on):** apply the `unslop` skill (if installed, or
  the same rules directly) to every commit message, PR body, upstream email,
  changelog entry, README, and doc changed. Cut AI filler, hedging, and
  unnecessary internal paths or symbols.
- **UI changes (`*.qml`, `*.css`, `*.scss`, `*.tsx`, `*.jsx`, `*.html`, themes,
  layout):** render offscreen or headless screenshots across dark and light
  themes, narrow widths, and non-English/RTL locales. Inspect every PNG visually
  before signing off.
- **Privileged code (`sudo`, `pkexec`, `polkit`, `chmod`, `chown`, staging,
  package hooks):** check every root path for TOCTOU, symlinks, world-writable
  ancestors, option injection (`--`), and signal-interrupted cleanup.

## Rules to include in every reviewer brief

- Read-only. Do not edit tracked files, commit, push, comment on PRs, or leave
  scratch files in the repo.
- Skip style, formatting, naming taste, and trivial refactors unless they hide a
  bug. Do not ask for permanent tests on rare cases, UI polish, or nits when
  repro proof exists; flag low-value or redundant new tests in the diff.
- Label each finding with a stable ID (`F1`, `F2`, ...), severity
  (`High`/`Medium`/`Low` by real user impact), `file:line`, concrete repro steps
  (who does what and what breaks), and the smallest fix.
- Run read-only probes (PTY, `qml`, `python3 -c`, `libxkbcommon`, grep installed
  platform sources) instead of guessing runtime behavior.
- End with 3-5 lines listing what you checked and found clean.

## Arbitration and Round 2

1. When the first delegate returns, check its findings against the code while
   the second finishes. Do not edit files while any delegate reads the same
   checkout.
2. Verify every finding yourself, and test any reviewer-suggested CLI flags or
   commands with `--help` or `--dry-run` before running them.
3. Prefer deleting or narrowing code over adding locks, helpers, flags, or
   tests. Push back on out-of-scope suggestions and nits in one line with
   evidence; if disputed after two rounds, show both sides in 2-3 lines for the
   user to decide.
4. Track findings in a short ledger (`F1: fixed | disagreed | declined` + proof).
5. In `deep`, stop after Round 1 if only `Low` findings or nits remain.
   Otherwise fix accepted issues, run tests, and start fresh Round-2 delegates
   with the ledger and the delta since Round 1, checking only open IDs and
   changed code.
6. Output one deduplicated report sorted `High` / `Medium` / `Low` with
   `file:line`, screenshots for UI diffs, verbatim delegate thread links, and
   (for `audit`) 3-4 ordered fix packages.
