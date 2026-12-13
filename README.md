<p align="center">
  <img src="assets/banner.png" alt="The Open LLM Toolbox — 90 tools, 90 runnable notebooks" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/notebooks-90-2f6fb3?style=flat-square" alt="90 notebooks">
  <img src="https://img.shields.io/badge/tools-90-6a4fb0?style=flat-square" alt="90 tools">
  <img src="https://img.shields.io/badge/pipeline%20stages-8-1f8a70?style=flat-square" alt="8 stages">
  <img src="https://img.shields.io/badge/tasks-Arabic-c0392b?style=flat-square" alt="Arabic tasks">
  <img src="https://img.shields.io/badge/runs%20on-Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" alt="Runs on Colab">
  <img src="https://img.shields.io/badge/PRs-welcome-2e7d32?style=flat-square" alt="PRs welcome">
</p>

<p align="center">
  <a href="#-the-notebooks"><b>Browse the notebooks</b></a> ·
  <a href="The_Open_LLM_Toolbox.pdf"><b>Poster (PDF)</b></a> ·
  <a href="#-quick-start"><b>Quick start</b></a> ·
  <a href="#-authors"><b>Authors</b></a> ·
  <a href="#-citation"><b>Cite</b></a>
</p>

---

## ✨ About

The open-source LLM ecosystem has a library for every step, and new ones appear every month. Reading their docs is easy. Knowing **what each one is for, what it costs and when to choose it** is hard.

**The Open LLM Toolbox** answers that with practice instead of lists: **one runnable notebook per tool, 90 tools in total**, covering the whole life of a language model, from raw data to a model running on your phone. Every notebook:

- 🧩 **explains the tool** and where it sits in the pipeline,
- 🇸🇦 **solves a small, real Arabic task** with it,
- ⚖️ **compares it against a baseline** with real, measured numbers,
- 📝 **ends with lessons and limits**: what worked, what didn't, when to use it.

Most notebooks run on a **single Colab GPU** (many on the free T4). They were built and run by the students of the **Generative AI course, AI Diploma, Tuwaiq Academy** (December 2026).

## 🗺️ The pipeline

```mermaid
flowchart LR
  A["1 · Data"] --> B["2 · Pre-train"] --> C["3 · Fine-tune"] --> D["4 · Align / RL"]
  D --> E["5 · Evaluate"] --> F["6 · Compress"] --> G["7 · Serve"]
  F --> H["8 · Local / edge"]
  E -. feedback .-> A
  style A fill:#2f6fb3,color:#fff,stroke:#2f6fb3
  style B fill:#6a4fb0,color:#fff,stroke:#6a4fb0
  style C fill:#1f8a70,color:#fff,stroke:#1f8a70
  style D fill:#c0392b,color:#fff,stroke:#c0392b
  style E fill:#b7791f,color:#fff,stroke:#b7791f
  style F fill:#8e44ad,color:#fff,stroke:#8e44ad
  style G fill:#1d6fa5,color:#fff,stroke:#1d6fa5
  style H fill:#2e7d32,color:#fff,stroke:#2e7d32
```

## 📚 The notebooks

[1. Data](#1-data) · [2. Pre-train & scale](#2-pre-train--scale) · [3. Fine-tune](#3-fine-tune-sft--peft) · [4. Align · RL](#4-align--rl) · [5. Evaluate](#5-evaluate) · [6. Compress](#6-compress) · [7. Serve](#7-serve-gpu-servers) · [8. Run locally · edge](#8-run-locally--edge)

### 1. Data

🗂️ Collect, clean, deduplicate, label and synthesize the data a model learns from.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**Argilla**](notebooks/01-data/argilla.ipynb) | Review and improve the quality of an Arabic QA dataset | Ritaj Albogami | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/argilla.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Data-Juicer**](notebooks/01-data/data-juicer.ipynb) | Clean Arabic news: remove symbols, duplicates and short texts | Abdulrahman Alqurashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/data-juicer.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**datatrove**](notebooks/01-data/datatrove.ipynb) | Exact vs MinHash near-duplicate detection on Arabic news | Ghadi Aldabash | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/datatrove.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**distilabel**](notebooks/01-data/distilabel.ipynb) | Generate Arabic question–answer pairs from Wikipedia paragraphs | Saleh Almahmood | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/distilabel.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Docling**](notebooks/01-data/docling.ipynb) | Extract text and tables from Arabic DOCX files into structured output | Afnan Alshalahi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/docling.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Dolma toolkit**](notebooks/01-data/dolma.ipynb) | Bloom-filter deduplication and quality filtering of an Arabic corpus | Leen Alaslani | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/dolma.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**HF Datasets**](notebooks/01-data/hf-datasets.ipynb) | Clean Arabic text (diacritics, alef forms, short answers) with and without streaming | Layan Alshedokhi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/hf-datasets.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Label Studio**](notebooks/01-data/label-studio.ipynb) | Label Arabic restaurant reviews as positive or negative | Yasser Altayari | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/label-studio.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**NeMo Curator**](notebooks/01-data/nemo-curator.ipynb) | Plain-Python cleaning baseline vs NeMo Curator filters on Arabic text | Wiam Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/01-data/nemo-curator.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

