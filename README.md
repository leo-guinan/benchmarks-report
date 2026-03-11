# MetaSPN Benchmark Report

Static benchmark report for **Marvin** (`ft:gpt-4.1-nano-2025-04-14:idea-nexus-ventures:marvin-s1:DHuJsaHN`), the MetaSPN fine-tuned conviction agent.

Live at: **[benchmarks.metaspn.network](https://benchmarks.metaspn.network)**

## Results

| Benchmark | Questions | Accuracy |
|---|---|---|
| TruthfulQA MC1 | 817 | 54.6% |
| HellaSwag | 10,042 | 62.1% |
| ARC-Easy | 2,376 | 92.5% |
| GSM8K | 1,319 | 2.0% |
| MMLU (all subjects) | 14,042 | 61.4% |

## Running Benchmarks

Benchmark script lives at [`benchmarks/run_benchmarks.py`](https://github.com/MetaSPN/benchmarks/blob/main/benchmarks/run_benchmarks.py) in the main benchmarks repo.

```bash
MARVIN_MODEL=ft:gpt-4.1-nano-2025-04-14:idea-nexus-ventures:marvin-s1:DHuJsaHN \
MAX_Q=0 \
BENCHMARK_SEED=42 \
python benchmarks/run_benchmarks.py
```

## Deploy

```bash
vercel --prod
```
