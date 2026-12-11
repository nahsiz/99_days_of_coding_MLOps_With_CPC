## Day 32: Feature Scaling (Titanic Dataset)

- **What I built:** A Day 32 feature scaling notebook on the Titanic dataset (`train.csv`), preprocessing categorical and missing values and comparing StandardScaler, MinMaxScaler, and Normalizer both numerically and visually.
- **What broke:** Scaling directly on raw `train.csv` fails due to string columns (`Name`, `Sex`, `Ticket`, `Cabin`Embarked`) and missing `Age` values, so categorical features had to be encoded and `Age` imputed using only the training split median.
- **What I learned:** Always split before imputing and scaling, never scale the target column (`Survived`), and keep in mind that `StandardScaler` and `MinMaxScaler` preserve the distribution shape (shifting/rescaling axes), whereas `Normalizer` changes relative feature values per row.
