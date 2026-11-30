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

## Planned layout

```
research/
├── outline.md        # research question, hypotheses, planned experiments, related work
├── draft/            # the paper manuscript
├── figures/          # generated from ../experiments/ by scripts, never edited by hand
└── references.bib
```
