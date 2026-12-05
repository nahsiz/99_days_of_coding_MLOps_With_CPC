Day 026 — Four-Column Correlation, Data Quality & Findings

- Dataset: tips.csv (244 rows, 7 columns; 0 missing values, 1 exact duplicate row)
- Shared X-Axis: total_bill
- Y-Columns: tip, size, smoker (Yes = 1, No = 0)

Three Findings

1. Strongest Correlation: Among the three y-columns, tip has the strongest linear correlation with total_bill at r = 0.6757 (strong positive), followed by size (r = 0.5983, moderate-to-strong positive) and smoker (r = 0.0857, negligible positive). Larger dining parties generate higher total bills and proportionally larger tips, while smoking status has virtually no linear effect on bill size or tip amount (tip vs smoker r = 0.006).
2. Histogram Skew and Spikes: total_bill (skewness = 1.1332), tip (skewness = 1.4655), and size (skewness = 1.4479) are all strongly right-skewed. Most bills cluster between 13 and 24 dollars, tips peak at round amounts like 2.00 and 3.00 dollars with a tail up to 10.00 dollars, size spikes heavily at parties of 2, and smoker (skewness = 0.4925) shows two discrete bars at 0 (151 No) and 1 (93 Yes).
3. Data Quality & Outliers: The IQR check on total_bill (Q1 = 13.35, Q3 = 24.13, IQR = 10.78, bounds = -2.82 to 40.30) flagged 9 high-end outliers above 40.30 dollars (ranging from 40.55 to 50.81 dollars). There are 0 missing values across all 7 columns, and 1 exact duplicate row (total_bill = 13.0, tip = 2.0, Female, Yes, Thur, Lunch, size = 2).

One Data Quality Issue

- Issue: The dataset contains 1 exact duplicate record (two identical Thursday lunch entries of 13.00 bill and 2.00 tip), 9 upper IQR outliers on total_bill above 40.30 dollars, and smoker stored as Yes/No strings instead of numeric values.
- Decision: Encoded smoker to binary 1/0 (Yes = 1, No = 0) before correlation, retained all 9 high-bill outliers because large restaurant tabs are normal for bigger groups, and kept the single duplicate row because two separate Thursday lunch diners can legitimately share the exact same standard 13.00 bill and 2.00 tip.

Three Lines

- What I built: A 16-cell Colab notebook running data quality checks, IQR outlier detection, binary Yes/No encoding, Pearson correlation analysis, a 4x4 heatmap, three regression scatter plots, and 2x2 distribution histograms on the Restaurant Tips dataset.
- What broke: smoker could not be included in Pearson correlation directly as Yes/No strings until mapped to 1/0 in Cell 8, and the duplicate check flagged 1 identical row that required a domain judgment call.
- What I learned: In small real-world transaction datasets, an exact duplicate row is not automatically a logging error—evaluating context alongside IQR outliers and skewness leads to better data-cleaning decisions.

Tools Used

- Python 3 (Google Colab)
- pandas
- numpy
- matplotlib
- seaborn
