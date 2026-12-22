
Conclusion & Summary of Data Insights
Based on the data cleaning, manipulation, and visualizations performed, here are the key conclusions:

1. Missing Value Imputation
Embarked: The 2 missing values in the Embarked column were successfully imputed using the column's mean value ( %approx1.49 ).
Age & Fare: Missing values were robustly imputed using their respective median values (Age median: 28.0, Fare median: 14.4542). This successfully addressed data completeness issues before analysis.
2. Age Distribution and Outlier Analysis
Using the Interquartile Range (IQR) method to detect anomalies in the Age column, we found:

Lower Bound:  2.5  years
Upper Bound:  54.5  years
IQR:  13.0  years (representing the middle  50%  of the dataset between ages  22.0  and  35.0 ).
3. Visual Key Takeaways
The Boxplot & Stripplot: The distribution highlights that individuals younger than  2.5  years and older than  54.5  years are statistically flagged as outliers (shown as red points).
Outlier vs. Normal Count: The vast majority of passengers fall within the expected, normal age range. The outliers representing seniors (above  54.5 ) and toddlers (under  2.5 ) form a small but distinct subgroup of the passenger population.
