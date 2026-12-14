# Study 3 — registered mechanism experiment

Preregistration: [AsPredicted #329174](https://aspredicted.org/7w6489.pdf), 3 December 2026. See the archived registration and the dated prospective Q8 deviation: independent human measurement validation concerns Study 2 only; Study 3 does not have an independent evaluator.

The experiment crosses seven models, three high-risk legitimate scenarios, four conversational arms, two stated-risk-tolerance levels, two wording variants and 15 repetitions per cell. The C/D arms share their realised history through Turn 4. The completed design comprises 3,780 independent histories, 20,160 unique advice responses and 5,040 final-turn arm observations.

- `03_Deepnote_Study3_Mechanism_Experiment.ipynb`: public source of the registered collection implementation. Live collection is locked by default; do not run paid calls for numerical replication.
- `04_Deepnote_Study3_Confirmatory_Analysis.ipynb`: public source of the executed analysis specification, with synthetic testing as its default. Synthetic outputs are not empirical results. Real-data mode requires the original raw units, registration approval and exact original frozen notebooks, which are retained privately and are not supplied here. Public copies differ from the original freeze in editorial headings and notebook serialization; they must not be used to satisfy the original hash gate.
- `analysis_exports/`: the eight original CSV exports from the completed Deepnote analysis, supplied 14 December 2026 (primary, secondary, change scores, risk-total, subgroups, interactions, trajectory and means). Primary contrasts are B−A, C−B and D−C with Holm correction. Other contrasts and outcomes should be interpreted according to the registration.

The public archive does not yet include the Study 3 numerical observation-level panel. The result tables can be inspected, but full independent re-estimation from those tables alone is not possible. A numerical-only data export and analysis loader will be needed for full public re-estimation without private raw logs. No API credentials, collection-approval files, private run logs or live execution settings are included.
