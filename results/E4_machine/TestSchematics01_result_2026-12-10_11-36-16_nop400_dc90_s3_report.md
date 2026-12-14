# Perturbation report — TestSchematics01_electric1 / 2026-12-10_13-20

Netlist `netlists\TestSchematics01.json`, catalogue section `iso13849`, seed 3, 193 variants × 39 functions.

| kind | relation | ok | lost | unchanged | changed | review | violation | invalid | binding_error |
|---|---|---|---|---|---|---|---|---|---|
| shuffle_order | equal | 195 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| rename_element | equal | 780 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| add_info_connection | equal | 780 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| remove_connection | not_better | 1170 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| retype_to_info | not_better | 780 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| remove_element | not_better | 819 | 78 | 0 | 0 | 0 | 0 | 0 | 0 |
| insert_series_element | not_better | 780 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| drop_parameter | not_better | 1170 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| drop_attribute | not_better | 975 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Statuses: ok — relation holds (a lower group may determine values); lost — the function no longer satisfies the condition of the analysis unit (e.g. no path from input to output), accepted for not_better; unchanged / changed — relation `any`; review — a value became determined or is outside the ranking; violation — relation broken; invalid — the variant failed the netlist check or the run; binding_error — a function of the baseline is not bound.
