# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-19 13:53 UTC** · 66 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **66** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 64 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering — Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA),
- [arxiv] CryptoBench-SC: A Benchmark for Verifiable Evaluation of Agents in Symmetric Cryptanalysis — Agents offer a new route to automating symmetric cryptanalysis, but evaluating their capabilities requires verifying final answers and check
- [arxiv] RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement — Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and rev
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 35 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools — As LLM-based agents advance in autonomous search, web browsing, and tool use, browsers and web tools have become critical infrastructure con
- [arxiv] TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents — Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating

## Findings by Source

### Arxiv (64)

- **[A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering](https://arxiv.org/abs/2612.28533v1)** _(score 17.367 · 2026-12-17 · Ella Zarandi, Rishant Sharma, Alireza Orouji…)_
  Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA), particularly for open-ended, patient-facing scenarios. However, existing evaluation approaches for medical QA often rely on narrow benchmar
- **[CryptoBench-SC: A Benchmark for Verifiable Evaluation of Agents in Symmetric Cryptanalysis](https://arxiv.org/abs/2612.29063v1)** _(score 16.933 · 2026-12-17 · Pengyuan Wang, Xutong Mu, Xiao Li…)_
  Agents offer a new route to automating symmetric cryptanalysis, but evaluating their capabilities requires verifying final answers and checking whether analytical conclusions are supported by reliable evidence. Existing benchmarks lack systematic coverage of research-level tasks
- **[RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623v1)** _(score 13.733 · 2026-12-15 · Kaizhi Xu, Xiaohan Wang, Yuliang Zhang…)_
  Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only
- **[LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools](https://arxiv.org/abs/2612.28703v1)** _(score 12.367 · 2026-12-17 · Siqi Mai, Chao Bian, Baohan Mi…)_
  As LLM-based agents advance in autonomous search, web browsing, and tool use, browsers and web tools have become critical infrastructure connecting agents to the open Web. To systematically evaluate their capabilities, we introduce Webstone (https://github.com/lexmount/webstone),
- **[TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents](https://arxiv.org/abs/2612.28863v1)** _(score 11.933 · 2026-12-17 · Hengjie Zhu, Yongxin Wang, Dayan Wu…)_
  Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEn
- **[Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation](https://arxiv.org/abs/2612.28509v1)** _(score 11.867 · 2026-12-17 · Zekai Sun, Huanjie Wang, Yuhua Wen…)_
  Recent audio-language models show strong performance on long-form audio tasks, and large language model (LLM)-based judges are widely used to evaluate such benchmarks. However, a subtle but critical flaw undermines the reliability of this evaluation pipeline: as generated text le
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838v1)** _(score 11.767 · 2026-12-08 · Xinyu Ye, Kaiwen Xiong, Haoqin Tu…)_
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ
- **[FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation](https://arxiv.org/abs/2612.28814v1)** _(score 10.433 · 2026-12-17 · Xiao Chen, Xiangmeng Wang, Haitao Li…)_
  Natural-language user profiles summarize interaction histories in LLM-based recommender systems, but their quality is typically assessed only indirectly through downstream utility, without verifying whether profile claims are supported by user histories or accurately capture the
- **[FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](https://arxiv.org/abs/2612.29424v1)** _(score 10.433 · 2026-12-17 · Qingle Liu, Chunyu Liu, Wenyi Li…)_
  Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies
- **[How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use](https://arxiv.org/abs/2612.28037v1)** _(score 10.367 · 2026-12-17 · Sirisilp Kongsilp)_
  Small on-device language models meet unfamiliar tools and often cannot send data away for retraining, so they would have to learn on the job. Such learning has mostly been studied in large models, one method at a time. We build an evaluation protocol and measure the learning pote
- **[Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation](https://arxiv.org/abs/2612.29410v1)** _(score 9.933 · 2026-12-17 · Arnav Mantro, Leslie Barrett)_
  Current LLM-based question answering systems provide cited evidence for their claims. However, determining whether each claim within the generated responses is fully supported by its cited evidence is still an ongoing research problem. The task of evaluating attribution quality,
- **[Evaluating the epidemiological fidelity of LLM-generated synthetic cardiovascular cohorts: A multi-country benchmarking study](https://arxiv.org/abs/2612.27883v1)** _(score 9.867 · 2026-12-17 · Nicholas I-Hsien Kuo, Blanca Gallego, Louisa Jorm)_
  Objectives: Large language models (LLMs) can generate synthetic healthcare data, but their suitability for epidemiological research is uncertain. We assessed whether LLM-generated cardiovascular cohorts reproduce benchmark population characteristics and risk relationships, and wh

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 12.98 · 2026-11-10 · 35 downloads)_
  Hugging Face dataset — 35 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.506 · 2026-10-18 · 58 downloads)_
  Hugging Face dataset — 58 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._