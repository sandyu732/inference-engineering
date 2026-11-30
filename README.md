# Inference Engineering

Hands-on notebooks, benchmarks and research on **LLM inference & serving** — from first principles
(what a forward pass is, why the KV cache exists) to production engines (**vLLM**, **SGLang**),
and original research on how model precision affects serving.

## Repository layout

```
inference-engineering/
├── notebook/      # Jupyter labs per topic: a starter notebook + a from-scratch deep dive (Colab-ready)
├── experiments/   # Benchmarks across serving frameworks and parameters: configs, scripts, results
└── research/      # Research questions, findings and the paper we intend to publish
```

| Folder | What goes here |
|---|---|
| [`notebook/`](notebook/) | Two notebooks per topic: **starter** (the concept in its simplest form, using high-level APIs) and **deep dive** (the same concept implemented with real code and the underlying math, no abstractions) |
| [`experiments/`](experiments/) | Every inference experiment we run — benchmarking vLLM vs SGLang, engine parameters, hardware, precision — each reproducible from its own config |
| [`research/`](research/) | The single source of truth for our research and the resulting paper(s) |

## Running the notebooks

Every notebook has an **Open in Colab** badge. Locally:

```bash
pip install -r requirements.txt
jupyter lab
```

GPU-only cells (e.g. vLLM / SGLang) are guarded by a flag and skipped on CPU.
