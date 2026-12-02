<!-- markdownlint-disable MD013 MD033 -->
# NOVA

[![CI](https://github.com/Balisa50/nova/actions/workflows/ci.yml/badge.svg)](https://github.com/Balisa50/nova/actions/workflows/ci.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

**A synthetic-data engine for finance, with two modes, served through a FastAPI and Next.js web app.**

- **Create** *(from nothing)* - define columns, distributions and **domain rules**, and NOVA generates brand-new, realistic data **with no source dataset**. Ships with presets for seven financial domains (banking, payments/fraud, insurance, remittances, macro, wealth, corporate) - or define your own. It is meant for regions where little data exists: someone with domain knowledge can describe the data they need and generate it.
- **Copy** *(from real data)* - upload a CSV and a **Conditional Tabular GAN, built from scratch in PyTorch**, learns its joint distribution and generates new rows that are statistically similar to the original, scored on four independent validation metrics, including a privacy check.

> A student project, built to learn how these models work. The ground-truth generator, the CTGAN, the preprocessing, the validation suite and the criteria engine are written in this repository rather than imported; no `sdv`/`ctgan` library is used for the model.

---

## Table of contents
1. [What's inside](#whats-inside)
2. [Architecture](#architecture)
3. [Use the model](#use-the-model)
4. [Working on the repository](#working-on-the-repository)
5. [Tests](#tests)
6. [The dataset](#the-dataset)
7. [The CTGAN](#the-ctgan)
8. [Benchmark against SDV](#benchmark-against-sdv)
9. [Validation](#validation)
10. [API](#api)
11. [Web app](#web-app)
12. [Deployment](#deployment)
13. [Design decisions and limitations](#design-decisions-and-limitations)
14. [Licence](#licence)

---

## What's inside

```
nova/
├── backend/
│   ├── synthfin/
│   │   ├── data/generator.py    # structural-causal ground-truth generator
│   │   ├── preprocessing.py     # mode-specific normalization + one-hot (+inverse)
│   │   ├── ctgan.py             # Generator, Discriminator, DataSampler, CTGAN
│   │   ├── validation.py        # KS/Chi2, correlation L1, TSTR, privacy MIA
│   │   └── schema.py            # automatic schema detection for any CSV
│   ├── app/                     # FastAPI service (main.py + service.py)
│   ├── scripts/                 # generate_dataset / check_preprocessing / train / validate
│   ├── data/west_african_loans.csv
│   └── models/ctgan_final.pth
├── frontend/                    # Next.js 16 + TypeScript + Tailwind
├── render.yaml                  # backend deploy blueprint
└── docs/                        # Medium article + LinkedIn post drafts
```

## Architecture

```
 Browser ──▶ Next.js (Vercel) ──▶ /api/generate ──▶ FastAPI (Render)
                                                        │
                              ┌─────────────────────────┼──────────────────────────┐
                              ▼                         ▼                          ▼
                     DataTransformer            CTGAN.sample()               validate_all()
              (mode-specific normalization)   (conditional generator)   (KS/Chi2 · corr · TSTR · MIA)
```

## Use the model

The model is packaged. If you only want synthetic data, you do not need this
repository, the web app or a deployment:

```bash
pip install synthfin
```

```python
import pandas as pd
from synthfin import synthesize

real = pd.read_csv("loans.csv")
synth, report = synthesize(real, n_rows=5000)
```

Column types are detected, ID columns are dropped rather than modelled, and
`report` carries the four validation metrics. `backend/README.md` is the
package documentation, including the Create-mode criteria engine and how to
drop down to `CTGAN` directly.

## Working on the repository

If you have GNU make, `make setup` installs both halves, `make test` runs the
suite and `make lint` runs ruff and eslint. `make help` lists the targets. The
long form, step by step:

```bash
# 1. Backend env
cd backend
pip install -r requirements.txt

# 2. Build the ground-truth dataset (verifies correlations + constraints)
python -m scripts.generate_dataset

# 3. Sanity-check the preprocessing round-trip
python -m scripts.check_preprocessing

# 4. Train the CTGAN (CPU-friendly, early stopping)
python -m scripts.train --epochs 300

# 5. Validate synthetic vs real
python -m scripts.validate

# 6. Run the API
uvicorn app.main:app --reload
# -> http://127.0.0.1:8000/docs

# 7. Frontend
cd ../frontend
npm install
echo "NEXT_PUBLIC_BACKEND_URL=http://127.0.0.1:8000" > .env.local
npm run dev
```

## Tests

```bash
cd backend
pip install pytest ruff==0.14.10
pytest -q          # CTGAN smoke tests: trains, samples, stays in domain, reproduces under a seed
ruff check . --config ruff.toml
```

GitHub Actions runs the same two checks plus an eslint and production build of
the frontend on every push and pull request. `.pre-commit-config.yaml` wires
ruff, a private-key scan and a large-file guard into `git commit`; enable it
with `pip install pre-commit && pre-commit install`.

## The dataset

A 10,000-row, 29-column synthetic ground-truth set simulating West African microfinance loans (`scripts/generate_dataset.py`). Columns span demographics, loan terms, collateral, borrower history, macro context, and three nested default flags.

Rather than drawing columns independently, the generator is a **structural causal model**: latent standard-normal drivers are combined and pushed through copula transforms, so the required correlations emerge from a coherent story (education → income → loan size; rural → agriculture; risk drivers → default). The script verifies all ten target correlations and seven integrity constraints on every run.

## The CTGAN

Follows Xu et al. (2019), *Modeling Tabular Data using Conditional GAN*:

| Component | Implementation |
|---|---|
| Continuous columns | Per-column Bayesian Gaussian Mixture, mode-specific normalization (alpha scalar + mode one-hot) |
| Discrete columns | One-hot, NaN carried as its own category |
| Generator | Residual MLP, tanh + gumbel-softmax outputs, conditional vector |
| Critic | PacGAN packing + LeakyReLU/Dropout, **WGAN-GP** gradient penalty |
| Training-by-sampling | Log-frequency category sampling so rare classes (defaulters) don't collapse |
| Early stopping | Best checkpoint by mean KS fidelity on a held-aside real subsample |

## Benchmark against SDV

Checked against SDV 1.38.2's `CTGANSynthesizer` on three of SDV's own demo
datasets, with identical data, split, hyperparameters and seed, and scored by
**SDV's own sdmetrics quality report** so the referee is not this project's code.

| Dataset | this CTGAN | SDV CTGAN |
|---|---|---|
| adult | **0.821** | 0.790 |
| news | **0.785** | 0.763 |
| insurance | **0.877** | 0.822 |

In this small comparison it scored slightly higher on all three, mostly on the
shape of individual columns rather than relationships between them. It also
did worse in three places: a narrower nearest-neighbour privacy margin on every
dataset, clearly worse train-on-synthetic utility on `adult` (0.59 against
0.71), and no speed advantage once past a startup-cost pilot.

Full numbers, losses and limitations, including that this is 3,000 rows at 100
epochs on one seed: [backend/benchmarks/BENCHMARK.md](backend/benchmarks/BENCHMARK.md).
Reproduce with `python -m benchmarks.sdv_comparison`.

## Validation

`synthfin/validation.py` - four independent checks, each with a pass/fail threshold:

| Metric | Method | Pass threshold | Result |
|---|---|---|---|
| Statistical similarity | Mean column-shape similarity (1 − KS statistic / 1 − TVD) | ≥ 0.90 | **0.943** |
| Correlation preservation | L1 mean \|corr_real − corr_synth\| | < 0.10 | **0.051** |
| TSTR utility | RandomForest trained on synthetic, tested on real | accuracy ratio ≥ 0.90 | **0.92** (AUC ratio **0.94**) |
| Privacy (DCR) | Distance to closest record vs a real holdout | ratio ≥ 0.90, duplicates ≤ 5% | **1.10**, **1.1%** |

**All four metrics pass** (model: 100 epochs, early-stopped; best validation KS 0.11). Full results in `backend/models/validation_report.json`; re-generate with `python -m scripts.validate`.

Two deliberate, documented departures from the original spec, both to be *more* rigorous, not less:

- **Statistical similarity is scored on the KS/Chi² statistic (effect size), not the p-value.** At n = 10,000 a KS p-value collapses to ~0 for differences far too small to matter, so a "p > 0.05 for 80% of columns" rule is unachievable for *any* generator. Mean column-shape similarity is the sample-size-independent measure (the SDMetrics convention); the p-value pass-rate is still reported for transparency.
- **Privacy is measured with Distance-to-Closest-Record, not a detection classifier.** A real-vs-synthetic detector measures *fidelity*, not privacy - and a high score is not a leak (a model that memorised the data would be undetectable yet maximally unsafe). DCR asks the correct question: are synthetic rows abnormally close to real training rows? The detection accuracy is still reported as a fidelity *diagnostic* (≈0.89 - synthetic data remains somewhat distinguishable, as expected from a from-scratch CTGAN on CPU).

## API

| Endpoint | Method | Mode | Description |
|---|---|---|---|
| `/api/health` | GET | - | Liveness + whether a model is loaded |
| `/api/status` | GET | - | Trained epochs, columns, target, device |
| `/api/generate` | POST | Copy | CSV (optional) + `num_rows` + `default_rate` → synthetic preview, full CSV, validation metrics |
| `/api/sample` | GET | Copy | Download a 1,000-row sample to try the app |
| `/api/presets` | GET | Create | List the financial-domain criteria presets |
| `/api/preset/{id}` | GET | Create | Full criteria spec for one preset |
| `/api/generate-criteria` | POST | Create | `preset_id` **or** custom `spec` + `num_rows` → data generated from rules alone |

## Create mode - the criteria engine

`synthfin/criteria.py` generates data from a JSON spec of **columns + distributions + ordered rules**, no source data required:

```jsonc
{ "columns": [
    {"name": "exam_score", "type": "continuous", "dist": {"dist": "normal", "mu": 62, "sigma": 18}, "min": 0, "max": 100},
    {"name": "school_setting", "type": "categorical", "dist": {"dist": "categorical", "values": ["Urban","Rural"], "weights":[0.4,0.6]}},
    {"name": "passed", "type": "binary"} ],
  "rules": [
    {"target": "exam_score", "when": "school_setting == 'Rural'", "expr": "exam_score - 8"},
    {"target": "passed", "expr": "exam_score >= 40"} ] }
```

Rule conditions/expressions are evaluated by a **whitelist AST evaluator** (never `eval()`), so a spec that arrives over the API cannot inject code - attribute access, arbitrary calls, subscripting and lambdas are all rejected. Run `python -m scripts.check_criteria` to see the rural-Gambia student example reproduce its domain rules and block three injection attempts; `python -m scripts.build_presets` writes and smoke-tests the seven domain presets.

## Web app

Next.js 16 (App Router) + TypeScript + Tailwind. A **Create / Copy** mode toggle drives the studio: Create lets you pick a domain (or edit the raw spec) and generate from rules; Copy is the drag-and-drop CSV → CTGAN flow with the four-metric dashboard. The UI is intentionally **flat** - accent rules and dividers instead of boxed cards.

## Deployment

- **Frontend → Vercel.** Set `NEXT_PUBLIC_BACKEND_URL` (and `BACKEND_URL`) to the backend URL.
- **Backend → Render** via `render.yaml` (`backend/Dockerfile`, CPU-only torch, numpy 2.x / scikit-learn 1.7.2 pinned so the checkpoint loads). The Fly deployment in `backend/fly.toml` is kept for reference; its trial ended and the host no longer answers. `.github/workflows/keepalive.yml` pings `vars.BACKEND_URL` and goes red when the backend is down, which is what it is currently reporting. + `backend/Dockerfile` (CPU-only torch; numpy 2.x / scikit-learn 1.7.2 pinned so the checkpoint loads). `render.yaml` is kept as an alternative. PyTorch + RandomForest validation wants >512 MB for heavy `/generate`; bump the VM or lower `MAX_ROWS`. (Create mode is light and runs comfortably in 512 MB.)

## Design decisions and limitations

- **Added `monthly_income_usd`.** The original spec's correlation table referenced an "Income" column that wasn't in the column list; income is the natural anchor for loan size and default, so it's made explicit.
- **`loan_amount_local = usd × fx` and `interest_rate_daily` derived from APR.** The spec drew these independently, which would let the two currencies / two rate quotes contradict each other. They're made internally consistent.
- **Generator width.** The canonical CTGAN (256×256 residual blocks) is used rather than the prompt's 256→512→1024 tower - it is both more faithful to the paper and ~5× faster on CPU with no measurable quality loss at this scale.
- **CTGAN does not enforce hard arithmetic identities.** `loan_amount_local` correlates strongly with `usd × fx` but is not exactly equal, because the model learns a joint distribution rather than a deterministic rule - expected GAN behaviour.

## Licence

MIT. See [LICENSE](LICENSE). All data in this repository is synthetic.
