# Notebooks

Numbered so they read in order; each one stands alone and opens in Colab.

**Naming:** `NN_short_topic_name.ipynb` — two-digit number, lowercase, underscores.
Use a letter suffix for follow-ups to an existing topic (e.g. `03b_paged_attention_block_size_sweep.ipynb`).

## Roadmap

| # | Notebook | Core idea | Status |
|---|---|---|---|
| 00 | [LLM inference from first principles](00_llm_inference_from_first_principles.ipynb) | Forward pass, manual decode loop, KV cache, prefill vs decode, KV memory math, batching, roofline, sampling | ✅ |
| 01 | KV cache deep dive | Cache layouts, MHA vs MQA vs GQA vs MLA, memory fragmentation | ⬜ |
| 02 | Batching & scheduling | Static vs dynamic vs continuous batching, a toy scheduler | ⬜ |
| 03 | PagedAttention | Block tables, on-demand allocation, copy-on-write, a toy implementation | ⬜ |
| 04 | Serving with vLLM | Offline + OpenAI-compatible server, key engine args, reading the logs | ⬜ |
| 05 | Serving with SGLang | RadixAttention, prefix caching, the frontend language | ⬜ |
| 06 | Benchmarking inference | TTFT, TPOT/ITL, throughput, goodput, load generators, SLOs | ⬜ |
| 07 | Attention kernels | FlashAttention, FlashInfer, why IO-awareness matters | ⬜ |
| 08 | Quantization | Weight-only (AWQ/GPTQ), FP8, KV-cache quantization, quality vs speed | ⬜ |
| 09 | Speculative decoding | Draft models, EAGLE, n-gram, acceptance rate math | ⬜ |
| 10 | Structured outputs | Constrained decoding, grammars, JSON schema | ⬜ |
| 11 | Parallelism | Tensor, pipeline, data & expert parallelism | ⬜ |
| 12 | Prefill/decode disaggregation | Chunked prefill, splitting phases across GPUs | ⬜ |
| 13 | Production serving | Autoscaling, routing, LoRA multiplexing, cost per token | ⬜ |

The roadmap is a plan, not a contract: rename/re-order freely as topics take shape.
Status: ⬜ not started · 🟨 in progress · ✅ done

## Conventions for every notebook

1. **Title cell** with a Colab badge and a table of "section → question it answers".
2. **Setup cell** that runs on CPU; GPU-only cells guarded by a flag (`RUN_VLLM = False`).
3. **Measure, then explain** — every claim gets a number or a plot.
4. End with **Key takeaways** and **Exercises**.
5. Commit notebooks with outputs cleared unless the outputs *are* the result
   (then note the hardware in the cell).
