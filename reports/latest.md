# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-16 18:41 UTC** · 61 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **61** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 59 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement — Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and rev
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 34 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research — Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporatin
- [arxiv] AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout — Binary verification gives no credit for repairing a broken connection if another remains open. Nominal simulation can miss failures under de
- [arxiv] When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation — Earth Observation (EO) uses satellite and aerial imagery to monitor the Earth's surface, supporting critical applications in infrastructure,
- [arxiv] RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents — Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -

## Findings by Source

### Arxiv (59)

- **[RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623v1)** _(score 13.933 · 2026-12-15 · Kaizhi Xu, Xiaohan Wang, Yuliang Zhang…)_
  Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838v1)** _(score 11.967 · 2026-12-08 · Xinyu Ye, Kaiwen Xiong, Haoqin Tu…)_
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ
- **[AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout](https://arxiv.org/abs/2612.24915v1)** _(score 11.933 · 2026-12-15 · Tianrun Gou, Qingyao Yang, Vincent Xu…)_
  Binary verification gives no credit for repairing a broken connection if another remains open. Nominal simulation can miss failures under device mismatch. We introduce AMS-LayoutBench, a benchmark for language model agents on 18 fixed analog and mixed-signal netlists in SKY130. W
- **[When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation](https://arxiv.org/abs/2612.24920v1)** _(score 10.933 · 2026-12-15 · Atul Dev, Shivank Garg, Gaurav Kumar Nayak)_
  Earth Observation (EO) uses satellite and aerial imagery to monitor the Earth's surface, supporting critical applications in infrastructure, agriculture, and climate change. As governments and industry scale EO pipelines, reliable automation has become essential. Yet, current Vis
- **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.25122v1)** _(score 10.5 · 2026-12-15 · Weiye Hu, Baijun Chen, Zhangzheng Tu…)_
  Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow tr
- **[DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics](https://arxiv.org/abs/2612.24662v1)** _(score 10.433 · 2026-12-15 · Ruyu Li, Qiuyuan Huang, Yifan Wang)_
  Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical values, reverse signs, alter rankings, or lead to contradictory business and scientif
- **[KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU](https://arxiv.org/abs/2612.24105v1)** _(score 10.433 · 2026-12-15 · Yuheng Si, Jiacheng Lu, Lingyi Du…)_
  As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators
- **[A Benchmark for Long-Horizon Reasoning with Dispute Resolution](https://arxiv.org/abs/2612.23283v1)** _(score 10.433 · 2026-12-14 · Chu Fei Luo, Kevin Wang, Charles Zhu…)_
  Applying large language models (LLMs) to legal applications has significant social implications. While law is a domain that could significantly benefit from recent advances in LLMs, evaluating these systems remains an open challenge, at the core to which is measuring proficiency
- **[Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach](https://arxiv.org/abs/2612.23640v1)** _(score 10.433 · 2026-12-15 · Zheren Zhu, Kento Tokuyama, Alisha Saboowala…)_
  Biomedical AI agents solve research tasks through iterative reasoning, retrieval, tool use, and code execution, yet evaluation typically emphasizes final-answer accuracy rather than end-to-end resource use. We instrument the open-source Biomni framework and serialize visible traj
- **[DocsQA: A Benchmark for Documentation Retrieval and Answer Coverage in Developer Support](https://arxiv.org/abs/2612.23599v1)** _(score 9.933 · 2026-12-15 · Fangze Xu, Yukai Song, Siqi Qi)_
  Developer-support agents must find product documentation and explain the conditions and steps needed to resolve a question. Retrieving a relevant page alone tells us little about which steps the answer covers or how many tokens the agent used. We introduce DocsQA, a benchmark lin
- **[Reasoning Length, Calculation Errors and Condition Dilution on WindBench](https://arxiv.org/abs/2612.24519v1)** _(score 8.933 · 2026-12-15 · Hailong Qu, Xinzhuo Li, Feng Wang…)_
  Evaluations of large language models (LLMs) in wind energy have focused primarily on domain knowledge and document retrieval, leaving multistep numerical calculation without a unified closed-book benchmark with independently verifiable results. How attention allocated to numerica
- **[How to Train a Frontier LLM-based ASR Model](https://arxiv.org/abs/2612.15931v1)** _(score 8.6 · 2026-12-10 · Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin…)_
  Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 13.113 · 2026-11-10 · 34 downloads)_
  Hugging Face dataset — 34 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.505 · 2026-10-18 · 47 downloads)_
  Hugging Face dataset — 47 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._