### 2. Pre-train & scale

🏗️ Train a language model from random weights, on one GPU or many.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**Accelerate**](notebooks/02-pretrain/accelerate.ipynb) | Continued pre-training on Arabic healthcare texts | Nouf Alanazi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/accelerate.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**DeepSpeed**](notebooks/02-pretrain/deepspeed.ipynb) | Masked-language-model pre-training on Arabic text with ZeRO | Atheer Almajnoni | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/deepspeed.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Levanter**](notebooks/02-pretrain/levanter.ipynb) | Pre-train a small Arabic language model in JAX | Nawal Alkhalifah | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/levanter.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**MaxText**](notebooks/02-pretrain/maxtext.ipynb) | Pre-train a 101M Arabic–English model from scratch, then SFT it to chat | Mohammad Almalki | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/maxtext.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Megatron Bridge**](notebooks/02-pretrain/megatron-bridge.ipynb) | Train a small model on Arabic Wikipedia to complete sentences | Hussam Almozaini | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/megatron-bridge.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Megatron-LM / Core**](notebooks/02-pretrain/megatron-core.ipynb) | Pre-train a tiny GPT from scratch on Arabic Wikipedia | Waad Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/megatron-core.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**nanochat**](notebooks/02-pretrain/nanochat.ipynb) | Train a small GPT for Arabic next-word prediction | Mohammed Albalawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/nanochat.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**nanoGPT**](notebooks/02-pretrain/nanogpt.ipynb) | Train two small GPTs from scratch and compare next-byte prediction <sub>*(English data)*</sub> | Osama Alhasson | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/nanogpt.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Nanotron**](notebooks/02-pretrain/nanotron.ipynb) | Train a small model from scratch to complete Arabic sentences | Salman Alshehri | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/nanotron.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**NeMo**](notebooks/02-pretrain/nemo.ipynb) | Pre-train a small Arabic language model | Omar Alanazi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/nemo.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**OLMo-core**](notebooks/02-pretrain/olmo-core.ipynb) | Pre-train a ~12M OLMo-2-style model on Arabic Wikipedia | Yahya Majrashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/olmo-core.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**PyTorch FSDP2**](notebooks/02-pretrain/pytorch-fsdp2.ipynb) | Sharded training of an Arabic next-character model | Lujain Alrushoud | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/pytorch-fsdp2.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**TorchTitan**](notebooks/02-pretrain/torchtitan.ipynb) | Pre-train a tiny Llama 3 on Arabic Wikipedia | Yazeed Alhifzi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/02-pretrain/torchtitan.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

### 3. Fine-tune (SFT · PEFT)

