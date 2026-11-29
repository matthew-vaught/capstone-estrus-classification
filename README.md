# Estrus-day classification from mouse temperature and activity

This capstone uses core body temperature and locomotor activity to classify recording days in 13 female mice. Recording days 2, 6, and 10 carry provisional estrus labels. Features use complete recordings, so the results describe retrospective classification. [Methods and limitations](docs/METHODS.md)

## Get the code and data

Install [Git](https://git-scm.com/downloads/) if needed. Run these commands in Terminal on macOS or Linux, or in PowerShell on Windows.

```bash
git clone -c core.autocrlf=false https://github.com/matthew-vaught/capstone-estrus-classification.git
cd capstone-estrus-classification
```

The clone includes the four original classroom files in `data/inputs/`. Keep `fem_temp.csv`, `fem_act.csv`, `male_temp.csv`, and `male_act.csv` there with those names. The build verifies all four files against their recorded checksums. The classifier uses the female recordings and the committed `outputs/features.csv` handoffs in the Matthew, Vivian, and Alisha feature engineering folders. These handoffs let a fresh checkout reproduce the model directly. [Data inventory and checksums](docs/DATA.md)

## Install the software

Install Python 3.12 if you need it. The [Python 3.12 installer page](https://www.python.org/downloads/release/python-31210/#files) has installers for Windows and macOS. On Linux, use your distribution's Python 3.12 and virtual environment packages.

Run the commands for your operating system from the repository root. They create a local `.venv` folder and install the project and its pinned dependencies with pip. We verified the full reproduction on Linux with Python 3.12.

**macOS or Linux (Terminal)**

```bash
python3.12 --version
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-lock.txt
python -m pip install --no-deps -e .
```

**Windows (PowerShell)**

```powershell
py -3.12 --version
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\.venv\Scripts\python.exe -m pip install --no-deps -e .
```

Use `.\.venv\Scripts\python.exe` in place of `python` for the remaining commands on Windows. This runs the virtual environment directly without PowerShell activation.

## Reproduce the submitted result

```bash
python run.py all --config config/mouse-relative-fixed-cutoff.json --save-details
```

On Windows, run the same build using the virtual environment's Python.

```powershell
.\.venv\Scripts\python.exe run.py all --config config/mouse-relative-fixed-cutoff.json --save-details
```

The command verifies the data, assembles the 28 submitted features, adds a copy of each measured relative to its own mouse, and fits the final model. The explicit config selects the November 15 final setup. Running without it uses the historical configuration. Open the printed `Model Building/results/run-…/report.html` to review results. The same run folder contains `predictions.csv`, `model.joblib`, and `details/` with the configuration, selected features, splits, metrics, and input hashes.

The selected logistic regression uses 20 of 56 available features (10 original, 10 mouse-relative). On the three reserved mice (f3, f6, f11), expect **35/36 days correct (97.2%) and average precision 0.980**, with 8/9 estrus-proxy days detected and zero false alarms. The separate evaluation holding out each of the 13 mice in turn recorded 148/156 correct. [Recorded results](docs/RESULTS.md#final-setup) · [Commands for the all-mice comparison](docs/REPRODUCING.md#model-configuration-and-variants)

To check the installation and export contracts, run the suite and validator. The suite includes a complete build on synthetic data.

```bash
python -m pytest -q
python run.py validate
```

## Repository map

| Location | Purpose |
| --- | --- |
| `* Feature Engineering/` | Contributor and experimental feature definitions, notebooks, and exports |
| `src/estrus/` and `run.py` | Shared data loading, feature assembly and transforms, model evaluation, reporting, and build entry point |
| `Model Building/` | Historical default settings, evaluation entry point, comparison scripts in `experiments/`, and generated runs in `results/` |
| `config/` | Named configurations for reproducing the final model and earlier comparisons |
| `data/inputs/` | Unmodified classroom recordings |
| `docs/` | Guides, feature definitions, research notes, and small versioned records of results in `docs/results/` |
| `tests/` | Shared unit and integration tests |
| `notebooks/archive/` | Historical modeling prototype |

## AI use

Human contributors supplied the research context, feature submissions, and project decisions. The AI-use record documents OpenAI Codex and Claude Code assistance with code, experiments, documentation, and tests under human direction. The team remains responsible for reviewing the code and scientific conclusions. See [AI_USE.md](AI_USE.md) for the available prompts, contributions, testing, and gaps in the earlier project history.

## Documentation and attribution

Start with the [documentation index](docs/README.md). Development and folder ownership are covered in the [collaboration guide](docs/COLLABORATION.md).

Feature contributors: Matthew, Vivian, Brandon, and Alisha. Research reference: Smarr et al. (2017), *Sex differences in variability across timescales in BALB/c mice*, Biology of Sex Differences 8:7, DOI [10.1186/s13293-016-0125-3](https://doi.org/10.1186/s13293-016-0125-3). A supplied copy is in [docs/references](docs/references/mouse_sex_diff.pdf).
