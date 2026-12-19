# Sentiment Analysis on Product & Movie Reviews

## Project Description
This project uses Machine Learning and Natural Language Processing (NLP) to analyze product and movie reviews and classify them as positive or negative.

## Objectives
- Analyze customer and movie reviews.
- Clean and preprocess text data.
- Convert text into numerical features using TF-IDF.
- Train and compare different machine learning models.
- Evaluate model performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- TF-IDF
- NLP

## Datasets
- Amazon Product Reviews Dataset
- IMDb 50K Movie Reviews Dataset

## Methodology
1. Dataset collection and loading.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Train-test splitting (80:20).
5. TF-IDF feature extraction.
6. Model training using:
   - Naive Bayes
   - Logistic Regression
   - Linear SVM
7. Hyperparameter tuning using GridSearchCV.
8. Model evaluation using accuracy, precision, recall, F1-score, and confusion matrix.

## Installation

Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib kagglehub
```

## How to Run
1. Clone or download this repository.
2. Open the project in VS Code or Google Colab.
3. Install the required libraries.
4. Import the datasets from Kaggle.
5. Run the notebook cells in order.
6. View the model evaluation results and sentiment predictions.

## Expected Output
The trained models predict whether a given review expresses positive or negative sentiment. Their performance is compared using evaluation metrics.

## Conclusion
This project demonstrates how NLP and Machine Learning techniques can be used to understand customer opinions and movie reviews through sentiment classification.
