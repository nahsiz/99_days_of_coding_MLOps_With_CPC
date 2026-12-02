Day 024 — Four-Column Correlation, Data Quality & Findings

- Dataset: Mall_Customers.csv (200 rows, 5 columns; 0 missing values, 0 duplicates)
- Shared X-Axis: Annual Income (k$)
- Y-Columns: Spending Score (1-100), Age, Gender (Male = 1, Female = 0)

Three Findings

1. Strongest Correlation: Against Annual Income (k$), all three linear correlations are near zero—Genre is highest in magnitude at r = 0.0564 (negligible positive), followed by Age (r = -0.0124, negligible negative) and Spending Score (1-100) (r = 0.0099, negligible positive). However, the 4x4 heatmap reveals that Age vs Spending Score (1-100) has a clear negative correlation of r = -0.327, and the Annual Income vs Spending Score scatter plot displays five distinct customer clusters that a straight regression line cannot capture.
2. Histogram Skew and Spikes: Spending Score (1-100) is nearly symmetric (skewness = -0.0472) with a prominent central peak around 40–60, Annual Income (k$) is mildly right-skewed (skewness = 0.3218) peaking around 50–80 k$, Age is mildly right-skewed (skewness = 0.4856) with most shoppers between 20 and 40, and Genre (skewness = 0.2436) shows two discrete bars at 0 (112 Female) and 1 (88 Male).
3. Data Quality & Outliers: The IQR check on Annual Income (k$) (Q1 = 41.50, Q3 = 78.00, IQR = 36.50, bounds = -13.25 to 132.75) flagged 2 high-end outliers (CustomerID 199 and 200, both at 137 k$). The dataset has 0 missing values and 0 duplicate rows across all 200 customers.

One Data Quality Issue

- Issue: The gender column is misspelled as Genre and stored as text (Male/Female), and Annual Income (k$) contains 2 upper IQR outliers at 137 k$ along with spaces and symbols in column names (Annual Income (k$), Spending Score (1-100)).
- Decision: Kept exact column names in quotes to avoid KeyError, encoded Genre into binary 1/0 (Male = 1, Female = 0) before correlation, and retained both 137 k$ income outliers because high-earning mall shoppers are valid customer records rather than data errors.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, binary encoding, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Mall Customers dataset.
- What broke: Genre could not be correlated directly as Male/Female strings, and a near-zero Pearson r on Annual Income (k$) vs Spending Score (1-100) initially made the relationship look flat until the scatter plot revealed five clear clusters.
- What I learned: A Pearson correlation near zero only means there is no linear trend—plotting the data is essential to catch strong nonlinear patterns like customer segments.

Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
