# Grid Risk Engine v2

A Python pipeline for preparing county-level EAGLE-I outage observations for forecasting research. This repository covers ingestion, schema validation and hourly aggregation. Model fitting, probability calibration and forecast evaluation remain future work.

[Original application prototype](https://github.com/adamdiaz313-collab/grid-risk-engine) · [Problem definition](docs/problem_definition.md) · [Data notes](data/README.md)

## Reproduce the checks

Use Python 3.12 in a fresh virtual environment. From the repository root run

```sh
python -m pip install -r requirements.txt
python -m pytest -q
```

The [ingestion fixtures](tests/test_ingest_eaglei.py) use synthetic observations. No data download is needed for the tests. The [schema tests](tests/test_schema.py) include negative counts and duplicate county timestamps.

## How to read an hour

For one county with observations of 10, 25, 20 and 15 customers out, the expected hourly record is

| Field | Value | Interpretation |
| --- | ---: | --- |
| `customers_out` | 25 | Highest observed count |
| `customers_out_mean` | 17.5 | Arithmetic mean of observations |
| `observations_in_hour` | 4 | Number of samples contributing |

Adding these counts would count some customers repeatedly. A missing hour is distinct from a reported zero. Aggregation keeps counties separate and leaves missing hours absent.

## Process a local file

Replace the example path with an EAGLE-I CSV or Parquet file. The [ingestion module](training/ingest_eaglei.py) standardizes timestamps to UTC and normalizes county identifiers before grouping.

```sh
python -m training.ingest_eaglei path/to/observations.csv
```

The command prints paths for standardized and hourly Parquet files and a JSON quality report. Review coverage and missing periods before defining prediction targets.

## Forecast evaluation plan

Freeze a target and prediction horizon, restrict features to information available at prediction time, and hold out later dates and separate counties. Compare with persistence and historical-frequency baselines. Report sample counts, precision–recall, Brier score and calibration by split.
