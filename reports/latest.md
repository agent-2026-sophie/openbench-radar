# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-07 21:28 UTC** · 63 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **63** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 61 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers — Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularie
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 129 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction — Existing evaluations of computer-use agents (CUAs) largely rely on predefined benchmark tasks and end-to-end success metrics, offering limit
- [arxiv] JHealthBench-L: Clinician-Reviewed Localization of HealthBench for Rubric-Based Medical LLM Evaluation in Japan — Rubric-based benchmarks such as HealthBench evaluate large language models (LLMs) on open-ended health consultations using case-specific phy
- [arxiv] CausalNarrative: Benchmarking Counterfactual Reasoning in Large Language Models with Corresponding Rules and Narratives — Counterfactual reasoning in natural narratives requires large language models (LLMs) to identify causal mechanisms and judge whether the evi
- [arxiv] AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling — The multi-satellite Earth observation scheduling problem (MSEOSP) requires maximizing observation reward under coupled time-window, attitude

## Findings by Source

### Arxiv (61)

- **[PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers](https://arxiv.org/abs/2612.06258v1)** _(score 15.233 · 2026-12-03 · Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis…)_
  Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in wh
- **[When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction](https://arxiv.org/abs/2612.07780v1)** _(score 12.3 · 2026-12-04 · Satwik Ram Kodandaram, Monalika Padma Reddy, Xiaojun Bi…)_
  Existing evaluations of computer-use agents (CUAs) largely rely on predefined benchmark tasks and end-to-end success metrics, offering limited insight into everyday use. They seldom consider accessibility, leaving it unclear how effectively CUAs support blind screen-reader users
- **[JHealthBench-L: Clinician-Reviewed Localization of HealthBench for Rubric-Based Medical LLM Evaluation in Japan](https://arxiv.org/abs/2611.34024v1)** _(score 11.2 · 2026-11-25 · Shohei Hisada, Keisuke Orimo, Kenji Igarashi…)_
  Rubric-based benchmarks such as HealthBench evaluate large language models (LLMs) on open-ended health consultations using case-specific physician criteria, many of which presuppose the healthcare institutions, medications, and care pathways of their source region. Under machine
- **[CausalNarrative: Benchmarking Counterfactual Reasoning in Large Language Models with Corresponding Rules and Narratives](https://arxiv.org/abs/2612.07472v1)** _(score 10.3 · 2026-12-04 · Bowen Deng, Jingyu Yang, Daifeng Li)_
  Counterfactual reasoning in natural narratives requires large language models (LLMs) to identify causal mechanisms and judge whether the evidence determines a counterfactual outcome. Existing benchmarks cover diverse causal tasks and representations, but it remains unclear how ex
- **[AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling](https://arxiv.org/abs/2612.07180v1)** _(score 10.3 · 2026-12-04 · Yu Yan, Ran Sun, Chengxi Zhang…)_
  The multi-satellite Earth observation scheduling problem (MSEOSP) requires maximizing observation reward under coupled time-window, attitude slewing, and dynamic resource constraints. However, traditional solvers need manual tuning, while direct prompting, function-level evolutio
- **[MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents](https://arxiv.org/abs/2612.07271v1)** _(score 10.3 · 2026-12-04 · Gongjie Zhang, Lanting Zeng, Hang-Yu Fan…)_
  Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for deployment, yet comprehensive e
- **[DSArena: Evaluating LLMs as Data Science Agents through Human Preferences](https://arxiv.org/abs/2611.36888v1)** _(score 9.833 · 2026-11-27 · Maojun Sun, Jian Huang, Ruijian Han…)_
  Large language model (LLM)-based data science agents show strong potential for automating end-to-end analytical workflows, yet evaluating their performance remains challenging because real-world problems are open-ended and rarely have a single correct solution. Existing benchmark
- **[Archaeo-NER-Greek: A Dataset and Benchmark for Entity Extraction in Archaeological Texts](https://arxiv.org/abs/2612.07830v1)** _(score 9.8 · 2026-12-04 · Stavroula Alexandropoulou, Prokopis Prokopidis)_
  We present Archaeo-NER-Greek, the first manually annotated Named Entity Recognition (NER) dataset and benchmark for archaeological texts in Modern Greek, intended to support information extraction and search over archaeological literature. The corpus comprises 1,464 sentences (5,
- **[EvidenceFlip: Counterfactual Evidence Audits for LLM Judges in Digital Forensics](https://arxiv.org/abs/2612.06967v1)** _(score 8.8 · 2026-12-04 · Arash Mahboubi, Yue Wang, Duoyi Zhang…)_
  Large language models are increasingly used as automatic judges, yet high accuracy on a fixed benchmark does not show that a judge is responding to the evidence that should determine its decision. We introduce EVIDENCEFLIP, a counterfactual audit protocol that tests two complemen
- **[HouseBench: Would You Live in a Generated Floor Plan?](https://arxiv.org/abs/2612.01873v1)** _(score 8.6 · 2026-12-01 · Yuxin Yang, Sizhong Qin, Wenjun Zhuang…)_
  Floor-plan generators have progressed from GANs to diffusion and language models, yet whether the generated plans are genuinely rational and usable remains unsettled. Two limitations hinder this: conventional metrics rely on ground-truth (GT) similarity and miss fatal rationality
- **[VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356v1)** _(score 8.6 · 2026-12-01 · Wei Zhang, Jian Yang, Jiajun Wu…)_
  Large language models (LLMs) are increasingly used in hardware-oriented coding workflows, yet open resources for evaluating first-pass RTL beyond execution remain limited. We present VeriScope, an open benchmark and evaluation suite of 568 problems spanning basic combinational ga
- **[Humanity's First Exam: Measuring the Reliability Floor of LLMs](https://arxiv.org/abs/2611.39374v1)** _(score 8.467 · 2026-11-29 · Oran Kelly, Anastasios Kementsietsidis, Chrysovalantis Anastasiou…)_
  Frontier Large Language Models (LLMs) now achieve breakthrough-level performance across domains such as mathematics, programming, and science. However, these same models can still occasionally fail on elementary tasks that humans can easily solve. We argue this is a byproduct of

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 13.723 · 2026-11-10 · 129 downloads)_
  Hugging Face dataset — 129 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.503 · 2026-10-18 · 35 downloads)_
  Hugging Face dataset — 35 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._