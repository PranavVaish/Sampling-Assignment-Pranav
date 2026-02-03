# Sampling Assignment: Credit Card Fraud Detection

**Author:** Pranav Vaish  
**Connect:** [LinkedIn Profile](https://www.linkedin.com/in/pranavvaish20/)

## Project Overview
This project analyzes the impact of different sampling techniques on the performance of various machine learning models using a credit card dataset. The dataset is originally highly imbalanced, requiring balancing techniques (SMOTE) before different sampling strategies are applied to train and evaluate five different machine learning models.

## Methodology

The project follows a structured pipeline to ensure accurate evaluation:

1. **Data Ingestion:** The dataset is loaded from the provided source.
2. **Balancing the Dataset:**
   - **Technique:** SMOTE (Synthetic Minority Over-sampling Technique).
   - **Reason:** The original dataset is highly imbalanced. To ensure the sampling techniques pick up meaningful patterns, we first balanced the classes.
3. **Sample Size Determination:**
   - Cochran's Formula was used to calculate the representative sample size, ensuring a 95% confidence level and 5% margin of error.
4. **Sampling Techniques:**
   Five distinct sampling techniques were applied to the balanced dataset:
   - **Sampling 1:** Simple Random Sampling
   - **Sampling 2:** Stratified Sampling
   - **Sampling 3:** Systematic Sampling
   - **Sampling 4:** Cluster Sampling
   - **Sampling 5:** Bootstrap Sampling
5. **Model Evaluation:**
   Five machine learning models were trained on each sample:
   - **M1:** Logistic Regression
   - **M2:** Decision Tree
   - **M3:** Random Forest
   - **M4:** Support Vector Machine (SVM)
   - **M5:** Gaussian Naive Bayes

## Results

The table below shows the accuracy score (in %) for every Model and Sampling Technique combination.

| Model | Sampling1 (Simple Random) | Sampling2 (Stratified) | Sampling3 (Systematic) | Sampling4 (Cluster) | Sampling5 (Bootstrap) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **M1 (Logistic Regression)** | 88.31 | 90.91 | 93.51 | 95.12 | 96.10 |
| **M2 (Decision Tree)** | 94.81 | 96.10 | 94.81 | 94.31 | 92.21 |
| **M3 (Random Forest)** | 97.40 | **98.70** | **98.70** | 98.37 | 97.40 |
| **M4 (SVM)** | 90.91 | **98.70** | 94.81 | 96.75 | 96.10 |
| **M5 (Naive Bayes)** | 88.31 | 85.71 | 77.92 | 70.73 | 85.71 |

## Discussion

### 1. Performance by Model
- **Random Forest (M3):** This model demonstrated the highest consistency and accuracy across all sampling techniques. It achieved a peak accuracy of **98.70%** with both Stratified and Systematic sampling. Its ensemble nature likely helped it handle the variance in different samples effectively.
- **SVM (M4):** Also performed exceptionally well, matching the top score of **98.70%** using Stratified Sampling.
- **Naive Bayes (M5):** Consistently underperformed compared to other models, particularly in Cluster Sampling (70.73%). This suggests the data features may not satisfy the independence assumptions required for Naive Bayes to thrive.

### 2. Performance by Sampling Technique
- **Stratified Sampling (Sampling 2):** Produced the best results for two of the top models (Random Forest and SVM). By ensuring the class distribution in the sample matches the population, it provided the most representative training data.
- **Systematic Sampling (Sampling 3):** Also yielded the highest accuracy (98.70%) for Random Forest, proving to be a highly effective and efficient sampling method for this dataset.
- **Cluster Sampling (Sampling 4):** Showed high variance; while it worked well for Logistic Regression (95.12%), it caused a significant drop in performance for Naive Bayes.

## Conclusion

Based on the experimental results:

- **Best Sampling Technique:** **Stratified Sampling** and **Systematic Sampling** are the most effective techniques for this dataset, achieving the highest accuracy scores.
- **Best Model:** **Random Forest (M3)** is the most reliable model, consistently delivering accuracies above 97% across all samples.

Therefore, the optimal combination for this specific dataset is **Random Forest using Stratified or Systematic Sampling**, achieving an accuracy of **98.70%**.
