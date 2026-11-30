# Notebooks

Each topic is covered by **two notebooks**:

| Type | File suffix | Purpose |
|---|---|---|
| **Starter** | `_starter.ipynb` | The concept explained in the simplest possible way, using high-level APIs. Fast to run, good for intuition. |
| **Deep dive** | `_deep_dive.ipynb` | The same concept rebuilt with real code: the math implemented by hand, every effect measured, no black boxes. |

Read the starter notebook first, then the deep dive to see what is happening underneath.

**Naming:** `NN_topic_name_starter.ipynb` / `NN_topic_name_deep_dive.ipynb` — two-digit number, lowercase, underscores.
Both notebooks of a topic share the same `NN_topic_name` prefix so they sort together.

## Index

| # | Topic | Starter | Deep dive | Core ideas |
|---|---|---|---|---|
| 00 | LLM inference fundamentals | [✅](00_llm_inference_fundamentals_starter.ipynb) | [✅](00_llm_inference_fundamentals_deep_dive.ipynb) | Forward pass, manual decode loop, KV cache, prefill vs decode, KV memory math, batching, roofline, sampling |
| 01 | KV cache | ⬜ | ⬜ | Cache layouts, MHA vs MQA vs GQA vs MLA, memory fragmentation |
| 02 | Batching & scheduling | ⬜ | ⬜ | Static vs dynamic vs continuous batching, a toy scheduler |
| 03 | PagedAttention | ⬜ | ⬜ | Block tables, on-demand allocation, copy-on-write |
| 04 | Serving with vLLM | ⬜ | ⬜ | Offline + OpenAI-compatible server, key engine args |
| 05 | Serving with SGLang | ⬜ | ⬜ | RadixAttention, prefix caching, the frontend language |
| 06 | Benchmarking inference | ⬜ | ⬜ | TTFT, TPOT/ITL, throughput, goodput, SLOs |
| 07 | Attention kernels | ⬜ | ⬜ | FlashAttention, FlashInfer, IO-awareness |
| 08 | Quantization | ⬜ | ⬜ | FP16 → FP8 / INT8 / INT4 weights, KV-cache quantization, quality vs speed |
| 09 | Speculative decoding | ⬜ | ⬜ | Draft models, EAGLE, n-gram, acceptance rate math |
| 10 | Structured outputs | ⬜ | ⬜ | Constrained decoding, grammars, JSON schema |
| 11 | Parallelism | ⬜ | ⬜ | Tensor, pipeline, data & expert parallelism |
| 12 | Prefill/decode disaggregation | ⬜ | ⬜ | Chunked prefill, splitting phases across GPUs |

Topics will be renamed and re-ordered as they take shape.
Status: ⬜ not started · 🟨 in progress · ✅ done

## Conventions for deep-dive notebooks

1. **Title cell** with a Colab badge, a link to its starter companion, and a "section → question it answers" table.
2. **Setup cell** that runs on CPU; GPU-only cells guarded by a flag (`RUN_VLLM = False`).
3. **Implement, then measure** — every claim gets code, a number or a plot.
4. End with **Key takeaways** and **Exercises**.
5. Commit with outputs cleared unless the outputs *are* the result (then note the hardware).
