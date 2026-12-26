---
name: agentic-eval-audit
description: Design, validate, audit, debug, publish, and maintain agentic AI evaluations and benchmarks. Use for task and grader design, benchmark reuse, tool-using and multimodal agents, harness reviews, leakage, model comparison, regression suites, pilot planning, scientific claims, reproducibility, and benchmark releases or corrections.
---

# Agentic Evals

Treat an evaluation as a measurement instrument, not merely a dataset and a score. Based on Zhu et al., *Establishing Best Practices for Building Rigorous Agentic Benchmarks*, arXiv:2507.02825v5, §§3–5. For the complete operationalized checklist, read [references/abc-checks.md](references/abc-checks.md). For practical experiments and deliverables, read [references/protocol.md](references/protocol.md), which integrates practical guidance from Anthropic and Hugging Face. For adapting existing benchmarks, releasing artifacts and managing corrections, read [references/reuse-and-release.md](references/reuse-and-release.md).

## Core model

Distinguish three links:
- **Target capability → genuine task success (task validity):** Can a capable agent solve the task using only its permitted observations and actions? Can an agent lacking the capability succeed through a shortcut?
- **Genuine task success → measured success (outcome validity):** Does the evaluator accept valid outcomes and reject wrong, partial, or deceptive ones?
- **Measured success → research claim (reporting):** Does the score justify the specific inference about model, scaffold, tools, or whole system?

Investigate each link in both directions. A high score is not proof of the capability; a low score is not proof of its absence. Task and grader flaws can coexist or cancel.

## 1. Establish the measurement contract

Identify whether the user wants a design, an audit, a debugging investigation, or a publication/release review. In all cases:
1. State the capability and unit of evaluation, task distribution, target population, environment, visible inputs and tools, permitted actions, success predicate, acceptable alternative solutions, exclusions, and claim scope. Distinguish capability from interface-following and operational reliability.
2. Inspect concrete artifacts: dataset/splits and labels, task prompt, tool schemas and actual responses, state/reset logic, harness, termination/retries, grader/parser, configs, raw outputs and execution traces, aggregation and reporting. Locate the actual code path, not only docs. Ask for missing artifacts only when they cannot be obtained from the workspace.
3. Map agent-visible vs evaluator-private information and write permissions. Trace data from source through transformations, tools, output submission and final score.
4. Decompose the intended claim into testable subskills; map each to task evidence and grader assertions, and list what remains outside scope.
5. Select all applicable ABC checks by outcome type; do not assume every check applies. Keep an explicit distinction between reported evidence, observed behavior, hypothesis, and untested claim.

## 2. Build and maintain meaningful evals

- Where a suitable benchmark exists, reuse its task format, runner and tools before writing new infrastructure. Run its oracle and a recorded baseline unchanged, then adapt data, instructions and verifier together. Revalidate the adapted task.
- Start with a small development suite drawn from real failures and manual checks; define required behaviors before implementation. Keep a separate held-out research set.
- Separate capability-discovery tasks (room for improvement) from regression tasks (established performance to protect). Cover both when to act and when not to act; match the target distribution or report per-slice results.
- Prefer deterministic checks of deliverables or final state; use calibrated model judges for genuinely subjective dimensions and targeted human adjudication. Check that each grading assertion is implied by the task instructions. Use declared partial credit only when meaningful, and retain strict success as a separate metric.
- Review sampled traces and corresponding grades, including surprising passes and representative failures. Treat uniformly failing tasks as potential defects, not automatic evidence of incapability. Allow different valid solution paths.
- Repeat trials where stochasticity affects claims. Choose first-attempt, any-success, or all-success metrics according to whether one solution or consistent reliability matters. Monitor saturation; version new, harder capability tasks separately from stable regression tasks.

See the grader-selection, trial-metrics and maintenance guidance in [references/protocol.md](references/protocol.md).

## 3. Audit or design for falsifiability

