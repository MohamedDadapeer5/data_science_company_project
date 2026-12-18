# Task 1 — Cyclone Machine Data Analysis

This folder contains the complete Task 1 time-series analysis from the Data Science
Take-Home Assignment. The analysis uses the cyclone sensor workbook located one level
above this folder:

```text
C:\Users\moham\Desktop\Task_01\data.xlsx
```

## What this project does

The notebook:

1. Loads and cleans approximately three years of cyclone sensor data.
2. Converts text sensor values such as `Not Connect` to missing values.
3. Creates a strict five-minute time index and reports timestamp gaps.
4. Produces summary statistics, correlations, and representative plots.
5. Detects and segments shutdown/idle periods.
6. Clusters active operation into four interpretable machine states.
7. Detects state-conditional anomalies using Isolation Forest.
8. Produces anomaly evidence and root-cause hypotheses for review.
9. Forecasts `Cyclone_Inlet_Gas_Temp` twelve steps, or one hour, ahead.
10. Compares persistence and gradient-boosting forecasting methods using RMSE and MAE.

## Folder contents

### Main code

- `task1_analysis.ipynb` — the complete executable Jupyter Notebook.

### Required output CSV files

- `shutdown_periods.csv` — detected shutdowns with start, end, and duration.
- `anomalous_periods.csv` — consolidated anomaly events and implicated variables.
- `clusters_summary.csv` — sensor statistics for each active operating state.
- `forecasts.csv` — actual values and forecast values for the held-out test period.

### Supporting output files

- `data_quality_summary.csv`
- `sensor_summary_statistics.csv`
- `cluster_duration_summary.csv`
- `forecast_metrics.csv`
- `anomaly_root_cause_hypotheses.csv`

### Visual outputs

The `plots/` folder contains:

- Correlation matrix
- Representative one-week and one-year slices
- Full-year shutdown visualization
- State occupancy chart
- Individual anomaly context plots
- Forecast comparison plot

## Software installed for Task 1

The following Python packages are required and were used to create and validate the notebook:

- Python 3.11
- `pandas`
- `openpyxl`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `jupyter`
- `nbconvert`

## Fresh installation setup

Open PowerShell and run:

```powershell
cd C:\Users\moham\Desktop\Task_01

python --version
python -m pip install pandas openpyxl numpy matplotlib seaborn scikit-learn jupyter nbconvert
```

If `python` is not recognized, install Python 3.11 or newer from
[python.org](https://www.python.org/downloads/) and select **Add Python to PATH**
during installation.

## Step-by-step: run Task 1

### Step 1 — Confirm the input files

The following files must exist:

```text
C:\Users\moham\Desktop\Task_01\data.xlsx
C:\Users\moham\Desktop\Task_01\Task1\task1_analysis.ipynb
```

### Step 2 — Open the Task 1 directory

```powershell
cd C:\Users\moham\Desktop\Task_01\Task1
```

### Step 3 — Execute the notebook

```powershell
python -m nbconvert `
  --to notebook `
  --execute task1_analysis.ipynb `
  --output task1_analysis.ipynb `
  --ExecutePreprocessor.timeout=1200
```

The notebook reads `data.xlsx` from the parent directory and recreates the CSV
outputs and PNG plots in the `Task1` folder.

### Step 4 — Open the results

Open the notebook in VS Code or Jupyter:

```powershell
code task1_analysis.ipynb
```

Alternatively:

```powershell
python -m jupyter notebook
```

Then open `task1_analysis.ipynb` in the browser.

## Method assumptions

The source data contains sensor sentinels, missing values, three one-day timestamp
gaps, and no confirmed shutdown labels. The notebook therefore uses explicit,
reviewable assumptions:

- Active operation requires inlet gas temperature and gas outlet temperature of at
  least 300 and material temperature of at least 100.
- A shutdown/idle event must last at least three five-minute observations, or
  fifteen minutes.
- Missing timestamp gaps are reported separately and are not automatically treated
  as downtime.
- Four KMeans clusters are used for interpretable operating states.
- Anomaly hypotheses are investigation aids, not confirmed causal diagnoses.

## Troubleshooting

### `ModuleNotFoundError`

Install the missing package:

```powershell
python -m pip install <package-name>
```

### The notebook cannot find `data.xlsx`

Confirm that the workbook is exactly here:

```text
C:\Users\moham\Desktop\Task_01\data.xlsx
```

### The notebook is slow

The dataset has more than 377,000 rows. Full execution can take several minutes
because it performs clustering, anomaly detection, plotting, and forecasting.

## Project administrator

**Mohamed Dadapeer**
