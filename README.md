# Breast Cancer Diagnostic Classification: A Comparative Study

## Overview

This repository contains a comprehensive analysis and comparative study of machine learning models for the diagnostic classification of breast cancer. Utilizing the **Breast Cancer Wisconsin (Diagnostic) Dataset**, this project evaluates the performance of Logistic Regression, K-Nearest Neighbors (KNN), and Random Forest classifiers. The primary goal is to identify models that demonstrate high accuracy and reliability in distinguishing between malignant and benign cases, with a focus on metrics critical for medical diagnostic applications.

## Project Structure

- `Breast_Cancer_Classification_Analysis.ipynb`: The main Jupyter Notebook containing all the code for data loading, preprocessing, model training, evaluation, and visualization.
- `README.md`: This file, providing an overview of the project and instructions.

## Dataset

The project uses the **Breast Cancer Wisconsin (Diagnostic) Dataset**, which is publicly available through scikit-learn. This dataset comprises 569 instances, each with 30 numeric features computed from a digitized image of a fine needle aspirate (FNA) of a breast mass. The target variable is binary, indicating whether the mass is malignant (cancerous) or benign (non-cancerous).

## Models Evaluated

1.  **Logistic Regression**: A linear model for binary classification, providing a baseline for performance.
2.  **K-Nearest Neighbors (KNN)**: A non-parametric, instance-based learning algorithm that classifies data points based on the majority class of their 'k' nearest neighbors.
3.  **Random Forest**: An ensemble learning method that constructs a multitude of decision trees during training and outputs the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.

## Evaluation Metrics

Given the critical nature of medical diagnostics, the models are evaluated using a suite of metrics beyond simple accuracy:

-   **Accuracy**: The proportion of correctly classified instances.
-   **Precision**: The proportion of true positive predictions among all positive predictions.
-   **Recall (Sensitivity)**: The proportion of true positive predictions among all actual positive instances. Crucial for minimizing false negatives in medical diagnosis.
-   **F1-Score**: The harmonic mean of Precision and Recall, offering a balance between the two.
-   **ROC-AUC (Receiver Operating Characteristic - Area Under the Curve)**: A measure of the model's ability to distinguish between classes across various threshold settings.

## Key Findings

-   Both **Logistic Regression** and **Random Forest** models demonstrated exceptional performance, achieving accuracy and F1-scores above 96% on the test set.
-   The **Random Forest** model exhibited robust stability, maintaining consistently high performance across different numbers of estimators.
-   The **K-Nearest Neighbors (KNN)** model's performance was sensitive to the choice of 'K' (number of neighbors), with K=5 and K=11 yielding strong results.
-   All evaluated models achieved high **ROC-AUC scores (approaching 0.99)**, indicating their strong capability in distinguishing between malignant and benign cases. This suggests their potential as valuable decision-support tools in clinical diagnostic workflows.

## How to Run the Notebook

To replicate the analysis and explore the notebook:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```
2.  **Create a virtual environment (recommended ):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```
3.  **Install the required libraries:**
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    ```
4.  **Launch Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
5.  Open `Breast_Cancer_Classification_Analysis.ipynb` in your browser and run all cells.

## Contributing

Feel free to fork this repository, open issues, or submit pull requests. Any contributions to improve the analysis or add new features are welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details. (Note: A `LICENSE` file is not included in this repository, but it's good practice to add one.)

## Contact

For any questions or suggestions, please open an issue in this repository.
