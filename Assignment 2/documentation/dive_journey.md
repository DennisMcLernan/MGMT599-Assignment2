
# DIVE Journey – Store Sales Prediction Analysis

## Discover (Surface-Level Findings)

Our team developed a linear regression model to predict daily store sales using store-level metadata, such as type and cluster, alongside calendar variables like day of the week and day of the month. The model evaluation produced the following metrics:

- R² = 0.355
- Mean Absolute Error (MAE) = $5,528
- Median Absolute Error (MedAE) = $3,803
- Mean Squared Log Error (MSLE) = 7.27

The 14-day sales forecast projects relatively stable daily sales across stores, with minor fluctuations tied to store types and day-of-week effects. 

**Key Observations:**  
Store type emerged as the most significant predictor of sales, with Type A stores consistently outperforming Types B through E. Cluster effects were present but less influential. Calendar variables, particularly the day of the week, introduced predictable variations that align with typical shopping patterns.

In summary, the model successfully identifies structural differences in store performance, though it leaves a substantial portion of variance unexplained, indicating the presence of additional influential factors not captured by the model.

## Investigate (Deeper Analysis of Patterns)

### Why Are Store Type and Cluster So Influential?
Store type appears to encapsulate a range of business characteristics, including location quality, store size, and target customer demographics. Type A stores are likely larger or more centrally located, leading to higher foot traffic and stronger sales. In contrast, Types C, D, and E may represent smaller stores or those situated in less advantageous markets.

Cluster effects likely reflect regional consumer behaviors or operational segmentation strategies. While not as impactful as store type, clusters still influence purchasing patterns, possibly due to demographic variations across regions.

### Calendar Effects on Sales Patterns
Day-of-week patterns are evident, with increased sales during weekends and lower activity midweek. These trends are consistent with general consumer shopping behaviors observed in retail environments.

### Differential Impact by Store Type
Regression weights show that Type A stores maintain sales levels close to the baseline, while Types C, D, and E have more negative coefficients. This suggests that structural or operational differences across store types significantly affect sales performance, with Type A stores consistently outperforming others.

## Validate (Challenging Model Assumptions and Blind Spots)

### Core Assumptions and Their Risks
The model is built on the premise that historical sales patterns will persist into the future. However, this assumption introduces several blind spots:

1. **External Factors Excluded:** The model does not incorporate external influences such as promotions, holidays, local events, or competitive actions. Economic fluctuations, like changes in oil prices, which are crucial to Ecuador’s economy, are also absent from the analysis.
2. **Data Limitations:** There is no integration of product-level data, promotional calendars, or competitive intelligence. Additionally, stores with less historical data, such as newly opened locations, may skew predictions.
3. **Scenarios Where Predictions May Fail:** The model may underperform during promotional campaigns, in periods of economic instability, or when significant changes occur in store operations, like remodels or closures.

## Extend (Actionable Business Recommendations)

Given these insights and the current limitations of the model, the following strategic actions are recommended:

### Actions for the Next Week:
1. Prioritize marketing initiatives aimed at underperforming store types, specifically Types C, D, and E.
2. Adjust staffing schedules to align with forecasted demand fluctuations across different days of the week.

### Actions for the Next Month:
1. Launch localized promotional campaigns in underperforming store types and monitor their impact against sales forecasts.
2. Initiate enhanced data collection efforts, focusing on promotional activities, local events, and weather patterns to refine future forecasting models.

### Long-Term Strategic Actions:
1. Develop more advanced predictive models that incorporate product-level sales data, promotional indicators, and external market factors.
2. Utilize store-level performance insights to inform decisions regarding store expansions, closures, and renovation projects.

### Measuring Success:
To assess the effectiveness of these initiatives, the following metrics should be tracked:
- Changes in forecast accuracy (MAE, R²) before and after interventions.
- Results of A/B testing for promotional campaigns to quantify sales uplift.
- Week-over-week performance trends in stores where interventions are applied, compared to control groups.

