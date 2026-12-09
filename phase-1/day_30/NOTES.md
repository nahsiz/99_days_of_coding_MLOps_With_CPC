Day 030 — Four-Column Correlation, Data Quality & Findings

- Dataset: vgsales.csv (16,598 rows, 11 columns; 0 duplicates; 0 missing values in selected sales columns)

- Shared X-Axis: Global_Sales

- Y-Columns: NA_Sales, EU_Sales, JP_Sales

Three Findings

1. Strongest Correlation: Among the three regional markets, NA_Sales has the strongest linear correlation with Global_Sales at r = 0.9410 (very strong positive), followed closely by EU_Sales (r = 0.9028, very strong positive) and JP_Sales (r = 0.6118, moderate-to-strong positive). North American and European sales move tightly together (r = 0.768) and drive global hits, whereas Japanese sales are more independent (r = 0.450 with NA_Sales and 0.436 with EU_Sales).

2. Histogram Skew and Spikes: All four sales columns are extremely right-skewed—EU_Sales (skewness = 18.8755), NA_Sales (18.7996), Global_Sales (17.4006), and JP_Sales (11.2065). Massive zero-spikes dominate the regional distributions (10,455 games have 0.00 in JP_Sales, 5,730 in EU_Sales, and 4,499 in NA_Sales), while a handful of blockbuster titles stretch the right tail all the way to 82.74 million (Wii Sports).

3. Data Quality & Outliers: The IQR check on Global_Sales (Q1 = 0.06, Q3 = 0.47, IQR = 0.41, bounds = -0.55 to 1.08) flagged 1,893 high-end outliers selling above 1.08 million copies. There are 0 duplicate rows across all 16,598 titles, and 0 missing values in all sales columns, though Year has 271 missing values and Publisher has 58 missing values.

One Data Quality Issue

- Issue: Year (271 missing) and Publisher (58 missing) contain null entries, and Global_Sales has 1,893 upper IQR outliers (11.4% of the dataset) with extreme right skewness (17.40) driven by blockbuster hits like Wii Sports (82.74M) and Super Mario Bros. (40.24M).

- Decision: Retained all 16,598 rows for the four-column sales analysis since none of the selected sales columns have missing values, and kept all 1,893 high-sales outliers because blockbuster games represent real market leaders rather than data entry errors.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Video Game Sales dataset.

- What broke: Nothing crashed during execution, though extreme blockbuster outliers (especially Wii Sports at 82.74M) compressed almost all 16,000+ regular games into the bottom-left corner of the histograms and scatter plots.

- What I learned: Hit-driven markets like video games produce extreme right-skew (skewness above 17) and massive zero-spikes in regional sales, making IQR outlier counts and distribution checks essential for interpreting global-vs-regional correlations.

Tools Used

- Python 3 (Google Colab)

- pandas

- numpy

- matplotlib

- seaborn
