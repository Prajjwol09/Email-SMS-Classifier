# Email/SMS Spam Classifier

## Overview

Email/SMS Spam Classifier is a machine learning project that detects whether an incoming text message is spam or ham (not spam). The solution demonstrates an end-to-end workflow: dataset cleaning, exploratory data analysis, NLP preprocessing & model training and validation.

## Features

- Predicts whether a message is spam or ham in real time
- Text preprocessing with tokenization, stopword removal, and stemming
- Feature extraction using TF-IDF vectorization
- Model built with Multinomial Naive Bayes and compared against multiple classifiers
- Simple Streamlit UI for interactive message classification
- Pickled model and vectorizer for easy deployment

## Why This Project

Spam filtering is a practical and high-impact application of natural language processing and classification. This project addresses the challenge of protecting users from unwanted or malicious messages while preserving legitimate communication. It is suitable for personal assistants, email clients, messaging platforms, and cybersecurity proof-of-concept systems.

## Dataset Overview

The dataset is provided in `spam.csv` with the following structure:

- `v1`: label (`ham` or `spam`)
- `v2`: raw text message content

This dataset is commonly associated with the SMS Spam Collection dataset, originally sourced from UCI Machine Learning Repository. It includes a natural class imbalance between ham and spam messages.

## Tech Stack

- Python
- pandas
- numpy
- scikit-learn
- nltk
- Streamlit
- matplotlib
- seaborn
- wordcloud
- xgboost (exploratory model comparison)

## Methodology

The notebook `spam_classifier.ipynb` follows a structured workflow:

1. Data loading and initial inspection
2. Data cleaning
   - Drop unused columns
   - Convert labels to numeric format
   - Remove duplicates
3. Exploratory Data Analysis (EDA)
   - Target distribution
   - Text length, word count, sentence count
   - Histograms, pair plots, and word clouds
4. Text preprocessing
   - Lowercasing
   - Tokenization
   - Removing non-alphanumeric tokens
   - Stopword removal
   - Stemming using Porter Stemmer
5. Feature engineering
   - Vectorization using `TfidfVectorizer`
6. Model training and evaluation
   - Naive Bayes models: Gaussian, Multinomial, Bernoulli
   - Additional classifiers for comparison: SVC, Logistic Regression, Decision Tree, Random Forest, AdaBoost, Bagging, Extra Trees, Gradient Boosting, XGBoost
7. Model selection based on performance, with emphasis on precision due to class imbalance
8. Serialization of the final vectorizer and model to `vectorizer.pkl` and `model.pkl`

## Model Performance

The final Multinomial Naive Bayes model trained on TF-IDF features achieved strong results in the notebook analysis:

- Accuracy: ~97.10%
- Precision: 1.00

These metrics indicate the model is highly effective at identifying spam while minimizing false positives in the test set.

## Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/your-username/email-sms-spam-classifier.git
cd email-sms-spam-classifier
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate
```

3. Install required packages:

```bash
pip install pandas numpy scikit-learn nltk streamlit matplotlib seaborn wordcloud xgboost
```

4. Download required NLTK data:

```bash
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

5. Run the Streamlit app:

```bash
streamlit run app.py
```

## Usage Guide

1. Open the Streamlit app in your browser using the local URL displayed in the terminal.
2. Enter an email or SMS message into the text area.
3. Click the **Predict** button.
4. View the classification result: `Spam` or `Not Spam`.

## Project Structure

```
├── app.py
├── model.pkl
├── spam.csv
├── spam_classifier.ipynb
├── vectorizer.pkl
└── README.md
```

## Future Enhancements

- Add support for email-specific metadata such as sender, subject, and URLs
- Improve preprocessing with lemmatization instead of stemming
- Use advanced NLP models like BERT, DistilBERT, or transformer-based embeddings
- Tune hyperparameters using cross-validation and grid search
- Add input validation and rich UI feedback in Streamlit
- Extend support to multilingual spam detection

## Acknowledgments

- SMS Spam Collection dataset (UCI Machine Learning Repository)
- Streamlit for fast and easy deployment of Python apps
- scikit-learn and NLTK for machine learning and NLP utilities

## License

This project is released under the MIT License.