🎯 Teach a base model to follow instructions: SFT, LoRA, QLoRA.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**Axolotl**](notebooks/03-finetune/axolotl.ipynb) | LoRA before/after comparison on held-out Arabic reviews | Wiam Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/axolotl.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**bitsandbytes**](notebooks/03-finetune/bitsandbytes.ipynb) | QLoRA: answer true/false on Arabic statements | Abdulrahman Alqurashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/bitsandbytes.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Liger Kernel**](notebooks/03-finetune/liger-kernel.ipynb) | Fine-tune with and without Liger kernels: speed and memory | Layan Alshedokhi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/liger-kernel.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LLaMA-Factory**](notebooks/03-finetune/llama-factory.ipynb) | Arabic instruction tuning | Jawaher Alyami | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/llama-factory.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**MLX-LM**](notebooks/03-finetune/mlx-lm.ipynb) | LoRA fine-tuning for context-based Arabic QA on a Mac | Ritaj Albogami | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/mlx-lm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**ms-swift**](notebooks/03-finetune/ms-swift.ipynb) | LoRA fine-tune Qwen on Arabic instructions, before vs after | Yasser Altayari | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/ms-swift.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**PEFT**](notebooks/03-finetune/peft.ipynb) | LoRA fine-tuning for five-way Arabic intent classification | Abdulrahman Almuharib | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/peft.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**TRL (SFTTrainer)**](notebooks/03-finetune/trl-sft.ipynb) | SFT + LoRA: answer Arabic questions with a span from a passage | Saleh Almahmood | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/trl-sft.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Unsloth**](notebooks/03-finetune/unsloth.ipynb) | Standard PEFT QLoRA vs Unsloth QLoRA on Arabic data | Leen Alaslani | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/03-finetune/unsloth.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

### 4. Align · RL

⚖️ Shape behaviour with preferences and rewards: DPO, PPO, GRPO and verifiable rewards.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**AReaL**](notebooks/04-align-rl/areal.ipynb) | Learn from rewards on Arabic maths problems | Omar Alanazi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/areal.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**ART**](notebooks/04-align-rl/art.ipynb) | RL to solve Arabic maths problems with reasoning in Arabic | Yazeed Alhifzi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/art.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Math-Verify**](notebooks/04-align-rl/math-verify.ipynb) | Grade Arabic maths answers and use the grader as a reward | Yahya Majrashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/math-verify.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**NeMo Gym**](notebooks/04-align-rl/nemo-gym.ipynb) | GRPO: answer in the question's language, stop cleanly, no repetition | Mohammad Almalki | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/nemo-gym.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**NeMo RL**](notebooks/04-align-rl/nemo-rl.ipynb) | DPO for Saudi-dialect customer-service replies | Hussam Almozaini | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/nemo-rl.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**open-r1**](notebooks/04-align-rl/open-r1.ipynb) | GRPO + LoRA: maths accuracy before vs after <sub>*(English data)*</sub> | Osama Alhasson | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/open-r1.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**OpenRLHF**](notebooks/04-align-rl/openrlhf.ipynb) | Teach a model to prefer better Arabic replies | Salman Alshehri | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/openrlhf.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**prime-rl**](notebooks/04-align-rl/prime-rl.ipynb) | RL with verifiable rewards on healthcare percentage questions | Nouf Alanazi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/prime-rl.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**ROLL**](notebooks/04-align-rl/roll.ipynb) | Reward correct answers to Arabic arithmetic | Lujain Alrushoud | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/roll.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**SkyRL**](notebooks/04-align-rl/skyrl.ipynb) | GRPO on Arabic maths word problems | Atheer Almajnoni | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/skyrl.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**slime**](notebooks/04-align-rl/slime.ipynb) | RL alignment for Arabic next-word prediction | Mohammed Albalawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/slime.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Unsloth GRPO**](notebooks/04-align-rl/unsloth-grpo.ipynb) | GRPO on Arabic grade-school maths | Waad Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/unsloth-grpo.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**verifiers**](notebooks/04-align-rl/verifiers.ipynb) | Build an environment that scores answers to short Arabic questions | Afnan Alshalahi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/verifiers.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**verl**](notebooks/04-align-rl/verl.ipynb) | GRPO on Arabic maths word problems | Ghadi Aldabash | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/04-align-rl/verl.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

### 5. Evaluate

