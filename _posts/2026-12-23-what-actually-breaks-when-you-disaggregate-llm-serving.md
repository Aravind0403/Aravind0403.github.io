---
layout: post
title: "What Actually Breaks When You Disaggregate LLM Serving"
subtitle: "Three lessons I learned the hard way—inspired by Callosum’s unusually honest Arbor I–III posts."
description: "Three failure-hygiene lessons from vLLM, SGLang, and Kubernetes when disaggregated LLM serving crosses saturation, aborts mid-flight, or drops a KV handoff."
date: 2026-12-23
image: /assets/images/three_failure_hygiene_rules.png
hardware: "RTX 4090 · B300 · GKE (3-node)"
dossier: https://anavindlabs.com/research.html#heterodisagg
github: https://github.com/Aravind0403/HeteroDisagg
badges:
  - kind: measured
    label: "Measured Silicon"
  - kind: merged
    label: "vLLM #65159 Merged"
  - kind: negative
    label: "Disclosed Trade-Offs"
---

Most infrastructure blog posts only show the good graphs. You see the clean frontier, the `3×` speedup, the happy path—and you’re left guessing what happened at 2 AM when traffic spiked or a worker died.

That’s why Callosum’s [Arbor I–III](https://www.callosum.com/blog/introducing-arbor) series stuck with me this week. Right alongside the wins, they published the cliffs:
- When they pulled 8 GPUs away from an already-busy model at **`1.30×` load** ([Arbor III](https://www.callosum.com/blog/arbor-adaptation)), roughly **28% of requests aborted** and attainment on that model collapsed to **`0.18%`**.
- When stock vLLM admitted every incoming coding-agent session without a cap ([Arbor II](https://www.callosum.com/blog/arbor-world-model)), it pinned **`96%` of host DRAM**, choked NVMe writes down to `0.16 GB/s`, and ended up recomputing **`54%` of prompt tokens** it had already processed.

Reading those numbers felt very familiar. Arbor focuses on making serving *faster and smarter*. The flip side—the part that rarely makes it into launch posts—is **what happens in the ugly seconds when load crosses the knee, a client hangs up, or a cache transfer fails.**

If you’re building or operating disaggregated serving (even if you’ve never heard of my code), here are three mental models that keep paying for themselves.

![Three Failure-Hygiene Rules for Elastic Disaggregated Serving](/assets/images/three_failure_hygiene_rules.png)

---

## 1. Borrowing from a drowning neighbor sinks both boats

When one model surges and another looks idle, moving GPUs over feels obvious. The trap is that **latency doesn’t degrade smoothly near saturation—it falls off a cliff.** Pulling capacity from a pool that’s barely keeping up doesn’t share the pain evenly; it pushes the donor into aborts and timeout cascades.

Two practical habits prevent that:
- **Make safety checks boring and local.** Don’t ask a slow optimizer, ML ranker, or remote sidecar whether it’s safe to shed load or steal a replica. Keep hard constraints (*is this donor still healthy? is this workload allowed on Spot?*) deterministic and fail-closed—so if your smart scoring service crashes, rankings degrade gracefully instead of breaking your invariants.[^1]
- **Be honest about the cost of saying “no.”** In my own open-loop overload tests on an RTX 4090 running vLLM (`48 RPS`, `58,528` requests total), letting every request in broke the `2.5 s` latency target (`2.57 s` E2E P99). Capping concurrency cleanly held admitted requests at **`1.50 s` E2E P99**—but forced me to shed excess requests and give up **`32.7%` of goodput**.[^2] There’s no free lunch here; you’re always choosing between *fast for who gets in* and *serving more total requests slowly*. (Arbor II makes the exact same honest trade: finishing `3.9×` more sessions came with a `138-minute` median wait to start.)

> **Takeaway:** Treat scaling *down* a donor the same way you treat admitting a new request—check headroom first, fail closed, and always publish the wait/shedding price next to the latency win.

---

## 2. In an async pipeline, failures happen in the past

This is the single most counterintuitive bug class I’ve run into in LLM serving.

When a scheduler pipelines work ahead of the GPU to keep hardware busy, **by the time you hear that something failed, the system has already moved on.** Two real-world examples make this click:

- **Running on top of garbage:** Suppose a request tries to load its KV cache from another worker, and that load fails. In a synchronous world, you just stop and recompute. In a pipelined scheduler, *later steps are already queued on the GPU* reading from those bad cache blocks. If you only roll back the one step that reported the error, those later steps keep marching forward—crashing internal token counters, poisoning the shared prefix cache, and hanging any other request that tries to reuse it. Fixing that in **vLLM** meant throwing away *every* downstream in-flight guess, evicting the bad cache blocks immediately, and letting the request restart cleanly from scratch—turning a **`>600s` hang** on B300 into a **`64.99s` passing run**.[^3]
- **Cleaning up something that doesn’t exist yet:** In disaggregated prefill/decode serving, a client can abort while its transfer metadata is still trickling in from multiple decode peers—*before* prefill has even created a sender object for that request. If your cleanup code only runs when a sender finishes, those half-formed rooms sit in memory forever until the worker runs out of RAM. Worse, if you blindly delete the room immediately, a late packet from a slow peer can silently resurrect it five milliseconds later. The clean pattern in **SGLang** is simple: don’t delete while bytes are actively in flight, wait for writes to drain, then purge the room *and* leave a tiny bounded tombstone behind so late arrivals get ignored.[^4]

> **Takeaway:** Anytime you overlap work with communication, ask two questions on every error path: *“What already got queued assuming this succeeded?”* and *“What happens if the cancel arrives before the setup—or a late retry arrives after the cleanup?”*

---

## 3. “Bytes arrived” is not the same thing as “ready to decode”

Moving a KV cache across machines or vendors (like Arbor I’s AMD-to-RNGD bridge) is where subtle bugs love to hide. It’s tempting to wrap the whole transfer in a single acknowledgment: send the cache, wait for the receiver to say “done.”

The problem is that a single ACK mixes together two completely different things—**network latency** and **receiver-side decoding health**. When a handoff gets slow or fails, you can’t tell whether the link stalled, the reshape choked, or the metadata didn’t match.

Splitting the handshake into two tiny signals fixes both:
1. **Transport ACK:** sent the instant raw bytes land in memory (clean network timing).
2. **Readiness verdict:** sent only after the receiver checks model checkpoint hash, dtype, shapes, and head coverage—and fails closed if anything doesn’t line up.[^5]

A quick bonus lesson from testing that bridge across links: **compression isn’t automatically a win.** On fast local links or short prompts, encoding overhead easily costs more than the bytes you save—and lossy wire quantization can occasionally blow up accuracy on specific prompt lengths in ways that smooth averages hide. Always keep an uncompressed control and test real token outputs, not just cosine similarity.

> **Takeaway:** Separate *did it arrive?* from *is it safe to run?*—and never skip a sanity check just because the transfer succeeded.

---

## Where I’m Looking Next

The next piece I want to test on a single GPU is **session-aware admission** (inspired by Arbor II): passing lightweight session identity and completion signals into the gateway so paused multi-turn agents don’t thrash each other’s cache—while letting subagents bypass the gate so a parent never deadlocks waiting on a child.

If you’ve hit weird saturation cliffs, abort storms, or async KV bugs in your own serving stack, I’d genuinely love to trade notes.

---

*Notes & receipts (for anyone who wants to inspect the code or raw data):*
- Callosum Arbor: [Introducing Arbor](https://www.callosum.com/blog/introducing-arbor) · [I: Specialisation](https://www.callosum.com/blog/arbor-specialisation) · [II: Shared World Model](https://www.callosum.com/blog/arbor-world-model) · [III: Continuous Adaptation](https://www.callosum.com/blog/arbor-adaptation) (Dec 16, 2026)

[^1]: Kubernetes scheduler prototype separating deterministic Go `Filter` safety checks from circuit-broken scoring: [`Aravind0403/Kube-Sentinel`](https://github.com/Aravind0403/Kube-Sentinel) (3-node non-GPU GKE validation; breaker cycle verified in `-race` subprocess tests).
[^2]: Open-loop RTX 4090 vLLM `0.7.2` serving benchmark (`Qwen2.5-1.5B-Instruct`, 48 paired runs): [`Aravind0403/aether-control-llm-infra`](https://github.com/Aravind0403/aether-control-llm-infra). Near the `35 RPS` knee, bounded-queue admission also cut shedding by `55%` vs. a static cap.
[^3]: [vLLM `#65159`](https://github.com/vllm-project/vllm/pull/65159) (merged Dec 15, 2026; B300 E2E verified by `@xsxszab`, plus 446 passing GPU unit tests).
[^4]: [SGLang `#39623`](https://github.com/sgl-project/sglang/pull/39623) (open, mergeable `+24/-1` prod-line follow-up to `#58401`; 44 local unit tests pass, upstream GPU CI pending `/tag-and-rerun-ci`).
[^5]: Cross-node KV handoff prototype with two-phase `ACKT` / `VALP` / `VALF` framing: [`Aravind0403/HeteroDisagg`](https://github.com/Aravind0403/HeteroDisagg) (cross-host run: `float16`, `tp=1→1`, `S=7` over SSH tunnel; also logs an open FP8 divergence at `S=64`, `cos=0.5177`).
