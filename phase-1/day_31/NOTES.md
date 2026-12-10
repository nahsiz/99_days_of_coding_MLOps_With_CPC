Day 031 — Four-Column Correlation, Data Quality & Findings

- Dataset: AB_NYC_2019.csv (48,895 rows, 16 columns; 38,843 rows after dropping missing values in reviews_per_month; 0 duplicates)

- Shared X-Axis: number_of_reviews

- Y-Columns: reviews_per_month, availability_365, price

Three Findings

1. Strongest Correlation: Among the three y-columns, reviews_per_month has the strongest linear correlation with number_of_reviews at r = 0.5499 (moderate positive), followed by availability_365 (r = 0.1936, weak positive) and price (r = -0.0359, negligible negative). Listings with higher review counts consistently receive more frequent monthly reviews and stay open more days per year, while nightly price has almost no linear link to review volume.

2. Histogram Skew and Spikes: All four selected columns are right-skewed—price is extreme at skewness = 23.6781 (median 101 dollars, max 10,000 dollars), number_of_reviews has skewness = 3.3237 (max 629), reviews_per_month has skewness = 3.1302 (max 58.50), and availability_365 has skewness = 0.7233 with a massive zero-day spike (12,688 reviewed listings showing 0 days available) and a secondary spike at 365 days.

3. Data Quality & Outliers: The IQR check on number_of_reviews (Q1 = 1.00, Q3 = 24.00, IQR = 23.00, bounds = -33.50 to 58.50) flagged 6,021 high-end outliers above 58.50 reviews (maximum: 629). There are 0 duplicate rows across all 48,895 listings, while reviews_per_month and last_review each have 10,052 missing values (exactly matching listings with 0 reviews), plus 21 missing in host_name and 16 in name.

One Data Quality Issue

- Issue: 10,052 listings (20.6% of the dataset) have NaN in reviews_per_month and last_review because they have 0 reviews, and 11 listings (10 in the reviewed subset) have a suspicious price of 0 dollars alongside extreme luxury prices up to 10,000 dollars.

- Decision: Applied dropna() on the four selected columns to remove the 10,052 unreviewed listings without fabricating monthly review rates, retaining 38,843 active reviewed listings. Kept all 6,021 high-review IQR outliers because long-running popular Airbnb listings legitimately accumulate hundreds of guest reviews.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the NYC Airbnb 2019 dataset.

- What broke: 10,052 rows had NaN in reviews_per_month, and extreme price outliers up to 10,000 dollars compressed the price histogram and scatter plot heavily toward the bottom edge.

- What I learned: Checking missing values alongside domain logic reveals structural nulls—here, every missing reviews_per_month value corresponds directly to a listing with zero reviews rather than random data loss.

Tools Used

- Python 3 (Google Colab)

- pandas

- numpy

- matplotlib

- seaborn
