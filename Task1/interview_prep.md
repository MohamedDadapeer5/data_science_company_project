# Task 1 - Cyclone Sensor Data Interview Guide

This project is an offline study of old sensor data. It is not a live monitoring or control system.

## 1. Project Summary

### What problem does this project solve?

The cyclone machine has many sensor readings. 
The data was recorded every five minutes for about three years.

I used this data to:

- Check machine operating behavior
- Find possible shutdown periods
- Find unusual sensor patterns
- Predict inlet gas temperature for the next hour

### What did I build?

I built a Python analysis workflow that:

1. Cleans the sensor data
2. Checks missing values and missing times
3. Finds simple machine statistics
4. Finds shutdown-like periods using temperature rules
5. Groups active readings into four machine states
6. Finds unusual readings inside each state
7. Predicts inlet gas temperature
8. Compares the prediction with a simple baseline

### Main tools

| Tool | Use |
|---|---|
| Python | Main analysis language |
| pandas | Read and clean time-series data |
| NumPy | Perform number calculations |
| Matplotlib | Create charts |
| Seaborn | Create statistical charts |
| StandardScaler | Put sensor values on a similar scale |
| K-Means | Group active readings into states |
| Isolation Forest | Find unusual readings |
| HistGradientBoostingRegressor | Predict inlet gas temperature |
| Jupyter Notebook | Run and show the analysis |

## 2. How the Analysis Works

```text
Sensor workbook
    |
Read timestamps and sensor values
    |
Create a five-minute timeline
    |
Find missing values
    |
Create charts and statistics
    |
Find shutdown-like periods
    |
Scale active sensor values
    |
Group values into four K-Means states
    |
Find anomalies inside each state
    |
Create lag and time features
    |
Predict temperature for the next hour
    |
Save CSV files and charts
```

### Main choices

- Text such as `Not Connect` is changed to a missing value.
- The timeline must use one reading every five minutes.
- Missing timeline points are shown as missing time, not as machine shutdown.
- Active operation needs:
  - Inlet gas temperature at least 300 degrees
  - Outlet gas temperature at least 300 degrees
  - Material temperature at least 100 degrees
- A shutdown-like period must last at least 15 minutes.
- K-Means uses six sensor columns and two new values:
  - Inlet temperature minus outlet temperature
  - Outlet draft minus inlet draft
- Each state is checked separately for anomalies.
- The forecast predicts 12 five-minute steps, or one hour.

## 3. Results

- Source readings: **377,719**
- Strict five-minute timeline readings: **378,580**
- Missing five-minute time points: **861**
- Rows with at least one missing sensor: **2,456**
- Rows with all six sensors missing: **2,181**
- Possible shutdown or idle events: **158**
- Possible shutdown or idle time: **5,932.7 hours**
- Anomaly events: **837**

The four active states are:

- Lower-load active
- Normal active
- Elevated-load active
- High-temperature active

### Forecast test

| Method | RMSE | MAE |
|---|---:|---:|
| Persistence baseline | 20.726 | 12.472 |
| Gradient boosting | 18.600 | 10.242 |

Lower values are better. The gradient-boosting model was better than the simple baseline.

## 4. Interview Questions and Short Answers

### Q1. Tell me about this project.

**Answer:** I studied about three years of cyclone sensor data. I cleaned the data, found possible shutdown periods, grouped active readings into states, found anomalies, and tested a one-hour temperature forecast.

### Q2. What problem did you want to solve?

**Answer:** Raw sensor data is hard to understand. I wanted to show when the machine was active or idle, find unusual readings, and predict the next hour of temperature.

### Q3. How did you handle missing data?

**Answer:** I made a strict five-minute timeline and showed missing times separately. I did not fill the main sensor table with average values. Missing readings were ignored when complete sensor data was needed.

For forecasting, I filled only short gaps of up to 12 readings in a copy of the inlet-temperature data.

### Q4. How did you find active and shutdown periods?

**Answer:** I used temperature rules. A row was active when:

- Inlet gas temperature was at least 300 degrees
- Outlet gas temperature was at least 300 degrees
- Material temperature was at least 100 degrees

A shutdown-like event had to last at least 15 minutes. This is only an estimate because confirmed shutdown logs were not available.

### Q5. Why did you use K-Means?

**Answer:** I did not have labels for machine states. K-Means found groups from the sensor values. I also scaled the values so large sensor numbers would not have more influence only because of their size.

### Q6. How did you name the four states?

**Answer:** K-Means gave each state a number. I sorted the states by average inlet temperature and gave them simple names. These names describe the sensor pattern, not official machine modes.

### Q7. Why did you use Isolation Forest for each state?

**Answer:** Unusual values can look normal in another state. Isolation Forest checked each state separately. It found readings that were different from similar readings in that state.

An anomaly is a warning for review. It does not prove that a fault happened.

### Q8. What does contamination 0.005 mean?

**Answer:** It tells Isolation Forest to expect about 0.5 percent of readings to be anomalies in each state. It is a model setting, not a confirmed failure rate.

### Q9. What did you forecast?

**Answer:** I forecast cyclone inlet gas temperature for 12 future readings. Because each reading is five minutes apart, this is one hour.

The model used each prediction as an input for the next prediction.

### Q10. What is the persistence baseline?

**Answer:** It is a simple prediction. It repeats the current temperature for all future steps.

This baseline helps show whether the main model is useful.

### Q11. How did you test the forecast?

**Answer:** I kept the final 14 days for testing. I did not mix old and future readings during testing.

I used RMSE and MAE to compare the models:

- RMSE: 18.600
- MAE: 10.242

The persistence baseline had 20.726 RMSE and 12.472 MAE.

### Q12. What are the main limits?

**Answer:** Shutdown periods are only estimates. Anomalies are not confirmed faults. The forecast may perform worse during shutdowns or sudden machine changes.

I would also test it on newer data and compare it with operator records.

### Q13. What would you improve next?

**Answer:** I would compare the results with operator logs, alarm records, and maintenance records. I would also add feed rate, fuel rate, and fan speed.

I would test errors for each state and forecast step. I would also update the model as new data arrives.

## 5. One Accuracy Note

The notebook says it uses active values for forecasting. However, the code builds the temperature series without clearly filtering for active operation.

In an interview, it is safer to say:

**Answer:** I forecast the complete inlet-temperature time series. An active-only forecast should clearly filter out inactive readings.

## 6. Project Files

- [Main notebook](./task1_analysis.ipynb)
- [Project overview](./README.md)
- [Forecast metrics](./forecast_metrics.csv)
- [Possible shutdown periods](./shutdown_periods.csv)
- [Anomaly events](./anomalous_periods.csv)
- [Machine state summary](./clusters_summary.csv)
