<p><sub>AI SAFETY · EVALUATION · RESEARCH ENGINEERING</sub></p>

# Aparajeet Shadangi

**I build tools and experiments for testing what we can trust about machine learning.**

I'm an independent researcher and the founder of **Phason Labs**, based in Bhubaneswar, India. My focus is AI safety research through reliable evaluation: testing whether metrics add useful information, finding where calibration breaks under distribution shift, and turning model and software failures into reproducible experiments.

My work spans Python/PyTorch tooling, statistical validation, and scientific computing. I'm interested in research and research engineering opportunities in AI safety, model evaluation, and ML reliability.

[Research portfolio](https://aparajeets.github.io/) · [Email](mailto:aparajeet.shadangi@proton.me) · [All repositories](https://github.com/AparajeetS?tab=repositories)

---

## Start here

### 01 / Evaluation you can interrogate

**[Marginal Baseline Evaluation](https://github.com/AparajeetS/marginal-baseline-eval)**

Does an ML metric tell us something useful beyond model family, training configuration, or other cheap baselines? MBE provides an installable audit package, CLI, experiment protocols, and evidence records for investigating that question. The research program tests calibration, transfer across environments, and when to abstain from recommending a metric.

**Status:** usable audit software; the broader estimator remains under validation. A proposed study of automated jailbreak and harmfulness judges is specified, with safety evidence still pending.

[Evidence](https://github.com/AparajeetS/marginal-baseline-eval/blob/master/SUPPORTING_EVIDENCE.md) · [Reproduction](https://github.com/AparajeetS/marginal-baseline-eval/blob/master/REPRODUCIBILITY.md) · [Safety study](https://github.com/AparajeetS/marginal-baseline-eval/blob/master/docs/SAFETY_STUDY_FEASIBILITY_MEMO.md)

### 02 / Claims turned into executable checks

**[Phason Evidence Audits](https://github.com/AparajeetS/phason-evidence-audits)**

Seven independent audits covering baseline reconstruction, federated optimization, conformal prediction, calibration under shift, numerical optimization, GPT-2 KV caching, and PEFT adapter state. Each audit connects a specific question to its protocol, recorded evidence, and limitations.

**Upstream contribution:** my [GPT-2 KV-cache fix](https://github.com/rasbt/LLMs-from-scratch/pull/1048) was merged into Sebastian Raschka's *LLMs-from-scratch*. It addresses the model/generator interface, cache activation, causal masking, and inference-state isolation, with deterministic regression tests.

[Audit index](https://github.com/AparajeetS/phason-evidence-audits#audit-index) · [KV-cache investigation](https://github.com/AparajeetS/phason-evidence-audits/tree/main/audits/PEA-006-llms-kv-cache)

### 03 / Visibility into training failures

**[Traintools](https://github.com/AparajeetS/Traintools)**

PyTorch diagnostics for gradient health, gradient noise scale, plasticity, data quality, example dynamics, and early stopping. Includes Python APIs, a JSON CLI, Hugging Face integration, and an optional local MCP server for coding agents.

**Status:** alpha tooling. Diagnostic thresholds are training signals that need interpretation in context.

[Package](https://pypi.org/project/traintools/) · [Usage and examples](https://github.com/AparajeetS/Traintools#quick-start)

## Research approach

The question connecting my projects is: **what evidence would justify trusting this result, and what would make us withdraw that trust?**

- **Test against simple baselines.** Separate useful incremental information from proxies and confounding.
- **Design for failure detection.** Use negative controls, held-out evaluations, and explicit checks under distribution shift.
- **Make evidence inspectable.** Publish executable protocols, provenance, recorded artifacts, and reproduction instructions.
- **Keep claims scoped.** Distinguish a working implementation, a synthetic result, and evidence that transfers to a new setting.

## More projects

My scientific computing projects explore uncertainty, inverse problems, and reproducible numerical research. The index below completes the public repository list alongside the three featured projects above.

| Project | Focus |
| :--- | :--- |
| **[Mineral World Model](https://github.com/AparajeetS/Mineral-World-Model)** | 3D mineral-system simulation and inference using geophysical data, a neural inverse model, and Bayesian parameter inference. Includes spatial validation and explicit synthetic-to-real transfer tests. |
| **[fσ8 Growth Consistency](https://github.com/AparajeetS/fsigma8-growth-consistency)** | Reusable cosmological growth-rate benchmark with data provenance, covariance accounting, optimization, MCMC/bootstrap diagnostics, and reproduction checks. |
| **[CDC-GeoK1 Research](https://github.com/AparajeetS/CDC-GeoK1-research)** | Public research dossier for a geometric cosmology candidate under validation: evidence ledger, scientific limitations, and selected reproducibility checks. |
| **[CDC](https://github.com/AparajeetS/CDC)** | Numerical solvers, support data, and reproducibility utilities for the CDC Paper II draft. |
| **[Phason Labs](https://github.com/AparajeetS/phason-labs)** | Research website source and a frozen synthetic benchmark of training diagnostics, with protocols, run-level data, and a correction log. |
| **[ICARUS](https://github.com/AparajeetS/Icarus)** | Exam practice tool with LaTeX/PDF import, timed tests, grading, detailed reports, and source-linked study cards. [Try it](https://aparajeets.github.io/Icarus/). |
| **[Research portfolio website](https://github.com/AparajeetS/aparajeets.github.io)** | Source for my personal research portfolio. [Visit](https://aparajeets.github.io/). |
| **[LLMs-from-scratch — contribution fork](https://github.com/AparajeetS/LLMs-from-scratch)** | Fork of Sebastian Raschka's educational project, used for my upstream GPT-2 KV-cache contribution. |

---

**Research conversations, replication attempts, and technical criticism are welcome.**

[Get in touch](mailto:aparajeet.shadangi@proton.me) about AI safety research, evaluation methodology, or research engineering.