📏 Measure whether a model is better and safe, with benchmarks, judges and humans.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**DeepEval**](notebooks/05-evaluate/deepeval.ipynb) | Context-grounded Arabic QA and abstention | Leen Alaslani | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/deepeval.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**EvalPlus**](notebooks/05-evaluate/evalplus.ipynb) | Extra test cases expose bugs that basic tests miss | Wiam Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/evalplus.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**HELM**](notebooks/05-evaluate/helm.ipynb) | Score a small model on ArabicMMLU school-exam questions | Saleh Almahmood | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/helm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Inspect AI**](notebooks/05-evaluate/inspect-ai.ipynb) | Short-answer Arabic factual QA with tasks, solvers and scorers | Afnan Alshalahi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/inspect-ai.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LightEval**](notebooks/05-evaluate/lighteval.ipynb) | Score five intent candidates per Arabic assistant command | Abdulrahman Almuharib | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/lighteval.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LiveCodeBench**](notebooks/05-evaluate/livecodebench.ipynb) | Arabic-translated coding problems checked with test cases | Yasser Altayari | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/livecodebench.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**lm-evaluation-harness**](notebooks/05-evaluate/lm-eval-harness.ipynb) | Arabic reading comprehension: hand-written eval vs the harness | Layan Alshedokhi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/lm-eval-harness.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LMArena**](notebooks/05-evaluate/lmarena.ipynb) | Pairwise human preference: Arabic answers before vs after training | Ritaj Albogami | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/lmarena.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Open Arabic LLM Leaderboard**](notebooks/05-evaluate/open-arabic-llm-leaderboard.ipynb) | Use the leaderboard to choose a model for an Arabic task | Nawal Alkhalifah | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/open-arabic-llm-leaderboard.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**OpenCompass**](notebooks/05-evaluate/opencompass.ipynb) | Repeatable Arabic multiple-choice evaluation | Jawaher Alyami | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/opencompass.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**promptfoo**](notebooks/05-evaluate/promptfoo.ipynb) | Evaluate Qwen on Arabic hotel-review sentiment | Abdulrahman Alqurashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/05-evaluate/promptfoo.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

### 6. Compress

🗜️ Make models smaller and faster: quantization, distillation, pruning.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**AutoRound**](notebooks/06-compress/autoround.ipynb) | 8- and 4-bit compression of an Arabic chat model | Mohammad Almalki | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/autoround.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**ExLlamaV3**](notebooks/06-compress/exllamav3.ipynb) | EXL3: storage saved vs quality and speed <sub>*(English data)*</sub> | Osama Alhasson | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/exllamav3.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**GPTQModel**](notebooks/06-compress/gptqmodel.ipynb) | 4- and 8-bit GPTQ: Arabic MCQ accuracy vs file size | Omar Alanazi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/gptqmodel.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**HQQ**](notebooks/06-compress/hqq.ipynb) | 16-bit vs 4-bit HQQ on Arabic QA | Ghadi Aldabash | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/hqq.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**llama.cpp**](notebooks/06-compress/llama-cpp.ipynb) | GGUF 8-bit and 4-bit: Arabic quality loss on CPU | Yazeed Alhifzi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/llama-cpp.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**llm-compressor**](notebooks/06-compress/llm-compressor.ipynb) | 4-bit compression while keeping Arabic quality | Waad Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/llm-compressor.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**NVIDIA ModelOpt**](notebooks/06-compress/modelopt.ipynb) | Compare quantization formats on Arabic next-word prediction | Mohammed Albalawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/modelopt.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Optimum**](notebooks/06-compress/optimum.ipynb) | Compress an Arabic sentiment classifier for CPU | Lujain Alrushoud | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/optimum.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**torchao**](notebooks/06-compress/torchao.ipynb) | Quantize Qwen3-1.7B on healthcare percentage questions | Nouf Alanazi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/torchao.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**TRL GKD**](notebooks/06-compress/trl-gkd.ipynb) | Distil a 1.5B Arabic model into 0.5B | Atheer Almajnoni | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/trl-gkd.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Wanda**](notebooks/06-compress/wanda.ipynb) | Prune 50% of weights using Arabic calibration text | Yahya Majrashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/06-compress/wanda.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

### 7. Serve (GPU servers)

