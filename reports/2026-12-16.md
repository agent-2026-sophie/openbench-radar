# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-16 03:30 UTC** · 61 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **61** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 59 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement — Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and rev
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 37 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research — Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporatin
- [arxiv] Would It Say That About Any System? Swap Tests Expose Generic Credit in LLM Threat-Model Evaluation — LLM threat-modelling tools are usually scored by coverage: the fraction of an expert's threat list that the model reproduces, as decided by
- [arxiv] Evaluation of Multilingual Competence in Multi-Turn Instruction Following for Low-Resource Languages — Multi-turn instruction-following benchmarks are predominantly evaluated in English, leaving large language model behavior in many African la
- [arxiv] KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU — As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency.

## Findings by Source

### Arxiv (59)

- **[RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623v1)** _(score 13.933 · 2026-12-15 · Kaizhi Xu, Xiaohan Wang, Yuliang Zhang…)_
  Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838v1)** _(score 12.033 · 2026-12-08 · Xinyu Ye, Kaiwen Xiong, Haoqin Tu…)_
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ
- **[Would It Say That About Any System? Swap Tests Expose Generic Credit in LLM Threat-Model Evaluation](https://arxiv.org/abs/2612.23106v1)** _(score 11.933 · 2026-12-14 · Samrudh Vandakudari, Pranav Aggarwal)_
  LLM threat-modelling tools are usually scored by coverage: the fraction of an expert's threat list that the model reproduces, as decided by an LLM judge. Coverage cannot tell a threat model written for this system from one that would fit any system. We add three cheap controls to
- **[Evaluation of Multilingual Competence in Multi-Turn Instruction Following for Low-Resource Languages](https://arxiv.org/abs/2612.22364v1)** _(score 11.933 · 2026-12-14 · Alban Manishimwe, Katushabe Calorine, Jagwara Eric Ofuono)_
  Multi-turn instruction-following benchmarks are predominantly evaluated in English, leaving large language model behavior in many African languages insufficiently examined. We build parallel Swahili, Luganda, and Kinyarwanda versions of 80 two-turn MT-Bench items and compare one
- **[KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU](https://arxiv.org/abs/2612.24105v1)** _(score 10.5 · 2026-12-15 · Yuheng Si, Jiacheng Lu, Lingyi Du…)_
  As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators
- **[A Benchmark for Long-Horizon Reasoning with Dispute Resolution](https://arxiv.org/abs/2612.23283v1)** _(score 10.433 · 2026-12-14 · Chu Fei Luo, Kevin Wang, Charles Zhu…)_
  Applying large language models (LLMs) to legal applications has significant social implications. While law is a domain that could significantly benefit from recent advances in LLMs, evaluating these systems remains an open challenge, at the core to which is measuring proficiency
- **[Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach](https://arxiv.org/abs/2612.23640v1)** _(score 10.433 · 2026-12-15 · Zheren Zhu, Kento Tokuyama, Alisha Saboowala…)_
  Biomedical AI agents solve research tasks through iterative reasoning, retrieval, tool use, and code execution, yet evaluation typically emphasizes final-answer accuracy rather than end-to-end resource use. We instrument the open-source Biomni framework and serialize visible traj
- **[DocsQA: A Benchmark for Documentation Retrieval and Answer Coverage in Developer Support](https://arxiv.org/abs/2612.23599v1)** _(score 9.933 · 2026-12-15 · Fangze Xu, Yukai Song, Siqi Qi)_
  Developer-support agents must find product documentation and explain the conditions and steps needed to resolve a question. Retrieving a relevant page alone tells us little about which steps the answer covers or how many tokens the agent used. We introduce DocsQA, a benchmark lin
- **[RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement](https://arxiv.org/abs/2612.22670v1)** _(score 8.933 · 2026-12-14 · Zhengyan Shi, Yixuan Su, Anqing Zheng…)_
  Automated evaluation and reinforcement learning (RL) rewards are a primary driving force of recursive self-improvement (RSI), yet as large language models (LLMs) generate benchmarks and RL environments faster than humans can validate them, ensuring their correctness has become a
- **[CMO-Bench: Measuring Marketing Judgment of AI Agents Across the Digital Campaign Lifecycle](https://arxiv.org/abs/2612.22656v1)** _(score 8.933 · 2026-12-14 · Guanyun Zou, Fei Ye, Tianyi Zhang…)_
  Frontier AI agents perform strongly on coding and reasoning benchmarks, yet these advances have not produced reliable decision-making in economically consequential workflows such as digital marketing. We argue that this disconnect reflects a core evaluation gap: existing benchmar
- **[How to Train a Frontier LLM-based ASR Model](https://arxiv.org/abs/2612.15931v1)** _(score 8.6 · 2026-12-10 · Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin…)_
  Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning
- **[What's Lost in Leaderboards? Use-Case-Specific Criteria for Preference-Based LLM Leaderboards](https://arxiv.org/abs/2612.23694v1)** _(score 8.5 · 2026-12-15 · Rachel M. Kim, Megan Li, Anna Kawakami…)_
  Human preference-based leaderboards have become a central approach for evaluating generative AI (GenAI) models. However, these leaderboards record only which response users prefer while obscuring the reasons why, limiting the interpretability, usefulness, and validity of rankings

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 13.18 · 2026-11-10 · 37 downloads)_
  Hugging Face dataset — 37 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.505 · 2026-10-18 · 45 downloads)_
  Hugging Face dataset — 45 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._