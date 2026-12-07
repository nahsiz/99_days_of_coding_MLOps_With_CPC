Day 028 — Four-Column Correlation, Data Quality & Findings

- Dataset: insurance.csv (1,338 rows, 7 columns; 0 missing values, 1 exact duplicate row)

- Shared X-Axis: charges

- Y-Columns: smoker (yes = 1, no = 0), age, bmi

Three Findings

1. Strongest Correlation: Among the three y-columns, smoker has the strongest linear correlation with charges at r = 0.7873 (strong positive), far ahead of age (r = 0.2990, weak-to-moderate positive) and bmi (r = 0.1983, weak positive). Smoking status is by far the dominant linear driver of medical insurance costs in this dataset, while smoker has near-zero correlation with age (-0.025) and bmi (0.004).

2. Histogram Skew and Spikes: charges is strongly right-skewed (skewness = 1.5159), with most policyholders billed under 16,640 dollars and a long right tail reaching 63,770.43 dollars. smoker (skewness = 1.4648) has two discrete spikes at 0 (1,064 non-smokers) and 1 (274 smokers), bmi is nearly bell-shaped and mildly right-skewed (skewness = 0.2840), and age is nearly uniform/symmetric (skewness = 0.0557) with a noticeable spike at ages 18–19.

3. Data Quality & Outliers: The IQR check on charges (Q1 = 4,740.29, Q3 = 16,639.91, IQR = 11,899.63, bounds = -13,109.15 to 34,489.35) flagged 139 high-end outliers above 34,489.35 dollars (maximum: 63,770.43 dollars). There are 0 missing values across all 7 columns, and 1 exact duplicate row (age 19, male, bmi 30.59, children 0, non-smoker, northwest, charges 1,639.5631).

One Data Quality Issue

- Issue: The dataset contains 1 exact duplicate record (rows 195 and 581), 139 upper IQR outliers on charges above 34,489.35 dollars, and smoker stored as lowercase yes/no text strings rather than numeric values.

- Decision: Encoded smoker to binary 1/0 (yes = 1, no = 0) before correlation, retained all 139 high-charge outliers because expensive medical claims from smokers and high-risk patients are genuine cost records rather than entry errors, and kept the single duplicate row noted in diagnostics since removing 1 row out of 1,338 has negligible impact on correlation.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, binary yes/no encoding, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Medical Insurance dataset.

- What broke: smoker could not enter Pearson correlation directly as yes/no strings until mapped to 1/0 in Cell 8, and the duplicate check flagged 1 identical policyholder record.

- What I learned: A single binary risk factor like smoking (r = 0.7873) can explain far more variance in medical charges than continuous demographic metrics like age or BMI, and right-tail cost outliers are often the exact subgroup driving insurance risk.

Tools Used

- Python 3 (Google Colab)

- pandas

- numpy

- matplotlib

- seaborn
