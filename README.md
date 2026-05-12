# NLP and Sequence Modeling Mini Project

## Project Summary

This project explores Natural Language Processing (NLP) methods for classifying sentiment in customer support interactions.

The project covers:

- Text preprocessing
- Text vectorization
- Classic machine learning methods
- Deep learning sequence models
- Attention and transformer principles

---

# Project Workflow

1. Load Dataset  
2. Analyze Dataset  
3. Clean Text Data  
4. Convert Text to Numerical Vectors  
5. Train Baseline ML Model  
6. Train LSTM Sequence Model  
7. Evaluate Models  
8. Reflect on Attention and Transformers  

---

# Dataset Details

## Dataset Name

`customer_support_text_classification.csv`

---

# Dataset Statistics

| Metric | Value |
|--------|--------|
| Total Records | 1500 |
| Number of Features | 6 |
| Number of Target Classes | 3 |
| Average Text Length | 12.72 words |

---

## Target Labels

- Positive
- Neutral
- Negative

---

## Class Distribution

| Sentiment | Number of Records |
|-----------|------------------|
| Neutral | 524 |
| Negative | 497 |
| Positive | 479 |

---

## Dataset Columns

| Column Name | Description |
|-------------|-------------|
| `ticket_id` | Unique support ticket identifier |
| `channel` | Communication source (chat, email, phone, social) |
| `customer_message` | Customer support message text |
| `sentiment_label` | Sentiment category |
| `word_count` | Number of words in message |
| `urgent_flag` | Indicates whether the issue is urgent |

---

## Target Column

`sentiment_label`

## Input Column

`customer_message`

---

# Completed Tasks

## Task 1: Dataset Exploration

### Executed Steps

- Loading dataset
- Analyzing records
- Examining class distribution
- Reviewing sample texts
- Computing average text length

---

## Task 2: Text Preprocessing

### Preprocessing Steps

- Lowercasing
- Special character removal
- Tokenization
- Stopword elimination
- Text cleanup

---

## Task 3: Text Vectorization

Applied **TF-IDF Vectorization** to convert text data into numerical vectors.

### Purpose

Machine learning models require numerical input to process textual information.

---

## Task 4: Baseline Model

### Model Used

- Logistic Regression
- TF-IDF Features

### Evaluation Metrics

- Accuracy
- Classification Report
- Confusion Matrix

---

# Model Performance

## Baseline Model: Logistic Regression + TF-IDF

| Metric | Score |
|--------|-------|
| Accuracy | 100% |
| Precision | 100% |
| Recall | 100% |
| F1-Score | 100% |

---

## Classification Summary

| Sentiment | Precision | Recall | F1-Score |
|-----------|------------|--------|----------|
| Negative | 1.00 | 1.00 | 1.00 |
| Neutral | 1.00 | 1.00 | 1.00 |
| Positive | 1.00 | 1.00 | 1.00 |

### Additional Information

- Test Samples Evaluated: 300
- Confusion Matrix generated and stored in the `results/` directory

---

# LSTM Sequence Model Results

| Metric | Value |
|--------|-------|
| Final Training Accuracy | 35.52% |
| Validation Accuracy | 32.92% |
| Test Accuracy | 34.67% |

---

## Loss Function

- Sparse Categorical Crossentropy

## Optimizer

- Adam

## Evaluation Metric

- Accuracy

### Saved Outputs

Training graphs for accuracy and loss were saved in the `results/` directory.

---

# Task 5: Sequence Model

## Model Used

LSTM (Long Short-Term Memory)

---

## Model Architecture

### Embedding Layer

Turns words into compact dense vectors.

### LSTM Layer

Captures sequence patterns and contextual information from the text.

### Dense Layer

Transforms extracted features before final classification.

### Softmax Output Layer

Produces sentiment probabilities for:

- Positive
- Neutral
- Negative

---

## Training Configuration

| Component | Value |
|-----------|-------|
| Loss Function | Sparse Categorical Crossentropy |
| Evaluation Metric | Accuracy |

---

# Task 6: Attention and Transformers

## Topics Covered

- RNN shortcomings
- LSTM memory management
- Attention mechanisms
- Transformers in modern NLP

---

# Tools Employed

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- NLTK

---

# Results Directory

The `results/` folder includes:

- Class distribution plot
- Confusion matrix
- LSTM accuracy plot
- LSTM loss plot
- Evaluation metrics
- Sample predictions

---

# Future Enhancements

- Adopt pretrained embeddings like Word2Vec or GloVe
- Test GRU and Bidirectional LSTM variants
- Fine-tune transformer models such as BERT
- Conduct hyperparameter tuning

---

# Summary

This project demonstrates both traditional NLP approaches and deep learning sequence models for sentiment analysis.