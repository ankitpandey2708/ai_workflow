# Quint Bug-Hunt Prompt

A prompt that has a coding agent find design bugs (ordering, timing, concurrency) in a repo by modeling its riskiest logic in [Quint](https://quint-lang.org), checking the models, and confirming every violation with a failing test.

## Requirements
- Quint CLI: `npm i -g @informalsystems/quint` (written against 0.35.0)
- Optional: Java, for `quint verify` (bounded exhaustive checking via Apalache)

## Usage
Save the prompt below as `quint-prompt.md`, then from the repo root:

```bash
claude -p --permission-mode acceptEdits \
  --allowedTools "Read Glob Grep Write Edit Bash(quint:*) Bash(npx tsx:*) Bash(node:*) Bash(java -version) Bash(ls:*) Bash(cat:*) Bash(mkdir:*) Bash(cp:*) Bash(rm specs/*) Bash(git status:*) Bash(git diff:*)" \
  < quint-prompt.md > quint-run.log 2>&1
```

Adapt the **Repo-specific notes** paragraph to the target repo: which test runner to use, and what the agent must not touch. To focus on a single component, replace Phase 1 with a line such as `Target: fetchAllDHBVNRawRows in lib/dhbvn-api.ts`.

## Design notes
- **Phases don't overlap:** choose targets, read the code, build the model, define the rules, validate the model, search for violations, triage, report. Each phase has one job.
- **The model is the weak link.** Phase 2 makes the agent cite `file:line` for every action, so it models what the code does, not what it was meant to do. Phase 5 checks that the risky situations are reachable (witnesses) and that a deliberately planted bug gets caught (mutation check).
- **No false alarms:** Phase 7 counts a bug as real only after a failing test reproduces it.
- **Sampling isn't proof:** `quint run` tries random runs. A clean result means "not found", not "doesn't exist".

## The prompt

````markdown
# Task: Find design bugs in this repo using Quint

Quint (`quint` on PATH) is a specification language with a random simulator and a model checker. You will build small executable models of this repo's riskiest logic, check them for property violations, and confirm every violation against the real code. Do not modify source code. Put all specs in `specs/` and all scratch output in a temp dir.

Repo-specific notes: there is no test framework installed. Write reproducing tests as TypeScript using `node:test` + `node:assert` under `specs/repro/`, and run them with `npx tsx --test specs/repro/<file>.test.ts`. Do not edit package.json or install packages. Do not commit or push anything.

## Phase 1: Pick targets
List candidate components whose correctness depends on the ORDER or TIMING of events:
- caches, dedupe and in-flight maps, retries, backoff and throttling
- polling, cancellation and abort, stale responses
- concurrent writers to the same store (cron + live paths, multiple instances)
- multi-state flows (status enums, subscriptions, sessions, optimistic UI)
- anything documented as a "state machine" in README/CLAUDE.md/comments

Rank them by (likelihood of a concurrency/ordering bug) × (impact if wrong). Pick the top 3. Skip pure data transformation and rendering; normal tests cover those better. State your ranking and reasoning before continuing.

## Phase 2: Extract ground truth (per target)
From the CODE, not the docs, write down:
- **State:** every variable that affects behavior, with its type and range.
- **Events:** every entry point that changes state (calls, callbacks, promise resolve/reject, timers, retries, process restarts, other instances). Cite `file:line` for each.
- **Guards and effects:** the condition under which each event fires, and exactly what it changes, including error paths and `finally`/cleanup.
- **Environment:** what is nondeterministic (time passing, network success or failure, ordering of async completions, number of concurrent callers or instances).
- **Intended rules:** what the docs, comments, names and tests say must always or never happen.
Wherever the docs and the code disagree, record it as a finding right away.

## Phase 3: Model
Write `specs/<target>.qnt`:
- One `var` per state item. `action init`. One `action` per event. `action step = any { ... }` over all events plus environment actions (tick time by a nondeterministic amount, fail or succeed, interleave callers).
- Model what the code DOES, including its bugs. Every action carries a comment citing `file:line`.
- Abstract aggressively: small bounded domains (1–3 keys/users/instances, small integer time), drop fields that no rule depends on. Explain each abstraction in a comment, and say what bugs it could hide.
- Every action must assign every var (unchanged ones as `x' = x`).
- Run `quint typecheck specs/<target>.qnt` until clean.

## Phase 4: Properties
Define each as a named `val`:
- **Safety invariants:** "never X" rules (no duplicate work, no stale data served, no lost update, no invalid status, counters bounded, no illegal state transition). Record previous state in a var if a rule is about transitions.
- **Witnesses:** for each invariant, an expression saying the interesting situation is reachable (e.g. `inFlight > 0`, `cacheExpired`, `twoWritersOverlap`). They exist to prove the invariants aren't vacuous.
- **Scenario tests:** `run <name>Test = init.then(...).then(...)` for the 2–4 key scenarios from the code's own intent, with `assert`s.

## Phase 5: Validate the model before trusting it
1. `quint test specs/<target>.qnt`: every test passes.
2. `quint run specs/<target>.qnt --witnesses "<w1> <w2> ..." --max-steps 30 --max-samples 5000`: every witness must be reached in some fraction of runs. If one is never reached, the model is too constrained: fix it, don't continue.
3. Mutation check: copy the spec, break one guard that an invariant depends on, and confirm `quint run --invariants "..."` reports a violation. Then discard the copy. If nothing is caught, the invariant is too weak: fix it.

## Phase 6: Search for violations
- `quint run specs/<target>.qnt --invariants "<inv1> <inv2> ..." --max-steps 50 --max-samples 20000`
- Repeat with several `--seed` values and a larger `--max-steps` (100+) for timing-heavy models.
- If Java is available, also run `quint verify specs/<target>.qnt --invariant <inv> --max-steps 10` for a bounded exhaustive check. Say whether you ran it.
- Each violation prints a trace and a seed. Save both.

## Phase 7: Triage every violation
For each trace, decide exactly one of:
- **Model bug:** the trace uses behavior the real code can't produce. Fix the model (cite the code line that rules it out) and go back to Phase 6.
- **Real bug:** replay the trace against the real code. Write a failing unit/integration test (fake timers, mocked fetch, controlled promise resolution) that reproduces it, run it, and confirm it fails. Don't fix the code.
- **Accepted behavior:** the code is consistent with a deliberate tradeoff that the docs or comments state. Cite that.
Never report a bug without a reproducing test, or (if one is truly impossible) a step-by-step explanation mapped to `file:line`.

## Phase 8: Report
Write the report to `specs/REPORT.md` and also print it as your final message.
For each target: model file, abstractions and what they could hide, properties checked, commands run with seeds, and whether it was simulated only or bounded-verified.
For each finding: severity, one-line summary, the event sequence in plain words, code locations, the reproducing test path and its output, and a suggested fix (not applied).
Also list doc/code disagreements, and targets you skipped with the reason.
Say plainly that "no violation found" from `quint run` is random sampling, not proof.
````
