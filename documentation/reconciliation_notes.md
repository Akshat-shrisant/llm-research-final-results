# Reconciliation notes

## GSM8K DeepSeek score
The final adjudication files supplied for this repository report 94/100 for DeepSeek-R1. The research paper draft supplied for comparison states 96/100. For this repository's canonical summary, 94/100 is used at the user's direction and in accordance with the uploaded final adjudication record. The paper must be corrected everywhere before final submission/publication. Preserve the earlier paper version as historical only if needed.

## Efficiency settings
The uploaded `efficiency_raw_20261221_194816.json` records temperature=0.0, top_p=1.0, seed=42, num_ctx=4096, and num_predict=256. The research paper's experimental setup describes temperature=0.6, top_p=0.95, and context length=2048. This discrepancy remains unresolved. Treat the efficiency measurements as a separate run/configuration unless experiment logs prove otherwise. Correct the report to accurately describe the configuration used for each experiment.

## Reasoning data
Internal reasoning fields named `thinking`, `reasoning`, `chain_of_thought`, or `internal_reasoning` were removed from public-ready JSON/JSONL records. Evaluation outcomes and non-reasoning metadata are retained.

## Benchmark redistribution
Verify benchmark dataset and official-input redistribution permissions before pushing this repository publicly. If a file is not redistributable, exclude it from the public Git repository and provide a link to the official source instead.
