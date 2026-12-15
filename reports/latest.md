# OpenBench Radar — AI/LLM Benchmark Digest

> Generated **2026-12-15 04:35 UTC** · 64 items · topics: LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation · analysis: extractive fallback

## Executive Summary

Retrieved **64** relevant items across topics (LLM evaluation benchmark, large language model leaderboard, code generation benchmark, reasoning benchmark LLM, agent benchmark evaluation): 62 from arxiv, 2 from huggingface. The most relevant findings, ranked by a keyword/recency/popularity heuristic, are listed below. (Set OPENAI_API_KEY to enable an LLM-written analytical summary.)

## Key Highlights

- [arxiv] Curriculum-Aligned Formal Program Specification Using a Locally Fine-Tuned Small Language Model: Benchmark Evaluation and Student Perceptions — As generative AI increasingly supports code generation, problem formulation and formal specification remain essential skills in programming
- [huggingface] goodgentleman918/ai-data-quality-llm-evaluation-benchmark — Hugging Face dataset — 45 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K,
- [arxiv] RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research — Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporatin
- [arxiv] Domain-Specific Robustness Evaluation of Vision-Language Models — Robustness evaluation of computer vision and vision-language models (VLMs) remains a critical challenge, particularly when models are deploy
- [arxiv] Swiss-Bench PII (SBP-004): HelveticPII, a Multi-Layer Benchmark for Offline Multilingual Swiss Document Redaction Beyond Flat-Text NER — Flat-text PII benchmarks miss three failure classes in Swiss document redaction: checksum identifiers next to legal citations that must stay
- [arxiv] SceneVAU-Bench: Benchmarking Scene-Specific Video Anomaly Understanding — Video Anomaly Detection (VAD) has gained significant attention with the emergence of Large Language Models (LLMs) and Multimodal Large Langu

## Findings by Source

### Arxiv (62)

- **[Curriculum-Aligned Formal Program Specification Using a Locally Fine-Tuned Small Language Model: Benchmark Evaluation and Student Perceptions](https://arxiv.org/abs/2612.20965v1)** _(score 15.433 · 2026-12-13 · Kovan Mzwri, Márta Turcsányi-Szabo, Zsuzsa Pluhár)_
  As generative AI increasingly supports code generation, problem formulation and formal specification remain essential skills in programming education, yet general-purpose model responses may bypass these foundational stages of problem solving. This study evaluated whether local,
- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838v1)** _(score 12.1 · 2026-12-08 · Xinyu Ye, Kaiwen Xiong, Haoqin Tu…)_
  Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ
