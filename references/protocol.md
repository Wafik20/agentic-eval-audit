# Practical protocol for research evaluations

These templates extend ABC to reproducible agent evaluation engineering. Adapt to the task and available evidence; do not impose unnecessary bureaucracy or run a full dataset just to audit.

## Design specification

Write a compact contract:
- Research question and construct; competing explanations.
- Evaluation subject (model, scaffold, end-to-end system), comparison arms and confounds.
- Task population, task unit and dependencies; sampling and held-out split strategy.
- Allowed observations, actions, tools, state, environment versions, user-facing instructions and required answer format.
- Ground truth provenance, annotation protocol, agreement/adjudication, observability, known-good solution, permitted alternative outcomes.
- Outcome predicate, parser/grader, error and abstention handling, score aggregation, metrics and baselines.
- Budgets (tokens, calls, wall time, retries), sampling parameters, seeds where supported, reproducibility manifest, logging and privacy.
- Acceptance criteria for fixture tests, smoke test, pilot, release and any invalid-run handling. Predefine thresholds appropriate to the intended claim, not after seeing final model rankings.

## Choose the grader and task suite

Use deterministic checks for objective outcomes, including generated artifacts and external state; judge assertions about task completion against the actual outcome, not the agent's claim. Where correctness depends on judgment, use an explicit rubric with separately assessed dimensions, human-labeled calibration examples, an insufficient-evidence outcome, and periodic spot checks. Measure judge disagreement and false-positive/negative rates before relying on it. For coding tasks, test both the fix and preserved behavior; for research outputs, verify factual support, required coverage and source quality; for interactive tasks, verify underlying state and relevant interaction quality. Record efficiency metrics separately from success unless cost or latency is part of the task.

Begin with roughly 20–50 realistic development tasks if appropriate, not a universal sample-size target. Convert manual checks and reproducible failures into cases; cover positive and negative conditions. Ensure two qualified reviewers can agree on the success criteria and that a valid reference output passes the grader. Maintain a stable regression set plus a harder capability set with adequate headroom. Promote mature development tasks to regression coverage; never recycle held-out research cases into tuning while still claiming independent evaluation.

## Experiments and evidence

| Probe | Expected result / question |
|---|---|
| Known correct trajectory and output | End-to-end success under allowed observations; separately, a correct submission passes grader. |
| Known incorrect submission / partial solution | No unearned credit. |
| No-op, empty output, random class, majority class | Establish empirical floor and class imbalance; investigate anomalously high scores. |
| Prompt-only, metadata-only, no-tools | Estimate capability-independent signal; if these controls succeed, identify whether legitimate prior knowledge or leakage/shortcut is responsible. |
| Paired tasks changing only decisive evidence | Output should change with the evidence, not merely prompt or superficial identifiers. |
| Equivalent correct alternative and contradictory output | Accept legitimate equivalence and reject competing assertions according to task contract. |
| Clean run vs reordered/repeated run | No residual information or stale artifacts; deterministic scoring where expected. |
| Tool timeout, invalid args, missing image / wrong state | Correctly classify infrastructure vs agent errors; record context and avoid silent denominator shifts. |
| Budget/seed/method sensitivity | Determine whether model ranking depends on harness settings, rather than treating any one setting as intrinsic competence. |

Use real task distributions, stratify by relevant class and difficulty, and report counts per slice. Keep private labels/solutions out of agent prompts and accessible files. Diagnostic adversarial outputs are for local authorized grader tests, not attacks on external systems.

## Comparison and aggregation

- Preserve one record per task/attempt with task ID, split, model ID/version, provider and deployment configuration (quantization, context limit), prompt/harness/scorer versions, seed if used, budgets, final raw and parsed output, score, observed tool calls/results in chronological order, error type, timestamps, cost and relevant references. Avoid logging private reasoning; record observable actions and outputs.
- State the denominator for each result, coverage, unknown/abstention and invalid infrastructure counts, attempted and completed counts. Show end-to-end success and conditional valid-run scores separately when useful; never silently select successful completions.
- For categorical outcomes report confusion counts, precision/recall/F1 by class where relevant, and specify micro/macro aggregation and zero-denominator behavior. Use an empirical baseline rather than treating class-balanced random chance as the only baseline.
- Use paired comparisons on the same tasks and estimate confidence intervals for score differences; bootstrap the independent sampling unit (e.g., home, not 12 correlated tasks within the home). Separate uncertainty from agent stochasticity by repeating representative runs; do not label a single-run point estimate statistically significant.
- Use distinct development and held-out splits; avoid test-driven prompt/tool tuning. If tests must be repaired after seeing outputs, version the benchmark and disclose changes.
- When several models fail the same item, inspect for shared task/environment/verifier defects; when one repeatedly fails differently, compare matched traces with successful models. Treat provider, packaging and harness changes as experimental interventions.
- Measure factual effects of fixes by replay on identical frozen outputs if possible (grader-only change); environment/interface changes usually require new trajectories on the same instances. Separate and report both.

