# GA4 Product Analytics & Conversion Modeling

A historical ecommerce analytics pipeline that turns the Google Merchandise Store GA4 sample into SQL marts, product diagnostics, conversion models, and reproducible reports. BigQuery performs warehouse transformations; Python handles analysis and modeling; a 16-task Airflow DAG coordinates optional replay.

**Stack:** BigQuery · SQL · dbt · Python · scikit-learn · Airflow

## Capabilities

- Event, session, user, and accepted-transaction transformations with explicit data grains and validation contracts.
- Ordered conversion funnels, device/acquisition segments, and D1/D7/D14/D30 retention with observation-window censoring.
- Matched-weekday conversion diagnosis, traffic-mix decomposition, and historical monitoring.
- Prospective experiment sample sizing from observed eligibility and conversion baselines.
- First-product-view conversion features, logistic regression and histogram gradient boosting, temporal evaluation, calibration, segment diagnostics, and weekly model health.
- Aggregate report publishing, input/query provenance, bounded warehouse replay, and repeat-run fingerprints.

## Data and interpretation

The source is the public, obfuscated GA4 ecommerce sample:

```text
bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*
2020-11-01 through 2021-01-31
```

The data is finite and historical. Funnel and segment findings are descriptive; predictions are not causal effects. Experiment sizing is a proposed design, not a completed treatment result. This repository does not implement live production scoring or automatic retraining.

Published files contain aggregate evidence and model summaries. Raw event, user, and session rows are not published.

## Architecture

```text
GA4 sample → canonical BigQuery SQL → validated marts
                                      ├─ product analysis → report/site
                                      └─ feature contract → train/evaluate → model health

dbt models mirror canonical transformations.
Airflow → shared replay runner → SQL/Python stages → publication gates.
```

The Airflow DAG executes the shared direct BigQuery/Python runner; dbt is a separate supported transformation/build path. The DAG is manually triggered, with two retries for ordinary task failures and one active run at a time.

## Local setup and reports

Use Python 3.11 or later. The local report and software checks use committed aggregates and test fixtures, without a BigQuery connection.

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[dev,ml]'
python scripts/sync_dbt.py --check
python -m pytest -q
python -m ruff check src tests scripts airflow
python -m src.pipeline site
python -m http.server 8080 --directory site
```

Open `http://localhost:8080`. Synthetic test fixtures validate software behavior; they are not observations from the GA4 sample.

## BigQuery configuration and replay

Authenticate with application-default credentials and choose a query project with BigQuery access. Set configuration in the shell; `.env.example` documents the fields, but is not loaded automatically.

```sh
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT="your-query-project"
export BQ_DATASET="product_analytics"
export BQ_LOCATION="US"
export BQ_MAX_BYTES="5000000000"
python -m src.replay estimate --start-date 2021-01-15 --end-date 2021-01-21
```

`estimate` dry-runs the source scan. Review the estimated bytes before executing a replay, which runs BigQuery jobs. Each executed query also has a dry-run check and maximum-bytes cap; the cap is per query, not a whole-run budget.

```sh
python -m src.replay all --start-date 2021-01-15 --end-date 2021-01-21
```

Each window uses an isolated `<BQ_DATASET>_replay_YYYYMMDD_YYYYMMDD` dataset and writes under `artifacts/replays/YYYYMMDD_YYYYMMDD/`. Same-window reruns replace tables rather than append rows. Use one writer per window.

The fixed temporal modeling protocol needs the full historical window:

```sh
python -m src.replay estimate --start-date 2020-11-01 --end-date 2021-01-31
python -m src.replay all --include-model --start-date 2020-11-01 --end-date 2021-01-31
```

Features are restricted to information available at the first product view. Training, calibration, selection, and final-test windows are separated; unsupported segment metrics are suppressed rather than reported as zero.

## Optional dbt build

Install the dbt extra, then build with a dataset and date variables matching the selected replay. Use a separate shell or subshell so the dataset suffix is not appended twice by a later replay command.

```sh
python -m pip install -e '.[dev,ml,dbt]'
(
  export BQ_DATASET="product_analytics_replay_20210115_20210121"
  dbt build --project-dir dbt --profiles-dir dbt --vars '{"start_date":"2021-01-15","end_date":"2021-01-21"}'
)
```

dbt builds and tests warehouse models; Python trains and evaluates the estimators. `scripts/sync_dbt.py --check` verifies the generated dbt SQL remains aligned with the canonical SQL.

## Airflow 3.1.7

Use a separate Python 3.12 environment on Linux or WSL2:

```sh
python3.12 -m venv .venv-airflow
. .venv-airflow/bin/activate
python -m pip install 'apache-airflow==3.1.7' --constraint https://raw.githubusercontent.com/apache/airflow/constraints-3.1.7/constraints-3.12.txt
python -m pip install -e '.[dev,ml]'
export AIRFLOW_HOME="$PWD/.airflow"
export AIRFLOW__CORE__LOAD_EXAMPLES=false
export AIRFLOW__CORE__DAGS_FOLDER="$PWD/airflow/dags"
airflow db migrate
python scripts/verify_airflow.py
python scripts/verify_airflow.py --failure-check
```

The first verification parses the 16-task DAG. The failure check uses an invalid date window to validate failure propagation without warehouse execution. After configuring BigQuery and reviewing the estimate, a real repeated replay can verify task results and table fingerprints:

```sh
python scripts/verify_airflow.py --execute --repeat --start-date 2021-01-15 --end-date 2021-01-21
```

The optional model branch adds feature validation, training, evaluation, calibration, segment and health checks before final publication. Short-window analytics replays leave it disabled.

## Outputs and validation

| Location | Contents |
|---|---|
| `data/published/` | Aggregate JSON/CSV, report inputs, execution records, and model summaries |
| `site/` | Rendered case study and downloadable aggregate artifacts |
| `artifacts/replays/` | Window-specific query logs, reports, and optional model artifacts |
| `artifacts/airflow-evidence.json` | DAG parse details and requested execution/failure checks |
| `dbt/target/` | dbt manifests and run results after a dbt invocation |

Review task states, query bytes, input hashes, row counts, and repeated-run fingerprints alongside model metrics. Local tests establish software behavior; actual warehouse runs require their own execution records.

Further detail: [data contracts](docs/data-dictionary.md), [prediction contract](docs/model-contract.md), [execution records](docs/execution-evidence.md), and [model operations](docs/model-operations.md).

## Repository layout

```text
sql/             Canonical staging, intermediate, mart, and analysis SQL
dbt/             Generated dbt models, profiles, and warehouse checks
src/             Replay, analytics, validation, modeling, and publishing
airflow/dags/    Manual 16-task replay DAG
scripts/         dbt synchronization and Airflow verification
tests/           Contract, SQL, analytics, replay, and modeling tests
docs/            Definitions, limitations, and execution evidence
```
