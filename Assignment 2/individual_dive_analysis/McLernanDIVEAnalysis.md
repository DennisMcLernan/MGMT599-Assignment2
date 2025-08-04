
# DIVE Analysis
**Dennis McLernan**

## DIVE Journey

### Surface-Level Insights & Emerging Patterns
- Built a linear regression model predicting daily sales using store type, cluster, day of week, and day of month.
- Model Performance Metrics:
  - R² = 0.355
  - Mean Absolute Error = $5,528
  - Median Absolute Error = $3,803
  - Mean Squared Log Error = 7.27
- 14-day forecast predicts stable daily sales with fluctuations driven by store type and calendar variables.
- Type A stores consistently outperform Types B-E; store classification is a key driver of sales potential.

### Deeper Investigation Findings
- Store Type indicates operational attributes: location desirability, store size, and target demographics.
- Cluster captures regional consumer habits with moderate influence on sales predictions.
- Calendar effects align with consumer behavior cycles: weekends spike, midweek slows.
- Certain stores deviate significantly from type-based expectations, suggesting localized operational factors.

### Model Assumptions & Limitations
- Model assumes historical trends persist, ignoring:
  - Promotions, holidays, competitive actions.
  - External economic shifts (e.g., oil price fluctuations).
  - Product-level granularity and real-time data inputs.
- Limited reliability for new stores with insufficient historical data.
- Strategic recommendation: Enrich model with external datasets and conduct store-level validations.

## DIVE Action Plan

### Immediate Actions (Next Week)
- **Launch "Midweek Momentum" flash sales at urban Type C-E stores.**
  - Target: +12% midweek sales uplift.
- **Dynamic staffing schedules aligned to forecasted traffic peaks.**
  - KPI: <3 min average wait time, 90%+ satisfaction.

### Short-Term Actions (Next Month)
- **Personalized promotions tailored by cluster and store type.**
  - Success Metric: +15% promotion ROI improvement.
- **Preemptive inventory positioning for high-demand SKUs before peak periods.**
  - Goal: >95% on-shelf availability.

### Long-Term Strategic Initiatives
- **Integrate external variables (weather, events, inflation) into forecasting model.**
  - KPI: RMSE improvement by 10%.
- **Utilize forecast heatmaps for expansion planning.**
  - Target: New store breakeven <6 months.

### Risk Mitigation Strategies
- A/B testing promotional strategies in select stores.
- Anomaly detection alerts for sales deviations.
- Monthly model audits post-major events.

## Appendix A - Figures
- **Figure 1**: Total Predicted Sales by Store Type (Aug 1-14)
- **Figure 2**: Predicted Sales Distribution by Day of Week
- **Figure 3**: Sales Variance by Individual Store

## Prompts Used
1. "What are the strongest sales drivers in the next 14-day prediction window?"
2. "Why do store types and clusters impact sales predictions disproportionately?"
3. "List potential blind spots where this model could fail."
4. "Given current model limitations, what actions should store managers prioritize in the next week, month, and year?"
5. "What external data variables should be incorporated into the model to enhance predictive accuracy?"

## Queries Used
```sql
-- Prepare Daily Store-Level Data
CREATE OR REPLACE TABLE `my-project.store_sales_team.store_daily_sales` AS
SELECT date, store_nbr, SUM(sales) AS daily_sales, store_type, cluster
FROM `my-project.store_sales_team.sales_data` s
JOIN `my-project.store_sales_team.store_info` i ON s.store_nbr = i.store_nbr
WHERE date < '2017-08-01'
GROUP BY date, store_nbr, store_type, cluster;

-- Build Linear Regression Model
CREATE OR REPLACE MODEL `my-project.store_sales_team.daily_sales_model`
OPTIONS(model_type='linear_reg', input_label_cols=['daily_sales']) AS
SELECT daily_sales, store_nbr,
EXTRACT(DAYOFWEEK FROM date) AS day_of_week,
EXTRACT(DAY FROM date) AS day_of_month,
store_type, cluster
FROM `my-project.store_sales_team.store_daily_sales`;

-- Evaluate Model Performance
SELECT * FROM ML.EVALUATE(MODEL `my-project.store_sales_team.daily_sales_model`);

-- Generate 14-Day Sales Predictions
WITH future_dates AS (
  SELECT DATE_ADD(DATE '2017-08-01', INTERVAL day_offset DAY) AS date
  FROM UNNEST(GENERATE_ARRAY(0, 13)) AS day_offset
),
store_metadata AS (
  SELECT DISTINCT store_nbr, store_type, cluster
  FROM `my-project.store_sales_team.store_daily_sales`
),
future_input AS (
  SELECT d.date, s.store_nbr,
  EXTRACT(DAYOFWEEK FROM d.date) AS day_of_week,
  EXTRACT(DAY FROM d.date) AS day_of_month,
  s.store_type, s.cluster
  FROM future_dates d
  CROSS JOIN store_metadata s
)
SELECT * FROM ML.PREDICT(MODEL `my-project.store_sales_team.daily_sales_model`, TABLE future_input);

-- Retrieve Model Feature Weights
SELECT * FROM ML.WEIGHTS(MODEL `my-project.store_sales_team.daily_sales_model`)
ORDER BY ABS(weight) DESC;
```
