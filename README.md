# ML Pipeline - ChatGPT Prompts Classification

A simple machine learning pipeline that classifies ChatGPT prompts based on their length using the `fka/awesome-chatgpt-prompts` dataset.

## Project Overview

This project builds a binary text classification model to categorize ChatGPT prompts as either "short" (≤100 words) or "long" (>100 words) using traditional machine learning techniques.

## Model Results

### Performance Metrics
- **Test Accuracy: 85.37%**
- **Training Accuracy: 85.19%**

### Detailed Classification Report
```
              precision    recall  f1-score   support

Short Prompt       0.85      1.00      0.92        35
 Long Prompt       0.00      0.00      0.00         6

    accuracy                           0.85        41
   macro avg       0.43      0.50      0.46        41
weighted avg       0.73      0.85      0.79        41
```