# Inference Engineering

Hands-on notes, notebooks and experiments on **LLM inference & serving** — from first principles
(what a forward pass is, why the KV cache exists) to production engines (**vLLM**, **SGLang**) and
original research.

## Repository layout

```
inference-engineering/
├── notebook/      # Jupyter labs, numbered from fundamentals → advanced (Colab-ready)
├── notes/         # Written notes per topic + exported sketches / boards (notes/_assets/)
├── experiments/   # Reproducible benchmarks: configs, scripts, raw results
└── paper/         # Research paper: draft, figures, references
```

| Folder | What goes here | Rule of thumb |
|---|---|---|
| [`notebook/`](notebook/) | Executable, self-explanatory labs | Each notebook teaches **one** idea and measures it |
| [`notes/`](notes/) | My own explanations, derivations, diagrams | Same number as the related notebook |
| [`experiments/`](experiments/) | Benchmark runs that may feed the paper | Every result has the config + hardware that produced it |
| [`paper/`](paper/) | Paper draft, figures, bibliography | Figures are generated from `experiments/`, never hand-edited |

## Learning roadmap

See [`notebook/README.md`](notebook/README.md) for the full list and status.

## Running the notebooks

Every notebook has an **Open in Colab** badge. Locally:

```bash
pip install -r requirements.txt
jupyter lab
```

GPU-only cells (e.g. vLLM / SGLang) are guarded by a flag and skipped on CPU.
