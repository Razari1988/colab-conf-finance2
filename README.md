## Code Overview (`gonbad2.ipynb`)
- **Data ingestion:** Downloads historical daily equity data via `yfinance` (configured in the notebook for `TSLA`, `2017-12-20` to `2024-12-19`), converts it to a pandas `DataFrame`, and exports a local copy to `dataset.csv`.
- **Series extraction:** Slices the `Close` column (`datasetClose = dataset['Close']`) for downstream modeling.
- **Preprocessing & scaling:** Imports `StandardScaler`, `RobustScaler`, and `MinMaxScaler` from `sklearn.preprocessing`.
- **Models & validation:** Imports `LGBMRegressor` (`lightgbm`), `train_test_split`, `GridSearchCV`, `RandomizedSearchCV`, `StratifiedKFold`, and evaluation utilities (`accuracy_score`, `confusion_matrix`, `classification_report`, `metrics`).
- **Visualization:** Uses `matplotlib.pyplot` and `numpy` arrays for numerical indexing and plotting.
