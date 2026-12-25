# Data dictionary

- `benchmark_scores/`: benchmark scoring and audit files. Multiple versions are retained; use corrected/final files where clearly marked.
- `ifeval_official_inputs/`: model responses supplied as inputs to IFEval evaluation.
- `ifeval_scores/`: strict and loose evaluation output records.
- `performance_metrics/`: raw local inference efficiency measurements.
- `raw_outputs/`: original benchmark-generation records and pilot/intermediate outputs.
- `FINAL_RESULTS_SUMMARY.*`: canonical comparison results for the report.
- `visualizations/`: generated charts based on the canonical summary.

Internal reasoning fields were removed from JSON/JSONL files prepared for public release.
