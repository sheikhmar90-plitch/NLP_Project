# Spam Detection using Deep Learning

## Overview

This project implements a Spam Detection System using Deep Learning and Natural Language Processing (NLP). The model is trained on SMS messages to classify them as either Spam or Ham (Not Spam). An LSTM (Long Short-Term Memory) neural network is used to learn patterns from text data and accurately identify unwanted messages.

## Dataset

The project uses the SMS Spam Collection Dataset, which contains labeled SMS messages categorized as:

* Ham (Not Spam)
* Spam

Dataset Size: 5,572 messages

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow
* Keras

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Label Encoding
5. Train-Test Split
6. Text Tokenization
7. Sequence Padding
8. LSTM Model Development
9. Model Training
10. Model Evaluation
11. Confusion Matrix Analysis
12. Classification Report
13. Custom Message Prediction

## Model Architecture

* Embedding Layer
* LSTM Layer
* Dropout Layer
* Dense Output Layer (Sigmoid Activation)

## Results

* Test Accuracy: 97.85%
* Effective classification of Spam and Ham messages
* Successful prediction on custom test messages

## Features

* SMS Spam Detection
* NLP-Based Text Processing
* Deep Learning with LSTM
* Binary Classification
* Custom Message Testing
* Performance Evaluation using Accuracy, Confusion Matrix, and Classification Report


## Conclusion

The project demonstrates the effectiveness of Deep Learning and NLP techniques in spam message classification. The LSTM-based model achieved high accuracy and successfully identified spam and non-spam messages, making it suitable for automated message filtering applications.

Author
Maryam Fatima
