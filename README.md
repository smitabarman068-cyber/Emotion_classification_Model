# Emotion Classification & Sentiment Analysis

## About the Project

**Emotion Classification & Sentiment Analysis from Text** is a Python-based
Natural Language Processing (NLP) project. It takes a text sentence as
input and analyzes it in two ways:

1.  **Emotion classification** -- predicts the emotion expressed in the
    text using a trained XGBoost machine-learning model.
2.  **Sentiment analysis** -- identifies whether the text is Positive,
    Negative, or Neutral using VADER and the NLTK Opinion Lexicon.


## Objectives

-   Prepare and explore a text emotion dataset.
-   Clean text data for machine-learning tasks.
-   Train and evaluate emotion classification models.
-   Compare CountVectorizer and TF-IDF text representations.
-   Perform sentiment analysis with two lexicon-based methods.
-   Combine the predictions in a single interactive application.
-   Save trained model components for reuse.

## Tools and Libraries

  Tool / Library        Use
  --------------------- ---------------------------------------------------
  Python                Main programming language,
  Google Colab          Development environment,
  Pandas, NumPy         Data handling,
  Scikit-learn          Text vectorization, model training and evaluation,
  XGBoost               Emotion classification,
  Random Forest         Comparison model,
  NLTK                  VADER and Opinion Lexicon,
  Matplotlib, Seaborn   Data visualization,
  Pickle                Saving model objects.

## Project Methodology

### 1. Dataset preparation

The Combined Emotion Dataset was downloaded from Kaggle and loaded into
a Pandas DataFrame. The dataset's text and emotion-label columns were
inspected before preprocessing.

### 2. Text preprocessing

The text was cleaned by converting it to lowercase, removing URLs and
unwanted characters, and handling empty or duplicate records.

### 3. Emotion classification

Two model pipelines were developed:

-   **XGBoost with CountVectorizer**
-   **Random Forest with TF-IDF**

The data was divided into training and testing sets. Models were
evaluated using accuracy, precision, recall, F1-score, and confusion
matrices.

### 4. Sentiment analysis

-   **VADER:** uses sentiment scores to classify text as Positive,
    Negative, or Neutral.
-   **Opinion Lexicon:** counts positive and negative words and assigns
    a sentiment label based on the comparison.

### 5. Combined prediction

The application accepts a sentence and displays its predicted emotion
and the sentiment results from both methods.

## Observed Model Results

The following accuracy values were observed in the development run:

  Model                         Accuracy
  --------------------------- ----------
  XGBoost + CountVectorizer       89.61%
  Random Forest + TF-IDF          45.68%

These results depend on the dataset, preprocessing, train/test split,
and model settings. They should not be interpreted as guaranteed
performance.

## Suggested Folder Structure

``` text
Emotion-Detection-and-Sentiment-Analysis/
│
├── dataset/
│   └── README.md
│
├── models/
│   ├── xgboost_model.pkl
│   ├── count_vectorizer.pkl
│   ├── label_encoder.pkl
│   ├── random_forest_model.pkl
│   ├── tfidf_vectorizer.pkl
│   └── emotion_sentiment_system.pkl
│
├── notebooks/
│   └── emotion_classification.ipynb
│
├── results/
│   └── model_comparison.png
│
├── requirements.txt
└── README.md
```


## Installation

Install the required libraries:

``` bash
pip install -r requirements.txt
```

For Google Colab, mount Google Drive if your dataset and project files
are stored there:

``` python
from google.colab import drive
drive.mount('/content/drive')
```

Download the dataset from its original Kaggle source, place it in the
expected dataset folder, and update the notebook's file path and column
names to match the downloaded CSV.

## Running the Application

Run the notebook cells in order:

1.  Install and import libraries.
2.  Load and inspect the dataset.
3.  Preprocess the text.
4.  Train and evaluate the emotion models.
5.  Run VADER and Opinion Lexicon.
6.  Create the combined prediction function.


```
## Future Scope

-   Improve Random Forest performance through feature and parameter
    tuning.
-   Evaluate class-wise errors and address class imbalance where
    appropriate.
-   Experiment with additional NLP and machine-learning models.
-   Deploy the interface as a persistent web application.
-   Add automated tests and further documentation.

## Author

**Smita Barman**\
BCA Graduate \| AI/ML Learner

## Acknowledgements

Thanks to the creators of the dataset and the open-source Python
libraries used in this project. Please add the exact Kaggle dataset URL
and follow its attribution and license requirements before publishing.
