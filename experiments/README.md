# Experiments

The single place for every inference experiment we run: benchmarking and inference engineering across
**different serving frameworks** (vLLM, SGLang, …) and **different parameters** — model and precision
(FP16, FP8, INT4, …), batch size and concurrency, context length, engine settings (KV-cache size,
chunked prefill, CUDA graphs, speculative decoding, …) and hardware.

Results here are the raw evidence behind [`../research/`](../research/).

## Layout

One folder per experiment:

```
experiments/
└── YYYY-MM-DD_short_name/
    ├── README.md      # hypothesis, setup, result, conclusion
    ├── config.yaml    # model, engine + version, engine args, workload
    ├── run.py / run.sh
    └── results/       # raw CSV/JSON (small files only; link large ones)
```

## What every experiment must record

GPU model & count, driver/CUDA version, engine and version, model + dtype/quantization, workload
(prompt/output length distribution, request rate, concurrency). A number without its setup is not a result.