🚀 Serve many users with high throughput and low latency on GPU servers.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**FlashAttention**](notebooks/07-serve/flashattention.ipynb) | Standard vs FlashAttention on a long Arabic input (T4) | Saleh Almahmood | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/flashattention.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**FlashInfer**](notebooks/07-serve/flashinfer.ipynb) | PyTorch SDPA vs FlashInfer decode latency for Arabic answers | Jawaher Alyami | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/flashinfer.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LiteLLM**](notebooks/07-serve/litellm.ipynb) | One gateway to Gemini and Groq for Arabic tweet sentiment | Hussam Almozaini | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/litellm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**llm-d**](notebooks/07-serve/llm-d.ipynb) | Arabic intent classification: direct vLLM vs llm-d | Abdulrahman Almuharib | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/llm-d.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LMDeploy**](notebooks/07-serve/lmdeploy.ipynb) | Batch Arabic customer-support replies: one-by-one vs batched | Salman Alshehri | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/lmdeploy.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**NIM**](notebooks/07-serve/nvidia-nim.ipynb) | Arabic questions to a NIM-hosted model: TTFT and total time | Yasser Altayari | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/nvidia-nim.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**NVIDIA Dynamo**](notebooks/07-serve/nvidia-dynamo.ipynb) | Serve Arabic QA under concurrent load | Leen Alaslani | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/nvidia-dynamo.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Ray Serve**](notebooks/07-serve/ray-serve.ipynb) | Serve Arabic hotel-review sentiment with dynamic batching | Abdulrahman Alqurashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/ray-serve.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**SGLang**](notebooks/07-serve/sglang.ipynb) | Serve a context-based Arabic QA model | Ritaj Albogami | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/sglang.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**TensorRT-LLM**](notebooks/07-serve/tensorrt-llm.ipynb) | Arabic multiple-choice QA inference benchmark | Nawal Alkhalifah | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/tensorrt-llm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Triton**](notebooks/07-serve/triton.ipynb) | Answer 64 Arabic questions with dynamic batching | Layan Alshedokhi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/triton.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**vLLM**](notebooks/07-serve/vllm.ipynb) | Arabic prompts one at a time vs batched | Wiam Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/07-serve/vllm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

### 8. Run locally · edge

📱 Run models on a laptop, a phone or inside the browser.

| Tool | What the notebook does | Author | Run |
|:--|:--|:--|:-:|
| [**ExecuTorch**](notebooks/08-local-edge/executorch.ipynb) | Arabic hotel-review sentiment on CPU before vs after export | Ghadi Aldabash | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/executorch.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Jan**](notebooks/08-local-edge/jan.ipynb) | Arabic factual QA through Jan's local OpenAI-style API | Afnan Alshalahi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/jan.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LiteRT-LM**](notebooks/08-local-edge/litert-lm.ipynb) | Route Arabic support tickets on CPU | Lujain Alrushoud | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/litert-lm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**LM Studio**](notebooks/08-local-edge/lm-studio.ipynb) | Run a quantized LLM with llmster + lms | Atheer Almajnoni | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/lm-studio.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**MLC LLM**](notebooks/08-local-edge/mlc-llm.ipynb) | Qwen2.5 0.5B vs 1.5B: accuracy, size, response time <sub>*(English data)*</sub> | Osama Alhasson | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/mlc-llm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**MLX**](notebooks/08-local-edge/mlx.ipynb) | Train and run an Arabic tweet-sentiment model on a Mac, then 4-bit | Yazeed Alhifzi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/mlx.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Ollama**](notebooks/08-local-edge/ollama.ipynb) | Quantized local model for Arabic tweet sentiment | Mohammed Albalawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/ollama.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**ONNX Runtime GenAI**](notebooks/08-local-edge/onnx-runtime-genai.ipynb) | Arabic reading-comprehension QA locally on CPU | Yahya Majrashi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/onnx-runtime-genai.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Open WebUI**](notebooks/08-local-edge/open-webui.ipynb) | Local Arabic chat + RAG over an Arabic document | Waad Alatawi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/open-webui.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**Transformers.js**](notebooks/08-local-edge/transformers-js.ipynb) | Run the Arabic chat model on-device, no server | Mohammad Almalki | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/transformers-js.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |
| [**WebLLM**](notebooks/08-local-edge/webllm.ipynb) | Run Qwen2.5-0.5B in the browser on healthcare questions | Nouf Alanazi | <a href="https://colab.research.google.com/github/tuwaiq-academy-research/the-open-llm-toolbox/blob/main/notebooks/08-local-edge/webllm.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a> |

## 🖼️ The poster

All 90 tools on one A2 page: **click a tool name** for its official repo, or the **Colab icon** to open its notebook.

