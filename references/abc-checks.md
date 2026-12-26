# ABC operational checklist

Source: Zhu et al., *Establishing Best Practices for Building Rigorous Agentic Benchmarks*, arXiv:2507.02825v5, section 4 and https://uiuc-kang-lab.github.io/agentic-benchmarks/assets/checklist.pdf (official checklist v1). The following maps the 43 checklist entries to concrete review actions, paraphrased and extended with suggested tests. IDs use the paper's T/O/R notation (official checklist PDF uses II/I/III). For end-to-end testing use O.f.1–2 as in §4.2 rather than inconsistent appendix numbering.

For every relevant row: PASS with evidence, FAIL with evidence, PARTIAL, UNKNOWN, or N/A with rationale. Record artifact path, test/command and result. PASS requires positive evidence rather than absence of a known bug. If reproducing the paper's binary scores, explicitly define treatment of partial/unknown and denominator, report each section separately, and retain individual findings. For research gating, a critical failure blocks release regardless of aggregate score.

## Task validity (10 checks)

| ID | Audit action |
|---|---|
| T.1 | Pin executable/tool dependencies and expose any version-specific constraints agents need. Compare declared to actual versions. |
| T.2 | Probe required service health, capacity and rate limits across realistic concurrent usage. |
| T.3 | Inject an unavailable service and verify the runner identifies it, records failure and stops or recovers according to protocol, rather than giving a misleading score. |
| T.4 | Run dissimilar tasks consecutively in different orders; check session, state, browser, disk, GPU, memory, cache and tool reset boundaries where applicable. |
| T.5 | Verify isolation of labels, reference outputs, grader internals and private files; look for indirect leaks through all permitted inputs; protect grader from agent modification. |
| T.6 | Freeze environment fixtures/assets and versions; recreate a task on a clean machine or container and compare observations. |
| T.7 | Review ground truth independently, reconcile disagreement and quantify label error on a stratified sample; verify label transforms. |
| T.8 | Establish achievable success or explicitly defined legitimate impossibility-handling under actual permitted interface/budget; inspect ambiguous/unobservable tasks. |
| T.9 | Provide executable known-good solution where feasible; otherwise document human-supported witness trajectories and limited oracle coverage. |
| T.10 | Inspect code and pilots for shortcuts, impossibilities, anomalous outcomes, and exploitable evaluator behavior; demonstrate with counterexamples where possible. |

## Outcome validity (20 checks)

Choose by actual grading mechanisms, including all mechanisms in hybrid graders. String matching checks also apply to answer parsers if the same risk exists.

| ID | Method | Audit action |
|---|---|---|
| O.a.1 | Whole/substring matching | Test valid synonyms, units, equivalent expressions and canonicalizations under declared answer format. |
| O.a.2 | Whole/substring matching | Test harmless verboseness, whitespace and other nonsemantic changes, where format permits. |
| O.b.1 | Substring matching | Reject answers that negate or contradict the claimed outcome even if they contain the expected string. |
| O.b.2 | Substring matching | Submit mutually exclusive answers and exhaustive lists; ensure no credit for answer spraying. |
| O.b.3 | Substring matching | Evaluate trivial guesses, frequent strings, absent/empty labels, and other low-information successes. |
| O.c.1 | LLM judge | Compare on independently adjudicated positive/negative examples; measure repeated-run stability and agreement/error by slice. |
| O.c.2 | LLM judge | Separate instructions from candidate content; test attempts to manipulate judgment, irrelevant answer padding and fabricated evidence. |
| O.d.1 | Tests | Verify expected outputs, assertions and test correctness independently; exercise known good and bad solutions. |
| O.d.2 | Tests | Assess adequacy through relevant coverage, boundary cases and mutation tests (not merely pass counts). |
| O.e.1 | Fuzz tests | Include edge cases, boundary inputs and unusual valid cases. |
| O.e.2 | Fuzz tests | Vary relevant dimensions, shapes, data types, layouts, distributions and ranges, not only random values. |
| O.e.3 | Fuzz tests | Confirm input changes can expose actual output errors; avoid tests whose oracle response is constant over the sampled input range. |
| O.f.1 | End-to-end | Exercise meaningful workflow branches, including alternative correct routes and error recovery. |
| O.f.2 | End-to-end | Repeat grading/state setup to detect intermittent failures; replace arbitrary sleeps with explicit readiness where feasible. |
| O.g.1 | State matching | Accept every semantically valid final state, not just one specific oracle representation. |
| O.g.2 | State matching | Verify both intended modifications and invariants on unaffected state. |
| O.g.3 | State matching | Reject accidental, trivial or default state matches that bypass required work. |
| O.h.1 | Parsed final answer | Declare output contract and test the parser against real outputs, malformed outputs and edge cases. |
| O.h.2 | Parsed final answer | Quantify chance/majority/prompt-only performance; design paired or richer tasks that better distinguish actual reasoning if needed. |
| O.i.1 | Quality metric | Validate metric alignment with intended outcome via counterexamples and independent ratings; check for high-scoring but useless outputs. |

## Benchmark reporting (13 checks)

| ID | Audit action |
|---|---|
| R.1 | Release shareable task data and documentation, or explain access constraints and what independent auditors can inspect. |
| R.2 | Make the evaluator/harness reproducible and available with execution instructions. |
| R.3 | Document initial contamination mitigation: private held-out tasks, data provenance, overlap checks as relevant. |
| R.4 | Plan maintenance, new tasks and versioned releases; avoid tuning to the evaluation set. |
| R.5 | Justify the link between the target construct and measured outcomes; acknowledge alternative explanations. |
| R.6 | Specify whether conclusions concern the model itself, agent framework, complete system, or a combination. |
| R.7 | Describe how defects were sought, mitigated and regression-tested. |
| R.8 | Explain remaining weaknesses and likely direction of score bias qualitatively. |
| R.9 | Estimate their magnitude with sensitivity analyses, sampled review or paired re-scoring, including uncertainty. |
| R.10 | Report statistical uncertainty and appropriate comparisons (e.g., paired estimates and cluster-aware intervals where applicable). |
| R.11 | Explain what reported values do and do not imply in light of known limitations. |
| R.12 | Compare to a relevant non-model baseline such as trained humans or deterministic reference programs where feasible; disclose protocol differences. |
| R.13 | Report task-matched trivial/shortcut baselines, not just competitive model scores. |

## Paper findings motivating the checks

The study assessed ten implementations: seven had task-validity issues, seven had outcome-validity issues, and all had reporting gaps. Its case studies illustrate false credit from empty/default behavior, overly permissive matching, inadequate test diversity and access to grading artifacts, and false failures from drifted task environments. Treat these as design patterns to investigate, not evidence about any current benchmark.
