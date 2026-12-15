## Day 36: KNN Tuning & Classical ML Benchmark (Wine Dataset)

- **What I built:** A Day 36 classical ML notebook on `wine.csv` (178 rows, 13 features, 3 classes) tuning `KNeighborsClassifier` across `k=1..25` with 5-fold CV, demonstrating scaling sensitivity, and benchmarking 5 classical models against a `DummyClassifier` baseline.
- **What broke:** Running unscaled KNN on raw chemical features dropped 5-fold CV accuracy sharply (69.09% at `k=17` vs. 97.91% with `StandardScaler`) because high-magnitude `proline` values (up to ~1,680) overwhelmed small-scale features like `nonflavanoid_phenols` (< 1.0).
- **What I learned:** Wrapping `StandardScaler` inside a `Pipeline` gave KNN a +28.82% CV accuracy boost (100% hold-out test accuracy at `k=17`), and every real model beat the 40.12% CV dummy baseline by over 50 percentage points—with Logistic Regression leading 5-fold CV at 99.31% (+/- 1.38%).
