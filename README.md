[![Rahul, AI systems engineer. Open portfolio.](assets/rahul-pai-cover.webp)](https://rahul-pai.vercel.app/)

I am obsessed with building and supporting teams that develop great products to help accomplish the vision.

[Portfolio](https://rahul-pai.vercel.app/) · [Hugging Face](https://huggingface.co/RahulPi) · [PyPI](https://pypi.org/user/RahulGPi/) · [LinkedIn](https://www.linkedin.com/in/rahul-pai17/)

## Agentic Systems

* [**TerraFlow**](https://github.com/RahulGPi/TerraFlow) — An agentic geospatial site-selection engine (**Top 15 / 600+ teams, Hackfest 2025**). Processes satellite imagery via **Google Earth Engine** and a **Random Forest** ML pipeline, with autonomous agents evaluating terrain outputs to identify optimal construction zones.
* [**SOLO**](https://github.com/RahulGPi/ExtremelyFastAgent) — A desktop agent with cross-session memory. Retrieves earlier conversations from SQLite and cites web sources when answering questions about current information.
* [**Scalex**](https://github.com/RahulGPi/Scalex) — A multi-agent voice assistant using **LangChain** and **Model Context Protocol (MCP)** to schedule Google Calendar events, update CSV records, and search the web—cutting task allocation and inventory sourcing time from 2 days to 10 minutes.

## ML Systems & Infrastructure

* [**TriTierCache (`tri-tier`)**](https://github.com/RahulGPi/TriTierCache) — A 3-tier hybrid quantized LLM KV cache engine combining an FP32 recent window, heavy-hitter salient token retention, and a 2-bit asymmetric quantized store with custom **C++ AVX2 SIMD** bit-packing kernels—achieving **~6.2× memory compression** over vanilla Hugging Face `DynamicCache` during long-context CPU decoding. ([PyPI `0.1.0`](https://pypi.org/project/tri-tier/0.1.0/) · [Benchmarks](https://github.com/RahulGPi/TriTierCache/tree/main/benchmarks))
* **Region-Aware FastProtect (RAFT)** — A single-pass deepfake defense pipeline using **YOLOv8n-Face** for landmark-guided spatial targeting and a **ResNet-UNet** to synthesize imperceptible perturbations under L-infinity constraints (`epsilon = 8/255`), demonstrating adversarial resistance against SDXL and ControlNet.
* [**FinQA Distillation Pipeline**](https://github.com/RahulGPi/Multi-Provider-Distillation-Pipeline) — Collects multi-provider model responses to financial reasoning questions, pairs them with reference answers, and exports training data as JSONL.

## Applied ML & Product Builds

* [**Telco**](https://github.com/RahulGPi/Telco) — Telecom analytics and machine learning workflow for modeling customer data and predicting retention outcomes.
* [**ML UI Color Picker**](https://github.com/RahulGPi/ML_UI-Color-Picker) — Machine learning-assisted color picker and palette utility designed for UI workflows.
* [**Pixie**](https://github.com/RahulGPi/Pixie) — Team-built virtual companion app where users complete real-world tasks to earn rewards and care for a virtual pet.
* [**Cmd Logging**](https://github.com/RahulGPi/Cmd_Logging) — Lightweight command-line logging utility for tracking and auditing terminal activity.
## Models & Packages

| Release | Description |
| --- | --- |
| [Qwen SQL Assistant](https://huggingface.co/RahulPi/qwen2.5-1.5B-sql) | `Qwen2.5-1.5B` fine-tuned with QLoRA to generate SQL from natural-language questions and table schemas. |
| [Email Text Formatter](https://huggingface.co/RahulPi/Email_Text_Formatter) | Fine-tuned `Phi-4` model that extracts business asset information from emails and returns structured records. |
| [tri-tier 0.1.0](https://pypi.org/project/tri-tier/0.1.0/) | Python package with C++ AVX2 SIMD kernels for ~6.2× KV-cache compression during long-context CPU inference. |



## Open Source Contributions
* [**Narwhals**](https://github.com/narwhals-dev/narwhals) — [#4182](https://github.com/narwhals-dev/narwhals/pull/4182), [#4334](https://github.com/narwhals-dev/narwhals/pull/4334). 


## Experience

### **MResult** — AI-Ops Engineer Intern *(Aug 2026 – Present)*
* **AWS AI-Ops & RAG Optimization:** Boosted healthcare RAG retrieval relevance by **27%** (mean top-k cosine similarity) by optimizing document chunking pipelines and deploying generative workflows on **AWS Bedrock**.
* **Distributed Backend & Caching:** Slashed API response latency by **78%** across complex medical dataset pipelines by decoupling synchronous **FastAPI** workloads into distributed **Celery** background workers and **Redis** caching layers.

### **Datavex.ai** — Project Intern *(Aug 2025 – Mar 2026)*
* **LLM Deployment & Intelligence:** Deployed fine-tuned LLMs via **Microsoft Foundry** (**99.9% uptime**, **0.3% error rate**), sustaining retrieval accuracy through dynamic **pgvector**-backed RAG pipelines.
* **Automated Data Engineering:** Architected a **Selenium** and Python scraping pipeline parsing 50+ domains and 1,000+ deep links, cutting structured dataset preparation time by **50%**.
* **Cloud Infrastructure & Operations:** Standardized **Azure** deployment environments as primary technical SME, reducing new developer onboarding and ramp-up time by **30%**.

## GitHub Activity

[![Rahul Pai’s contribution calendar for the past 365 days. View activity on GitHub.](assets/activity.svg)](https://github.com/RahulGPi?tab=overview)

<sub>Updated daily through the previous UTC day.</sub>
