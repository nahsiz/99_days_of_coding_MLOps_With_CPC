## Day 35: Always Beat a Baseline (Diamonds Dataset)

- **What I built:** A Day 35 baseline benchmarking notebook on `diamonds.csv` (53,794 unique rows) classifying 5 diamond `cut` grades, comparing `DummyClassifier` (`most_frequent`, `stratified`, `uniform`) against Logistic Regression, Decision Tree, Random Forest, and HistGradientBoosting.
- **What broke:** Raw `diamonds.csv` contained 146 exact duplicate rows (risking train/test leakage) and ordinal text columns (`color`, `clarity`) that could not be scaled directly, so I deduplicated first and mapped both columns to their gemological rank order.
- **What I learned:** A majority-class `DummyClassifier` gets 39.95% accuracy just by guessing `Ideal` every time, but its Macro F1 is only 0.1142; tree-based ensembles crushed the baseline, with `HistGradientBoosting` reaching 79.96% accuracy (+40.01% gain) and 0.7972 Macro F1.
