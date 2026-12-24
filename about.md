---
layout: about
title: About
permalink: /about/
description: "Founder & LLM Inference / ML Infrastructure Engineer at Anavind Labs. Nine years across Microsoft, Amazon, and GPU/LLM serving systems."
---

I am an inference and distributed systems engineer (**9 years total**) and founder of **[Anavind Labs](https://anavindlabs.com/)**. Before going independent in late 2023, I spent 6+ years building high-availability control planes and fleet orchestration at **Microsoft R&D India** (Azure Service Tree governing 17,000+ microservices at 99.99% availability) and **Amazon Development Centre** (Alexa/FireOS Device Farm scheduling across 50+ device categories at 98.4% uptime)—building systems that handle load quietly and fail gracefully.

My recent work sits at the boundary between scheduling, serving runtime internals, and GPU hardware limits:

- **Upstream Engine Internals & Hopper Kernels:** Authored merged fixes in **[vLLM (`#65159`)](https://github.com/vllm-project/vllm/pull/65159)** (`AsyncScheduler` KV load-failure recovery turning a `>600s` B300 hang into a `64.99s` pass) and **[SGLang (`#39741`)](https://github.com/sgl-project/sglang/pull/39741)** (Qwen3.5 GDN quantization fallback), alongside active PRs across `vLLM`, `SGLang` (`#39623` P/D abort room purge), and `vllm-torchtpu`. In Meta × Paradigm’s `8×H200` Open Kernel Challenge, landed 1 of 356 passing Serving Track PRs (`1.0782×` lossless via SM90 NVLink multicast, [`patch_v3_adaptive.diff`](https://github.com/Aravind0403/open-kernel-challenge/blob/master/serving/patch_v3_adaptive.diff)) and verified 4/4 Kernel Track decode optimizations (`1.090×–1.256×` composite; `2.33×` router GEMV single-token).
- **[Clairvoyant](https://arxiv.org/abs/2606.07248) & [Aether Control](https://github.com/Aravind0403/aether-control-llm-infra):** Drop-in Go predictive SJF routing proxy (`0.029 ms` P99 ONNX classifier, cutting short-request burst P50 latency `70–76%` and trace-replay TTFT `83.6%`), paired with an OpenAI-compatible SSE gateway quantifying overload admission vs. goodput across 48 paired runs (`58,528` requests).
- **[HeteroDisagg](https://github.com/Aravind0403/HeteroDisagg) & [Kube-Sentinel](https://github.com/Aravind0403/Kube-Sentinel):** Cross-architecture P/D KV-cache disaggregation prototype (`RTX 3090 → RTX 4090`, split `ACKT`/`VALP` handshakes, FP8 wire compression, `ACD` roofline RFC), plus a native Go Kubernetes GPU scheduler plugin (`Filter`/`Score` + gRPC telemetry + 3-state circuit breaker, validated across 8 GKE acceptance scenarios).
- **Training Verification & Community:** Published **[`trainsight-preflight`](https://pypi.org/project/trainsight-preflight/)** (`PyPI`, SFT/DPO causal loss-mask validator), **[ServiceScope](https://github.com/Aravind0403/ServiceScope-v2)** polyglot AST dependency analyzer, **MLCommons Individual Observer Member**, and accepted speaker for **TritonNext 2027**.

For structured system dossiers, hardware baselines, and live PR status, see **[anavindlabs.com](https://anavindlabs.com/)** ([Research Dossiers](https://anavindlabs.com/research.html) · [Upstream PRs](https://anavindlabs.com/upstream.html) · [Benchmarks & Provenance](https://anavindlabs.com/benchmarks.html)).

This blog is where I write about what the benchmarks miss—the failure modes, edge cases, and lessons from live runs.

---

*Lab: [anavindlabs.com](https://anavindlabs.com/)*  
*GitHub: [Aravind0403](https://github.com/Aravind0403)*  
*LinkedIn: [aravind-sundaresan](https://www.linkedin.com/in/aravind-sundaresan/)*  
*arXiv: [2606.07248](https://arxiv.org/abs/2606.07248)*  
*PyPI: [trainsight-preflight](https://pypi.org/project/trainsight-preflight/)*  
*Email: [aravind@anavindlabs.com](mailto:aravind@anavindlabs.com)*
