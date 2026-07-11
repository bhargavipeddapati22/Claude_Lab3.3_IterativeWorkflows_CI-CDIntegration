# Lab 3.3: Exercises

**Module 3 — Claude Code Configuration & Workflows**
From Refinement to Pipeline: Iterative Workflows & CI/CD Integration
Scenario: Putting Claude Code on the NorthPeak Refunds Pipeline

---

## Environment Setup

![alt text](images/lab3.3_env.png)

## Exercise 1: Add a Feature with a Test-Driven Loop (S5)

**Background:** Test-driven development makes the test the specification. For new behaviour you write a failing test first, watch it fail (red), then implement just enough to make it pass (green) — looping write-test → run → implement → run. The project's `CLAUDE.md` sets this as the default working style and adds a hard rule: never weaken or delete a test to go green — fix the code.

New rule to add: if a returned item was opened, the refund is reduced by a 15% restocking fee — still only within the 30-day window (outside the window the refund is still 0).

**Task:** Add the restocking-fee rule by writing the test first, then implementing it without breaking the existing suite.

### Step 1 — Write the failing test first

> **Prompt:** Write failing tests for a new rule: refund_amount should take an `opened` flag; opened items within the window get 85% of the price (15% restocking fee), and outside the window the refund is still 0. Don't change refunds.py yet — just add the tests and run them so we see them fail.

**Expected:** two new tests — `test_opened_item_restocking_fee` asserting `refund_amount(100.0, 10, opened=True) == 85.0`, plus a paired `test_opened_item_outside_window_still_zero` for the outside-window case (`refund_amount(100.0, 45, opened=True) == 0.0`).

**Result**

![alt text](images/lab3.3_ex1_step1.png)

### Step 2 — Confirm it fails (red)

Run the suite. The new tests fail because `refund_amount` doesn't accept `opened` yet — which proves the tests actually exercise the new behaviour.
```bash
pytest -q   # expect: 2 failed, 6 passed (the new tests are RED)
```

![alt text](images/lab3.3_ex1_step2.png)

### Step 3 — Make it pass (green)

> **Prompt:** Now implement the `opened` parameter in refund_amount so all tests pass.

The target implementation adds an `opened: bool = False` parameter and a `RESTOCKING_FEE_RATE = 0.15`; defaulting to `False` keeps every existing call and test working:
```python
RESTOCKING_FEE_RATE = 0.15

def refund_amount(price, days_since_delivery, opened=False):
    if price < 0:
        raise ValueError("price must not be negative")
    if not within_return_window(days_since_delivery):
        return 0.0
    if opened:
        return round(price * (1 - RESTOCKING_FEE_RATE), 2)
    return round(price, 2)
```

![alt text](images/lab3.3_ex1_step3.png)

### Step 4 — Confirm green
```bash
pytest -q   # expect: 8 passed (GREEN)
```

**Result**

![alt text](images/lab3.3_ex1_step4.png)

**Verified**
- [Yes] Two new tests were added and failed first (red).
- [Yes] The implementation made the whole suite pass (green).
- [Yes] The original tests never changed.
- [Yes] `opened=False` by default keeps every existing call working, so the new behaviour is additive.

### Reflection
**1. Why write the failing test first instead of implementing and then testing — what does watching it fail (red) actually prove?**

***Answer***

A failing (red) test proves the test is valid and actually detects the missing behavior before you implement the code.

**2. The `opened` parameter defaults to `False`. Why does that matter for the existing tests and callers?**

***Answer***

It preserves existing behavior, so current callers and tests continue to work without modification while supporting the new functionality.

**3. `CLAUDE.md` says "never weaken or delete a test to go green — fix the code." Why is that rule essential to a TDD loop?**

***Answer***

Tests define the required behavior. Changing or removing them to make the build pass hides defects instead of fixing them, defeating the purpose of TDD.

---

## Exercise 2: Run Claude Headless in CI (S6)

**Background:** Headless ("print") mode runs Claude once and prints a result, with no interactive session: `claude -p "<prompt>"`. That is exactly what a CI step needs — no REPL, no human in the loop. The workflow in `.github/workflows/claude-review.yml` installs Claude Code, captures the PR diff, runs `claude -p ... --output-format json`, and pipes the result into the gate.

**Task:** Read the pipeline end to end and run the headless command yourself.

### Step 1 — Read the workflow

Open `.github/workflows/claude-review.yml`. Trace the steps: checkout with `fetch-depth: 0` (so the base branch can be diffed), install Claude Code, `git diff origin/<base>...HEAD > pr.diff`, `claude -p ... --output-format json`, then `review_gate.py`.

### Step 2 — Run the headless command locally

With `ANTHROPIC_API_KEY` set and Claude Code installed:
```bash
claude -p "Summarize what src/northpeak/refunds.py does in one sentence." \
  --output-format json
```

The result is a JSON envelope — the assistant's text is in the `result` field. That is why the gate unwraps `result`:
```json
{
  "type": "result",
  "is_error": false,
  "result": "refund_amount returns the refund for a NorthPeak order ..."
}
```

**Result**

![alt text](images/lab3.3_ex2_step2.png)

### Step 3 — Use it for real

Push the repo to GitHub and add `ANTHROPIC_API_KEY` as an Actions secret. Open a pull request and the workflow runs the review automatically on the diff.

**Verified:**
- [Yes] You can explain each step of the workflow — full-history checkout, install, diff the base branch, headless `claude -p`, gate the JSON.
- [Yes] You understand why the run is non-interactive and why the key is a repo secret, never committed.

