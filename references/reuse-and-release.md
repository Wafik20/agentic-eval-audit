# Benchmark reuse, diagnosis, and release

Use this reference when building from an existing benchmark, designing a new dataset, publishing results, or repairing a released evaluation. It adapts the practical workflow and transparency guidance from Avijit Ghosh, Ben Burtenshaw, and Irene Solaiman, [How to build and maintain an agentic evaluation](https://huggingface.co/blog/agentic-evals), Hugging Face, 2026-11-23. Combine it with the ABC validity checks rather than treating it as a substitute.

## Adapt a benchmark with a controlled baseline

1. Define the claim narrowly. Map subskills to task evidence and assertions; list capabilities not exercised.
2. Find a reusable task format, environment, agent harness, evaluator, reference solution or verifier. Inspect license, assumptions, resource needs, and current validity.
3. Execute the original reference solution and a few unchanged agent trials. Record versions, configuration and outcomes; resolve broken setup before interpreting scores.
4. Adapt examples, instructions, environment and evaluator coherently. When using synthetic data, derive independent ground truth from generation parameters and validate realism and observability with experts. Make units, output schema, tolerances or other success criteria explicit without disclosing answers.
5. Gate expansion on reference solutions, no-op controls, intentionally incomplete plausible outputs, wrong answers, and valid alternative solutions. A no-op should not pass where the task requires action; legitimate non-action must be distinguished from accidental default state. A valid shortcut is not a flaw unless it bypasses a capability claimed by the evaluation.
6. Review chronological traces and final artifacts; separate early termination, missing prerequisites, data parsing, tool failure, genuine task failure, and grading problems. Pin or preinstall prerequisites when their acquisition is not part of the capability. Compare the same tasks and model settings before and after changing prerequisites.
7. Report repeated-trial behavior and task-clustered uncertainty using the protocol reference. Specify which data were used for development versus independent evaluation.
8. Compare models on the same instances; investigate shared failures before making model-specific claims. Pin provider, model revision, precision, context limits, scaffold and budgets where controllable. Do not infer equivalence from the model name alone.

Prefer reuse over incompatible new infrastructure, but never inherit claims, labels or verifier validity without evidence.

## Claim-to-evidence worksheet

For each claimed skill record:

| Claim component | Observable evidence | Task coverage | Grader assertion | Missing/ambiguous cases |
|---|---|---|---|---|
| [Subskill] | [Artifact or state] | [Task IDs or slice] | [Check ID and tolerance] | [Untested scenario] |

For example, a synthetic geometry evaluation measuring hazard recognition cannot establish general clinical assessment expertise just by scoring yes/no predictions. Test observable geometry, ambiguous cases and legitimately absent hazards; explicitly exclude unsupported broader abilities.

## Selective disclosure and release

Plan access at the artifact level, not only at the benchmark level. Obtain authorization before publishing any restricted material. Review traces for sensitive content and held-out answers; release only approved public portions.

| Artifact | Standard shareable evidence | If restricted |
|---|---|---|
| Tasks/data | Public development examples, sampling/generation method, licenses, dataset version | Keep live evaluation items/answers gated; specify review route and refresh criteria. |
| Environment | Build instructions, pinned dependencies, synthetic fixtures | Safe substitute and documented differences. |
| Agent scaffold/tools | Source/revision, interfaces, permissions, execution budgets | Document contract; enable authorized inspection where possible. |
| Runs/traces | Representative successes and failures, per-attempt grades, reproducibility manifest | Redact or provide controlled case review. |
| Reference solutions/verifier | Public examples, assertions, tolerances and test fixtures | Authorized domain experts inspect protected cases and answer keys. |
| Evaluation runner | Orchestration, model/provider settings, aggregation script | Preserve restricted configuration privately; publish safe equivalent. |
| Results/claims | Counts, uncertainty, costs, exclusions, limitations and linked evidence | Safe summaries with explicit restrictions. |
| Corrections | Versioned defect record, affected results, changes and comparability | Do not expose protected items; still identify affected versions and report impact. |

On a Hugging Face publication, choose dataset cards for task documentation, linked datasets for reviewed traces, and reproducibility manifests or source links for the remaining infrastructure. Do not mandate a specific hosting service.

## Correction record

Maintain one entry per material flaw: affected version/task slice; failed assumption; discovery method; evidence/reproducer; correction and regression test; estimated or measured impact; which old scores remain comparable; required reruns; published replacement version. Distinguish a new evaluation condition from a grader-only correction.

Provide an issue-reporting route and a process for independent expert review of disputed items. Do not conflate memorization risk (contamination) with lack of score headroom (saturation). Retire or refresh saturated capability tasks without destroying reproducible historical evidence; reuse mature tasks as regression tests.

The claim matrix, correction record and release table are operational templates, not mandatory formats from the source.
