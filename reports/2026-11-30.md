# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-11-30 20:53 UTC** · 60 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **60** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 58 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] SOTA or Luck? The Winner's Curse in LLM Leaderboards — Public LLM leaderboards guide model evaluation and adoption, yet the reported performance of top-ranked models can be systematically oversta
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 121 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] SAGE-QA: Semantic-Aware, Grounded Evaluation for Closed-Context Question Answering on SQuAD 2.0 — Closed-context question answering (QA) requires a system to generate an answer strictly supported by a supplied passage, or to abstain when
- [arxiv] CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation — High-quality data for 3D computer-aided design (CAD) are difficult to scale because geometry, engineering drawings, annotations, and assembl
- [arxiv] EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis — Clinicians increasingly ask language models what the evidence says about a treatment, and agents that search the literature are now practica
- [arxiv] JHealthBench-L: Clinician-Reviewed Localization of HealthBench for Rubric-Based Medical LLM Evaluation in Japan — Rubric-based benchmarks such as HealthBench evaluate large language models (LLMs) on open-ended health consultations using case-specific phy

## Findings by Source

### Arxiv (58)

- **[SOTA or Luck? The Winner's Curse in LLM Leaderboards](https://arxiv.org/abs/2611.22227v1)** _(score 15.133 · 2026-11-17 · Sikun Xu, Raphael Thomadsen, Dennis J. Zhang…)_
  Public LLM leaderboards guide model evaluation and adoption, yet the reported performance of top-ranked models can be systematically overstated. This leaderboard winner's curse arises because ranking noisy benchmark scores rewards sampling luck alongside genuine ability. The same
- **[SAGE-QA: Semantic-Aware, Grounded Evaluation for Closed-Context Question Answering on SQuAD 2.0](https://arxiv.org/abs/2611.16300v1)** _(score 12.8 · 2026-11-12 · Chandra N Sekharan, Vishakan Umapathy, Abhishek Phadke)_
  Closed-context question answering (QA) requires a system to generate an answer strictly supported by a supplied passage, or to abstain when the passage lacks adequate evidence. SQuAD 2.0 is a widely used benchmark for this setting, scored by Exact Match (EM) i.e., character-level
- **[CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation](https://arxiv.org/abs/2611.37262v1)** _(score 11.8 · 2026-11-27 · Junchao Li, Jinghang Wang, Yuchen Zhang…)_
  High-quality data for 3D computer-aided design (CAD) are difficult to scale because geometry, engineering drawings, annotations, and assembly semantics are often created separately. We introduce CAD-from-Code, a programmatic data engine that compiles shared executable recipes and
- **[EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis](https://arxiv.org/abs/2611.37125v1)** _(score 11.8 · 2026-11-27 · Abdurrahman Gumus)_
  Clinicians increasingly ask language models what the evidence says about a treatment, and agents that search the literature are now practical. Whether their answers match the best available synthesis, and state its certainty correctly, is rarely measured. EvidenceAgentBench is a
- **[JHealthBench-L: Clinician-Reviewed Localization of HealthBench for Rubric-Based Medical LLM Evaluation in Japan](https://arxiv.org/abs/2611.34024v1)** _(score 11.667 · 2026-11-25 · Shohei Hisada, Keisuke Orimo, Kenji Igarashi…)_
  Rubric-based benchmarks such as HealthBench evaluate large language models (LLMs) on open-ended health consultations using case-specific physician criteria, many of which presuppose the healthcare institutions, medications, and care pathways of their source region. Under machine
- **[Schedule, Rank, Profile: Continuous Evaluation of LLM Agents in Games](https://arxiv.org/abs/2611.28368v1)** _(score 11.4 · 2026-11-20 · Martyna Plomecka, Yao Yan, DJ Sterling…)_
  Games are a robust test for large language model agents: they require sequential decisions, adversarial or cooperative interaction, state tracking, reasoning under uncertainty, and long-horizon planning. However, a one-time game benchmark can go stale as models, prompts, environm
- **[Puns Lost in Translation: A Location-Based Measure and Benchmark for English-French Pun Translation](https://arxiv.org/abs/2611.37881v1)** _(score 10.3 · 2026-11-27 · Liana Ermakova, Igor Kuzmin, Jaap Kamps)_
  Existing machine translation measures and LLM-as-a-judge setups focus on global fluency and adequacy, so they fail to assess whether English-French translations preserve a pun or wordplay. Pun translation is a hard testbed for creative generation, requiring reconstruction of ambi
- **[DSArena: Evaluating LLMs as Data Science Agents through Human Preferences](https://arxiv.org/abs/2611.36888v1)** _(score 10.3 · 2026-11-27 · Maojun Sun, Jian Huang, Ruijian Han…)_
  Large language model (LLM)-based data science agents show strong potential for automating end-to-end analytical workflows, yet evaluating their performance remains challenging because real-world problems are open-ended and rarely have a single correct solution. Existing benchmark
- **[CoworkerBench: Evaluating AI Agents as Coworkers in a Living Organization](https://arxiv.org/abs/2611.36650v1)** _(score 10.3 · 2026-11-26 · Victor Barres, Bharat Mekala, Aden Barton…)_
  Much of the difficulty of a job is organizational: it comes from the people around the work, and few agent benchmarks measure it. We introduce CoworkerBench, a new form of evaluation: an AI agent spends a workday as one of the coworkers in a simulated organization, on 100 tasks o
- **[Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments](https://arxiv.org/abs/2611.37136v1)** _(score 10.3 · 2026-11-27 · Qiyi Wang, Weigao Sun, Junpeng Zhao…)_
  Long-term memory enables agents to retain past experience, yet existing evaluations largely treat accumulated memory as a self-contained source of truth. In an evolving mobile environment, however, historical records may disappear from the current application state while recent u
- **[Origami as a Real-Image Benchmark for Procedural State-Transition Reasoning](https://arxiv.org/abs/2611.36124v1)** _(score 10.233 · 2026-11-26 · Ikumi Numaya, Reina Akama, Kise Yoshida…)_
  General-purpose embodied AI systems are increasingly expected to interpret multimodal instructions and perform fine-grained physical tasks. However, many manipulation benchmarks provide limited support for jointly evaluating procedural correctness, local geometric sensitivity, an
- **[A Comparative Reproducibility Study of Jev and Leading Reranking Models](https://arxiv.org/abs/2611.37664v1)** _(score 8.8 · 2026-11-27 · Sajad Ebrahimi, Alireza Mirrokni, Negar Arabzadeh…)_
  Large Language Models achieve state-of-the-art effectiveness in zero-shot document reranking, but their reliance on autoregressive text generation makes them prohibitively slow and expensive for production search environments. Non-generative decision models, which return calibrat

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 14.189 · 2026-11-10 · 121 downloads)_
  Hugging Face dataset — 121 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.636 · 2026-10-18 · 25 downloads)_
  Hugging Face dataset — 25 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._