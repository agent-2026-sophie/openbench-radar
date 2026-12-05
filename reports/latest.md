# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-05 16:51 UTC** · 61 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **61** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 59 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers — Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularie
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 128 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] Evaluating Enterprise Agents From the Traces They Leave — The adoption of AI agents in enterprise environments is hindered by unreliability, motivating researchers to benchmark the behavior of agent
- [arxiv] RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations — The advancement of Large Language Models (LLMs) into higher-level reasoning domains has rendered traditional heuristic evaluators insufficie
- [arxiv] The Agent Amendments: Repairing exams for trustworthy evaluation — Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To
- [arxiv] JHealthBench-L: Clinician-Reviewed Localization of HealthBench for Rubric-Based Medical LLM Evaluation in Japan — Rubric-based benchmarks such as HealthBench evaluate large language models (LLMs) on open-ended health consultations using case-specific phy

## Findings by Source

### Arxiv (59)

- **[PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers](https://arxiv.org/abs/2612.06258v1)** _(score 15.433 · 2026-12-03 · Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis…)_
  Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in wh
- **[Evaluating Enterprise Agents From the Traces They Leave](https://arxiv.org/abs/2612.05459v1)** _(score 12.367 · 2026-12-03 · Lorenzo Antonelli, Negar Arabzadeh, Mert Cemri…)_
  The adoption of AI agents in enterprise environments is hindered by unreliability, motivating researchers to benchmark the behavior of agents and test their capabilities. Amid a fast-growing body of evaluation frameworks, enterprise practitioners face two gaps. On the one hand, t
- **[RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations](https://arxiv.org/abs/2612.05184v1)** _(score 11.867 · 2026-12-03 · Manasi Sharma, Brad Kenstler, Bing Liu)_
  The advancement of Large Language Models (LLMs) into higher-level reasoning domains has rendered traditional heuristic evaluators insufficient for long-form open-ended responses, precipitating the widespread adoption of rubric-based benchmarks. While these frameworks utilize expe
- **[The Agent Amendments: Repairing exams for trustworthy evaluation](https://arxiv.org/abs/2612.04609v1)** _(score 11.867 · 2026-12-02 · Matthew Hull, Alex Greenhalgh, Jonathan Bodea…)_
  Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and rea
- **[JHealthBench-L: Clinician-Reviewed Localization of HealthBench for Rubric-Based Medical LLM Evaluation in Japan](https://arxiv.org/abs/2611.34024v1)** _(score 11.333 · 2026-11-25 · Shohei Hisada, Keisuke Orimo, Kenji Igarashi…)_
  Rubric-based benchmarks such as HealthBench evaluate large language models (LLMs) on open-ended health consultations using case-specific physician criteria, many of which presuppose the healthcare institutions, medications, and care pathways of their source region. Under machine
- **[When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT](https://arxiv.org/abs/2612.05650v1)** _(score 10.867 · 2026-12-03 · Aniello Raffaele Patrone)_
  Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU.
- **[DSArena: Evaluating LLMs as Data Science Agents through Human Preferences](https://arxiv.org/abs/2611.36888v1)** _(score 9.967 · 2026-11-27 · Maojun Sun, Jian Huang, Ruijian Han…)_
  Large language model (LLM)-based data science agents show strong potential for automating end-to-end analytical workflows, yet evaluating their performance remains challenging because real-world problems are open-ended and rarely have a single correct solution. Existing benchmark
- **[A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier](https://arxiv.org/abs/2612.04985v1)** _(score 9.867 · 2026-12-03 · Haotian Gao, Feng Zhang, Changya Li…)_
  Large language models (LLMs) exhibit increasingly complex reasoning and agentic capabilities, broadening their applicability to diverse real-world tasks. Their increasing model sizes and computational demands of inference make efficient deployment more challenging. Quantization e
- **[How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B](https://arxiv.org/abs/2612.05890v1)** _(score 8.867 · 2026-12-03 · Theodore O. Cochran)_
  MIT CSAIL researchers reported in November 2026 that GPT-6 Astra, editing 131,072 weights of the small reasoning model Qwen3.5-0.8B without training, raised its MATH-500 accuracy from 7.9 to 48.1 percent in thinking mode. The authors attribute the gain to repairing reasoning loop
- **[HouseBench: Would You Live in a Generated Floor Plan?](https://arxiv.org/abs/2612.01873v1)** _(score 8.733 · 2026-12-01 · Yuxin Yang, Sizhong Qin, Wenjun Zhuang…)_
  Floor-plan generators have progressed from GANs to diffusion and language models, yet whether the generated plans are genuinely rational and usable remains unsettled. Two limitations hinder this: conventional metrics rely on ground-truth (GT) similarity and miss fatal rationality
- **[VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356v1)** _(score 8.733 · 2026-12-01 · Wei Zhang, Jian Yang, Jiajun Wu…)_
  Large language models (LLMs) are increasingly used in hardware-oriented coding workflows, yet open resources for evaluating first-pass RTL beyond execution remain limited. We present VeriScope, an open benchmark and evaluation suite of 568 problems spanning basic combinational ga
- **[Humanity's First Exam: Measuring the Reliability Floor of LLMs](https://arxiv.org/abs/2611.39374v1)** _(score 8.6 · 2026-11-29 · Oran Kelly, Anastasios Kementsietsidis, Chrysovalantis Anastasiou…)_
  Frontier Large Language Models (LLMs) now achieve breakthrough-level performance across domains such as mathematics, programming, and science. However, these same models can still occasionally fail on elementary tasks that humans can easily solve. We argue this is a byproduct of

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 13.856 · 2026-11-10 · 128 downloads)_
  Hugging Face dataset — 128 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.503 · 2026-10-18 · 33 downloads)_
  Hugging Face dataset — 33 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._