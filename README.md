# Sentiment Analysis Using Machine Learning and NLP

## Project Overview

This project focuses on Sentiment Analysis using Natural Language Processing (NLP) and Machine Learning techniques. The objective is to classify textual data into Positive, Negative, and Neutral sentiments. The model helps analyze public opinion, customer feedback, and social media discussions.

## Dataset

**Dataset Used:** Twitter Sentiment Dataset (Kaggle)

Dataset Features:

* `clean_text` – Preprocessed tweet text
* `category` – Sentiment label

  * `1` = Positive
  * `0` = Neutral
  * `-1` = Negative

The dataset contains thousands of Twitter posts labeled according to sentiment.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* WordCloud
* Scikit-learn

---

## Methodology

### 1. Data Loading

The Twitter sentiment dataset is loaded using Pandas.

### 2. Data Preprocessing

* Removed missing values.
* Mapped sentiment labels into readable sentiment categories.

### 3. Exploratory Data Analysis

* Sentiment Distribution Chart
* Sentiment Percentage Pie Chart
* Positive Word Cloud
* Negative Word Cloud
* Neutral Word Cloud

### 4. Feature Engineering

TF-IDF (Term Frequency–Inverse Document Frequency) vectorization was used to convert text into numerical features.

### 5. Train-Test Split

The dataset was divided into:

* 80% Training Data
* 20% Testing Data

### 6. Machine Learning Models

The following algorithms were implemented:

* Multinomial Naive Bayes
* Logistic Regression
* Support Vector Machine (SVM)

### 7. Model Evaluation

Models were evaluated using:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Visualizations

The project generates:

1. Sentiment Distribution Bar Chart
2. Sentiment Percentage Pie Chart
3. Positive Word Cloud
4. Negative Word Cloud
5. Neutral Word Cloud
6. Model Accuracy Comparison Chart
7. SVM Confusion Matrix

---

## Key Insights

### Sentiment Distribution

The dataset contains a mixture of positive, neutral, and negative tweets, enabling balanced sentiment classification.

### Word Cloud Analysis

* Positive tweets frequently contain words expressing satisfaction, appreciation, and positive emotions.
* Negative tweets contain complaint-related and dissatisfaction-related terms.
* Neutral tweets mostly contain informational and non-opinionated content.

### Feature Engineering

TF-IDF effectively captures important words and reduces the impact of common terms, improving classification performance.

### Model Comparison

Three machine learning models were trained and compared:

* Naive Bayes
* Logistic Regression
* Support Vector Machine (SVM)

Among them, SVM demonstrated the strongest performance and was selected as the final prediction model.

### Prediction Capability

The trained model can predict sentiment for unseen text inputs and classify them as:

* Positive
* Negative
* Neutral

---

## Sample Predictions

Input:
"This product is amazing"

Output:
Positive

Input:
"Worst experience ever"

Output:
Negative

Input:
"It is okay"

Output:
Neutral

---

## Conclusion

This project successfully demonstrates how NLP and Machine Learning can be applied to sentiment classification. TF-IDF feature extraction combined with machine learning algorithms provides effective sentiment prediction. The Support Vector Machine model achieved the best overall performance and was selected as the final classifier.

---

## Future Enhancements

* Hyperparameter tuning
* Deep Learning models (LSTM, GRU)
* Transformer-based models (BERT)
* Real-time Twitter sentiment monitoring
* Deployment using Flask or Streamlit
