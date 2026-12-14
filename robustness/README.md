# Additional robustness analyses (Studies 1 and 2)

This directory contains the retrospective robustness analysis and original aggregate exports from 3 December 2026. The original Studies 1 and 2 preregistered specifications and data are unchanged. All additional sensitivity and heterogeneity analyses are exploratory.

Open Notebook 05 from the repository root. Install the root `requirements.txt` if needed. Run all cells without API calls. The public numerical loader uses the existing `data/study1_analysis_ready.csv.gz` and `data/study2_analysis_ready_long.csv.gz`; it reproduces tables 01–09. If running elsewhere, set `JBEF_NUMERICAL_DIR` to the repository's `data` directory. Alternatively, set `JBEF_RAW_DIR` to the original JSONL logs; their SHA-256 hashes are checked before analysis. Only raw mode recomputes tables 10–12 (API metadata). New exports go to `replication_outputs/rr_robustness_exports/` by default, distinct from the archived results. `JBEF_RR_EXPORTS` overrides that directory.

The included `rr_robustness_exports/` contains the original 13 CSV files and run metadata: pooled replication, equivalence, exclusion sensitivity, endorsement/reversal counts, scenario dispersion, formal model heterogeneity, retained API configuration/retries/finish reasons, and the original Notebook 02 replay summary. The numerical CSVs cannot establish provider defaults, hidden retries or abandoned calls. No standardized-inference experiment was run. Scenario-level estimates are conditional on the stimuli tested.

The public Notebook 05 differs from the internal executed source only in documentation, the numerical-only fallback loader, the conditional metadata-audit cell, and output location/provenance.
