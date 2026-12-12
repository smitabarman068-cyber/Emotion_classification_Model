# Emotion Classification & Sentiment Analysis

## About the Project

**Emotion Classification & Sentiment Analysis from Text** is a Python-based Natural Language Processing (NLP) project that analyzes text and identifies the emotions and sentiment expressed in a sentence.

The project performs two main tasks:

1. **Emotion Classification:** Predicts the emotion expressed in the text using a trained XGBoost machine-learning model.
2. **Sentiment Analysis:** Identifies whether the text is Positive, Negative, or Neutral using VADER and NLTK Opinion Lexicon.

## Objectives

- Prepare and explore a text emotion dataset.
- Clean and preprocess text data for machine learning.
- Train and evaluate emotion classification models.
- Compare CountVectorizer and TF-IDF text representations.
- Perform sentiment analysis using two lexicon-based methods.
- Combine emotion and sentiment predictions in one application.
- Save trained models and other components for future use.

## Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Scikit-learn | Text vectorization, model training and evaluation |
| XGBoost | Emotion classification |
| Random Forest | Comparison model |
| NLTK | VADER and Opinion Lexicon sentiment analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Pickle | Saving trained models |

## Project Methodology

### 1. Dataset Preparation
- Downloaded the Combined Emotion Dataset from Kaggle.
- Loaded the dataset using Pandas.
- Inspected text and emotion-label columns.
- Explored the dataset before preprocessing.

### 2. Text Preprocessing

Cleaned the text data by:
- Converting text into lowercase.
- Removing URLs.
- Removing special characters.
- Removing extra spaces.
- Handling empty and duplicate records.

### 3. Emotion Classification

Developed and compared two machine-learning models:

**Model 1: XGBoost + CountVectorizer**
- Converts text into numerical word-count features.
- Trains an XGBoost classifier.
- Predicts emotions from input text.

**Model 2: Random Forest + TF-IDF**
- Converts text into numerical TF-IDF features.
- Trains a Random Forest classifier.
- Compares its performance with XGBoost.

The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 4. Sentiment Analysis

Two sentiment analysis techniques were implemented:

**VADER Sentiment Analysis**
- Analyzes text using sentiment scores.
- Classifies text as Positive, Negative, or Neutral.

**NLTK Opinion Lexicon**
- Identifies positive and negative words.
- Counts positive and negative words.
- Determines the overall sentiment based on word counts.

### 5. Combined Prediction

The final system accepts a text sentence as input and displays:
- Predicted emotion using XGBoost.
- Sentiment result using VADER.
- Sentiment result using Opinion Lexicon.

## Model Performance

The following accuracy values were observed during the development process:

| Machine Learning Model | Accuracy |
|---|---:|
| XGBoost + CountVectorizer | 89.61% |
| Random Forest + TF-IDF | 45.68% |

*Note: Model accuracy may vary depending on dataset preparation, preprocessing, training configuration, and testing data.*

## Project Folder Structure

```text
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

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Emotion-Detection-and-Sentiment-Analysis
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Google Colab Setup

If the dataset and project files are stored in Google Drive, mount your Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
```

### 5. Dataset Setup

Download the Combined Emotion Dataset from Kaggle and place it in the dataset folder.

Update the dataset path and column names in the notebook according to the downloaded CSV file.

## How to Run the Project

Open the Jupyter Notebook in Google Colab and execute the cells in the following order:

1. Install and import required libraries.
2. Load and explore the dataset.
3. Clean and preprocess text data.
4. Encode emotion labels.
5. Apply CountVectorizer and TF-IDF.
6. Split the dataset into training and testing sets.
7. Train the XGBoost and Random Forest models.
8. Evaluate and compare model performance.
9. Perform VADER sentiment analysis.
10. Perform NLTK Opinion Lexicon analysis.
11. Run the combined emotion and sentiment prediction system.

## Future Scope

- Improve Random Forest model performance through hyperparameter tuning.
- Experiment with additional machine-learning and deep-learning models.
- Improve prediction accuracy.
- Handle class imbalance where necessary.
- Develop a web-based application for real-time predictions.
- Deploy the project for practical use.

## Author

**Smita Barman**

BCA Graduate | AI/ML Learner

## Acknowledgements

- Kaggle for providing the dataset.
- Python community for open-source libraries.
- Scikit-learn and XGBoost documentation.
- NLTK documentation for sentiment analysis tools.

