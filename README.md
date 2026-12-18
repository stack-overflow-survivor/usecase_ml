---
title: "Usecase ML"
sdk: gradio
sdk_version: "4.44.1"
python_version: "3.10"
app_file: app.py
pinned: false
license: mit
---

# Usecase ML

Builds five synthetic machine learning projects modeled on large technology company use cases.

**Status:** Working prototype | **Stack:** Python, Gradio, scikit learn | **Run:** `python app.py`

[Core Capabilities](#core-capabilities) · [Projects](#projects) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

Each project creates synthetic data, trains a model, saves metrics, and writes model artifacts. Nothing here is copied from any company system, and the company names label the problem shape rather than a real internal system.

A Gradio app lets a visitor pick a project and a synthetic row count, then run it and view summary visuals. The same projects can run from the command line through a shared runner.

## Core Capabilities

* **Synthetic data**: Every project generates its own dataset, so the repo needs no private or downloaded data.
* **Shared runner**: One command runs the project set and writes artifacts to a chosen output folder.
* **Metrics and artifacts**: Projects save metrics as JSON plus model files and sample outputs for review.
* **Interactive demo**: The Gradio interface runs a selected project with a slider for generated rows.
* **Smoke test**: A pytest smoke test runs four of the five projects on small inputs and checks artifacts and metrics.

## Projects

### Uber arrival time prediction

Predicts ride arrival time from trip distance, city, traffic, weather, airport trips, driver supply, and time patterns. Outputs include the synthetic training table, a model file, and metrics, with a feature schema and a golden prediction check for serving consistency.

### Stripe fraud ring detection

Finds connected groups of merchant accounts that reuse signals such as bank accounts, devices, IP ranges, email domains, and merchant categories. Pair similarity features feed a supervised model, and high confidence pairs form a graph whose connected components are saved for analyst review.

### Instacart item availability

Predicts whether a shopper will find an item, using category, retailer, region, inventory age, basket size, promotion status, and recent found rate. Segment level threshold logic and a saved threshold config let the operating point change without retraining.

### NVIDIA graph fraud detection

Combines transaction features with graph features from shared accounts, cards, and devices, including degree, PageRank, and clustering. The project reports ranking style fraud metrics and saves graph metadata with the model results.

### Dropbox search relevance

Trains a search relevance model from a small set of human style labels and a larger set of teacher labels over synthetic query and document pairs. Ranking quality is scored with NDCG, and a labeling policy file is saved with the outputs.

## Quickstart

Create an environment, install the dependencies, and install the package in editable form:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

Run the full project set or start the demo:

```bash
python -m industrial_ml_projects.run_all --output-dir artifacts --rows 8000
python app.py
```

Run the smoke test with `python -m pytest tests -q` after installing pytest. Generated artifacts land in the output folder and can be recreated at any time.

## Project Structure

```text
app.py                                  Gradio demo interface
src/industrial_ml_projects/
  common.py                             Shared helpers
  run_all.py                            Command line runner for all projects
  projects/uber.py                      Arrival time prediction
  projects/stripe.py                    Fraud ring detection
  projects/instacart.py                 Item availability prediction
  projects/nvidia.py                    Graph fraud detection
  projects/dropbox.py                   Search relevance ranking
assets/company_logos/                   Project images for the demo
tests/test_smoke.py                     Smoke test for four projects
pyproject.toml                          Package metadata and dependencies
requirements.txt                        Pinned demo dependencies
Makefile                                Setup, run, test, and clean targets
```

## Limits And Next Steps

* **Synthetic only**: Metrics describe generated data with known patterns, not production traffic or real fraud rates.
* **Smoke coverage**: The test covers four projects, so the graph fraud project still needs a smoke case.
* **Next step**: Add a results table from one recorded full run so readers can compare projects without rerunning everything.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
