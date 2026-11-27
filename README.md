# Beyond Imputation Accuracy: Evaluating the Reliability of Heart-Disease Prediction Under Missing Clinical Data

This research project investigates how different missing-data imputation techniques influence heart-disease prediction using traditional machine learning algorithms. The main objective is to determine whether better imputation accuracy leads to better classification performance.

## Key Features

- Heart-disease dataset containing 918 records and 11 input features.
- Five imputation methods: Mean, Median, k-NN, Random Forest, and MICE-style imputation.
- Four classification algorithms: Decision Tree, Random Forest, k-NN, and SVM.
- Simulated missing-data levels of 10%, 30%, and 50%.
- 180 classification experiments and 45 imputation evaluations.
- Performance evaluation using Accuracy, Precision, Recall, F1-score, MAE, and RMSE.
- Comparative analysis using graphs, heatmaps, and performance tables.

## Research Contribution

The project demonstrates that the imputation method with the lowest reconstruction error does not necessarily achieve the highest classification performance. It highlights the importance of task-aware imputation selection in clinical machine learning applications.

## Technologies Used

- Python
- Google Colab
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Authors

- D. Naga Srinidhi

Department of Computer Science and Engineering  
SRM University-AP, Andhra Pradesh, India

## Disclaimer

This project is intended for academic and research purposes and is not a clinically validated diagnostic system.