- **[Domain-Specific Robustness Evaluation of Vision-Language Models](https://arxiv.org/abs/2612.20727v1)** _(score 11.933 · 2026-12-13 · Mario Koddenbrock, Rudolf Hoffmann, David Brodmann…)_
  Robustness evaluation of computer vision and vision-language models (VLMs) remains a critical challenge, particularly when models are deployed in domain-specific settings that differ significantly from their training distributions. While existing benchmarks target generic corrupt
- **[Swiss-Bench PII (SBP-004): HelveticPII, a Multi-Layer Benchmark for Offline Multilingual Swiss Document Redaction Beyond Flat-Text NER](https://arxiv.org/abs/2612.20774v1)** _(score 10.433 · 2026-12-13 · Fatih Uenal)_
  Flat-text PII benchmarks miss three failure classes in Swiss document redaction: checksum identifiers next to legal citations that must stay readable, non-text leaks (QR-bills, scans, embedded images), and spreadsheets. HelveticPII is a versioned benchmark that tests all three, w
- **[SceneVAU-Bench: Benchmarking Scene-Specific Video Anomaly Understanding](https://arxiv.org/abs/2612.20127v1)** _(score 10.367 · 2026-12-12 · Furkan Mumcu, Lokman Bekit, Nghia T. Nguyen…)_
  Video Anomaly Detection (VAD) has gained significant attention with the emergence of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs), enabling increasingly sophisticated anomaly understanding. However, recent approaches predominantly focus on multi-scene
- **[Beyond Correctness: Benchmarking and Improving API-Level Efficiency in LLM-Generated Code](https://arxiv.org/abs/2612.19722v1)** _(score 10.367 · 2026-12-12 · Weifeng Sun, Siyao Yu, Jieke Shi…)_
  Large language models (LLMs) have made substantial progress in code generation, yet functionally correct programs may still incur considerable runtime and memory overhead. Existing studies primarily examine inefficiencies arising from algorithmic and data-structure choices, leavi
- **[Evaluating LLM Translation into First-Order Logic: Surface Similarity and Prover Accuracy](https://arxiv.org/abs/2612.18742v1)** _(score 10.3 · 2026-12-11 · Faith Sang, Mina Gabriel, Pei Wang)_
  Neuro-symbolic reasoning systems use large language models (LLMs) to translate natural language into first-order logic (FOL) and automated theorem provers to reason over the generated formulas. The reliability of these systems depends on how accurately the generated formulas pres
- **[Similar but Not Asserted: RELEVER, a Benchmark for Relation Evidence Retrieval](https://arxiv.org/abs/2612.19826v1)** _(score 9.867 · 2026-12-12 · Eyal Stolov, Yoav Goldberg, Oren Glickman)_
  High-stakes applications demand retrieving textual evidence for specific relational facts rather than broad topical similarity. However, standard retrieval benchmarks focus on general semantic relevance, masking dense models' inability to filter out superficially similar distract
- **[How to Train a Frontier LLM-based ASR Model](https://arxiv.org/abs/2612.15931v1)** _(score 8.667 · 2026-12-10 · Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin…)_
  Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning
- **[PrefGUI: Evaluating Preference-Conditioned Selective Information Use in Mobile GUI Agents](https://arxiv.org/abs/2612.20095v1)** _(score 8.367 · 2026-12-12 · Hannuo Zhang, Zhixiang Chi, Seyed Mehdi Ayyoubzadeh…)_
  Mobile GUI agents now navigate confidently across apps, but a capability one level above navigation remains unmeasured: once at the right screens, do they use the information there in a way that reflects the user's preferences? We call this preference-conditioned selective inform
- **[Axiomatic Bridge Worlds: A Resource for Evaluating Conceptual Bridge Formation in Large Language Models](https://arxiv.org/abs/2612.18807v1)** _(score 8.3 · 2026-12-11 · Margarita Sharkova, André Freitas)_
  Current AI benchmarks mostly evaluate reasoning over concepts that are already given. We introduce Axiomatic Bridge Worlds (ABW), a synthetic benchmark for mathematical computational creativity via abstractive bridge formation: inventing compact conceptual bridges that connect ax
- **[REGENUI-BENCH: Evaluating Elicitation and Revision in Generative Interfaces](https://arxiv.org/abs/2612.18589v1)** _(score 8.3 · 2026-12-11 · Jinghan Yu, Renlong Cheng, Jiachen Mao…)_
  Generative user interface (GenUI) agents build task-specific interfaces and often produce a reasonable first page, but real decisions rarely arrive fully specified: hard constraints remain hidden until elicited, and requirements are revised mid-task. Existing benchmarks cover tex

### Huggingface (2)

- **[goodgentleman918/ai-data-quality-llm-evaluation-benchmark](https://huggingface.co/datasets/goodgentleman918/ai-data-quality-llm-evaluation-benchmark)** _(score 13.248 · 2026-11-10 · 45 downloads)_
  Hugging Face dataset — 45 downloads, 1 likes. Tags: task_categories:reinforcement-learning, language:en, license:mit, size_categories:n<1K, modality:text
- **[abdullahashraf122/algomyth-code-generation-benchmark](https://huggingface.co/datasets/abdullahashraf122/algomyth-code-generation-benchmark)** _(score 5.505 · 2026-10-18 · 45 downloads)_
  Hugging Face dataset — 45 downloads, 0 likes. Tags: task_categories:text-generation, annotations_creators:machine-generated, multilinguality:monolingual, source_datasets:original, language:en

---

_Produced by [OpenBench Radar](https://github.com/) — automated benchmark retrieval, research & reporting._