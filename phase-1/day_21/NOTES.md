Day 21 — Four-Column Correlation, Data Quality & Findings

- Dataset: heart_failure_clinical_records_dataset.csv (299 rows, 13 columns; 0 missing values, 0 duplicates)
- Shared X-Axis: serum_creatinine
- Y-Columns: DEATH_EVENT, serum_sodium, age

Three Findings

1. Strongest Correlation: Among the three y-columns, DEATH_EVENT has the strongest linear correlation with serum_creatinine at r = 0.2943 (moderate positive), followed by serum_sodium (r = -0.1891, weak negative) and age (r = 0.1592, weak positive). Higher serum creatinine levels are associated with a higher risk of a fatal heart failure event and slightly lower sodium levels.
2. Histogram Skew and Spikes: serum_creatinine is severely right-skewed (skewness = 4.4560), with most patients clustered between 0.5 and 1.4 mg/dL and a long tail reaching up to 9.4 mg/dL. serum_sodium is moderately left-skewed (skewness = -1.0481) with low extreme values down to 113 mEq/L, age is mildly right-skewed (skewness = 0.4231), and DEATH_EVENT (skewness = 0.7703) shows two discrete spikes at 0 (203 survived) and 1 (96 deceased).
3. Data Quality & Outliers: The IQR check on serum_creatinine (Q1 = 0.90, Q3 = 1.40, IQR = 0.50, bounds = 0.15 to 2.15) flagged 29 outliers above 2.15 mg/dL (maximum: 9.4 mg/dL). The dataset has 0 missing values and 0 duplicate rows across all 299 patient records.

One Data Quality Issue

- Issue: serum_creatinine contains 29 high-end IQR outliers (values from 2.2 to 9.4 mg/dL, creating a skewness of 4.4560), and the age column is stored as float64 because two patient records contain the fractional value 60.667.
- Decision: Retained all 29 serum_creatinine outliers and kept age as-is because elevated creatinine reflects genuine severe renal dysfunction in critical heart failure patients rather than entry errors, and removing them would erase key mortality signals.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Heart Failure Clinical Records dataset.
- What broke: Nothing crashed during execution, but the extreme right-tail outliers in serum_creatinine visually compressed the main data cluster on the left side of the scatter plots and stretched the regression line.
- What I learned: In clinical datasets, statistical outliers are often the most medically important records, so checking IQR and skewness alongside domain meaning prevents accidentally deleting real high-risk cases.

Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
