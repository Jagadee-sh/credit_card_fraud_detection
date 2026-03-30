## Credit Card Fraud Detection Analysis

This project focuses on building a fraud detection system for credit card transactions. Utilizing a synthetic dataset that mimics real-world credit card transaction data, the project demonstrates a complete workflow from data generation and exploratory data analysis (EDA) to model training and evaluation.

## Project Objective

The primary objective is to identify fraudulent transactions with high accuracy and recall, minimizing false negatives to prevent financial losses. The project emphasizes understanding the data distribution, feature relationships, and the performance of a classification model in a highly imbalanced dataset.

## Methodology

1.  **Synthetic Data Generation**: A synthetic dataset is generated with a skewed class distribution (a small percentage of fraudulent transactions) to simulate real-world scenarios. Features include `Time`, `Amount`, and 28 anonymized PCA-transformed features (`V1` to `V28`).
2.  **Data Preprocessing**: The `Time` and `Amount` features are scaled using `StandardScaler` to ensure they contribute equally to the model training process.
3.  **Exploratory Data Analysis (EDA)**: Various visualizations are created to understand the dataset characteristics:
    *   **Class Distribution**: Bar and pie charts to show the imbalance between normal and fraudulent transactions.
    *   **Transaction Amount Analysis**: Histograms and box plots to compare the distribution of transaction amounts for both normal and fraudulent cases.
    *   **Feature Correlation Heatmap**: A heatmap to visualize the correlation between the top 15 features and the `Class` variable, helping to identify influential features.
    *   **PCA Plot**: A 2D PCA plot to visually separate normal and fraudulent transactions based on their principal components, revealing potential clusters.
4.  **Model Training**: A Logistic Regression model is trained on the preprocessed data. Due to the imbalanced nature of the dataset, `class_weight='balanced'` is used to give more importance to the minority class (fraudulent transactions) during training.
5.  **Model Evaluation**: The model's performance is rigorously evaluated using key metrics:
    *   **Confusion Matrix**: Visualizes the counts of true positives, true negatives, false positives, and false negatives.
    *   **ROC Curve and AUC**: Plots the True Positive Rate against the False Positive Rate, with the Area Under the Curve (AUC) providing a single metric for model discrimination capability.
    *   **Performance Metrics**: Accuracy, Precision, Recall, and F1-Score are calculated and summarized to provide a comprehensive view of the model's effectiveness.

## Key Findings

*   The dataset exhibits significant class imbalance, which is a common challenge in fraud detection.
*   The Logistic Regression model, with balanced class weights, demonstrates strong performance in identifying fraudulent transactions, achieving high recall and a perfect AUC score on this synthetic dataset.
*   Visualizations provide clear insights into the distinct patterns of fraudulent transactions compared to normal ones, particularly in amount distribution and PCA-transformed features.

## Technologies Used

*   **Python**
*   **Pandas** for data manipulation
*   **NumPy** for numerical operations
*   **Matplotlib** and **Seaborn** for data visualization
*   **Scikit-learn** for machine learning (StandardScaler, PCA, LogisticRegression, metrics)
