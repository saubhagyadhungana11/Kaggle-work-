1. Data Overview
The dataset (train.csv) contains 9,800 transactional sales records from January 2015 through late December 2018. It includes:
-Customer segments
-Shipping classes
-Geographic attributes (country, state, city, postal code)
-Product hierarchy (category, sub-category, product name)
-Sales values

2. Key Findings & Insights
Outlier Analysis:
-Threshold: Using the Interquartile Range (IQR) method, normal daily-level transaction sales are defined as values below 500.64.
-Volume: Out of 9,800 records, 1,145 transactions (~11.7%) are classified as outliers (above 500.64).
-Business Implication: Revenue is heavily concentrated in a relatively small share of high-value orders, such as bulk business purchases or premium items.
- 7-Day Sales Forecast
-Baseline Projection: An ARIMA time-series model projects daily aggregate sales to stabilize between 2,730 and 2,830 per day from December 31, 2018, to January 6, 2019.
-Uncertainty: Wide 95% confidence intervals (approximately -1,400 to +7,000) indicate substantial day-to-day sales volatility.

3. Actionable Recommendations
-Nurture High-Value Accounts: Establish a VIP or key-account loyalty program for outlier buyers. Because they contribute disproportionately to revenue, even
minor drops in purchase frequency can materially affect performance.
-Plan for Daily Volatility: Use the forecast baseline (~$2,800/day) for staffing and operational planning, while holding a flexible cash reserve to absorb low-sales days.
-Analyze Seasonality & Drivers: Segment sales trends by product category (e.g., Furniture, Technology) and customer group (e.g., Corporate vs. Consumer) to
pinpoint what drives high-value outliers.