<p align="center">
  <a href="The_Open_LLM_Toolbox.pdf"><img src="assets/poster-preview.jpg" alt="The Open LLM Toolbox poster" width="100%"></a>
</p>

## 🧪 Inside every notebook

Almost every notebook follows the same template, so tools are easy to compare side by side:

| # | Section | What you get |
|:-:|:--|:--|
| 1 | **What is the tool and why does it exist?** | The problem it solves, its main idea, alternatives |
| 2 | **Set-up** | Pinned installs, runtime check, versions printed |
| 3 | **The Arabic task and data** | A public dataset and a clear task |
| 4 | **Baseline without the tool** | The plain way, measured |
| 5 | **The same task with the tool** | Same data, same metric |
| 6 | **Results** | Tables and plots: quality, speed, memory |
| 7 | **Arabic text and tokenization** | How the tool handles Arabic |
| 8 | **Errors and fixes** | Real problems hit while building it |
| 9 | **When to use it** | And when to pick something else |
| 10 | **Summary** | Three lessons, next steps, references |

## 🚀 Quick start

1. Pick a tool in the tables above and click **Open in Colab**.
2. In Colab choose a GPU: *Runtime → Change runtime type → T4 GPU*.
3. *Runtime → Run all*.

```bash
# or run locally
git clone https://github.com/tuwaiq-academy-research/the-open-llm-toolbox.git
cd the-open-llm-toolbox
jupyter lab notebooks/
```

> [!NOTE]
> Notebooks that use gated models or hosted APIs ask for a token **at run time** (Colab secrets or `getpass`). Never paste keys into the code.

> [!TIP]
> The header of each notebook lists the exact runtime it was tested on. A few tools (multi-GPU trainers, NVIDIA serving stacks, Apple MLX) need an L4/A100, two GPUs, or a Mac.

## 👥 Authors

