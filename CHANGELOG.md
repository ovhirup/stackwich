# Changelog

Headings are `## <repo version> — <what moved>`. Ports are named in the body with their own rev
counters: a port tracks the parent's layer structure, not its revision number.

## 3.7.0 — a repeated failure leaves a regression check behind

The Claude Code policy is unchanged: `policy-rev` stays at 9 and `stackwich-codex-rev` at 7.
`advisor.md` changed, so re-run `/stackwich:stackwich` and accept the agent refresh it offers.
Grok moves to `stackwich-grok-rev 7`.

### Added
- When `advisor` re-plans after a second failure, it leaves a check behind: if the project has a
  test suite or linter, the plan adds a test or lint rule that fails on that mistake, run before the
  fix to show it fails. Shared CI changes go under `Requires user confirmation`; with no suite, it
  says so instead of inventing one. Mirrored in the Codex `advisor.toml` template and Grok's
  failure ladder. `evals/evals.json` case 11 describes it. (#55)

### Fixed
- The Codex installer left Stackwich agents from an earlier revision in place on an upgrade. Step 4
  now treats an agent carrying the Stackwich Codex credit as an earlier install and offers an
  in-place refresh that keeps its `name` and model settings; step 5 checks it. Codex users pick it
  up by copying `codex/` again. (#51)
- The policy word-budget check moved from an inline `wc -w` step in CI into `tools/validate.py`.
  GitHub's runner moved to Ubuntu 26.04, whose `wc` counts a lone em dash as a word even with
  `LC_ALL=C`, so CI measured 741 words where the budget's own count is 734. The count is now
  computed in Python, the same on every machine and locale, and tests guard it. (#56)

## 3.6.1 — confirm agents without `/agents`

The policy is unchanged: `policy-rev` stays at 9 and there is nothing to re-run. Update the plugin
to get the corrected installer text.

### Fixed
- The installer's final report and the README told users to run `/agents` to confirm the three
  agents. Current Claude Code has removed that command. Both now say to start a new session and
  ask Claude to list the user-level (or project-level) subagents. (#49)

## 3.6.0 — policy-rev 9: research that retries, then says what it didn't check

The Claude Code policy changes, so `policy-rev` moves from 8 to 9: re-run `/stackwich:stackwich`
to apply it in place, and accept the agent refresh it offers, because `advisor.md` changed. The
`<!-- stackwich:v1 -->` marker is unchanged.

### Policy
- A research fork states its question and done condition. On thin results it rephrases or
  switches source (code, docs, history, issues, web), at most twice more, then returns
  `Sources:`, `NOT FOUND:` and `UNCHECKED:` lines; `UNCHECKED:` items stay open. (#30)
- `advisor.md` lists `NOT FOUND:` and `UNCHECKED:` items under `Open questions` and never builds a
  step on them.
- The block stays inside its 735-word budget (734 words): the Context fork bullet drops
  "exploration", which "research" already covers.
- `evals/evals.json` case 10 describes the expected behavior; `docs/evals.md` now lists cases 8–10.

### Ports
- Codex moves to `stackwich-codex-rev 7` and Grok to `stackwich-grok-rev 6` with the same rule;
  Codex's `advisor` template gets the open-questions line.

## 3.5.0 — policy-rev 8: a leaner policy with one failure ladder

The Claude Code policy changes, so `policy-rev` moves from 7 to 8: re-run `/stackwich:stackwich`
to apply it in place. The `<!-- stackwich:v1 -->` marker is unchanged. `executor.md` changed too;
on re-run the installer now finds agents scaffolded by an earlier release and offers to refresh
them in place.

### Policy
- One failure ladder replaces the 2-cycle cap and the two-strike rule, which overlapped. A first
  `GATE: FAIL` or `REVISE:` goes back to `executor`; a second goes to `advisor` to re-plan; a
  third stops and goes to the user. The count never resets. (#39)
- Read-heavy scans go to a fork, never to `executor`, which only writes. `executor.md`'s
  description no longer offers scans. (#40)
- The block is 700 words, down from 952, and is read on every turn. Removed: the
  memory/plans/tasks bullet and "don't re-read a file you just wrote", which restate Claude Code's
  own behavior; the separate "consult `advisor` before" bullet, merged into the mandatory-sandwich
  rule with the same triggers. The handoff rule now keeps `.stackwich/` out of git. (#41)
- CI fails if the block grows past a 735-word budget.

### Ports
- Codex moves to `stackwich-codex-rev 6` (failure ladder; scans never go to `executor`) and Grok
  to `stackwich-grok-rev 5` (failure ladder as EXECUTE, then PLAN, then the user). Their other
  bullets are unchanged: the cuts above rely on Claude Code's own behavior, which the ports'
  runtimes may not share.

### Fixed
- An upgrade left agents scaffolded by an earlier release in place, and nothing reported it.
  `SKILL.md` step 3 treats an agent carrying the Stackwich credit as an earlier install and offers
  an in-place refresh that keeps its `name:` and `model:`; step 4 checks it. `check_install.py`
  fails an agent whose body differs from its asset, naming the line, and `diagnose.py` reports it
  as stale. Renames that extend a role name, such as `executor-stackwich`, still match. (#31)
- `handoff.py` and `verify_gate.py` create `.stackwich/` with a `.gitignore` of `*`, so their
  state is never committed. (#34)

### Added
- `python3 tools/validate.py` runs the repository checks CI's skill-lint job runs, with the same
  messages; CI calls it, and CONTRIBUTING documents the one command. (#35)

## 3.4.0 — policy-rev 7: resume interrupted work safely

The Claude Code policy changes, so `policy-rev` moves from 6 to 7: re-run `/stackwich:stackwich`
to apply it in place. The `<!-- stackwich:v1 -->` marker is unchanged.

### Policy
- When work may outlive the session, keep `.stackwich/handoff.md` current at each stage change:
  the plan, the stage, the next step, the last gate verdict, and the commit plus
  `git status --short`. On resuming, read it first, compare the repository with it, and treat any
  difference as unverified. (#26)
- `evals/evals.json` case 9 describes the expected behavior after an interruption.

### Added
- `tools/handoff.py`: `save` writes the handoff and a fingerprint of every product file;
  `resume` prints it, names each file changed since, reports a moved commit, and says whether the
  last `verify_gate` PASS still holds. It handles a missing or hand-written handoff.
- `docs/handoff.md` explains the handoff and the tool.

### Ports
- Codex moves to `stackwich-codex-rev 5` and Grok to `stackwich-grok-rev 4` with the same rule.

## 3.3.0 — policy-rev 6: work from the user's own plan

The Claude Code policy changes, so `policy-rev` moves from 5 to 6: re-run `/stackwich:stackwich`
to apply it in place. The `<!-- stackwich:v1 -->` marker is unchanged. Agents scaffolded before
this release keep the older `advisor.md`; accept the scaffolding again to pick up its new plan
format.

### Policy
- If the user already has a plan, spec, or ticket, that is the plan. `advisor` refines it into
  executor-ready steps without redesigning it, returns gaps and conflicts to the user as open
  questions, and reviews the diff against the user's plan as well as the refinement. (#24)
- `advisor.md` records the plan's `Source:` and its `Open questions:`.
- `evals/evals.json` case 8 describes the expected behavior with an existing spec.

### Ports
- Codex moves to `stackwich-codex-rev 4` and Grok to `stackwich-grok-rev 3` with the same rule;
  re-apply each port to pick it up.

### Fixed
- `report.py` counts the latest decision of each human gate, keyed by work id and gate. A gate
  that moves pending → approve is one approved gate, not one approved and one pending.
- `report.py` counts the latest state of each iteration item, keyed by work id and item id. An
  item logged not done and then done is one committed, one done, and no carryover.
- "Latest" is log order, not `ts`. `docs/teams-layer.md` documents identities, ordering, and
  that a report covers the whole log it is given.

### Added
- `gate_events` and `iteration_events` in the JSON report, and matching lines in Markdown, keep
  event history separate from current state.
- Regression tests for transitions, repeated events, distinct identities, and log ordering.
- `tools/check_install.py` checks an installed scope against `SKILL.md`: markers, current
  `policy-rev`, the block line for line, agent renames, unrelated content, and agent
  frontmatter. It only reads files.
- `tools/test_check_install.py`: fixtures for fresh install, upgrade, collision, policy-only, and
  missing-marker paths, plus deliberately broken installs that must fail with a named reason.
- CI runs the install-result fixtures and the measured-layer tests.
- `tools/diagnose.py` lists the policy revision and agents at user and project level and
  reports conflicts: stale or malformed blocks, a pre-3.0 clone, policy at both levels, and
  agents defined at both levels. It prints names and revisions, never file contents.
- `tools/uninstall.py` removes the policy block and only the agents that carry the Stackwich
  credit, keeping everything else. It previews by default, backs up `CLAUDE.md` on `--apply`,
  and refuses a malformed block.
- `examples/first-task/`: a small demo with one bug, used by `docs/first-task.md`. CI checks
  that it fails and passes exactly as the walkthrough shows.

- `tools/verify_gate.py` binds a verification verdict to the commit and every product file it
  tested. `check` fails after any later product change and names the files. A command that edits
  product files fails the gate. After the first run and 2 failed correction cycles, `run` refuses
  until a person records a reset. Optional and local; see `docs/verify-gate.md`.
- `measured/` accepts an optional `tree` hash on `sandwich.verified` events.
- `examples/first-task/.gitignore` ignores bytecode and `.stackwich/`.

- `recipes/`: acceptance checks a verifier can run: `api-check.mjs`, `browser-flow.mjs`,
  `responsive.mjs`, and `a11y-basics.mjs`. Each prints what it checked and what it did not, and
  reads secrets only from environment variables. A separate CI job runs them against a fixture
  site.

### Changed
- README's uninstall steps use `tools/uninstall.py`. Deleting `advisor.md`, `executor.md`, and
  `verifier.md` by name could delete a user's own agent after a collision rename.

### Documentation
- `docs/recipes.md` explains each recipe, its limits, and how to use it as the gate.
- `docs/verify-gate.md` explains verification records with a recorded example.
  `docs/enforcement.md` lists which rows the tool makes mechanical, and only where `check` runs.
- `docs/first-task.md` walks from install through diagnostics, a failing test, a gated fix, and
  evidence, to a clean uninstall, with recorded command output.
- `docs/evals.md` separates deterministic checks, which CI runs, from behavior evals, which need
  a model, and documents how to run and record each.
- `docs/enforcement.md` lists, for the Claude Code plugin, the Codex and Grok ports, the
  measured approval gate, and the Dynamic LLM Router integration, which safeguards are
  mechanical, which depend on the model following instructions, and which are not provided.
- README, the port READMEs, and `docs/teams-layer.md` use the same wording. `approve.py` checks
  names; it does not authenticate people or bind approval to a diff. Test and build artifacts
  are not product edits. No policy revision or runtime behavior changed.
- README names `ovhirup/stackwich` as the canonical source and the plugin as the only supported
  install path, separates the repository version from `policy-rev` and each port's revision,
  and marks the older `abhirup-artizent/stackwich` copy, whose clone instructions no longer
  work after 3.0.
- README links the interactive showcase at abhirupbanerjee.com/stackwich.

## 3.2.0 — measured teams layer

The Claude Code policy is unchanged: `policy-rev` stays at 5 and there is nothing to re-run.
The `<!-- stackwich:v1 -->` marker is unchanged. This release adds an optional local measured
layer beside the skill. `/stackwich:stackwich` does not install it and does not write it into
`CLAUDE.md`.

### Added
- `measured/schema.json`, `measured/log_event.py`, `measured/report.py`, and
  `measured/approve.py`: append-only JSONL events, a Markdown or JSON report, and a four-role
  approval gate. A dry run writes nothing. A second execute is refused.
- `measured/examples/sprint.jsonl`: a public demo log. It contains no customer data.
- `measured/test_measured.py`: checks the append-only log, the report rates, and the gate.
- `docs/teams-layer.md`: what is recorded, how a report is produced, and what this base does
  not do.
- The skill points at the layer from a new section. The policy block is not edited.

### Fixed
- `log_event.py` refuses a non-string identifier, and it refuses `NaN` and `Infinity`.
- `report.py` counts the latest state of each risk, so closing a risk does not leave it open.
- `schema.json` requires the fields each event type actually uses.

### Ports
Grok stays at `stackwich-grok-rev 2`. Codex stays at `stackwich-codex-rev 3`.

## 3.1.2 — stackwich-codex-rev 3: parallel runs fit one verifier pass

The Codex port's policy block changes, so `stackwich-codex-rev` moves from 2 to 3 and existing
Codex installs should re-apply it. The `<!-- stackwich-codex:v1 -->` marker is unchanged. The
Claude Code plugin is unchanged: `policy-rev` stays at 5 and there is nothing to re-run.

### What was missing
The port's Graph layer said to parallelize only independent work and to state how many parallel
runs and why, but never said how those runs are verified. Each run could fit one `verifier`
pass on its own while nothing bounded the combined result.

### Codex — stackwich-codex-rev 3
- **Graph:** the parallel-work bullet gains "Verify parallel runs together in one `verifier`
  pass over the combined result, and launch only as many as that pass and `advisor` can check."
  Remaining work runs as sequential gated batches, as the port's Harness rule already required.
  There is no numeric cap.
- No other bullet changed. The agent TOMLs are unchanged — nothing to re-scaffold.

### Upgrading
Copy the updated `codex/` directory over your install (see `codex/README.md`), then ask Codex to
install Stackwich again. It shows the installed block and replaces it in place once you confirm.

### Ports
Grok is unchanged at `stackwich-grok-rev 2`: it runs as one agent with explicit phases, so it
has no parallel runs to verify.

## 3.1.1 — policy-rev 5: parallel shards fit one verifier pass

The policy block changes, so `policy-rev` moves from 4 to 5 and existing installs should
re-apply it. The `<!-- stackwich:v1 -->` marker is unchanged.

### What was wrong
3.1.0 sized each delegation to what `verifier` and the reviewer can check in one pass, but the
Graph rule still fanned every parallel shard into a single `verifier` pass. Each shard could fit
one pass while the combined diff needed several — the review overload 3.1.0 set out to prevent.
Codex's automated review of the 3.1.0 pull request found it.

### Policy block
- **Graph:** "Before launching, state the shard count and why that many." becomes "Launch only as
  many shards as that pass and the reviewer can check; state the count and why." The shards
  launched together now fit the one `verifier` pass they fan into, and remaining work runs as
  sequential gated batches, as the Harness rule already required. There is still no numeric cap.
- No other bullet changed; the block is the same length.

### Why not gate each shard separately
Parallel shards write to the same working tree, so a `verifier` run on one shard would test and
scope-check a tree still holding the other shards' unfinished edits. One pass over the combined
result avoids that and is also the check that sees breaks between shards.

### Upgrading
Update the plugin, then re-run `/stackwich:stackwich`. It shows your installed `policy-rev: 4`
and replaces the block in place once you confirm. The agents are unchanged — nothing to
re-scaffold.

### Ports
Unchanged at `stackwich-grok-rev 2` and `stackwich-codex-rev 2`. Neither port fans parallel work
into a single verification pass, so neither had this conflict.

### Repo
- CI asserts `policy-rev: 5`.
- `evals/evals.json`: cases 1 and 2 expect `policy-rev 5`; case 7 now checks that the shards
  launched together fit one `verifier` pass.

## 3.1.0 — policy-rev 4: every efficiency gets a ceiling

The policy block changes, so this is a real upgrade: `policy-rev` moves from 3 to 4. The
`<!-- stackwich:v1 -->` marker is unchanged, so existing installs upgrade in place.

### Why
Stackwich lowers the unit cost of agent work — cheap executors, warm forks, loops instead of
re-running by hand, parallel shards. Cheaper units invite more of them (the rebound effect, or
Jevons paradox), so total spend and review load can rise even as each step gets cheaper. Each of
those efficiencies now comes paired with a limit or a count. The reasoning lives in
`assets/rebound.md`, read only when a user asks about cost, loops, or fan-out; the policy block
carries only the imperatives.

### Policy block
- **Loop:** every loop, fixed-cadence or self-paced, states its stop condition and a maximum run
  count before it starts, and asks the user when either is missing. A loop with no change for 3
  consecutive runs stops and reports. The ceiling is a run count, not a spend figure, because run
  count is observable and spend usually is not.
- **Graph:** sharding across parallel executors now states the shard count and the reason for
  it. There is no numeric cap — the right number depends on the work.
- **Harness:** delegations are sized to what `verifier` and the reviewer can check in one pass,
  and a done report counts delegations, forks, and loop runs. Token or cost figures appear only
  where the environment shows them, so a report never states a number nobody observed.

### Agents
- `advisor`'s plan template gains a `Demand check:` line, and its blast-radius review item now
  asks whether making something cheaper or automatic raises load, spend, or review volume
  elsewhere. Re-scaffold `advisor` to pick this up; `executor` and `verifier` are unchanged.

### Upgrading
Update the plugin, then re-run `/stackwich:stackwich`. It finds the existing block by its marker,
shows you the installed `policy-rev: 3`, and replaces the block in place once you confirm.

If a pre-3.0 clone is still at `~/.claude/skills/stackwich` or `./.claude/skills/stackwich`,
remove it first (see 3.0.0 below) — from this release on, it would install the stale
`policy-rev: 3` block.

### Ports
- Grok — `stackwich-grok-rev 2`: the same three limits for a single agent. Standing tasks carry
  a stop condition and run ceiling, the batch count is stated, and each pass is sized for VERIFY
  and REVIEW.
- Codex — `stackwich-codex-rev 2`: the same three limits, applied to scheduled automations and
  parallel subagents.

### Repo
- CI asserts `policy-rev: 4`.
- `evals/evals.json`: case 1 expects `policy-rev 4`, case 2 asserts no older revision remains,
  and two new cases cover an unbounded loop request and a large parallel batch.

## 3.0.0 — installs as a plugin

Stackwich is now a Claude Code plugin marketplace rather than a repo you clone into your skills
directory. **Your policy and your agents are unchanged.** `policy-rev` stays at 3, the
`CLAUDE.md` block is identical, the scaffolded `advisor` / `executor` / `verifier` keep their
names and contents, and there is nothing to re-run — only the delivery mechanism moved.

### Upgrading

```
/plugin marketplace add ovhirup/stackwich
/plugin install stackwich@stackwich
```

Then remove the old clone — `rm -rf ~/.claude/skills/stackwich` at user level, and
`rm -rf ./.claude/skills/stackwich` in any repo you installed it into. Leaving it in place gives
you two skills both named `stackwich`.

**Do not `git pull` instead.** The skill no longer lives at the repo root, so pulling into an
existing clone removes `SKILL.md` and `assets/` and leaves a directory Claude Code can load as
neither a skill nor a plugin. `/stackwich` stops resolving, with no error and no pointer to the
new install method.

### Why the layout moved
- Claude Code discovers skills only by scanning a plugin's `skills/` directory, and no manifest
  field can point at a root-level `SKILL.md`. The skill therefore moved to
  `plugins/stackwich/skills/stackwich/`.
- `assets/` moved with it. `SKILL.md` resolves the agent definitions relative to its own
  directory, so the two are only correct together — which also makes the skill directory
  self-contained.

### What the plugin deliberately does not ship
- **No `agents/` directory.** Plugin-supplied agents install namespaced, as `stackwich:advisor`.
  That would break the policy block's bare references, remove the
  choice to decline scaffolding, and make rename-on-collision impossible, since a file in the
  plugin cache is overwritten on update. The skill keeps scaffolding them from `assets/`.
- **No stub `SKILL.md` at the repo root.** For anyone still holding a 2.x clone inside a skills
  directory, a stub would itself be a skill named `stackwich` — the very duplicate this release
  tells them to remove.

### Repo
- CI validates both manifests, checks the marketplace entry and `plugin.json` agree on name,
  checks `plugin.json`'s version matches the skill's frontmatter, and fails if a root
  `SKILL.md`, a root `assets/`, or a `plugins/stackwich/agents/` ever reappears.
- The `grok/` and `codex/` ports are untouched and stay at the repo root — nothing there sits on
  a Claude Code discovery path.

## 2.2.0 — ports reach five-layer parity

The `grok/` and `codex/` ports now install the same Prompt / Context / Harness / Loop / Graph
structure as the Claude parent. **The parent policy block is unchanged and `policy-rev` stays at
3** — diff an existing Claude install against this release and you will find nothing, and no
re-install is needed.

### Grok — stackwich-grok-rev 1
- The installed `GROK.md` block grows from seven flat bullets to the five layers, carrying
  single-writer, nothing-done-on-intent, capped failure routing, and per-phase input contracts.
- Graph is expressed as explicit phases inside one agent rather than three subagents — the
  port's deliberate design. The fan-out rule becomes the reason behind it: batch independent
  work, never interleave edits to one file across passes.
- The install step gained a marker-search procedure. It previously said only "or update it if it
  already exists", which would have appended a second block to every existing install now that
  the block is six times longer.
- Fixed literal backslash-escaped backticks that left the copy-verbatim policy block with no
  code-fence boundary.

### Codex — stackwich-codex-rev 1
- The `AGENTS.md` block keeps its twelve bullets, redistributed under the five layers, and gains
  read-only-in-practice, capped `GATE: FAIL` / `REVISE:` routing with an infrastructure-versus-
  change split, and orchestrator hand-off contracts.
- The three agent TOMLs gained explicit input contracts: `advisor` no longer reviews a diff
  without the plan that produced it, `executor` says when it could not verify rather than
  inventing a command, and `verifier` separates an environment failure from a failed change so
  one cannot burn a capped cycle.
- The `stackwich-codex:v1` marker is unchanged.

### Repo
- CI asserts every marker and rev comment as an exact whole-line match, plus all five layer
  headings in each port, so a port cannot silently drift — the failure this release corrects.
  Whole-line matching is the point: these files document their own marker syntax in prose, so a
  substring check is satisfied by the documentation instead of the thing it documents. That bit
  us during this release, in the parent's own check as well as both ports'.
- `evals/evals.json` expected `policy-rev 2`; corrected to 3.

## 2.1.0 — policy-rev 3

Restructures the policy block under the five engineering layers and promotes **harness** to a
named layer. Marker unchanged; v1 and v2 installs upgrade in place.

- Policy block reorganized from twelve flat bullets into `### Prompt / Context / Harness / Loop
  / Graph`. Future audits become mechanical — "what's my harness rule?" now has an address.
- **Harness promoted to a stated layer.** In v2 it existed only as scattered implementation
  (tool scoping in agent frontmatter, the step-4 self-check) with no principle behind it. Now
  explicit: single writer, read-only-in-practice, nothing "done" on intent alone, model tiering.
- Prompt layer gains a done-condition rule: every delegation carries its verification command
  and expected output, so nothing is handed off unverifiable.
- Layer names deliberately kept as headers rather than taught as vocabulary — the block is read
  every turn, and explaining a taxonomy there costs tokens without changing behavior.

## 2.0.0 — policy-rev 2

Upgrade pass across five layers: prompt, context, harness, loop, and graph. The
`<!-- stackwich:v1 -->` marker is unchanged, so v1 installs upgrade in place.

### Context
- Moved `advisor`/`executor`/`verifier` definitions out of `SKILL.md` into `assets/`. They're
  read only when the user accepts scaffolding — roughly a 55% smaller body on every trigger,
  and nothing loaded at all when the scaffolding is declined.
- Dropped the per-task model-tiering restatement from the policy block; tiers are already
  declared in each agent's frontmatter.

### Loop
- Defined routing for `GATE: FAIL` and `REVISE:` — both return to `executor` with the original
  plan attached, capped at 2 cycles, then escalate to the human. Previously both verdicts were
  produced but had no defined destination, leaving revise cycles unbounded.
- `verifier` now separates infrastructure failures (missing dependency, unavailable service)
  from failed changes, so cycles aren't burned on environment problems.
- Added `evals/evals.json` covering five install paths: fresh install, v1 upgrade, name
  collision, policy-only (agents declined), corrupt install.

### Harness
- Added step 4: the skill verifies its own install (marker pair count, `policy-rev` match,
  agent frontmatter validity, rename propagation) and reports observed results. A skill that
  mandates verify-before-done now applies that to itself.
- Scoped `Bash` explicitly to inspection/verification in `advisor` and `verifier`, since
  read-only can't be enforced by the tool list once `Bash` is granted.
- Step 1 now handles a corrupt install (opening marker without closing marker) by asking for
  boundary confirmation instead of guessing.

### Graph
- Added an explicit orchestrator-forwarding contract: each agent's required inputs are named in
  the policy block and restated in the agent file, with instructions to stop rather than
  reconstruct a missing input.
- Named the single-writer rule (`executor` only) as policy rather than leaving it implicit.
- Added fan-out/fan-in guidance: shard large *independent* batches across parallel executors
  into one verifier pass; keep shared-file or order-dependent work serial.

### Prompt
- Added a worked terse-vs-meta-prompt contrast, plus a concrete plan template in `advisor`. The
  central habit was previously described but never demonstrated.
- Moved concrete "hard to reverse" examples (schema migrations, prod config, published APIs,
  auth, history rewrites, CI/CD, data deletion) into the policy block, where the orchestrator
  making the consult-advisor decision actually reads them.
- Broadened the skill description to catch indirect requests ("set up planner/reviewer
  subagents", "add a review gate", "my agents make sloppy edits").
- Fixed a stale instruction referring to "the three bracketed subagent names" — nothing in the
  block was bracketed.
- Made `REVISE:` items required to be independently actionable, since each vague item costs one
  of two capped cycles.

## 1.0.0

Initial release: policy block, marker-based idempotent install, three companion subagents,
two-strike rule.
