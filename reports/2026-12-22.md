# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-22 15:36 UTC** · 64 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **64** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 62 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] The Ruler and the Judge: Benchmark-Conditional Evaluation of LLM-as-a-Judge — LLM judges are increasingly used to rank systems and validate claimed improvements, but their validation often reduces to a single question:
- [arxiv] BenchPress: Evaluation Planning with Cognitive-Ability Tags Aligned to LLM Benchmark Score Patterns — As the ecosystem for evaluating Large Language Models (LLMs) expands, selecting the right benchmarks has become a decision-making bottleneck
- [arxiv] LawBranch: Branch-Aware Evaluation of Multi-Turn Legal Consultation — Large language models (LLMs) hold promise for making legal consultation more accessible. In realistic legal consultation, however, user quer
- [arxiv] RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement — Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and rev
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 29 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] HOP-CAT: Higher-Order Profile-Constrained Adaptive Testing for Efficient Multidomain LLM Evaluation — Evaluating large language models (LLMs) on modern benchmarks often requires answering a large number of questions (items), making evaluation

## Findings by Source

### Arxiv (62)

- **[The Ruler and the Judge: Benchmark-Conditional Evaluation of LLM-as-a-Judge](https://arxiv.org/abs/2612.34382v1)** _(score 15.433 · 2026-12-21 · Adrián Ghajari, Alejandro Benito-Santos, Víctor Fresno)_
  LLM judges are increasingly used to rank systems and validate claimed improvements, but their validation often reduces to a single question: how well do judge scores correlate with aggregated human ratings? We argue that this question is too fragile. A judge can correlate with hu
- **[BenchPress: Evaluation Planning with Cognitive-Ability Tags Aligned to LLM Benchmark Score Patterns](https://arxiv.org/abs/2612.33010v1)** _(score 15.367 · 2026-12-20 · Giyoon Jang, Seonghyeon Cho, Doyun Kim…)_
  As the ecosystem for evaluating Large Language Models (LLMs) expands, selecting the right benchmarks has become a decision-making bottleneck. While existing leaderboards and frameworks partially alleviate this, they do not directly support constructing evaluation sets tailored to
- **[LawBranch: Branch-Aware Evaluation of Multi-Turn Legal Consultation](https://arxiv.org/abs/2612.33931v1)** _(score 13.933 · 2026-12-21 · Hui Liu, Yifan Bai, Xuhan Li…)_
  Large language models (LLMs) hold promise for making legal consultation more accessible. In realistic legal consultation, however, user queries are often initially underspecified and incomplete, so legal experts must ask clarification questions over multiple turns to elicit missi
- **[RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623v1)** _(score 13.533 · 2026-12-15 · Kaizhi Xu, Xiaohan Wang, Yuliang Zhang…)_
  Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only
- **[HOP-CAT: Higher-Order Profile-Constrained Adaptive Testing for Efficient Multidomain LLM Evaluation](https://arxiv.org/abs/2612.33769v1)** _(score 11.933 · 2026-12-21 · Chengyuan Yao, Weixuan Xiao, Renzhe Yu)_
  Evaluating large language models (LLMs) on modern benchmarks often requires answering a large number of questions (items), making evaluation costly. Existing efficient evaluation methods typically reduce this burden by selecting small subsets of items to estimate overall benchmar
- **[Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality](https://arxiv.org/abs/2612.33656v1)** _(score 11.933 · 2026-12-20 · Maria Ivanova, Vitaly Kadulin, Dmitrii Babaev)_
  Text-code embeddings underpin modern code intelligence systems, but progress in this area is held back by a systemic problem: code retrieval benchmarks routinely treat valid alternative implementations as negatives, making cross-model comparison unstable and depressing measured p
- **[Same Agent, Different Conclusion: Why Recovery-Method Evaluation Is Underspecified](https://arxiv.org/abs/2612.34839v1)** _(score 11.933 · 2026-12-21 · Ruofan Xing, Yangbo Wei, Xuan Zhang…)_
  Tool-using agents recover from execution failures by retrying a call or switching tools, which is what lets one finish in a complex environment. Every comparison of such methods is scored by a rule that either counts the calls or ignores them, and each case can decide the result.
- **[Same Image, Different Ranking: Task Formulation Matters in MLLM Evaluation](https://arxiv.org/abs/2612.29722v1)** _(score 11.733 · 2026-12-17 · Aviya Maimon, Issar Tzachor, Amir David Nisan Cohen…)_
  Multimodal Large Language Models (MLLMs) are typically evaluated using benchmark scores that are often interpreted as stable measures of model capability. In this work we demonstrate inconsistencies in the VLM/MLLM performance measures in popular benchmarks. Instead, rankings ten
- **[Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation](https://arxiv.org/abs/2612.28509v1)** _(score 11.667 · 2026-12-17 · Zekai Sun, Huanjie Wang, Yuhua Wen…)_
  Recent audio-language models show strong performance on long-form audio tasks, and large language model (LLM)-based judges are widely used to evaluate such benchmarks. However, a subtle but critical flaw undermines the reliability of this evaluation pipeline: as generated text le
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838v1)** _(score 11.567 · 2026-12-08 · Xinyu Ye, Kaiwen Xiong, Haoqin Tu…)_
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ
- **[Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity](https://arxiv.org/abs/2612.35267v1)** _(score 10.5 · 2026-12-21 · Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen…)_
  One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary
- **[SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing](https://arxiv.org/abs/2612.35160v1)** _(score 10.5 · 2026-12-21 · Zhixin Cai, Zhangchi Feng, Yangyifei Luo…)_
  In academic writing, researchers use large language models to draft new passages and revise existing prose. These diverse uses blur the boundary between human and AI writing, complicating the detection of AI-generated academic text. Despite extensive research on AI-generated text

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 12.713 · 2026-11-10 · 29 downloads)_
  Hugging Face dataset — 29 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.507 · 2026-10-18 · 72 downloads)_
  Hugging Face dataset — 72 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._