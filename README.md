# Bike Sharing: End-to-End Big Data Pipeline

A big data pipeline that predicts bike rentals using **Spark SQL**, **Spark ML**, and **Spark Structured Streaming**.

**Team:** 
Nouran hisham 42310264
Salma khaled  42310335
Alaa mahmoud  42310466

## Dataset

[UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset), file `hour.csv`.

- 17,379 rows. Each row is one hour, from 2011 to 2012.
- Columns include: season, year, month, hour, holiday, weekday, working day, weather, temperature, humidity, wind speed.
- Target: `cnt` = number of bikes rented in that hour.

The notebook downloads the dataset automatically, so you do not need to download anything.

## How the pipeline works

1. **Spark SQL (batch):** load the data, check it (no nulls, no duplicates), drop the columns we do not need, answer questions with SQL, and save the cleaned data as Parquet.
2. **Spark ML:** read the cleaned data, train 4 models, compare them, and save the best model (`gbt_model`).
3. **Structured Streaming:** simulate live data (one file per day), load the saved model, and predict the rentals of each new day.

The three parts are connected: the batch part feeds the ML part, and the ML part feeds the streaming part.

## Part 1: Spark SQL findings

- Busiest hours: 5 PM, 6 PM and 8 AM (commute time).
- On working days there are 2 peaks (8 AM and 5 PM). On days off there is one peak around midday.
- Summer has the most rentals and winter the fewest.
- Clear weather has the most rentals. Rain and snow reduce them a lot.
- Registered users make most of the rentals.
- 2012 is higher than 2011 in every month.

## Part 2: Spark ML results

- Features: season, year, month, hour, holiday, weekday, working day, weather, temp, atemp, humidity, wind speed.
- We do not use `casual` and `registered` as features, because together they equal the target.
- Time-based split: train on 2011 + Jan to Aug 2012, test on Sep to Dec 2012. This avoids data leakage between neighbouring hours.

| Model | RMSE | R2 |
|---|---|---|
| **GBT Regression** | **82.8** | **0.855** |
| Tuned Random Forest | 131.6 | 0.635 |
| Random Forest | 155.8 | 0.488 |
| Linear Regression | 181.4 | 0.306 |

GBT is the best model.

## Part 3: Structured Streaming

The test period is split into 10 daily files in `stream_input/`. Spark reads one file at a time, the saved GBT model predicts the rentals, and the notebook prints actual vs. predicted rentals for each day. The average error is around 7% per day.

## Spark UI

We used the Spark UI to monitor the jobs (Jobs tab, job details, stages, shuffle). Screenshots are in the [`screenshots`](screenshots) folder.

## How to run

1. Open `Bike_Sharing_Big_Data_Project.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Click **Runtime > Run all** (an internet connection is needed to download the data).
3. Wait a few minutes. The notebook runs from top to bottom with no extra setup.

## Files

- `Bike_Sharing_Big_Data_Project.ipynb`: the full project.
- `screenshots/`: Spark UI screenshots.ٍ
