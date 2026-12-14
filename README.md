# rack-13849-data -- schematics, netlists and results (EN ISO 13849-1)

Data accompanying the article *Auditable determination of safety categories and Performance Levels from electrical schematics: an axiomatic approach with explicit assumption tracking* (M. Skupny, Poznan University of Technology).

The article, which uses the RACK platform, determines the EN ISO 13849-1 category, PL and PFHd of safety functions from QElectroTech schematics using Kleene three-valued logic and explicit provenance. This repository holds the inputs and the result files, so that the figures in the article can be checked. **The implementation (engine, parser, Python operator plug-ins) is not published.** Platform version used: v4_07_01_00.

## Layout

| Folder | Content | Article |
|---|---|---|
| `schematics/` | QElectroTech drawings: `TestFunctionsBGIA.qet` (reference set, 7 IFA functions redrawn, 18 instances), `TestSchematics01.qet` (anonymised schematic of a real installation, 39 instances) | E1, E2 |
| `netlists/` | Netlists (JSON) extracted from the drawings | E1, E4 |
| `sistema/` | SISTEMA project of the installation. The SISTEMA projects of the reference examples are published by IFA (IFA Report 2/2017) and are not redistributed here | E2 |
| `results/E1_reference/` | Results for the reference set: without program analysis (`noPLC`), with program analysis (`withPLC`), assumed values switched off (`no_assumption`) | E1, E3 |
| `results/E1_machine/` | Results for the installation: DC 60 % and DC 90 % for the PLC and drive, assumed values switched off | E1, E3 |
| `results/E4_reference/`, `results/E4_machine/` | Metamorphic perturbation testing, seeds 1--3: `*_comparison.csv` (one row per variant--function pair), `*_log.json`, `*_report.md` | E4 |
| `module/` | Rule module (declarations only) | Method |
| `SHA256SUMS` | SHA-256 digests of all files | |

`*_comparison.csv` columns: variant, kind, relation (`equal` / `not_better`), function, affected, status (`ok` / `lost` / `violation`), detail, change. The three seeds give 10 530 pairs for the reference set and 22 581 for the installation (33 111 in total).

## Reproducing the numbers

The pair counts, statuses and sensitivity/locality reported in the article can be recomputed from the `*_comparison.csv` files alone. Results of E1--E3 are in the `.docx` reports, one per configuration.

## Licence

Data, results and the rule module: CC BY 4.0 (see `LICENSE.md`). QElectroTech element definitions embedded in the drawings remain under the QElectroTech licence.

## Citation

See `CITATION.cff`. The article reference will be added after publication.
