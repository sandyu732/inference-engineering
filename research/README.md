# Research

The single source of truth for our research on LLM serving and the paper(s) that come out of it.

## Focus

We will run many experiments on the **vLLM** and **SGLang** serving frameworks to understand how they
behave when we change the **precision of the model weights** — for example taking an FP16 Llama model
and serving it as FP8 or INT4 — and measure how inference reacts:

- **Speed:** time to first token, time per output token, throughput
- **Capacity:** GPU memory, KV-cache headroom, maximum concurrency
- **Quality:** accuracy / perplexity loss from quantization
- **Framework differences:** how vLLM and SGLang handle the same precision on the same hardware

The experiments live in [`../experiments/`](../experiments/). Based on their results we will write a
research paper, which we aim to publish in the public domain.

## Candidate topics (brainstorming)

> Still being explored — none of these is committed yet. Topics will be narrowed down to one or two
> research questions once early experiments show where the interesting gaps are.

### 1. Quantization and memory engineering — fewer bytes per weight

A 70B model needs 2 bytes per weight in BF16, 1 byte in FP8 and half a byte in INT4:

| Precision | Weights for a 70B model | Fits on one 80 GB GPU? |
|---|---|---|
| BF16 | ~141 GB | No |
| FP8 | ~71 GB | Barely (little room left for KV cache) |
| INT4 | ~35 GB | Yes, with ~45 GB left for KV cache |

Lower precision saves memory and speeds up decode, but costs some answer quality.
**Possible questions:** load the same model in FP8 and INT4 on both vLLM and SGLang and measure memory,
speed (TTFT, TPOT, throughput) and quality. Where is the best trade-off? Does one engine handle a given
format better? How much extra concurrency does the freed KV-cache memory actually buy?

### 2. Multi-GPU serving — tensor vs pipeline parallelism

- **Tensor parallelism (split every matrix):** each GPU holds a slice of every layer and does part of
  every matrix multiply, synchronising over NVLink at every layer. A 70B model on 4 × H100 puts ~35 GB
  of weights on each GPU; the rest holds KV cache.
- **Pipeline parallelism (split the layers):** GPU 1 runs layers 1–20, GPU 2 runs 21–40, and so on.
  Less communication, so it works across servers, but each GPU waits for the previous one unless
  several batches are in flight.

**Possible questions:** how does each engine split one model over 2 (or 4) GPUs, and what is the speed
cost versus a single GPU? When does pipeline parallelism beat tensor parallelism, and why do engines
default to tensor parallelism on a single server?

### 3. Mixture-of-experts serving

How expert parallelism compares to tensor/pipeline parallelism for MoE models, and how each engine
balances load across experts.

### Combining topics

Precision and parallelism interact: an INT4 70B model fits on one GPU, an FP8 one may need two, a BF16
one needs at least two. A study of **"one big GPU with heavy quantization vs several GPUs at higher
precision"** — comparing cost, speed and quality on vLLM and SGLang — could join topics 1 and 2.

## Planned layout

```
research/
├── outline.md        # research question, hypotheses, planned experiments, related work
├── draft/            # the paper manuscript
├── figures/          # generated from ../experiments/ by scripts, never edited by hand
└── references.bib
```
