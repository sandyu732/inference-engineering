# Experiments

Reproducible benchmarks. One folder per experiment:

```
experiments/
└── YYYY-MM-DD_short_name/
    ├── README.md      # hypothesis, setup, result, conclusion
    ├── config.yaml    # model, engine + version, engine args, workload
    ├── run.py / run.sh
    └── results/       # raw CSV/JSON (small files only; large ones → Drive, link them)
```

Always record: GPU model & count, driver/CUDA, engine version, model + dtype, workload (prompt/output length
distribution, request rate, concurrency). A number without its setup is not a result.
