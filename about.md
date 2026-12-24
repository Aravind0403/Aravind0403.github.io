---
layout: about
title: About
permalink: /about/
description: "Founder & Distributed Systems / ML Infrastructure Engineer at Anavind Labs. Nine years across Microsoft, Amazon, and LLM serving & GPU systems."
---

Most infrastructure engineering is defined by its failure modes, not its happy paths.

I spent six years proving that across large production fleets—Microsoft’s 17,000-service metadata control plane (99.99% availability) and Amazon’s 24×7 Alexa hardware scheduler (50+ device categories)—before spending the last three years building **[Anavind Labs](https://anavindlabs.com/)** around one question: *what actually breaks between an LLM request arriving at a gateway and tokens leaving a GPU?*

That question pulled me across the full stack: catching silent training-data truncation before GPUs allocate ([`trainsight-preflight`](https://pypi.org/project/trainsight-preflight/)), discovering head-of-line queue inversions under burst traffic ([Clairvoyant](https://arxiv.org/abs/2606.07248)), trading goodput cleanly for tail latency ([Aether Control](https://github.com/Aravind0403/aether-control-llm-infra)), bridging mismatched GPUs and fail-closed cluster placement ([HeteroDisagg](https://github.com/Aravind0403/HeteroDisagg) and [Kube-Sentinel](https://github.com/Aravind0403/Kube-Sentinel)), tuning `8×H200` decode kernels ([Open Kernel Challenge](https://github.com/Aravind0403/open-kernel-challenge/blob/master/serving/patch_v3_adaptive.diff)), and fixing async recovery and quantization crashes upstream in **[vLLM](https://github.com/vllm-project/vllm/pull/65159)** and **[SGLang](https://github.com/sgl-project/sglang/pull/39741)**.

Every post on this blog keeps the caveats next to the wins—documenting the failure cliffs, negative results, and runtime edges from real hardware. Structured system dossiers, hardware baselines, and live PR trackers live at **[anavindlabs.com](https://anavindlabs.com/)** ([Research](https://anavindlabs.com/research.html) · [Upstream PRs](https://anavindlabs.com/upstream.html) · [Benchmarks](https://anavindlabs.com/benchmarks.html)). If you’re working on similar distributed or inference problems, I’m always glad to trade notes.

---

*Lab: [anavindlabs.com](https://anavindlabs.com/)*  
*GitHub: [Aravind0403](https://github.com/Aravind0403)*  
*LinkedIn: [aravind-sundaresan](https://www.linkedin.com/in/aravind-sundaresan/)*  
*arXiv: [2606.07248](https://arxiv.org/abs/2606.07248)*  
*PyPI: [trainsight-preflight](https://pypi.org/project/trainsight-preflight/)*  
*Community: MLCommons Individual Observer Member · TritonNext 2027 Speaker*  
*Email: [aravind@anavindlabs.com](mailto:aravind@anavindlabs.com)*
