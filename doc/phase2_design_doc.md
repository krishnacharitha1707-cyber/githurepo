# FleetSense Phase 2: Demand Forecasting Model
**Design Document – Team 3**

* **Author:** Charitha
* **Team:** Team 3
* **Mentor:** Chandan Mishra
* **Client:** MetroCab (fictional), represented by Dana Okafor-Reyes, Head of Transport Planning, Corvane Arena Logistics
* **Document Status:** Draft v1

---

## 1. Targets (PRD Section 3 – M2.1)
* **Prediction Target:** Hourly trip demand (`trip_count`) per NYC taxi pickup zone (`PULocationID`), aggregated from `fact_trips` into `hourly_demand_by_zone`.
* **Forecast Horizon:** 7 days (168 consecutive hours) ahead from forecast generation time $t_0$.
* **Granularity:** Zone-hour (`LocationID` × `pickup_hour`).

## 2. Feature List (Known at Forecast Time)
To prevent data leakage, all features are strictly computed using information available at or before forecast generation time $t_0$:
* **Historical Demand Lags:** `trips_lag_168h` (same hour last week), `trips_lag_336h` (2 weeks ago), `trips_lag_504h` (3 weeks ago). *(Note: Lags shorter than 168h are excluded or recursively predicted because the horizon is 7 days).*
* **Rolling Window Statistics (shifted by $\ge 168\text{h}$):** 7-day rolling mean and standard deviation of hourly zone demand ending at $t_0$.
* **Calendar & Time Features (from `dim_calendar`):** Hour of day (`0–23`), day of week (`0–6`), `is_weekend`, month, and NYC public holiday flag.
* **Spatial Features (from `dim_zone`):** `LocationID` (encoded), `Borough`, and `service_zone`.

## 3. Time-Based Split Plan
Data is split chronologically across the 12 months of 2025 (`2025-01-01` to `2025-12-31`) to simulate production forecasting and prevent future leakage:
* **Training Set:** January 1, 2025 – September 30, 2025 (9 months)
* **Validation Set:** October 1, 2025 – November 15, 2025 (6 weeks — used for hyperparameter tuning and model selection)
* **Test Set:** November 16, 2025 – December 31, 2025 (6 weeks — held-out final evaluation)

## 4. Seasonal-Naive Baseline
* **Definition:** Predicts that demand for zone $z$ at target hour $t$ equals the actual observed demand for zone $z$ at the exact same day of the week and hour of the day one week earlier:
  $$\hat{y}_{z, t} = y_{z, t - 168}$$
* **Evaluation Metrics:** Root Mean Squared Error (RMSE), Mean Absolute Error (MAE), and Weighted Absolute Percentage Error (WAPE) evaluated across all zone-hours in the validation and test splits.

## 5. API Contract
* **Endpoint:** `POST /api/v1/forecast`
* **Request Payload (JSON):**
```json
{
  "zone_ids":,
  "forecast_start_time": "2025-12-01T00:00:00Z",
  "horizon_hours": 168
}
```
* **Response Payload (JSON - `200 OK`):**
```json
{
  "model_version": "v1.0.0",
  "forecast_start_time": "2025-12-01T00:00:00Z",
  "predictions": [
    {
      "zone_id": 107,
      "timestamp": "2025-12-01T00:00:00Z",
      "predicted_demand": 142.5
    }
  ]
}
```
* **Error Responses:** `400 Bad Request` (invalid `zone_id` or `horizon_hours`), `422 Unprocessable Entity` (malformed timestamp).
