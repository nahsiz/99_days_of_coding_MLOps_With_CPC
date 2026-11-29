# Day 20 — Four-Column Correlation, Data Quality & Findings

- **Dataset:** netflix_titles.csv (8,807 rows, 12 columns; 8,794 rows after dropping missing values in selected features)
- **Shared X-Axis:** release_year
- **Y-Columns:** year_added, type_encoded (Movie = 1, TV Show = 0), duration_num

## Three Findings

1. **Strongest Correlation:** Among the three y-columns, duration_num has the strongest linear correlation with release_year at **r = -0.2499** (weak negative), followed by type_encoded (**r = -0.1826**) and year_added (**r = 0.1115**). Newer titles on Netflix skew more toward TV Shows (whose durations are recorded in small season counts) and shorter runtimes.
2. **Histogram Skew and Spikes:** release_year is heavily left-skewed (**skewness = -3.4473**), with a sharp spike in titles released between 2015 and 2021 and a long tail stretching back to 1925. duration_num (**skewness = -0.1923**) shows a bimodal pattern due to combining TV Show season counts (1–17) and Movie runtimes (up to 312 minutes), while type_encoded (**skewness = -0.8567**) has two discrete spikes at 0 (TV Show) and 1 (Movie).
3. **Data Quality & Outliers:** The IQR check on release_year (Q1 = 2013.0, Q3 = 2019.0, IQR = 6.0, bounds = 2004.0 to 2028.0) flagged **719 outliers** representing classic older titles released before 2004 (earliest: 1925). There were **0 duplicate rows**, and director (2,634), country (831), and cast (825) had the highest missing counts overall.

## One Data Quality Issue

- **Issue:** netflix_titles.csv contained only one native numeric column (release_year), while date_added (10 missing values, leading whitespace) and duration (3 missing values, mixed units of minutes and seasons) were stored as text strings.
- **Decision:** Extracted year_added via pd.to_datetime(...).dt.year, encoded type into binary type_encoded (Movie = 1, TV Show = 0), parsed the numeric value from duration into duration_num, and applied .dropna() on the four selected columns (removing 13 rows, retaining 8,794 rows). Retained the 719 release_year IQR outliers because they are valid historical releases rather than data entry errors.

## Three Lines

- **What I built:** A 16-cell Colab notebook performing data quality checks, feature extraction, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Netflix Titles dataset.
- **What broke:** Running numeric correlation directly failed at first because date_added, type, and duration were object columns with text formats and 13 combined missing rows.
- **What I learned:** Extracting numeric features from mixed-format text columns and checking distributions reveals hidden structure—like bimodal duration spikes and heavy left-skew in catalog release years—that raw correlation numbers alone do not show.

## Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
