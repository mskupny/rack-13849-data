# Perturbation report — TestBGIA_electric_WITHplc / 2026-12-10_12-15

Netlist `netlists\TestFunctionsBGIA.json`, catalogue section `iso13849`, seed 3, 195 variants × 18 functions.

| kind | relation | ok | lost | unchanged | changed | review | violation | invalid | binding_error |
|---|---|---|---|---|---|---|---|---|---|
| shuffle_order | equal | 90 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| rename_element | equal | 360 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| add_info_connection | equal | 360 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| remove_connection | not_better | 536 | 3 | 0 | 0 | 0 | 1 | 0 | 0 |
| retype_to_info | not_better | 359 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| remove_element | not_better | 420 | 29 | 0 | 0 | 0 | 1 | 0 | 0 |
| insert_series_element | not_better | 360 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| drop_parameter | not_better | 538 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| drop_attribute | not_better | 450 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Statuses: ok — relation holds (a lower group may determine values); lost — the function no longer satisfies the condition of the analysis unit (e.g. no path from input to output), accepted for not_better; unchanged / changed — relation `any`; review — a value became determined or is outside the ranking; violation — relation broken; invalid — the variant failed the netlist check or the run; binding_error — a function of the baseline is not bound.

## violation (5)

| variant | function | change | detail |
|---|---|---|---|
| v0050_remove_connection | 5S1-9M1 | safety_output connection 5K6 -> 9T1 removed | pfhd 1.563231e-05 -> 1.52e-05 |
| v0092_retype_to_info | 5S1-9M1 | safety_output connection 5K6 -> 9T1 marked info | pfhd 1.563231e-05 -> 1.52e-05 |
| v0114_remove_element | 5S1-9M1 | element 5K6 removed with 9 connections | pfhd 1.563231e-05 -> 1.52e-05 |
| v0157_drop_parameter | 4B1-8M2 | parameter b10d of 4Q1 deleted (was 616438.3561643836) | pfhd 4.046e-09 -> 3.186e-09 |
| v0161_drop_parameter | 7B2-9M3 | parameter b10d of 7Q3 deleted (was 616438.3561643836) | pfhd 2.766e-08 -> 1.866e-08 |
