Day 029 — Four-Column Correlation, Data Quality & Findings

- Dataset: student_habits_performance.csv (1,000 rows, 16 columns; 0 duplicates; 0 missing values in selected numeric columns)

- Shared X-Axis: exam_score

- Y-Columns: study_hours_per_day, mental_health_rating, netflix_hours

Three Findings

1. Strongest Correlation: Among the three y-columns, study_hours_per_day has the strongest linear correlation with exam_score at r = 0.8254 (very strong positive), followed by mental_health_rating (r = 0.3215, moderate positive) and netflix_hours (r = -0.1718, weak negative). Daily study time is by far the primary linear predictor of exam scores, while the three habit variables are nearly independent of one another (all pairwise correlations under 0.032).

2. Histogram Skew and Spikes: All four selected columns are nearly symmetric with low skewness—exam_score (-0.1564), study_hours_per_day (0.0543), mental_health_rating (0.0378), and netflix_hours (0.2372). However, exam_score has a sharp ceiling spike at 100.0 (48 students capped at the maximum score), netflix_hours has a zero-floor spike (59 students at 0.0 hours), and mental_health_rating is roughly uniform across integer scores 1 through 10.

3. Data Quality & Outliers: The IQR check on exam_score (Q1 = 58.48, Q3 = 81.33, IQR = 22.85, bounds = 24.20 to 115.60) flagged 2 low-end outliers scoring below 24.20 (18.4 and 23.1). There are 0 duplicate rows across all 1,000 students, and 0 missing values in all numeric columns, though parental_education_level has 91 missing values.

One Data Quality Issue

- Issue: parental_education_level contains 91 missing values (9.1% of the dataset), exam_score is capped at 100.0 for 48 students (creating a boundary spike), and 2 students fall below the lower IQR bound on exam_score (18.4 and 23.1).

- Decision: Retained all 1,000 rows for the four-column numeric analysis since none of the selected columns have missing values, and kept both low-score IQR outliers because genuine low exam results are valid student records rather than data entry errors.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Student Habits Performance dataset.

- What broke: Nothing crashed during execution, though the 48 students capped at an exam_score of 100.0 created a noticeable right-edge boundary spike in the exam_score histogram and scatter plots.

- What I learned: Checking histograms alongside skewness catches boundary effects—like score caps at 100 or zero-hour floors—that a near-zero skewness value alone would hide.

Tools Used

- Python 3 (Google Colab)

- pandas

- numpy

- matplotlib

- seaborn
