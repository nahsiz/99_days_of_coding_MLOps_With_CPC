## Day 34: Cross-Validation (Netflix Titles Dataset)

- **What I built:** A Day 34 cross-validation notebook on `netflix_titles.csv` (8,797 clean rows) classifying Movies vs. TV Shows using 5-fold `cross_val_score` with `LogisticRegression`, comparing `cv=3/5/10` inside a `Pipeline`, and benchmarking 4 classical ML models.
- **What broke:** Using raw `netflix_titles.csv` directly failed because almost all columns are text, and including `duration` would have caused target leakage (`min` vs. `Seasons`), so I engineered 9 non-leaking metadata features and dropped 10 rows missing `date_added`.
- **What I learned:** Cross-validation gives a reliable accuracy estimate with variance (Logistic Regression: 95.17% +/- 0.48% across 5 folds; Random Forest led CV at 95.57% +/- 0.38%), and wrapping `StandardScaler` in a `Pipeline` prevents validation-fold leakage.
