# Project documentation

This project evaluates temperature and activity features for retrospective classification of female mouse-days. The root [README](../README.md) provides installation and the shortest path to a report.

**Final model (adopted November 15, 2026):** original 28 features plus mouse-relative copies, with a fixed-model F2 decision cutoff, using [config/mouse-relative-fixed-cutoff.json](../config/mouse-relative-fixed-cutoff.json). Test accuracy 97.2% (35/36); 148/156 across all 13 mice. Both experimental feature families are excluded. The [results guide](RESULTS.md) gives the retained scores and the recorded reasons for excluding those experiments.

| Guide | What it explains |
| --- | --- |
| [Reproducing the project](REPRODUCING.md) | Environment, build stages, regeneration, configuration, and synthetic verification |
| [Results](RESULTS.md) | Final result, previous final setup, historical presentation milestone, experiments, and evaluation limits |
| [Historical improvement research plan](research/estrus-improvement-2026-11-11.md) | Original error analysis, literature, and hypotheses before the completed experiments |
| [Mouse-relative features experiment](research/mouse-relative-2026-11-15.md) | November 15 tests of within-mouse feature rescaling and cutoff selection; one configuration improved accuracy on all 13 mice and the test mice and became the final model |
| [Decision-threshold tuning](THRESHOLD_TUNING.md) | Final development-only cutoff selection, F2 objective, comparison with 0.5, and saved-model behavior |
| [Data](DATA.md) | Classroom recordings, checksums, provisional labels, and data-retention policy |
| [Methods](METHODS.md) | Features, grouped evaluation, metrics, and scientific limitations |
| [Modeling and reports](MODELING.md) | Available models, saved artifacts, and inference |
| [Feature contract](FEATURE_CONTRACT.md) | CSV schema, canonical keys, validation, and input requirements |
| [Collaboration](COLLABORATION.md) | Contributor ownership and development workflow |

## Feature documentation

Each contributor or experimental family owns the calculations that produce its submitted CSV. The shared pipeline assembles these tables and applies the configured mouse-relative scaling.

| Contributor | Current submission | Documentation |
| --- | --- | --- |
| Matthew | 4 features: Morse amplitudes, next-day LA change, and threshold fractions | [Definitions and diagnostics](features/matthew.md) |
| Alisha | 18 within-mouse DTW time-shift features | [Definitions and exploratory analysis](features/alisha.md) |
| Vivian | 6 activity-adjusted CBT and correlation features | [Definitions and notebook regeneration](features/vivian.md) |
| Brandon | Feature evaluation notebook and starter exporter; no submitted feature CSV | [Starter and submission instructions](features/brandon.md) |
| Mouse Baseline (excluded) | 4 within-mouse contrasts; historical experiment only | [Rationale, formulas, and experiment](features/mouse-baseline.md) |
| LA CBT Relationship (excluded) | 4 day-local joint-signal descriptors; historical experiment only | [Paper motivation, definitions, and experiment](features/la-cbt-relationship.md) |

The final configuration reads 28 submitted features for each of 156 mouse-days. Shared preprocessing adds a [mouse-relative copy](features/mouse-relative.md) of each, and the selected model uses 10 originals and 10 copies. All three supplied feature families require complete-recording context.

## References and repository design

The supplied [research paper](references/mouse_sex_diff.pdf) motivates the analysis. The [course software-engineering guidelines](references/repo_formatting_best_practices.pdf) emphasize reproducibility, configuration, reusable code, and synthetic testing.

The shared package isolates data handling, CSV validation, modeling, and reporting. Contributor folders preserve independent ownership and communicate through validated CSVs. A thin root build script makes those stages discoverable without relocating contributors' implementation. Detailed documentation lives here so a reviewer can start from a concise root README.

The [configuration index](../config/README.md) identifies the final setup and the experiments. Executable comparisons live in [Model Building/experiments](../Model%20Building/experiments/). Training writes the HTML report, predictions, and fitted model to a new local run under `Model Building/results/`. The [results guide](RESULTS.md) links to the small, versioned records in `docs/results/` that a reviewer can read directly on GitHub.

Raw input CSVs and submitted feature exports are deliberately retained for the course submission. This is an explicit exception to the course's general data-versioning recommendation; see the [data policy](DATA.md#version-control-policy). Notebook-based extraction remains contributor-owned, so rebuilding every real feature family from raw data is not yet one automated command. The [reproduction guide](REPRODUCING.md#feature-regeneration) identifies that boundary.
