## Day 33: First Classical ML Model — SVM (Titanic Dataset)

- **What I built:** A Day 33 SVM classification notebook on the Titanic dataset (`train.csv`), starting with the linear SVM baseline (`C=0.1`), plotting its confusion matrix, comparing 6 kernel/`C` combinations, and verifying the impact of feature scaling.
- **What broke:** Running `SVC(kernel='rbf', C=1.0)` on unscaled Titanic features dropped accuracy drastically (65.36% vs. 82.12%) because high-magnitude columns like `Fare` and `Age` dominated distance calculations.
- **What I learned:** SVM is highly sensitive to feature scales (making Day 32 scaling essential), and switching from a linear boundary (`C=0.1`, 78.21% accuracy) to a non-linear `rbf` kernel (`C=1.0`, 82.12% accuracy) captures survival interactions much better.