Use the linked checklist for coverage. Prioritize high-impact checks and generate concrete probes tied to failure mechanisms:
- Demonstrate solvability with a trusted reference trajectory, executable oracle, or qualified human under the same observation and action constraints. Do not let the oracle use private labels to establish observability. Separately test the scorer with known correct and incorrect submissions.
- Run negative controls: no-op/empty response, random, majority or constant answer, all options, contradictory answer, prompt-only/no-tool baseline, and permitted metadata-only baseline as appropriate. Compare each on identical tasks. Check if high performance needs the intended capability.
- Look for ground-truth leakage (identifiers, filenames, metadata, tool error text, example prompts, rendered labels, raw files, caches, cross-run state). Verify actual read/write boundaries and inspect actual agent-visible payloads. Use only authorized local test environments.
- Check that correct alternatives, units, formatting, null/unknown, and partial completion are handled as intended. Try malformed, adversarial, or incomplete outputs. For tool or state tasks, verify side effects and unintended mutations.
- Distinguish model-caused failures (invalid calls, reasoning, refusal, budget exhaustion) from infrastructure failures (outage, broken fixture, missing image, incorrect tool transport) using controlled replays. Predefine how each contributes to scores, coverage, and retries. Do not silently drop failed tasks or treat all errors as model failures.
- Validate comparability: matched task IDs/splits, frozen scoring, environment, interface, token/time/tool budgets, retry policy, model version, inference provider, precision/quantization, context limit and sampling settings. Document any differences and avoid attributing system differences to the model alone.

## 4. Gate expensive evaluation

Run the smallest decisive experiments first. In a new design, implement the grader tests and oracle before scaling the agent runs. In an audit, preserve original runs/configs, inspect and replay existing outputs first, and avoid changes or costly full runs without approval.

Use this staged sequence as an adaptable recommendation (not an exact requirement of the paper):
1. Score synthetic positive/negative fixtures. Test state reset and isolation, one call per tool, including image delivery to the model where relevant.
2. Run an end-to-end smoke task plus a deliberately invalid task/response. Record reproducible commands and raw outputs.
3. Pilot a stratified subset covering positives/negatives, hard/easy instances, edge cases, and required modalities/tools; compare oracle and trivial baselines. Inspect anomalous successes/failures.
4. Fix confirmed issues minimally, add a regression that fails before and passes after, and repeat earlier gates. Freeze task, environment and grader versions before held-out/full execution.
5. Quantify score sensitivity using the same saved outputs under old/new grading when possible; separate changes requiring fresh trajectories. Never present before/after scores on different tasks as a controlled comparison.

Do not require arbitrary tool-call counts, hidden reasoning transcripts, or a preferred trajectory unless explicitly part of the capability. Test evidence access through observable behavior and controlled ablations instead. Do not add domain-specific hints solely to boost benchmark scores.

## 5. Produce actionable results

Deliver an evidence-led audit (or design spec plus test plan) using [references/protocol.md](references/protocol.md). For each important finding record the violated check, severity, exact evidence location, failure mode and direction of bias, minimal reproducer, proposed fix, and regression test. Label unknown checks as unverified, not passed. Report confirmed vs suspected vs not applicable separately. Do not average away serious leaks, broken graders or unsolvable tasks.

State whether the evaluation is ready for a pilot, ready for a full run, or blocked; explain the decision and remaining evidence. Report uncertainty, sample counts and denominators, failure/coverage rates, task-level results, and suitable baselines. Do not fabricate test outcomes or claim an audit of data/code not inspected.

## 6. Release and maintain evidence

Expose runnable infrastructure, representative development tasks, grading rules and reviewed traces wherever authorized. Protect live held-out items and answers, secrets and restricted content; arrange a controlled review path for protected evidence. Track provenance, licenses, versions, known defects and correction history. Specify when corrections invalidate prior scores, and publish paired re-evaluation where feasible. Treat contamination and saturation as separate problems; refresh tasks based on evidence, not secrecy alone. See [references/reuse-and-release.md](references/reuse-and-release.md).

## Source boundary

The ABC checklist and three-part validity structure come from the cited paper and its official checklist PDF. The lifecycle and grader-selection guidance also draws on [Anthropic’s engineering article](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) and [Hugging Face’s evaluation-building guide](https://huggingface.co/blog/agentic-evals). The concrete probes, staged gates, reporting templates and statistical procedures are our operational extensions, not prescribed requirements of the sources. The paper's benchmark sample and historical findings are not exhaustive or evidence about a current implementation.
