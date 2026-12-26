# Agentic Evals

A practical, installable skill for designing, validating, auditing, publishing, and maintaining agentic AI evaluations.

Build a benchmark that measures what you intend—not simply one that produces a score.

## What it helps you do

| Stage | Workflow |
| --- | --- |
| **Design** | Specify the capability, task distribution, environment, tools, success criteria and scope of the claim. |
| **Build** | Reuse existing infrastructure, validate reference solutions, and define a small development suite. |
| **Audit** | Apply the 43-point Agentic Benchmark Checklist (ABC); find shortcuts, leakage, broken tasks, weak graders and confounds. |
| **Evaluate** | Run controlled pilots, inspect traces, compare models fairly, and quantify first-attempt performance and reliability. |
| **Maintain** | Separate regression and capability tests, investigate failures, and detect saturation. |
| **Publish** | Share reproducible evidence, protect active test items, and document corrections and limitations. |

The skill separates task validity, outcome validity, and reporting. It prioritizes evidence and minimal decisive experiments over large, costly runs.

## Install

Clone the repository into your agent's configured skills directory. Keep the local folder named `agentic-eval-audit` to match the skill identifier:

```bash
git clone https://github.com/Wafik20/agentic-evals.git \
  /path/to/skills/agentic-eval-audit
```

Alternatively, download the repository as a ZIP, extract it, and move the folder containing `SKILL.md` into your agent's skills directory. There are no runtime dependencies. If your agent does not support skills, give it `SKILL.md` and the relevant references as context.

## Example prompts

**Design an evaluation**

> Use the agentic-eval-audit skill to design a benchmark for my tool-using agent. Define the claims, tasks, reference solutions, graders, controls, and pilot plan.

**Audit an existing evaluation**

> Use the agentic-eval-audit skill to inspect my evaluation implementation. Identify evidence-backed validity issues and propose the smallest tests needed to confirm them. Do not launch a full evaluation yet.

**Review a benchmark for publication**

> Use the agentic-eval-audit skill to check reproducibility, compare models fairly, and propose a release and maintenance plan.

## Structure

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Primary workflow and principles |
| [references/abc-checks.md](references/abc-checks.md) | Operationalized 43-item ABC checklist |
| [references/protocol.md](references/protocol.md) | Grader design, trial metrics, regression tests, audit templates |
| [references/reuse-and-release.md](references/reuse-and-release.md) | Benchmark adaptation, claim-to-evidence mapping, selective disclosure and correction records |
| [agents/openai.yaml](agents/openai.yaml) | Optional agent interface metadata |

## Foundations

The skill synthesizes three complementary sources:

1. **Zhu et al. (2025),** [Establishing Best Practices for Building Rigorous Agentic Benchmarks](https://arxiv.org/abs/2507.02825). Academic foundations: task validity, outcome validity, benchmark reporting and the [official ABC checklist](https://uiuc-kang-lab.github.io/agentic-benchmarks/assets/checklist.pdf).
2. **Grace, Hadfield, Olivares and De Jonghe (Anthropic, 2026),** [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents). Practical grader design, capability/regression suites, trace review and repeated-trial reliability.
3. **Ghosh, Burtenshaw and Solaiman (Hugging Face, 2026),** [How to build and maintain an agentic evaluation](https://huggingface.co/blog/agentic-evals). Benchmark reuse, controlled adaptation, reproducible comparison, independent review, strategic openness and correction history.

This is an independent operational synthesis, not an official implementation or endorsement by the source authors. Its templates, statistical procedures, and test recommendations extend the source guidance. Using the skill is not a certification of scientific validity.

## License

The original skill material is distributed under the [MIT License](LICENSE). The referenced publications remain subject to their respective licenses.
