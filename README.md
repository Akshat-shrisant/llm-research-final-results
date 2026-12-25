# LLM Research Final Results

This repository contains experimental result files for the comparative evaluation of three locally executed open-weight language models:

- DeepSeek-R1-Distill-Qwen-7B
- Qwen3-8B
- Llama-3.1-8B-Instruct

## Contents

- `benchmark_scores/`: scoring, verification, adjudication, and corrected execution records.
- `ifeval_official_inputs/`: IFEval model-response input files supplied with the experiment.
- `ifeval_scores/`: strict and loose IFEval evaluation outputs.
- `performance_metrics/`: raw efficiency measurements (CSV and JSON).
- `raw_outputs/`: model-generated benchmark records and historical pilot/intermediate outputs.
- `FINAL_RESULTS_SUMMARY.csv` and `.json`: canonical summary table.
- `FINAL_RESULTS_AND_RECONCILIATION.xlsx`: summary and discrepancy notes.
- `visualizations/`: charts generated from the canonical summary.

## Canonical benchmark results

The canonical GSM8K DeepSeek result in this repository is **94/100 (94.00%)**, following the uploaded final adjudication file. The current research paper draft previously stated 96/100. The paper must be revised to 94/100 in its results table, discussion, conclusion, abstract (if mentioned), charts, and any other references before it is treated as the final matching publication.

## Efficiency configuration note

The uploaded raw efficiency JSON records: temperature 0.0, top-p 1.0, seed 42, context length 4096, and maximum output tokens 256. The research paper's model-setup section records temperature 0.6, top-p 0.95, and context length 2048. These records do not currently describe the same configuration. Do not claim they do. Confirm whether the efficiency experiment used a separate configuration, and update the paper's methods/limitations and repository documentation accordingly.

## Data handling and limitations

- Reasoning/internal `thinking` fields have been removed from public-ready JSON/JSONL files. This does not alter the scored answer fields or measured numeric metrics.
- Historical pilot, intermediate, corrected, and final files are retained; filenames are not silently overwritten. Consult the dates and version labels when selecting records.
- MMLU final sample: 95 questions after five exclusions.
- GSM8K sample: 100 questions; two answer-key corrections were recorded.
- HumanEval: 164 problems; one generated solution per problem (pass@1).
- IFEval: 541 prompts and 834 instructions.
- Efficiency: five prompts, one warm-up request and three measured runs per prompt (15 measured responses per model).

## Reproducibility and responsible reuse

This repository is a record of one experimental environment and is not a claim that results will generalize to all hardware or model versions. Before making this repository public, verify the redistribution terms of benchmark datasets and official prompt/input files. If a benchmark license does not permit redistribution, remove the restricted source files and provide the official dataset link and retrieval instructions instead.

Check all files for private information before publication. The original experiment was performed on a local Windows system; local user paths have been redacted where detected.

## Related implementation repository

Implementation scripts and model configurations are maintained separately:
https://github.com/shrisantaka/llm-open-weight-model-evaluation
