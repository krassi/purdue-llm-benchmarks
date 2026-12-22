# purdue-llm-benchmarks

Benchmark results for locally hosted Large Language Models (LLMs): capability suites and a long-context retrieval probe, measured on NVIDIA DGX Spark hardware. The repository holds measurements only. It contains no model weights, no benchmark items, and no model replies.

## Layout

The repository is grouped by model at the first level. Each model folder holds one folder per run.

```
models/
  <model>/
    runs/
      <run-id>/
        results.tsv        one row per suite: score, confidence interval, wall time
        provenance.tsv     what was run, on what, and what the folder includes and omits
        progress.log       the harness log of the run (start, end and score of each suite)
        suites/
          <suite>/
            results_<timestamp>.json   aggregate result file written by the evaluation harness
        suite_windows.tsv  start and end time of each suite (some runs)
        timing_<port>.jsonl  per-request timings without any text (some runs)
        needle-probe/
          summary.json     long-context retrieval probe: context size, trials, accuracy, wall time
```

A run is one model file on one machine configuration with one inference engine and one mode. It produces every suite in the set, so its files stay together.

## Run identifier

`<date>_<variant>_<quant>_<machine>_<engine>_<mode>`

| Field | Meaning | Example |
|---|---|---|
| `date` | Start date of the run | `2026-11-09` |
| `variant` | `abl` for an abliterated build of the model, `stock` for the original | `abl` |
| `quant` | Quantization of the model file | `UD-Q4_K_XL` |
| `machine` | Where the model ran | `spark-cluster` (two DGX Sparks) |
| `engine` | Inference engine | `llamacpp` |
| `mode` | Decoding mode | `nodraft` (no speculative decoding) |

A suffix beginning with `INVALID` marks a run whose results must not be used. Such a run is kept as a record only; the reason is in its `provenance.tsv`.

## Runs

| Model | Run | Status |
|---|---|---|
| `qwen3-235b-a22b` | `2026-11-04_abl_Q4_K_M_spark-cluster_llamacpp_nodraft` | Valid |
| `qwen3.8-flash-next` | `2026-11-09_abl_UD-Q4_K_XL_spark-cluster_llamacpp_nodraft` | Valid |
| `qwen3.8-flash-next` | `2026-12-19_abl_UD-Q4_K_XL_spark-cluster_llamacpp_nodraft-math500-nostop` | Valid; MATH-500 only, rerun with the task stop string removed, two Sparks |
| `qwen3.8-flash-next` | `2026-12-19_abl_UD-Q4_K_XL_spark-1_llamacpp_nodraft-math500-nostop` | Valid; MATH-500 only, same rerun on one Spark |

### Qwen4-35B-A3B on llama.cpp

`models/qwen4-35b-a3b/runs/` holds 12 valid llama.cpp runs from December 2026, all on `spark-1` (one DGX Spark) with the `UD-Q4_K_XL` quant, in stock and abliterated variants. The modes are `nodraft`, `mtp`, `nodraft-x3` and `mtp-x3`. Runs whose mode ends in `-x3` repeat the three thinking-on suites (AIME-25, GPQA-Diamond, MATH-500) at three times the token budget; the other runs cover all nine suites.

`mtp` means the model's multi-token prediction draft layer was used for speculative decoding. Some run identifiers occur on two dates; each is a separate run. These folders also hold `verify.json`, the load check recorded at server start.

## Reading a run

Start with `provenance.tsv`, then read `results.tsv`.

`provenance.tsv` is a two-column table (field, value). It names the model file, variant, quantization, machine, engine build and mode, states whether the run is valid, and carries a `note` field with the caveats that apply to the scores. Read the note before using any number from the run.

`results.tsv` has one row per suite:

| Column | Meaning |
|---|---|
| `suite` | Suite name (see the table below) |
| `N` | Number of items scored |
| `metric` | The metric the score reports |
| `score`, `stderr` | Score between 0 and 1, and its standard error |
| `ci95_lo`, `ci95_hi` | 95 % confidence interval |
| `wall_s`, `wall_hms` | Wall time of the suite |
| `avg_tok_per_item` | Mean generated tokens per item |
| `notes` | Run settings (thinking mode, token budget, client concurrency) and any caveat for that row |

The files under `suites/` are the aggregate result files of the evaluation harness. They record the task configuration, sampling settings, seeds and software versions of each suite, without per-item data.

## Suites

| Suite | Benchmark | Items run | Metric |
|---|---|---|---|
| `humaneval` | HumanEval+ | 164 | pass@1 on the extended tests |
| `mbpp` | MBPP+ | 378 | pass@1 on the extended tests |
| `gsm8k500` | GSM8K | 500 | exact match, flexible extraction |
| `math500` | MATH-500 | 150 | `math_verify` |
| `aime25` | AIME 2025 | 30 | exact match |
| `bbh40` | BIG-Bench Hard | 1,080 (40 per task, 27 tasks) | exact match, flexible extraction |
| `mmlu_pro1000` | MMLU-Pro | 1,000 | exact match, flexible extraction |
| `gpqa_diamond` | GPQA-Diamond | 198 | exact match, flexible extraction |
| `ifeval` | IFEval | 541 | prompt-level strict accuracy |
| `needle-probe` | Single-needle long-context retrieval probe | a few trials per context size (`n` in `summary.json`) | share of trials that return the one planted fact |

Several suites run on a subset of the published benchmark, and the token budgets and thinking modes differ by suite. These scores are therefore not directly comparable to leaderboard figures.

HumanEval+ and MBPP+ are scored by a separate tool and have a row in `results.tsv` but no folder under `suites/`.

## Caveats

- **MATH-500.** The thinking-on MATH-500 score of the 2026-11-09 Qwen3.8-Flash-Next run is a harness artifact (a task stop string cut the reasoning text short) and is not a valid capability figure. The `note` field of that run explains the substitute rows. The two `math500-nostop` runs of 2026-12-19 repeat the suite with the stop string removed; they differ from each other in the number of nodes and in server settings (see each `provenance.tsv`).
- **Exact match on MATH-500.** `math_verify` is the metric; the `exact_match` value in the harness files is not informative.

## What stays out

Per-item samples and model replies, generated code, and server logs are not stored here. Some benchmarks (GPQA among them) ask that their items not be posted online, and the per-item files contain them.

## License

See `LICENSE`.
