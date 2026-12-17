# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-17 14:54 UTC** · 61 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **61** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 59 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs — Evaluating every new LLM on every benchmark is costly. Sparse evaluation instead estimates a model's full score from a few answers, learning
- [arxiv] RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement — Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and rev
- [arxiv] AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents — Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring
- [arxiv] Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation — Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show ess
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 34 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research — Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporatin

## Findings by Source

### Arxiv (59)

- **[Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs](https://arxiv.org/abs/2612.25779v1)** _(score 13.933 · 2026-12-16 · Yanchao Li, Jiaqing Xie, Yusu Zhang…)_
  Evaluating every new LLM on every benchmark is costly. Sparse evaluation instead estimates a model's full score from a few answers, learning from public leaderboard records of past models. These estimates lean towards past models and underestimate strong new models in particular.
- **[RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623v1)** _(score 13.867 · 2026-12-15 · Kaizhi Xu, Xiaohan Wang, Yuliang Zhang…)_
  Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only
- **[AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](https://arxiv.org/abs/2612.25601v1)** _(score 13.433 · 2026-12-15 · Saloni Garg, Amit Sagtani)_
  Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it
- **[Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529v1)** _(score 13.433 · 2026-12-16 · Vadim Liventsev, Arseny Kravchenko, Joey Orlando…)_
  Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We argue that these sym
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838v1)** _(score 11.9 · 2026-12-08 · Xinyu Ye, Kaiwen Xiong, Haoqin Tu…)_
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ
- **[When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation](https://arxiv.org/abs/2612.24920v1)** _(score 10.933 · 2026-12-15 · Atul Dev, Shivank Garg, Gaurav Kumar Nayak)_
  Earth Observation (EO) uses satellite and aerial imagery to monitor the Earth's surface, supporting critical applications in infrastructure, agriculture, and climate change. As governments and industry scale EO pipelines, reliable automation has become essential. Yet, current Vis
- **[BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](https://arxiv.org/abs/2612.27086v1)** _(score 10.5 · 2026-12-16 · Qizhen Lan, Hang Zhang, Xiangchen Guan…)_
  Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchm
- **[Beyond Meter: Benchmarking Formal Compliance, Lexical Diversity, and Aesthetic Quality in Persian Poetry Generation](https://arxiv.org/abs/2612.26638v1)** _(score 10.433 · 2026-12-16 · Melika Nobakhtian, Erfan Ahmadi, Golboo Rashidi…)_
  Large language models (LLMs) now write poetry in many forms, but it is unclear how close their poems come to human-written poetry and which evaluations can tell. Classical Persian poetry makes this testable: every form follows a quantitative meter (aruz) that can be recognized au
- **[DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics](https://arxiv.org/abs/2612.24662v1)** _(score 10.433 · 2026-12-15 · Ruyu Li, Qiuyuan Huang, Yifan Wang)_
  Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical values, reverse signs, alter rankings, or lead to contradictory business and scientif
- **[Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring](https://arxiv.org/abs/2612.25928v1)** _(score 10.433 · 2026-12-16 · Zhangchi Feng, Yangyifei Luo, Zhuoxiao Yang…)_
  In open-ended bioinformatics research, several analyses can support defensible conclusions. Evaluating an autonomous agent therefore requires assessing how it justifies its claims, even when no single reference answer exists. We introduce Codar-Bio-Bench, a benchmark of 20 studie
- **[KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU](https://arxiv.org/abs/2612.24105v1)** _(score 10.367 · 2026-12-15 · Yuheng Si, Jiacheng Lu, Lingyi Du…)_
  As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators
- **[SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages](https://arxiv.org/abs/2612.27083v1)** _(score 9.0 · 2026-12-16 · Avyav Kumar Singh, Alejo López-Ávila, Jose Luis Cantarero Delgado…)_
  Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthe

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 13.047 · 2026-11-10 · 34 downloads)_
  Hugging Face dataset — 34 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.505 · 2026-10-18 · 47 downloads)_
  Hugging Face dataset — 47 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._