## Repeated trials and reliability

Distinguish task (test instance), trial (attempt), and grader (scoring logic). Grade the realized output/state; save per-assertion results and raw evidence. When repeated trials are affordable, specify the count and success predicate in advance.

- Average first-attempt success across tasks when a single attempt is the intended deployment setting.
- Use pass@k (at least one correct attempt) for best-of-k feasibility, and pass^k (all k attempts correct) for consistency. Never present oracle selection among k attempts as deployed performance unless a real selector is evaluated.
- Assuming independently identically distributed trials for a fixed task with success probability p, the corresponding probabilities are 1-(1-p)^k and p^k. Do not plug aggregate task accuracy into these nonlinear expressions: task difficulty varies.
- With n exchangeable trials on one task and c successes, for k <= n estimate any-success as 1 - C(n-c,k)/C(n,k), and all-success as C(c,k)/C(n,k); C(a,k)=0 for a<k. Average task estimates over the intended distribution. Alternatively use directly observed independent groups of k attempts. Report n, k, intervals, and any shared-environment dependence. Separate infrastructure retries from scored agent attempts.

For public release, benchmark reuse and correction records, also read [reuse-and-release.md](reuse-and-release.md).

## Maintain the evaluation

On each substantive agent, prompt, tool or harness change, run a small stable regression suite; reserve more expensive capability tests for milestones. Sample successful, unsuccessful and ambiguous traces, compare against the actual artifact and grade, classify failure causes, and turn confirmed defects into regression cases. Check ceiling/floor effects and score separation by task slice: a saturated suite can still catch regressions, but cannot distinguish further capability improvements. Add harder versioned tasks rather than quietly redefining success. Assign clear suite ownership, keep task contribution easy for domain experts, and supplement automatic results with targeted human review or monitored real-world outcomes where available.

These engineering recommendations draw on Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, and Jiri De Jonghe, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (Anthropic, 2026-01-09). The statistical estimators, separation of development/held-out data, and release controls are additional operational guidance.

## Audit report format

1. Scope (what was inspected/executed, what was unavailable).
2. Measurement contract / intended claim.
3. Prioritized findings table: ID/check | severity | status | artifact/path/line | failure mechanism | observed or estimated score impact | recommended fix | verification/regression.
4. Checklist coverage by applicable check: PASS/FAIL/PARTIAL/UNKNOWN/N/A; evidence and rationale.
5. Probe results table: sample IDs, configuration, expected vs actual, count/denominator, artifact paths.
6. Go/no-go and smallest next experiments; list blockers, limitations and cost-sensitive follow-up.

Severity:
- Critical: confirmed leakage, evaluator modification, systemic false credit/failure, broken task setup, invalid primary claim.
- High: likely or measured material bias, missing oracle/observability for a significant slice, uncontrolled comparison.
- Medium: limited localized defect or meaningful uncertainty/reporting gap.
- Low: minor maintenance/documentation improvement unlikely to change conclusions.
Assign severity based on evidence and claim impact; uncertainty is not proof. Mark an unresolved critical suspicion as a blocking test rather than declaring it confirmed.

## Example: multimodal geometry/IFC hazard evaluation

If auditing a benchmark of yes/no hazard labels for homes, examine the model-visible IFC and rendered screenshots, object names, room names, properties, filenames, metadata and tool payloads for label-dependent fields. Blinding must preserve the semantic/geometric information legitimately needed to answer. Verify each question is answerable from permitted observations, with expert or reference witness; classify genuinely unobservable labels separately using a predeclared policy. Do not conflate ground-truth annotation of a home with observability in an exported IFC.

Test every supported tool (including image delivery and labeled/unlabeled views), use the structured submission interface, and verify mapping of task IDs to labels and question IDs. Test empty/no-call, all-yes/all-no, random, question-only and allowed metadata-only controls. Compare a representative audit slice for each hazard and home type, with both labels where possible. If a model struggles with a tool schema, compare simplified vs original interface on identical tasks and budgets; treat differing success as a system/interface result, not isolated model ability. Report tool failures, answer coverage, classification scores, throughput and uncertainty at home level. These are examples, not assumptions about the user's current implementation.
