Day 023 — Four-Column Correlation, Data Quality & Findings

- Dataset: weatherAUS.csv (145,460 rows, 23 columns; 138,446 rows after dropping missing values in selected columns)
- Shared X-Axis: MaxTemp
- Y-Columns: Temp3pm, Humidity3pm, RainTomorrow (Yes = 1, No = 0)

Three Findings

1. Strongest Correlation: Among the three y-columns, Temp3pm has the strongest linear correlation with MaxTemp at r = 0.9845 (very strong positive), followed by Humidity3pm (r = -0.5093, moderate negative) and RainTomorrow (r = -0.1572, weak negative). Afternoon temperature closely mirrors daily maximum temperature, while hotter days tend to have lower afternoon humidity and slightly lower odds of next-day rain.
2. Histogram Skew and Spikes: MaxTemp (skewness = 0.2330), Temp3pm (skewness = 0.2384), and Humidity3pm (skewness = 0.0347) are all nearly symmetric and bell-shaped. RainTomorrow is right-skewed (skewness = 1.3301) with two discrete spikes at 0 (107,557 No-rain days) and 1 (30,889 Rain days), reflecting class imbalance.
3. Data Quality & Outliers: The IQR check on MaxTemp (Q1 = 17.90, Q3 = 28.20, IQR = 10.30, bounds = 2.45 to 43.65) flagged 489 outliers (320 cold extremes down to -4.8 C and 169 heat extremes up to 48.1 C). There are 0 duplicate rows, while missing values are widespread across the full dataset, led by Sunshine (69,835), Evaporation (62,790), Cloud3pm (59,358), and Cloud9am (55,888).

One Data Quality Issue

- Issue: Missing values exist across 21 of the 23 columns—including 1,261 in MaxTemp, 3,609 in Temp3pm, 4,507 in Humidity3pm, and 3,267 in RainTomorrow—and RainTomorrow is stored as Yes/No text rather than numeric values.
- Decision: Encoded RainTomorrow to binary 1/0 (Yes = 1, No = 0) and applied dropna() across the four selected columns, removing 7,014 incomplete rows and retaining 138,446 clean records. Retained all 489 MaxTemp IQR outliers because sub-zero alpine days and 48 C heatwaves are legitimate Australian weather observations.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, binary target encoding, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Australia Weather dataset.
- What broke: RainTomorrow could not enter Pearson correlation directly as Yes/No strings, and 7,014 rows had missing values across the four selected columns until map() encoding and dropna() were applied.
- What I learned: On large real-world weather datasets, encoding binary text targets and dropping only the subset of rows missing in selected features preserves over 95% of the data while keeping statistical summaries clean.

Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
