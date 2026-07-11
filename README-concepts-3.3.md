# Lab 3.3: Concepts

**Module 3 — Claude Code Configuration & Workflows**
From Refinement to Pipeline: Iterative Workflows & CI/CD Integration
Scenario: Putting Claude Code on the NorthPeak Refunds Pipeline

---

## Exercise 1 — Add a Feature with a Test-Driven Loop (S5)

Test-driven development makes the test the specification. For new behaviour you write a failing test first, watch it fail (red), then implement just enough to make it pass (green) — looping write-test → run → implement → run. The project's `CLAUDE.md` sets this as the default working style and adds a hard rule: never weaken or delete a test to go green — fix the code.

**Why write the failing test first instead of implementing and then testing?** Watching it fail (red) proves the test actually exercises the new behaviour — a test written after the fact often just confirms what the code does, bugs included.

**Why does the `opened` parameter default to `False`?** A default keeps every existing call and test working — the new behaviour is purely additive, so nothing that already passed can regress.

**Why is "never weaken or delete a test to go green" essential to a TDD loop?** The whole method depends on the test being an honest specification. If a failing test can just be edited or deleted, the loop stops proving anything — the discipline only works if the fix is always in the implementation, never in the spec.

---

## Exercise 2 — Run Claude Headless in CI (S6)

Headless ("print") mode runs Claude once and prints a result, with no interactive session: `claude -p "<prompt>"`. That is exactly what a CI step needs — no REPL, no human in the loop. The workflow in `.github/workflows/claude-review.yml` installs Claude Code, captures the PR diff, runs `claude -p ... --output-format json`, and pipes the result into the gate.

**What does headless mode change versus an interactive session, and why does CI need that?** CI has no terminal to type into — a workflow step needs something that runs once, produces output, and exits, which is exactly what `-p` gives you instead of a REPL waiting on input.

**Why diff only `origin/<base>...HEAD` instead of reviewing the whole repo, and why does that need `fetch-depth: 0`?** Reviewing just the diff keeps the review focused on what actually changed in the PR; a shallow checkout doesn't have the base branch's history available to diff against, so the workflow needs full history to compute that diff at all.

**Why supply the key as the `ANTHROPIC_API_KEY` Actions secret instead of committing it?** A committed key is visible to anyone with repo access and can't be rotated cleanly if it leaks; a secret is injected at run time and can be rotated without touching the codebase.

---

## Exercise 3 — Gate on Structured JSON (S6)

Machines gate on structure, not prose. The `/pr-review` command (in `.claude/commands/pr-review.md`) tells Claude to output only a `{decision, issues}` JSON object; `scripts/review_gate.py` parses it and exits 0 for `approve` or 1 for `request_changes` — the same logic CI uses to block a bad PR.

**Why have Claude emit strict JSON instead of a prose review?** Free text is ambiguous and fragile to parse reliably; a `decision` field with two known values is something a script can act on deterministically, every time.

**Why does the gate tolerate both a bare review object and the `--output-format json` envelope, and strip code fences?** Different call paths (a raw object vs. the CLI's JSON envelope, with or without Markdown fences around it) can all produce technically-valid-but-differently-shaped output — building in that tolerance means the gate doesn't break on a shape it wasn't expecting.

**How does an exit code become a PR gate?** CI treats a non-zero exit from any step as a failed step; mapping `approve → 0` and `request_changes → 1` turns Claude's verdict directly into "this step passed" or "this step failed," which is the mechanism CI already uses to block a merge.

---

## Common Mistakes

| Mistake | Why it matters and what to do instead |
|---|---|
| Implementing first, then writing a test. | A test written after the fact often just confirms what the code does, bugs included. Write it first and watch it fail so you know it tests the new behaviour. |
| Editing a test to make it pass. | That changes the spec to match buggy code. Fix the implementation; never weaken or delete a failing test to go green. |
| Expecting an interactive session in CI. | CI has no terminal to type into. Use `claude -p` (headless) so the run is non-interactive and exits with a result. |
| Committing the API key. | A committed key leaks to anyone with repo access and can't be rotated cleanly. Store it as the `ANTHROPIC_API_KEY` Actions secret. |
| Gating on prose instead of JSON. | Free text is ambiguous and fragile to parse. Have Claude emit a strict `{decision, issues}` object and gate on the `decision` field. |

---

## Final Self-Check (Section 5.1 of the Lab)

Answer each question without looking back:

**1. What are the four steps of a test-driven loop, and why must the test fail before you implement?**

***Answer***

Red → Green → Refactor → Repeat. The test must fail first (Red) to prove it correctly detects the missing behavior before you implement the code.


**2. Why does adding a parameter with a default keep an existing suite green, and why does the "never edit a test to go green" rule matter?**

***Answer***

A default value preserves existing behavior, so current callers and tests continue to pass. Tests should define the required behavior—changing them just to pass hides bugs instead of fixing the code.


**3. What does `claude -p` do, and why is headless mode required for CI?**

***Answer***

claude -p runs Claude non-interactively, prints the output, and exits. Headless mode is required for CI because automated workflows cannot respond to interactive prompts.


**4. Why review the PR diff (not the whole repo), and why is the API key a secret rather than committed?**

***Answer***

Reviewing only the PR diff focuses on the changes being introduced, making reviews faster and more relevant. The API key is stored as a secret to prevent exposure, unauthorized access, and misuse.


**5. How does a structured JSON verdict become a pass/fail gate, and why use exit codes?**

***Answer***

The CI workflow parses the JSON verdict (e.g., "pass": true/false) and converts it into an exit code. An exit code of 0 indicates success, while a non-zero exit code marks the job as failed, allowing CI systems to automatically enforce quality gates.

---

## CI/CD Workflow — Shape

| Workflow step | What it does |
|---|---|
| checkout (`fetch-depth: 0`) | Full history so the base branch can be diffed. |
| install Claude Code | `npm install -g @anthropic-ai/claude-code`. |
| `git diff base...HEAD` | Capture just the PR's changes for review. |
| `claude -p --output-format json` | Headless review; emits the JSON verdict. |
| `review_gate.py` | Maps the verdict to exit 0/1 to pass or block the PR. |
s
