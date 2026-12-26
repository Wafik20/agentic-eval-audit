# Agentic Eval Audit

An installable agent skill for designing, auditing, and stress-testing agentic AI benchmarks. Turn evaluation methodology into concrete checks, controlled experiments, and evidence-backed findings.

## Why?

A high benchmark score is meaningful only if the task measures the intended capability, the grader recognizes genuine success, and the reported result supports the scientific claim.

This skill operationalizes the **Agentic Benchmark Checklist (ABC)** and incorporates Anthropic's practical agent evaluation guidance, organized around three review dimensions:

- **Task validity** — check solvability, shortcuts, tool reliability, isolation, and ground truth.
- **Outcome validity** — challenge graders with valid alternatives, wrong answers, trivial baselines, and adversarial fixtures.
- **Benchmark reporting** — check reproducibility, controlled comparisons, uncertainty, and the scope of claims.

## Install

Clone the repository into your agent's configured skills directory (replace the path with the correct location for your agent):

```bash
git clone https://github.com/Wafik20/agentic-eval-audit.git \
  /path/to/skills/agentic-eval-audit
```

Alternatively, download the repository as a ZIP, extract it and move the resulting directory containing `SKILL.md` into your agent's skill directory. No runtime dependencies are required.

For an agent without skill support, provide `SKILL.md` together with the two Markdown references as task context.

## Usage

Invoke `agentic-eval-audit` with a concrete task, for example:

> Use the agentic-eval-audit skill to audit our evaluation harness. Inspect the actual code, tools, grader, annotations, and traces. Identify threats to validity and propose the smallest experiments that can confirm or refute them. Don't run the full benchmark yet.

Other uses:

- Design a new benchmark and define pre-run acceptance criteria.
- Investigate suspiciously high or low scores.
- Compare models on matched tasks while controlling for agent scaffolds and tools.
- Review a paper's claims against its experimental evidence.

The skill distinguishes confirmed problems from hypotheses and unverified checks. It encourages regression tests and minimal experiments before expensive evaluation runs. It also covers capability versus regression suites, end-state grading, trace review, repeated trials (pass@k and pass^k), and saturation.

## Structure

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Primary workflow and evaluation principles |
| [references/abc-checks.md](references/abc-checks.md) | Operationalized 43-item ABC checklist |
| [references/protocol.md](references/protocol.md) | Test plan, audit report template, and worked domain example |
| [agents/openai.yaml](agents/openai.yaml) | Optional agent interface metadata |

## Source and attribution

Based on Zhu et al., *Establishing Best Practices for Building Rigorous Agentic Benchmarks* (2025), [arXiv:2507.02825](https://arxiv.org/abs/2507.02825).

- [Original paper](https://arxiv.org/abs/2507.02825)
- [Official ABC project](https://uiuc-kang-lab.github.io/agentic-benchmarks/)
- [Official checklist](https://uiuc-kang-lab.github.io/agentic-benchmarks/assets/checklist.pdf)

The eval lifecycle guidance also draws on Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, and Jiri De Jonghe, [*Demystifying evals for AI agents*](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (Anthropic, January 2026).

This is an independent adaptation, not an official implementation or endorsement by either source's authors. The validation protocols, negative controls, audit templates, statistical estimators, and examples are practical extensions. The skill is a guide, not a certification of benchmark validity.

## License

The original skill material in this repository is provided under the [MIT License](LICENSE). The cited paper, official checklist, and article remain subject to their own licenses.
