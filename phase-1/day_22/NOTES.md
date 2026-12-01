Day 022 — Four-Column Correlation, Data Quality & Findings

- Dataset: global_air_pollution_data.csv (23,463 rows, 12 columns; 0 duplicates; 0 missing values in numeric columns)
- Shared X-Axis: aqi_value
- Y-Columns: pm2.5_aqi_value, co_aqi_value, ozone_aqi_value

Three Findings

1. Strongest Correlation: Among the three y-columns, pm2.5_aqi_value has the strongest linear correlation with aqi_value at r = 0.9843 (very strong positive), followed by co_aqi_value (r = 0.4306, moderate positive) and ozone_aqi_value (r = 0.4053, moderate positive). Overall city AQI is overwhelmingly driven by PM2.5 particulate levels.
2. Histogram Skew and Spikes: All four columns are heavily right-skewed: co_aqi_value is extreme at skewness = 23.0842 (75% of cities are at 1 or below, with rare spikes up to 133), aqi_value has skewness = 3.2889 (with a ceiling spike of 103 cities capped at 500), ozone_aqi_value has skewness = 3.1018, and pm2.5_aqi_value has skewness = 2.8233.
3. Data Quality & Outliers: The IQR check on aqi_value (Q1 = 39.00, Q3 = 79.00, IQR = 40.00, bounds = -21.00 to 139.00) flagged 2,935 high-end outliers above 139 (maximum: 500). There are 0 duplicate rows and 0 missing values in all numeric AQI columns, though country_name has 427 missing values and city_name has 1 missing value.

One Data Quality Issue

- Issue: The raw CSV header for co_aqi_value contained a hidden trailing tab character (co_aqi_value\t), and 428 text rows were missing location metadata (427 in country_name, 1 in city_name), while 2,935 cities exceeded the upper IQR bound on aqi_value.
- Decision: Stripped whitespace and tab characters from column names on load using str.strip() so co_aqi_value could be referenced cleanly without KeyError. Retained all 23,463 rows and all 2,935 high-AQI outliers because extreme pollution readings represent real heavily polluted cities rather than data entry errors.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Global Air Pollution dataset.
- What broke: Selecting co_aqi_value initially risked a KeyError due to a hidden trailing tab character in the raw CSV header until column name stripping cleaned it up.
- What I learned: Always sanitize column names on load to catch invisible whitespace or tab characters, and inspect skewness alongside correlation because extreme right tails (like co_aqi_value at 23.08) heavily influence visual trends.

Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
