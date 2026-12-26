[![Rahul, AI systems engineer. Open portfolio.](assets/rahul-pai-cover.webp)](https://rahul-pai.vercel.app/)

I am obsessed with building and supporting teams that develop great products to help accomplish the vision.

[Portfolio](https://rahul-pai.vercel.app/) · [Hugging Face](https://huggingface.co/RahulPi) · [PyPI](https://pypi.org/user/RahulGPi/) · [LinkedIn](https://www.linkedin.com/in/rahul-pai17/)

## Agentic Systems

- [**TerraFlow**](https://github.com/RahulGPi/TerraFlow) uses Google Earth Engine and a Random Forest model to process satellite imagery, then runs agents over the outputs to find optimal construction zones. Top 15 out of 600+ teams at Hackfest 2025.
- [**SOLO**](https://github.com/RahulGPi/ExtremelyFastAgent) is a desktop agent with cross-session memory. It pulls earlier conversations from SQLite and cites web sources when answering questions about current information.
- [**Scalex**](https://github.com/RahulGPi/Scalex) is a multi-agent voice assistant built with LangChain and MCP. It schedules Google Calendar events, updates CSV records, and searches the web from spoken requests, cutting task allocation and inventory sourcing from 2 days to 10 minutes.

## ML Systems & Infrastructure

- [**Bommy**](https://github.com/RahulGPi/Bommy) is an offline CPU text-to-speech model for a natural female Indian English voice, handling Indian names, cities, acronyms (UPI, OTP, GST), and casual Hinglish. Built on a 38.11M-parameter Conditional Flow-Matching TTS (Matcha-TTS / OT-CFM) + ALBERT-base-v2 + Vocos-24kHz architecture with 1,747 Indian English IPA pronunciation entries, it ships as a 148.07 MB FP32 ONNX model running on ONNX Runtime only (no PyTorch or Transformers) at 6.3× real-time on 4 CPU threads (`0.1587` mean RTF, `0.425 s` load time). ([Hugging Face](https://huggingface.co/RahulPi/Bommy))
- [**TriTierCache (`tri-tier`)**](https://github.com/RahulGPi/TriTierCache) is a 3-tier KV cache engine for long-context CPU decoding. It pairs an FP32 recent window and heavy-hitter token retention with a 2-bit asymmetric quantized store backed by custom C++ AVX2 SIMD bit-packing kernels, hitting ~6.2× memory compression over Hugging Face `DynamicCache`. ([PyPI `0.1.0`](https://pypi.org/project/tri-tier/0.1.0/) · [Benchmarks](https://github.com/RahulGPi/TriTierCache/tree/main/benchmarks))
- **Region-Aware FastProtect (RAFT)** is a single-pass deepfake defense pipeline. It uses YOLOv8n-Face for landmark-guided targeting and a ResNet-UNet to generate imperceptible perturbations under L-infinity constraints (`epsilon = 8/255`), holding up against SDXL and ControlNet pipelines.
- [**FinQA Distillation Pipeline**](https://github.com/RahulGPi/Multi-Provider-Distillation-Pipeline) collects responses to financial reasoning questions across multiple model providers, pairs them with reference answers, and exports training data as JSONL.

## Applied ML & Product Builds

- [**Telco**](https://github.com/RahulGPi/Telco) is a telecom analytics and ML pipeline for modeling customer data and predicting churn.
- [**ML UI Color Picker**](https://github.com/RahulGPi/ML_UI-Color-Picker) is an ML-assisted color picker and palette tool for UI workflows.
- [**Pixie**](https://github.com/RahulGPi/Pixie) is a team-built virtual companion app where users complete real-world tasks to earn rewards and care for a virtual pet.
- [**Cmd Logging**](https://github.com/RahulGPi/Cmd_Logging) is a lightweight CLI utility for logging and auditing terminal activity.

## Models & Packages

| Release | Description |
| --- | --- |
| [Bommy](https://huggingface.co/RahulPi/Bommy) | 38.11M-parameter Conditional Flow-Matching TTS (Matcha-TTS / OT-CFM) + ALBERT-base-v2 + Vocos-24kHz ONNX model for Indian English and Hinglish, running at 6.3× real-time on CPU with ONNX Runtime only. |
| [Qwen SQL Assistant](https://huggingface.co/RahulPi/qwen2.5-1.5B-sql) | `Qwen2.5-1.5B` fine-tuned with QLoRA to generate SQL from a question and table schema. |
| [Email Text Formatter](https://huggingface.co/RahulPi/Email_Text_Formatter) | Fine-tuned `Phi-4` model that extracts business asset information from emails and returns structured records. |
| [tri-tier 0.1.0](https://pypi.org/project/tri-tier/0.1.0/) | Python package with C++ AVX2 SIMD kernels for ~6.2× KV-cache compression during long-context CPU inference. |

## Open Source Contributions

- [**Narwhals**](https://github.com/narwhals-dev/narwhals) — [#4182](https://github.com/narwhals-dev/narwhals/pull/4182), [#4334](https://github.com/narwhals-dev/narwhals/pull/4334).

## Experience

### **MResult** — AI-Ops Engineer Intern *(Aug 2026 – Present)*

- Improved healthcare RAG retrieval relevance by 27% (mean top-k cosine similarity) by tuning document chunking pipelines and deploying workflows on AWS Bedrock.
- Cut API response latency by 78% on medical dataset pipelines by moving synchronous FastAPI workloads to Celery background workers with Redis caching.

### **Datavex.ai** — Project Intern *(Aug 2025 – Mar 2026)*

- Deployed fine-tuned LLMs on Microsoft Foundry (99.9% uptime, 0.3% error rate) alongside dynamic pgvector-backed RAG pipelines.
- Built a Selenium and Python scraping pipeline covering 50+ domains and 1,000+ deep links, cutting structured dataset prep time by 50%.
- Standardized Azure deployment environments as the primary technical SME, reducing new developer onboarding time by 30%.

## GitHub Activity

[![Rahul Pai’s contribution calendar for the past 365 days. View activity on GitHub.](assets/activity.svg)](https://github.com/RahulGPi?tab=overview)

<sub>Updated daily through the previous UTC day.</sub>
