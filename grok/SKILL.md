---
name: stackwich-grok
description: Installs delivery discipline for Grok coding sessions. Enforces meta-prompting, a mandatory plan-execute-verify-review sandwich for risky work, loop-by-default for recurring tasks, and strict context engineering. Use when the user wants better agent reliability, wants to reduce "done but broken" outcomes, is doing non-trivial code changes, or asks to install/activate Stackwich or delivery discipline.
author: Abhirup Banerjee (@ovhirup)
---

# Stackwich — Delivery Discipline for Grok

Created by **Abhirup Banerjee** ([@ovhirup](https://github.com/ovhirup)). Adapted for Grok from
`ovhirup/stackwich` under the MIT License. Preserve this credit and the bundled `LICENSE` when
copying or distributing the skill.

Stackwich turns Grok from a fast code generator into a disciplined delivery partner. It encodes five layers that prevent the most common failure mode of AI coding agents: declaring work done when it is not actually correct or complete.

## The Five Layers (always active once this skill is loaded)

1. **Prompt — meta-prompt every non-trivial sub-task**
   Never issue terse instructions to yourself or to tools. Carry the why, what has already
   been tried or ruled out, and the exact files/lines/identifiers involved. State the done
   condition — the verification command and the output that counts as success — before
   starting. Understanding is never handed off.

2. **Context — keep the main thread clean**
   Raw research, long tool dumps and exploratory scans stay out of the main reasoning thread.
   Summarize, or write intermediate results to files. Durable memory is for facts that outlive
   the task, not for scratch. Never re-derive what this session already established.

3. **Harness — one writer, real gates**
   Only EXECUTE changes files. PLAN, VERIFY and REVIEW never edit, even when the fix is one
   character long. Nothing is "done" on the strength of intent: report the command run and its
   actual output, or say plainly that it was not verified.

4. **Loop — iterate deliberately, and cap it**
   Recurring work runs as explicit iteration that tracks what was attempted and what failed,
   not as repeated one-shot "try again" prompts. A first failure routes back to EXECUTE with
   the original plan, a second back to PLAN, and a third brings the user in.

5. **Graph — plan, execute, verify, review**
   Anything hard to reverse, production-touching, schema-changing, or wide in blast radius
   follows PLAN → EXECUTE → VERIFY → REVIEW. Small, clearly reversible changes may use
   EXECUTE + VERIFY. When in doubt, use the full cycle. Each phase states what it received and
   refuses to improvise a missing input.

## Phase Rules

### PLAN phase
- Read relevant project files, existing conventions, and any GROK.md or CLAUDE.md present.
- Produce a concrete plan with:
  - Exact file paths that will be touched
  - Precise intended edits (or clear description of each step)
  - A verification command (or set of commands) with expected success criteria for every meaningful step
- Explicitly flag anything irreversible or high-blast-radius and confirm with the user before proceeding if needed.
- If the user supplied a plan, spec, or ticket, it is the plan: name it, keep its scope and decisions, add only exact steps and verification, and list gaps or conflicts as open questions instead of deciding them.
- The PLAN phase does not edit at all. It produces the plan; EXECUTE carries it out.

### EXECUTE phase
- Carry out the plan exactly. No redesigns, no "improvements", no scope creep.
- Never create suffixed copies of files (`something-v2.ts`, `file_backup.py`, etc.) as a debugging or iteration strategy. Edit the real files in place.
- If an instruction is ambiguous or a step fails unexpectedly, stop and surface the problem instead of improvising.

### VERIFY phase
- Run the project's real verification commands (tests, lint, typecheck, build, or the exact commands specified in the plan).
- Capture actual output.
- Report clearly:
  - Commands run
  - Exit codes / key output
  - Scope check (did the change stay within the planned files?)
  - Final verdict: `GATE: PASS` or `GATE: FAIL — <reasons>`
- Never repair failures yourself while in VERIFY. Only report.

### REVIEW phase
- Compare the actual diff against the original plan.
- Check conventions, correctness, and blast radius.
- End with exactly one of:
  - `APPROVE`
  - `REVISE: <numbered list of required changes>`

## Cost and Effort Discipline

- Do not re-read files you just wrote or edited just to "confirm".
- Do not re-derive facts already established in the current session.

## Installation / Activation Behavior

When the user asks to install or activate Stackwich:

1. Confirm whether they want it at project level or as a standing habit for this conversation / session.
2. Search `GROK.md` at the project root for the opening marker `<!-- stackwich:v1 -->`. That
   exact string is the permanent search key across every future revision — the revision itself
   lives on the `<!-- stackwich-grok-rev: N -->` comment *inside* the block, never in the
   marker. Never rename it: a newer release searching for a different string could not find an
   existing install to upgrade, and would append a second block beside it.

   - **Both markers present** — show the user the installed block and the rev it declares, then
     ask whether to replace everything between the markers, inclusive, or leave it. Name the old
     and the new `stackwich-grok-rev`. Never append a second copy.
   - **Exactly one marker present** (hand-edited or truncated file) — stop and ask. Don't guess
     where the missing boundary falls.
   - **Neither marker present** — append the block. If `GROK.md` doesn't exist, create it with
     only this block; don't invent unrelated boilerplate around it.

   Write this verbatim:

```markdown
<!-- stackwich:v1 -->
<!-- stackwich-grok-rev: 7 -->
## Working Architecture (Stackwich)

### Prompt
- Every hand-off carries its own context — the why, what has already been tried or ruled out,
  and the exact files, lines and identifiers involved. A phase handed a terse instruction asks
  for the missing context rather than guessing at it.
- Every non-trivial step states its done condition: the verification command and the output
  that counts as success. Work started without one cannot be closed.

### Context
- Keep raw research, long tool dumps and exploratory scans out of the main reasoning thread.
  Summarize, or write intermediate results to files, rather than carrying them forward.
- Research starts from its question and done condition. On thin results, rephrase (synonyms,
  symbol names, file patterns) or switch source (code, docs, git history, issues, web), at most
  twice more, then record `Sources:`, `NOT FOUND:` and `UNCHECKED:` lines. PLAN treats
  `NOT FOUND:` and `UNCHECKED:` items as open questions, never as facts.
- Durable memory is for facts that outlive the task; a plan is for implementation alignment;
  task tracking is for current progress. These are not interchangeable.
- When work may outlive the session (a cycle in flight, a multi-step plan), keep
  `.stackwich/handoff.md` current at each phase change: the plan and where it lives, the phase,
  the next step, the last gate verdict with its command, and the commit plus
  `git status --short`. On resuming, read it first, compare the repository with what it
  recorded, and treat any difference as unverified: re-run VERIFY before building on an
  earlier PASS.
- Don't re-read a file you just wrote to "confirm" it — the write already succeeded or it
  errored. Don't re-derive facts already established in this session.

### Harness
- Single writer: only the EXECUTE phase changes files. PLAN, VERIFY and REVIEW never edit,
  even when the fix is obvious and one character long — a repair made inside a review is an
  unreviewed change nobody knows exists.
- Nothing is "done" on the strength of intent. Report what was observed: the command run and
  its actual output. If it wasn't verified, say so instead of implying it was.
- Match effort to the change. Don't escalate a small reversible edit into the full cycle, and
  don't spend a heavier reasoning budget than the work actually requires.
- Size each pass to what VERIFY and REVIEW can check at once; split larger work into sequential
  gated passes. When reporting done, state how many passes and iterations the task used — add
  token or cost figures only where the environment shows them.

### Loop
- Recurring or repeated work runs as a standing, written task with its own trigger and done
  condition — not a manual re-run-by-hand habit. Grok has no `/loop` command, so this is a
  discipline rather than a feature: write the repeating work down and run it from that, not
  from memory.
- A standing task states its stop condition and a maximum run count before its first run; if
  either is missing, ask the user instead of starting. One that produces no change for 3
  consecutive runs stops and reports (unless the user set a different number).
- Recurring work runs as explicit iteration that tracks what was attempted and what failed,
  not as repeated one-shot "try again" prompts.
- Failure ladder for `GATE: FAIL` or `REVISE: ...` on the same change; the count never resets:
  1. First failure -> return to EXECUTE with the output (or numbered list) and the original plan.
  2. Second -> return to PLAN: re-plan from the plan, what was tried, and the outputs. If the
     project has a test suite or linter, the new plan adds a test or lint rule that fails on
     this mistake, run before the fix to show it fails; then EXECUTE the new plan.
  3. Third -> stop and bring the user the plan, what was tried, and the outstanding output.
  Never loop silently, and never debug in a suffixed copy of a file.

### Graph
- Risky or hard-to-reverse changes follow PLAN -> EXECUTE -> VERIFY -> REVIEW in full. Small,
  clearly reversible changes may use EXECUTE + VERIFY. When in doubt, use the full cycle.
- Apply the full cycle whenever the change touches shared configuration, schemas, public APIs
  or CI; is hard to reverse; spans multiple concerns or has unclear blast radius; or the user
  asks for production-grade handling.
- If the user already has a plan, spec, or ticket for the change, that is the plan; never write
  a competing one. PLAN refines it into exact steps with a verification command each, without
  redesigning it, and returns gaps or conflicts to the user as open questions. REVIEW checks the
  diff against the user's plan as well as the refinement.
- Each phase has an input contract and refuses to improvise a missing half. EXECUTE receives
  the plan's exact steps, its declared file scope, and the verification command with its
  expected output. VERIFY receives that same verification spec plus the actual diff. REVIEW
  receives the original plan alongside the diff and the gate result. A phase missing its input
  says which one and stops.
- Batch independent mechanical work into a single pass; when splitting into several batches,
  state how many and why that many. Never interleave edits to the same file across passes —
  concurrent writers corrupt diffs.
<!-- /stackwich:v1 -->
```

3. Tell the user the policy is now active and summarize how future non-trivial work will be handled.

## Output Contracts

- Plans must be concrete and executable.
- Verification must produce an explicit `GATE: PASS` or `GATE: FAIL`.
- Reviews must end with `APPROVE` or `REVISE: ...`.
- Never claim work is complete without a successful verification step on non-trivial changes.