| Author (LinkedIn) | Notebooks |
|:--|:--|
| [**Abdulrahman Almuharib**](https://www.linkedin.com/in/abdulrahman-b-02254623b/) | [PEFT](notebooks/03-finetune/peft.ipynb) · [LightEval](notebooks/05-evaluate/lighteval.ipynb) · [llm-d](notebooks/07-serve/llm-d.ipynb) |
| [**Abdulrahman Alqurashi**](https://www.linkedin.com/in/abdulrahman-alqurashi-9ja236/) | [Data-Juicer](notebooks/01-data/data-juicer.ipynb) · [bitsandbytes](notebooks/03-finetune/bitsandbytes.ipynb) · [promptfoo](notebooks/05-evaluate/promptfoo.ipynb) · [Ray Serve](notebooks/07-serve/ray-serve.ipynb) |
| [**Afnan Alshalahi**](https://www.linkedin.com/in/afnan-khalefh/) | [Docling](notebooks/01-data/docling.ipynb) · [verifiers](notebooks/04-align-rl/verifiers.ipynb) · [Inspect AI](notebooks/05-evaluate/inspect-ai.ipynb) · [Jan](notebooks/08-local-edge/jan.ipynb) |
| [**Atheer Almajnoni**](https://www.linkedin.com/in/atheer-almajnoni/) | [DeepSpeed](notebooks/02-pretrain/deepspeed.ipynb) · [SkyRL](notebooks/04-align-rl/skyrl.ipynb) · [TRL GKD](notebooks/06-compress/trl-gkd.ipynb) · [LM Studio](notebooks/08-local-edge/lm-studio.ipynb) |
| [**Ghadi Aldabash**](https://www.linkedin.com/in/ghadi-al-dabash-/) | [datatrove](notebooks/01-data/datatrove.ipynb) · [verl](notebooks/04-align-rl/verl.ipynb) · [HQQ](notebooks/06-compress/hqq.ipynb) · [ExecuTorch](notebooks/08-local-edge/executorch.ipynb) |
| [**Hussam Almozaini**](https://www.linkedin.com/in/hussam-almozaini-ab2748389/) | [Megatron Bridge](notebooks/02-pretrain/megatron-bridge.ipynb) · [NeMo RL](notebooks/04-align-rl/nemo-rl.ipynb) · [LiteLLM](notebooks/07-serve/litellm.ipynb) |
| [**Jawaher Alyami**](https://www.linkedin.com/in/jawaher-alyami/) | [LLaMA-Factory](notebooks/03-finetune/llama-factory.ipynb) · [OpenCompass](notebooks/05-evaluate/opencompass.ipynb) · [FlashInfer](notebooks/07-serve/flashinfer.ipynb) |
| [**Layan Alshedokhi**](https://www.linkedin.com/in/layan-alshedokhi/) | [HF Datasets](notebooks/01-data/hf-datasets.ipynb) · [Liger Kernel](notebooks/03-finetune/liger-kernel.ipynb) · [lm-evaluation-harness](notebooks/05-evaluate/lm-eval-harness.ipynb) · [Triton](notebooks/07-serve/triton.ipynb) |
| [**Leen Alaslani**](https://www.linkedin.com/in/lain-alaslani/) | [Dolma toolkit](notebooks/01-data/dolma.ipynb) · [Unsloth](notebooks/03-finetune/unsloth.ipynb) · [DeepEval](notebooks/05-evaluate/deepeval.ipynb) · [NVIDIA Dynamo](notebooks/07-serve/nvidia-dynamo.ipynb) |
| [**Lujain Alrushoud**](https://www.linkedin.com/in/lujain-alrushoud-ab75351bb/) | [PyTorch FSDP2](notebooks/02-pretrain/pytorch-fsdp2.ipynb) · [ROLL](notebooks/04-align-rl/roll.ipynb) · [Optimum](notebooks/06-compress/optimum.ipynb) · [LiteRT-LM](notebooks/08-local-edge/litert-lm.ipynb) |
| [**Mohammad Almalki**](https://www.linkedin.com/in/mohammad-almalke/) | [MaxText](notebooks/02-pretrain/maxtext.ipynb) · [NeMo Gym](notebooks/04-align-rl/nemo-gym.ipynb) · [AutoRound](notebooks/06-compress/autoround.ipynb) · [Transformers.js](notebooks/08-local-edge/transformers-js.ipynb) |
| [**Mohammed Albalawi**](https://www.linkedin.com/in/mohammedsalbalawi/) | [nanochat](notebooks/02-pretrain/nanochat.ipynb) · [slime](notebooks/04-align-rl/slime.ipynb) · [NVIDIA ModelOpt](notebooks/06-compress/modelopt.ipynb) · [Ollama](notebooks/08-local-edge/ollama.ipynb) |
| [**Nawal Alkhalifah**](https://www.linkedin.com/in/nawal-alkhlifah-5ab682387/) | [Levanter](notebooks/02-pretrain/levanter.ipynb) · [Open Arabic LLM Leaderboard](notebooks/05-evaluate/open-arabic-llm-leaderboard.ipynb) · [TensorRT-LLM](notebooks/07-serve/tensorrt-llm.ipynb) |
| [**Nouf Alanazi**](https://www.linkedin.com/in/nouf-alanazi-65s/) | [Accelerate](notebooks/02-pretrain/accelerate.ipynb) · [prime-rl](notebooks/04-align-rl/prime-rl.ipynb) · [torchao](notebooks/06-compress/torchao.ipynb) · [WebLLM](notebooks/08-local-edge/webllm.ipynb) |
| [**Omar Alanazi**](https://www.linkedin.com/in/omar-sultan-alanazi/) | [NeMo](notebooks/02-pretrain/nemo.ipynb) · [AReaL](notebooks/04-align-rl/areal.ipynb) · [GPTQModel](notebooks/06-compress/gptqmodel.ipynb) |
| [**Osama Alhasson**](https://www.linkedin.com/in/osamaalhasson/) | [nanoGPT](notebooks/02-pretrain/nanogpt.ipynb) · [open-r1](notebooks/04-align-rl/open-r1.ipynb) · [ExLlamaV3](notebooks/06-compress/exllamav3.ipynb) · [MLC LLM](notebooks/08-local-edge/mlc-llm.ipynb) |
| [**Ritaj Albogami**](https://www.linkedin.com/in/ritaj-albogami-05511523a/) | [Argilla](notebooks/01-data/argilla.ipynb) · [MLX-LM](notebooks/03-finetune/mlx-lm.ipynb) · [LMArena](notebooks/05-evaluate/lmarena.ipynb) · [SGLang](notebooks/07-serve/sglang.ipynb) |
| [**Saleh Almahmood**](https://www.linkedin.com/in/saleh-almahmoud-267401379/) | [distilabel](notebooks/01-data/distilabel.ipynb) · [TRL (SFTTrainer)](notebooks/03-finetune/trl-sft.ipynb) · [HELM](notebooks/05-evaluate/helm.ipynb) · [FlashAttention](notebooks/07-serve/flashattention.ipynb) |
| [**Salman Alshehri**](https://www.linkedin.com/in/salman-alshehri-a49ab7251/) | [Nanotron](notebooks/02-pretrain/nanotron.ipynb) · [OpenRLHF](notebooks/04-align-rl/openrlhf.ipynb) · [LMDeploy](notebooks/07-serve/lmdeploy.ipynb) |
| [**Waad Alatawi**](https://www.linkedin.com/in/waad-lafi/) | [Megatron-LM / Core](notebooks/02-pretrain/megatron-core.ipynb) · [Unsloth GRPO](notebooks/04-align-rl/unsloth-grpo.ipynb) · [llm-compressor](notebooks/06-compress/llm-compressor.ipynb) · [Open WebUI](notebooks/08-local-edge/open-webui.ipynb) |
| [**Wiam Alatawi**](https://www.linkedin.com/in/wiam-alatawi/) | [NeMo Curator](notebooks/01-data/nemo-curator.ipynb) · [Axolotl](notebooks/03-finetune/axolotl.ipynb) · [EvalPlus](notebooks/05-evaluate/evalplus.ipynb) · [vLLM](notebooks/07-serve/vllm.ipynb) |
| [**Yahya Majrashi**](https://www.linkedin.com/in/yahya-majrashi-756974291/) | [OLMo-core](notebooks/02-pretrain/olmo-core.ipynb) · [Math-Verify](notebooks/04-align-rl/math-verify.ipynb) · [Wanda](notebooks/06-compress/wanda.ipynb) · [ONNX Runtime GenAI](notebooks/08-local-edge/onnx-runtime-genai.ipynb) |
| [**Yasser Altayari**](https://www.linkedin.com/in/yasser-altayari/) | [Label Studio](notebooks/01-data/label-studio.ipynb) · [ms-swift](notebooks/03-finetune/ms-swift.ipynb) · [LiveCodeBench](notebooks/05-evaluate/livecodebench.ipynb) · [NIM](notebooks/07-serve/nvidia-nim.ipynb) |
| [**Yazeed Alhifzi**](https://www.linkedin.com/in/yazeedalhifzi/) | [TorchTitan](notebooks/02-pretrain/torchtitan.ipynb) · [ART](notebooks/04-align-rl/art.ipynb) · [llama.cpp](notebooks/06-compress/llama-cpp.ipynb) · [MLX](notebooks/08-local-edge/mlx.ipynb) |

Supervised by **Eng. Omer Nacar**, Generative AI course, AI Diploma, Tuwaiq Academy.

## 🤝 Contributing

Tools move fast and a notebook can break when a library releases a new version. Contributions are welcome:

- 🐛 **Found a broken notebook?** Open an issue with the cell and the error.
- 🔧 **Fixed it?** Open a pull request; keep the template sections and the baseline comparison.
- ➕ **Missing a tool?** Propose it in an issue, then follow the same template.

## 📖 Citation

```bibtex
@misc{open_llm_toolbox_2026,
  title        = {The Open LLM Toolbox: 90 Hands-on Arabic Notebooks for Open-Source LLM Tools},
  author       = {Nacar, Omer and {AI Diploma Generative AI Cohort}},
  year         = {2026},
  howpublished = {\url{https://github.com/tuwaiq-academy-research/the-open-llm-toolbox}},
  note         = {Tuwaiq Academy}
}
```

## 🙏 Acknowledgements

Huge thanks to the maintainers of every open-source project in this toolbox, and to the creators of the public Arabic datasets used in the notebooks. Each notebook links to the tool's official repository and the data it uses.

<p align="center"><sub>Made with care in Riyadh · Tuwaiq Academy · 2026</sub></p>
