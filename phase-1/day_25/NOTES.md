Day 025 — Four-Column Correlation, Data Quality & Findings

- Dataset: StudentsPerformance.csv (1,000 rows, 8 columns; 0 missing values, 0 duplicates)
- Shared X-Axis: math score
- Y-Columns: reading score, writing score, test preparation course (completed = 1, none = 0)

Three Findings

1. Strongest Correlation: Among the three y-columns, reading score has the strongest linear correlation with math score at r = 0.8176 (strong positive), closely followed by writing score (r = 0.8026, strong positive) and test preparation course (r = 0.1777, weak positive). Students who perform well in math also tend to score high in reading and writing, and the 4x4 heatmap shows reading and writing are even more tightly linked at r = 0.955.
2. Histogram Skew and Spikes: All three exam score distributions are mildly left-skewed and bell-shaped—math score (skewness = -0.2789), reading score (skewness = -0.2591), and writing score (skewness = -0.2894)—with scores concentrated between 55 and 80 and a small tail toward very low scores. test preparation course (skewness = 0.5933) shows two discrete bars at 0 (642 none) and 1 (358 completed).
3. Data Quality & Outliers: The IQR check on math score (Q1 = 57.00, Q3 = 77.00, IQR = 20.00, bounds = 27.00 to 107.00) flagged 8 low-end outliers scoring below 27 (including one student with a 0 in math). The dataset has 0 missing values and 0 duplicate rows across all 1,000 student records.

One Data Quality Issue

- Issue: The dataset has only three native numeric columns, so test preparation course was stored as text (completed/none), column names contain spaces (math score, reading score, writing score, test preparation course), and 8 students fell below the lower IQR bound on math score (values from 0 to 26).
- Decision: Kept all column names exactly in quotes, encoded test preparation course to binary 1/0 (completed = 1, none = 0) before correlation, and retained all 8 low-scoring outliers because genuine low exam scores are valid student outcomes rather than data entry errors.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, binary encoding, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Students Performance dataset.
- What broke: test preparation course could not enter Pearson correlation directly as completed/none strings until it was mapped to 1/0 in Cell 8.
- What I learned: Comparing a binary categorical indicator alongside continuous exam scores shows that academic performance across subjects correlates far more strongly (r > 0.80) than completing a test prep course alone (r = 0.1777).

Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
