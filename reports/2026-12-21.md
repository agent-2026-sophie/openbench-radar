# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-21 17:38 UTC** · 61 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **61** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 59 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering — Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA),
- [arxiv] RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement — Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and rev
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 32 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] Same Image, Different Ranking: Task Formulation Matters in MLLM Evaluation — Multimodal Large Language Models (MLLMs) are typically evaluated using benchmark scores that are often interpreted as stable measures of mod
- [arxiv] Beyond Codebook Uniformity: Triplet-Level Metrics and Triplet-Driven Semantic IDs for Generative Retrieval — Generative retrieval replaces item IDs with Semantic IDs(SIDs) decoded autoregressively by a sequence model. Playing the role of tokenizer,
- [arxiv] Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation — Recent audio-language models show strong performance on long-form audio tasks, and large language model (LLM)-based judges are widely used t

## Findings by Source

### Arxiv (59)

- **[A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering](https://arxiv.org/abs/2612.28533v1)** _(score 17.233 · 2026-12-17 · Ella Zarandi, Rishant Sharma, Alireza Orouji…)_
  Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA), particularly for open-ended, patient-facing scenarios. However, existing evaluation approaches for medical QA often rely on narrow benchmar
- **[RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623v1)** _(score 13.6 · 2026-12-15 · Kaizhi Xu, Xiaohan Wang, Yuliang Zhang…)_
  Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only
- **[Same Image, Different Ranking: Task Formulation Matters in MLLM Evaluation](https://arxiv.org/abs/2612.29722v1)** _(score 11.8 · 2026-12-17 · Aviya Maimon, Issar Tzachor, Amir David Nisan Cohen…)_
  Multimodal Large Language Models (MLLMs) are typically evaluated using benchmark scores that are often interpreted as stable measures of model capability. In this work we demonstrate inconsistencies in the VLM/MLLM performance measures in popular benchmarks. Instead, rankings ten
- **[Beyond Codebook Uniformity: Triplet-Level Metrics and Triplet-Driven Semantic IDs for Generative Retrieval](https://arxiv.org/abs/2612.30455v1)** _(score 11.8 · 2026-12-18 · Xiang Tan, Dongliang Liao, Junwu Du…)_
  Generative retrieval replaces item IDs with Semantic IDs(SIDs) decoded autoregressively by a sequence model. Playing the role of tokenizer, the codebook largely determines the quality of generative retrieval. Existing codebook metrics, however, only characterize the global unifor
- **[Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation](https://arxiv.org/abs/2612.28509v1)** _(score 11.733 · 2026-12-17 · Zekai Sun, Huanjie Wang, Yuhua Wen…)_
  Recent audio-language models show strong performance on long-form audio tasks, and large language model (LLM)-based judges are widely used to evaluate such benchmarks. However, a subtle but critical flaw undermines the reliability of this evaluation pipeline: as generated text le
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838v1)** _(score 11.633 · 2026-12-08 · Xinyu Ye, Kaiwen Xiong, Haoqin Tu…)_
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ
- **[Benchmarking and Developing Optimized Agentic AI Workflows for Enterprise Customer Service in Dual-Control Environments](https://arxiv.org/abs/2612.30753v1)** _(score 10.3 · 2026-12-18 · Ahmad Rizki, Fadhlan Nazhif Azizy, Ayu Purwarianti…)_
  In online Customer Service Automation, the evaluation of Large Language Models (LLMs)-based Agentic AI systems remains a critical challenge due to the lack of interactive environments that capture real-world stateful constraints. This paper presents an interactive evaluation plat
- **[Ask Less, Ask Right: Evaluating Multi-Turn History Taking in Single- and Multi-Specialty Clinical LLM Agents](https://arxiv.org/abs/2612.30413v1)** _(score 10.3 · 2026-12-18 · Aniruddha Mukherjee, Adithya Ubaradka, Hrishikesh Haritas)_
  LLM doctors are increasingly popular due to their accessibility, speed and low cost. However, most benchmarks evaluating them are exam-style MCQs - where the full case history is available ab initio and 4 options are provided. Whereas, in the real clinics, patients arrive with an
- **[How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use](https://arxiv.org/abs/2612.28037v1)** _(score 10.233 · 2026-12-17 · Sirisilp Kongsilp)_
  Small on-device language models meet unfamiliar tools and often cannot send data away for retraining, so they would have to learn on the job. Such learning has mostly been studied in large models, one method at a time. We build an evaluation protocol and measure the learning pote
- **[MedCOBE: Diagnosing LLMs' Collaboration Failures before Clinical Deployment](https://arxiv.org/abs/2612.30989v1)** _(score 8.8 · 2026-12-18 · Kai Tzu-iunn Ong, Juhyun Park, Eun Young Choi…)_
  Large language models are increasingly deployed as collaborative partners in the clinical domain, supporting clinicians through interaction. Yet their evaluation often relies on MedQA-style benchmarks that assess LLM knowledge in non-interactive, standalone settings. This evaluat
- **[RIGI-1: Hill-Climbing Medicine](https://arxiv.org/abs/2612.30445v1)** _(score 8.8 · 2026-12-18 · Saikiran Akkapaka, Elias Baumann, Bogdan Danciu…)_
  We present RIGI-1, a 122B-parameter assistant for healthcare professionals that rivals frontier models. Across nine medical benchmarks, seven of them public, RIGI-1 scores 72.9 on average, up from 64.4 for its base model, Qwen3.5-122B, and within 1.4 points of GPT-6.1 Sol, the hi
- **[Evaluating Cultural Knowledge and Reasoning in LLMs Through Persian Allusions](https://arxiv.org/abs/2612.30536v1)** _(score 8.3 · 2026-12-18 · Melika Nobakhtian, Yadollah Yaghoobzadeh, Mohammad Taher Pilehvar)_
  Allusion recognition, a task demanding contextual activation of cultural knowledge, serves as a critical test of LLMs' ability to deploy stored information in open-ended, figurative settings. We introduce a framework for evaluating Persian literary allusions through (1) classical

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 12.78 · 2026-11-10 · 32 downloads)_
  Hugging Face dataset — 32 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.507 · 2026-10-18 · 69 downloads)_
  Hugging Face dataset — 69 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._