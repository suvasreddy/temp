# Reflection Brief — Harness Engineering Capstone

**Name:** Suvas Reddy Allugubelli
**Date:** 05-12-2026

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

* Model(s): `claude-haiku-4-5-20251001` (System 1), `claude-sonnet-4-5` in `shift_C_2026-04-30.json` (System 4)

* OS / Python: Linux (code-server workspace) / Python 3.13.0 (pytest runs: 30 + 30 + 35 + 33 = 128 passed)

* Approx. API spend: \~\$0.54 USD total across runs (\~$0.1193 USD on System 1 `runs/20261205_061404/summary.md`, 8 fixtures)

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → In run `20261205_061404`, `runs/20261205_061404/traces/claim_01_kitchen_fire.json` records the `stop_reason` sequence `"tool_use"` on turn 1 followed by `"end_turn"` on turn 2 (`"tool_calls": []`, `"total_turns": 2`, `"total_tokens": 6889`). Control flow is decided in `claims_intake/loop.py` inside `run(...)`, which loops `while True:` and continues only when `response.stop_reason == "tool_use"`, returns `FinalState` when `response.stop_reason == "end_turn"`, and raises `UnexpectedStopReason` for any other value. Rather than using a hardcoded integer turn limit or string matching against assistant text, `run(...)` calls `budget.check()` each iteration as a token and wall-clock safety net. Evidence is captured in `system1/01-pytest-30-passed.png`, `system1/02-summary-table.png`, `system1/03-trace-claim-01-kitchen-fire-part1.png`, `system1/03-trace-claim-01-kitchen-fire-part2.png`, and `system1/03b-trace-claim-01-raw-lines.png`.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → `tests/test_antipatterns.py` checks `test_no_string_membership_against_text_in_loop` (alongside `test_no_integer_literal_iteration_cap_in_loop`, `test_stop_reason_is_loop_control`, and `test_no_claim_type_equality_branching_in_package`), passing across all `30` tests in `pytest tests/ -v` (`system1/01-pytest-30-passed.png`). If `claims_intake/loop.py` used string-membership tests on assistant text to drive control flow instead of `response.stop_reason`, a claim in run `20261205_061404` such as `claim_01_kitchen_fire` could stop prematurely or fail to terminate cleanly after a `"tool_use"` turn. Driving the loop strictly on `response.stop_reason` allowed all `8` fixtures in `runs/20261205_061404/summary.md` (`system1/02-summary-table.png`) to reach a clean terminal state.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → In `claims_intake/tools.py`, `route_to_adjuster` and `escalate_to_human` are both terminal tools invoked once a claim's facts, classification, and severity are evaluated. Their `TOOL_SCHEMAS` descriptions prevent misrouting by directing `route_to_adjuster` when classification confidence is at least `0.6` and severity is assessed, whereas `escalate_to_human` applies when confidence is below `0.6` even after clarification or when ambiguity, missing facts, or policy disputes prevent safe routing. In addition, `_t_route_to_adjuster`, `_t_escalate_to_human`, and `make_executor` return structured JSON errors (`{"is_error": true, "error_category": ..., "is_retryable": ..., "message": "..."}`) rather than raising exceptions or returning a bare string—such as when `session.terminal_called` is already set or `structured_summary` is missing required fields—letting the model receive structured error context without crashing the loop (`system1/01-pytest-30-passed.png`, `system1/02-summary-table.png`).

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → In `runs/20261205_061404/summary.md` (`system1/02-summary-table.png`; Model: `claude-haiku-4-5-20251001`, `8` fixtures processed, estimated total cost `$0.1193` USD), `claim_01_kitchen_fire` has outcome `escalated` in `2` turns (`6,371` input tokens and `518` output tokens, matching `"total_turns": 2` and `"total_tokens": 6889` in `traces/claim_01_kitchen_fire.json`, `system1/03-trace-claim-01-kitchen-fire-part1.png`) at an estimated cost of `$0.009` (`5.9s` elapsed). By comparison, `README.md` notes an approximate cost of `≈ $0.05` on Haiku 4.5 for the full 8-fixture run (`6` routed, `1` escalated, `1` ambiguous-but-resolvable routing after clarification). Differences in turn counts and costs come from live model decisions across turns, growing context tokens across tool-use turns, and run-to-run variation in model responses and fixture handling.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → From `runs/20261205-105955/budget.json` (`system2/04-budget-json.png`, measured via Anthropic's `messages.count_tokens` endpoint), `baseline_tokens` is `38,708` and `assembled_tokens` is `16,768`, yielding a `56.68%` reduction (`reduction_pct: 56.68`). The `active` segment dominates the assembled context at `15,789` tokens (`~94.2%` of `assembled_tokens`). Keeping the `active` segment verbatim preserves exact turn-by-turn conversation state, tool outputs, and error codes (such as `AVS_MISMATCH` and card last-4 `7782` verified in `Q3` and `Q4` of `eval.jsonl`, `system2/05-eval-jsonl-part1.png`, `system2/06-eval-jsonl-part2.png`) without risking summarization loss on the ongoing issue.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → Resolved issue segments are compressed into structured summaries while the active, unresolved segment is preserved byte-exact (`"\n\n".join(t.render() for t in seg.turns)`, enforced by `test_assembled_context_active_segment_byte_exact`, `system2/01-pytest-28-passed-2-skipped.png`, `system2/02-pytest-30-passed.png`). In `runs/20261205-105955/budget.json` (`system2/04-budget-json.png`), the two resolved segments were summarized down to `382` tokens (`resolved_refund`, compressed from `12,334` input tokens) and `411` tokens (`resolved_subscription`, compressed from `11,475` input tokens), alongside a `204`-token `case_facts` header. Meanwhile, the active segment was kept verbatim at `15,789` tokens (`204 + 382 + 411 + 15,789 = 16,786` sum of section counts vs. `16,768` assembled tokens).

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → In `runs/20261205-105955/eval.jsonl` (`system2/05-eval-jsonl-part1.png`, `system2/06-eval-jsonl-part2.png`), all `6/6` evaluation questions passed (`100%` accuracy across `101,052` input tokens and `547` output tokens). In the case-facts-stripped control (`runs/20261205-105955/eval_control.jsonl`, `system2/07-eval-control-jsonl.png`, `1/2` passed, `50%` accuracy), `Q1` (refund amount `$22.14`) still passed from the resolved refund summary, whereas `Q6` (`"What is the structured status of the payment-method update issue..."`, expected fragment `"in_progress"`) regressed to `"unknown"` (`"passed": false`). This proves that structured canonical state like `payment_update_status: in_progress` is not recoverable from prose conversation turns alone and depends on the explicit `case_facts` block at the top of the assembled context.

### System 3 — Claude Code config

 8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
    → In `.claude/rules/tests.md` (`system3/07-rule-tests-glob.png`), the glob frontmatter is:

    ```
    paths:
      - "**/*.test.tsx"
      - "**/*.test.ts"
    
    ```

    (alongside `.claude/rules/api.md` targeting `"src/api/**/*"` in `system3/05-rule-api-glob.png` and `.claude/rules/react.md` targeting `"src/components/**/*"` and `"src/pages/**/*"` in `system3/06-rule-react-glob.png`). Because tests in this repo are co-located next to source files (`Cart.tsx` next to `Cart.test.tsx`) rather than isolated in a single `__tests__/` folder, a directory-level `CLAUDE.md` cannot match test files scattered across `src/api/`, `src/components/`, and `src/pages/`. Glob frontmatter loads test conventions automatically whenever any `*.test.ts` or `*.test.tsx` file is touched, layering on top of API or React rules without polluting non-test sessions (`system3/01-pytest-35-passed.png`, `system3/02-validator-ok.png`).

 9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
    → In `.claude/skills/deploy-check/SKILL.md` (`system3/08-skill-deploy-check-fork.png`), the frontmatter specifies:

    ```
    context: fork
    allowed-tools:
      - Read
      - Grep
      - Glob
      - Bash(git status:*)
      - Bash(git diff:*)
      - Bash(git log:*)
      - Bash(git rev-parse:*)
      - Bash(git ls-files:*)
      - Bash(gh pr view:*)
      - Bash(gh pr checks:*)
    
    ```

    Running forked isolates verbose intermediate discovery outputs (file enumerations, `git status` lists, and diff hunks) inside the sub-agent so only the compact pass/fail summary returns to the parent session, while the read-only `allowed-tools` list guarantees `/deploy-check` cannot modify files, push, or run migrations (`system3/01-pytest-35-passed.png`, `system3/02-validator-ok.png`). Without `context: fork` and read-only scoping, running pre-deploy checks would flood the main conversation window with megabytes of raw command logs and risk accidental workspace mutations during a validation check.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → Verified by `python -m ecommerce_team_config` (`OK`, `system3/02-validator-ok.png`, `system3/03-claude-md-hierarchy.png`) and `pytest tests/ -v` (`35 passed`, `system3/01-pytest-35-passed.png`, including `test_us03_review_command.py::test_ac_06_is_project_scoped` and `test_us04_deploy_check_skill.py::test_ac_06_personal_customization_note`), project-level scope lives inside the repository's `.claude/` directory and is shared via Git with the whole team, whereas user-level scope lives in `~/.claude/` for personal, uncommitted customizations (`system3/03-claude-md-hierarchy.png`). In this config, `.claude/commands/review.md` (`system3/04-command-review.png`) and `.claude/skills/deploy-check/SKILL.md` (`system3/08-skill-deploy-check-fork.png`) are project-scoped team artifacts, while both files explicitly document user-level personal variants in `~/.claude/commands/review-strict.md` and `~/.claude/skills/deploy-check-strict/` that add stricter personal checks without affecting teammates.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → In the `run-shift --shift C --since 2026-04-01T00:00:00Z` run (`system4/02-run-shift-output.png`, `since=2026-04-01T00:00:00Z`), the SQL query returned `17` new defects (`shift C: 17 new defects`) out of the `40` total defects seeded from `fixtures/defects.json` into `data/warm.sqlite`. Filtering happens on the SQLite side via `WarmStore.defects_since(since_ts, limit=50)`, which executes `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?` backed by the `idx_defects_ts` index on `defects(ts)` (alongside `idx_defects_shift_ts` on `(shift, ts)`). The model never sees the full defect history because `gather_new_defects` in `pipeline.py` passes only the bounded `since_ts` window (capped at `limit=50`) into `build_rich_prompt`, keeping token usage small and focused on current shift changes rather than replaying historical rows (`system4/01-pytest-33-passed.png`, `system4/05-hot-state-json-and-sizes.png`).

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → In `shift_monitor/recovery.py` (`system4/01-pytest-33-passed.png`), `decide(state, now)` returns `"fresh"` if `not state.steps` or `state.complete` is true, returns `"resume"` if `now - last_step.ts <= timedelta(minutes=STALE_RESUME_THRESHOLD_MINUTES)` where `STALE_RESUME_THRESHOLD_MINUTES = 30` (\~`1/16` of an 8-hour shift), and otherwise returns `"fresh"`. A fresh start with prior manifest findings injected as a summary is often more reliable than resuming an old partial run because stale intermediate execution state may reflect outdated assumptions, partial steps, or shifted context after a long pause. Starting fresh with a distilled summary carries forward verified conclusions cleanly without inheriting corrupted or stale mid-run state.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → Your `data/hot_state.json` is `985` bytes (`system4/05-hot-state-json-and-sizes.png`, `1` line, well under the `~5 KB` / `5,120`-byte budget and bounded by `HOT_STATE_BYTE_BUDGET` and `_trim_to_budget` in `pipeline.py`). For a pipeline run once per shift indefinitely, keeping `hot_state.json` tiny prevents unbounded state bloat, keeps every prompt payload predictable in token cost and latency, and ensures atomic writes (`write_atomic`) and compact rolling state (`recent_defect_hashes` capped via `MAX_RECENT_HASHES`, `current_shift_summary`, `active_alerts`, and `threshold_statuses`) remain fast and reliable across hundreds or thousands of shifts (`system4/04-shift-scratchpad-jsonl.png`, `system4/05-hot-state-json-and-sizes.png`).

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: `shift_C_2026-04-30.json` (`system4/03-recorded-response-fixture.png`, recording `"model": "claude-sonnet-4-5"`), which performs the reasoning and synthesis over the supplied context—such as clustering the `5` same-lot defects (`3` high, `2` medium) on `capacitor-bank-C-7` for lot `2026-0430-B` (`DAR` collapsed to `0.39`, `ESR` `+19 mOhm`) and recommending lot quarantine.
    → Harness: `.claude/skills/deploy-check/SKILL.md` (`system3/08-skill-deploy-check-fork.png`) and `.claude/rules/tests.md` (`system3/07-rule-tests-glob.png`) in System 3 (plus `claims_intake/loop.py` and `tests/test_antipatterns.py` in System 1, `system1/01-pytest-30-passed.png`), which shape how the model operates via read-only `allowed-tools`, `context: fork` isolation, path-scoped globs (`"**/*.test.tsx"`, `"**/*.test.ts"`), and deterministic loop/anti-pattern checks.
    → Orchestration: `shift_monitor/pipeline.py` and `shift_monitor/recovery.py` in System 4 (`system4/01-pytest-33-passed.png`, `system4/02-run-shift-output.png`) alongside `retail_context/run.py` / `budget.json` in System 2 (`system2/03-run-all-eval-output.png`, `system2/04-budget-json.png`), which control execution flow, SQL pre-filtering (`WarmStore.defects_since`), resume-vs-fresh recovery (`decide` with a `30`-minute threshold), token budgets, and atomic state persistence (`data/hot_state.json`, `985` bytes, `system4/05-hot-state-json-and-sizes.png`).

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Deterministic in code: In System 4 (`shift_monitor/pipeline.py` and `data/hot_state.json`, `system4/05-hot-state-json-and-sizes.png`), `_trim_to_budget` and `write_atomic` enforce a strict byte budget (`HOT_STATE_BYTE_BUDGET`) and atomic file updates so `data/hot_state.json` stays `985` bytes—well under `~5 KB` (`5,120` bytes)—regardless of how the model formats prose. In System 3, `.claude/skills/deploy-check/SKILL.md` (`system3/08-skill-deploy-check-fork.png`) enforces a read-only `allowed-tools` list in code/configuration rather than hoping the model refrains from mutating files.
    → Guided by prompt: In System 3, `.claude/rules/tests.md` (`system3/07-rule-tests-glob.png`) and `.claude/commands/review.md` (`system3/04-command-review.png`) guide qualitative judgment—such as requiring tests to assert on rendered output rather than internal hook state, or triggering clarifying interview questions before reporting findings.
    → When each is right: Use deterministic code for hard invariants like budgets, read-only permissions, SQL filtering, and atomic writes where a single drift or side effect would corrupt state or exceed limits. Use prompt guidance for nuanced reasoning, trade-off evaluation, and domain-specific review criteria where rigid rules would be brittle.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → System 2 (intra-session): `runs/20261205-105955/budget.json` (`system2/04-budget-json.png`) compresses a `38,708`-token baseline down to `16,768` assembled tokens (`56.68%` reduction) within a single long conversation by summarizing resolved segments (`resolved_refund` to `382` tokens from `12,334`, `resolved_subscription` to `411` tokens from `11,475`), keeping `case_facts` at `204` tokens, and preserving the active segment verbatim at `15,789` tokens (`6/6` passed in `eval.jsonl`, `system2/05-eval-jsonl-part1.png`, `system2/06-eval-jsonl-part2.png`, while stripping `case_facts` in `eval_control.jsonl`, `system2/07-eval-control-jsonl.png`, caused `Q6` to regress to `"unknown"`).
    → System 4 (cross-session): `shift_monitor/warm.py` and `data/hot_state.json` (`system4/02-run-shift-output.png`, `system4/04-shift-scratchpad-jsonl.png`, `system4/05-hot-state-json-and-sizes.png`) manage context across recurring shift runs by querying only `17` new defects via SQL (`WHERE ts > ?`) out of `40` seeded rows in `data/warm.sqlite` (`fixtures/defects.json`) and carrying forward a compact `985`-byte `hot_state.json` plus `645`-byte `data/shift_scratchpad.jsonl`.
    → Same principle, different mechanism: Both apply selective context compression—keeping high-signal active/current state compact and structured while compressing or excluding resolved/historical bulk—but System 2 shapes a single prompt's token budget mid-conversation (`budget.json`), whereas System 4 externalizes history into SQLite (`warm.sqlite`) and rolling JSON/JSONL state (`hot_state.json`, `shift_scratchpad.jsonl`) across discrete shift runs.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → In System 4 (`tests/test_us03_crash_recovery.py` and `shift_monitor/recovery.py`, `system4/01-pytest-33-passed.png`), `test_recovery_decide_truth_table` exercises edge cases across the resume-vs-fresh decision and `STALE_RESUME_THRESHOLD_MINUTES = 30` (such as incomplete vs. complete manifests and fresh vs. stale timestamps), while `tests/test_us04_fork_scratchpad.py` verifies that two forks produce independent scratchpads and merge findings without mutating base state or rewriting existing entries.
    → A single successful shift run only proves one happy path on one dataset; it will not expose boundary bugs around `30`-minute staleness cutoffs, crash recovery after partial steps, or parallel fork isolation. Catching those in `pytest` (`33 passed in 0.90s`, `system4/01-pytest-33-passed.png`) before shipping prevents silent state corruption or bad resume decisions in production.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → System chosen: System 4 — Multi-Shift Quality Monitoring (`shift_monitor/pipeline.py`, `shift_monitor/warm.py`, `data/warm.sqlite`, `data/hot_state.json`, `data/shift_scratchpad.jsonl`, `system4/02-run-shift-output.png`, `system4/04-shift-scratchpad-jsonl.png`, `system4/05-hot-state-json-and-sizes.png`).
    → Misbehavior & blast radius: If a shift run misbehaves (for example, due to a bad `since_ts` window, a malformed model response, or bloated alerts), it could emit a false lot-quarantine recommendation or overwrite current shift status—but its blast radius is bounded because `WarmStore.defects_since` only reads from `data/warm.sqlite`, `run_shift` executes a single bounded completion rather than an open-ended tool loop, and `_trim_to_budget` caps `data/hot_state.json` (`985` bytes observed, well under `~5 KB` / `5,120` bytes, `system4/05-hot-state-json-and-sizes.png`).
    → Kill switch & enforcement: Offline recorded-response execution (`--recorded-response`, `system4/02-run-shift-output.png`, `system4/03-recorded-response-fixture.png`) bypasses live API calls completely, `write_atomic` protects `data/hot_state.json` against half-written state files, `HOT_STATE_BYTE_BUDGET` / `_trim_to_budget` enforces the size cap in state persistence, and `data/shift_scratchpad.jsonl` (`645` bytes, `system4/04-shift-scratchpad-jsonl.png`, `system4/05-hot-state-json-and-sizes.png`) preserves an append-only audit trail so operators can inspect or revert `hot_state.json` cleanly.

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → Two first-try friction points came up in the environment: forgetting to export `ANTHROPIC_KEY` initially caused an API/auth error, and running System 2's `pytest` suite before generating run artifacts left `2` tests skipped (`28 passed, 2 skipped in 0.60s`, `system2/01-pytest-28-passed-2-skipped.png`) until `python -m retail_context.run --all` was executed to produce `runs/20261205-105955` (`budget.json`, `eval.jsonl`, `eval_control.jsonl`, `system2/03-run-all-eval-output.png`, `system2/04-budget-json.png`).
    → Exporting `ANTHROPIC_KEY` resolved the credential failure, and generating the full run via `python -m retail_context.run --all` provided the missing run artifacts so the skipped tests could run and pass (`30 passed in 3.12s`, `system2/02-pytest-30-passed.png`).

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → In System 4 (`shift_monitor/pipeline.py`, `system4/01-pytest-33-passed.png`), `_parse_hot_state_update` extracts JSON from a fenced ```` ```json ... ``` ```` block in `response.content` and falls back to `_short_summary_from_response` or prior `hot_state` fields if parsing fails.
    → Grounded in observing `shift_C_2026-04-30.json` (`system4/03-recorded-response-fixture.png`, `system4/02-run-shift-output.png`, where prose and JSON both appear in the response), I would enforce a strict structured output schema / validation step rather than regex-extracting a JSON fence from free-form text, so partial or malformed JSON blocks never silently fall back to mismatched summaries or stale alerts.