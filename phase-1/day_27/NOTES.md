Day 027 — Four-Column Correlation, Data Quality & Findings

- Dataset: penguins_size.csv (344 rows, 7 columns; 342 rows after dropping 2 incomplete measurement rows; 0 duplicates)
- Shared X-Axis: flipper_length_mm
- Y-Columns: body_mass_g, culmen_length_mm, culmen_depth_mm

Three Findings

1. Strongest Correlation: Among the three y-columns, body_mass_g has the strongest linear correlation with flipper_length_mm at r = 0.8712 (very strong positive), followed by culmen_length_mm (r = 0.6562, strong positive) and culmen_depth_mm (r = -0.5839, moderate negative). Heavier penguins consistently have longer flippers and longer bills, while the negative relationship with culmen_depth_mm reflects species differences—Gentoo penguins have long flippers and shallow bills compared to Adelie and Chinstrap penguins.
2. Histogram Skew and Spikes: All four measurement columns have low overall skewness—flipper_length_mm (0.3457), body_mass_g (0.4703), culmen_length_mm (0.0531), and culmen_depth_mm (-0.1435)—yet their histograms are clearly bimodal with two distinct humps (for example, flipper_length_mm peaks around 190 mm and 215 mm) because three penguin species are mixed together.
3. Data Quality & Outliers: The IQR check on flipper_length_mm (Q1 = 190.00, Q3 = 213.00, IQR = 23.00, bounds = 155.50 to 247.50) found 0 outliers (range: 172.0 to 231.0 mm). There are 0 duplicate rows, 2 missing values in each of the four numeric columns (from the same 2 rows), and 10 missing values in sex.

One Data Quality Issue

- Issue: Two records (rows 3 and 339) are missing all four physical measurements as well as sex, and the sex column also contains 10 missing values plus 1 invalid period character (.) as a placeholder.
- Decision: Applied dropna() on the four selected numeric columns to cleanly remove the 2 unmeasured penguins, retaining 342 complete records for correlation and plotting without needing to drop rows solely missing sex.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Palmer Penguins dataset.
- What broke: Two rows had NaN across every physical measurement column, and combining all three species produced bimodal histograms and a negative overall slope for culmen_depth_mm.
- What I learned: Low skewness does not guarantee a single bell curve—bimodal peaks in histograms and unexpected negative correlations often signal distinct subgroups (like species) inside the data.

Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
