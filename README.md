# Malicious-Website-Detection-ML-R
Detecting malicious websites using Decision Tree, Random Forest, and Naive Bayes in R
# Malicious Website Detection Using Machine Learning in R

## Author
**Mohit Roka Chhetri**  
Student ID: S8113967

## Project Overview
This project focuses on detecting malicious websites using machine learning algorithms implemented in R.  
Websites are classified as:
- **Malicious (1)**
- **Benign (0)**

The dataset contains 1,781 website records with structural, WHOIS, and network-based features.

## Machine Learning Algorithms Used
- Decision Tree
- Random Forest
- Naive Bayes

## Tools & Libraries
- RStudio
- caret
- rpart
- randomForest
- e1071

## Dataset
- Total records: 1,781
- Train/Test split: 80% / 20%
- Missing values handled using `na.omit()`

## Results Summary

| Model          | Accuracy |
|---------------|----------|
| Decision Tree | 95.5%    |
| Random Forest | 92.6%    |
| Naive Bayes   | 52.7%    |

Decision Tree performed best due to its ability to handle structured security features effectively.

## How to Run
1. Clone the repository
2. Open RStudio
3. Run scripts in the `code/` folder in order:
   - data_preprocessing.R
   - decision_tree.R
   - random_forest.R
   - naive_bayes.R

## Conclusion
Machine learning significantly improves malicious website detection.  
Decision Tree proved to be the most reliable classifier for this dataset.

## References
Refer to the project report for full academic references.