### Reflection
1. What does `claude -p` (headless / print mode) change versus an interactive session, and why is that necessary for CI?
2. The workflow diffs `origin/<base>...HEAD` and reviews only the diff, not the whole repo. Why — and why is `fetch-depth: 0` needed?
3. The key is supplied as the `ANTHROPIC_API_KEY` Actions secret rather than committed. Why, and what would go wrong otherwise?

---

## Exercise 3: Gate on Structured JSON (S6)

**Background:** Machines gate on structure, not prose. The `/pr-review` command (in `.claude/commands/pr-review.md`) tells Claude to output only a `{decision, issues}` JSON object; `scripts/review_gate.py` parses it and exits 0 for `approve` or 1 for `request_changes` — the same logic CI uses to block a bad PR.

**Task:** Run the gate on the samples, then read how it maps a verdict to an exit code.

### Step 1 — Run the gate on the provided samples
```bash
python scripts/review_gate.py samples/sample_review.json        # PASS (exit 0)
python scripts/review_gate.py samples/sample_review_fail.json   # FAIL (exit 1)
echo $?   # inspect the exit code (PowerShell: $LASTEXITCODE)
```

**Result**

![alt text](images/lab3.3_ex3_step1.png)

![alt text](images/lab3.3_ex3_step1_1.png)

![alt text](images/lab3.3_ex3_step1_2.png)



The fail sample is wrapped in the `--output-format json` envelope (the verdict is a JSON string inside `result`); the gate unwraps it automatically.

### Step 2 — Generate a verdict with `/pr-review`

Make a small change, then run `/pr-review` in Claude Code and feed its JSON to the gate:

> **Prompt:** /pr-review

![alt text](images/lab3.3_ex3_step2.png)

```bash
# paste Claude's JSON into review.json, then:
python scripts/review_gate.py review.json
```

**Result**

![alt text](images/lab3.3_ex3_step2_1.png)

### Step 3 — Read how the gate works

Open `scripts/review_gate.py`. It strips Markdown fences, unwraps the `result` envelope if present, reads `decision`, and returns an exit code. CI treats a non-zero exit as a failed step — which blocks the merge.

**Verified**
- [Yes] An "approve" verdict passes the gate (exit 0).
- [Yes] A "request_changes" verdict fails it (exit 1) — the exact logic CI uses to block a bad PR.
- [Yes] The `/pr-review` command produces the `{decision, issues}` object the gate consumes.

### Reflection
**1. Why have Claude emit a strict `{decision, issues}` JSON object instead of a prose review for the CI gate?**

***Answer***

claude -p runs non-interactively, prints the result to stdout, and exits. This makes it suitable for automated CI workflows where no user interaction is possible.

**2. The gate accepts both a bare review object and the `--output-format json` envelope, and strips code fences. Why build in that tolerance?**

***Answer***

Reviewing only the diff focuses on the changes introduced by the PR, making reviews faster and more relevant. fetch-depth: 0 fetches the full Git history so the workflow can correctly compare the branch against the base branch.

**3. The gate maps `approve` → exit 0 and `request_changes` → exit 1. How does an exit code become a PR gate, and why exit codes specifically?**

***Answer***

Secrets keep the API key private and securely injected during workflow execution. Committing the key would expose it to anyone with repository access, risking unauthorized use, security breaches, and costly API abuse.

---

## Quick Reference

### The test-driven loop
```
# 1. write the failing test first (the test is the spec)
# 2. run it -> RED           pytest -q
# 3. implement just enough (don't touch other tests)
# 4. run again -> GREEN      pytest -q
# Rule: never weaken/delete a test to go green - fix the code.
```

### Headless Claude (print mode)
```bash
claude -p "<prompt>" --output-format json   # one-shot, non-interactive
# returns an envelope: { "type":"result", "result":"<assistant text>" }
claude -p "<prompt>" --output-format json --allowedTools "Read"   # CI-safe
```

### The JSON review contract
```json
// /pr-review tells Claude to output ONLY:
{
  "decision": "approve" | "request_changes",
  "issues": [ { "severity": "blocker"|"warning"|"nit", "message": "..." } ]
}
```

### The pass/fail gate
```bash
python scripts/review_gate.py samples/sample_review.json        # PASS, exit 0
python scripts/review_gate.py samples/sample_review_fail.json   # FAIL, exit 1
claude -p "..." --output-format json | python scripts/review_gate.py
# exit 0 = approve (CI step passes); exit 1 = request_changes (CI blocks merge)
```

### CI/CD workflow — shape

| Workflow step | What it does |
|---|---|
| checkout (`fetch-depth: 0`) | Full history so the base branch can be diffed. |
| install Claude Code | `npm install -g @anthropic-ai/claude-code`. |
| `git diff base...HEAD` | Capture just the PR's changes for review. |
| `claude -p --output-format json` | Headless review; emits the JSON verdict. |
| `review_gate.py` | Maps the verdict to exit 0/1 to pass or block the PR. |

### File inventory

| File | Section | Purpose |
|---|---|---|
| `src/northpeak/refunds.py` | S5 | Refund logic; refined with the TDD loop. |
| `src/tests/test_refunds.py` | S5 | pytest suite; the failing-test-first target. |
| `.claude/commands/pr-review.md` | S6 | `/pr-review` → strict `{decision, issues}` JSON. |
| `.github/workflows/claude-review.yml` | S6 | Headless Claude review as a PR gate. |
| `scripts/review_gate.py` | S6 | JSON verdict → exit 0 (pass) / 1 (fail). |
| `samples/sample_review*.json` | S6 | Approve / request_changes examples for the gate. |
| `requirements.txt` | Setup | Pinned test dependency (`pytest>=8.0.0`). |
| `CLAUDE.md` | S5 | TDD working style and the "never weaken a test to go green" rule. |
