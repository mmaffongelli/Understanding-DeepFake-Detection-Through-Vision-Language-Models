# Understanding DeepFake Detection Through Vision-Language Models

This repository contains the research and implementation for the Master's Thesis: **"Understanding DeepFake Detection through Vision-Language Models: Prompting with Technical Visual Cues"**.

## 📌 Overview

As generative models make it increasingly difficult to distinguish between authentic and synthetic images, the need for transparent and accurate detection systems grows. This project explores the use of **Vision-Language Models (VLMs)**—multimodal architectures not specifically trained for forensics—to perform binary image classification (Real vs. Fake).

The core innovation is a **dynamic prompting strategy** that translates technical visual artifacts (e.g., lighting, texture, edge sharpness) into natural language descriptions to guide the model's reasoning.

---

## 🚀 Key Features

**Zero-Shot Evaluation:** Testing of general-purpose VLMs including **InstructBLIP, Qwen VL, InternVL, Idefics2, and LLaVA-Next**.

**Dynamic Prompting Pipeline:** A modular system that extracts forensic cues (lighting consistency, depth discontinuity, etc.) via computer vision and synthesizes them into coherent paragraphs using an LLM.

**Domain Adaptation:** Implementation of **LoRA (Low-Rank Adaptation)** for task-specific fine-tuning.

**Explainability Analysis:** Investigation into attention mechanisms to understand how VLMs process forensic descriptions versus classification tokens.

---

## 🛠 Methodology

The project follows a structured pipeline combining multimodal reasoning with technical feature analysis:

1. **Technical Analysis:** Extraction of visual cues such as edge sharpness, texture, and semantic coherence.


2. **Prompt Generation:** Feeding extracted features into an LLM to generate a "dynamic prompt" ().


3. **VLM Classification:** The image and the dynamic prompt are processed by the VLM for final classification.


### Datasets

**SIDA (Social media Image Detection Dataset):** Used for primary benchmarking.

**AI vs Real (192-Class Scene Image Dataset):** Used for generalization testing and fine-tuning.

---

## 📈 Key Results

**Prompting Impact:** Models with strong visual grounding perform best in zero-shot contexts, but dynamic prompts benefit most those models optimized for complex instructions.

**Fine-Tuning:** LoRA fine-tuning significantly improves accuracy, particularly when combined with static prompts, by aligning the model with the forensic domain.

**Attention Bottleneck:** Analysis shows models often focus on the final classification tokens (e.g., "FAKE") rather than the detailed forensic descriptions in the prompt.

---

## 🎓 Author & Supervisor

**Candidate:** Mattia Maffongelli
**Supervisor:** Prof. Irene Amerini 


