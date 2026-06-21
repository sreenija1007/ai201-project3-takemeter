# Text Classification using LLM Fine-Tuning (Groq + LLaMA)

## 📌 Project Overview

This project builds a text classification system to categorize short text posts into four classes:

- Interpretation
- Reaction
- Review
- Recommendation

We implement:
1. A zero-shot LLM baseline using Groq (LLaMA 3.3 70B)
2. A fine-tuned classification model
3. Evaluation on a held-out test set

The goal is to analyze how fine-tuning improves structured classification performance compared to a general-purpose LLM.

---

## 📊 Dataset

The dataset consists of short text posts labeled into 4 categories:

- **Interpretation**: Explaining meaning or reasoning behind ideas
- **Reaction**: Emotional or immediate response
- **Review**: Opinion or evaluation of content (e.g., books, media)
- **Recommendation**: Suggesting content to others

Dataset split:
- Train: 70%
- Validation: 15%
- Test: 15%

Total test samples: 30

---

## ⚙️ Methodology

### 1. Baseline Model (Zero-shot LLM)
- Model: `llama-3.3-70b-versatile` via Groq API
- Prompt includes label definitions and examples
- Model outputs are strictly parsed into label names

### 2. Fine-Tuned Model
- Trained on labeled dataset
- Optimized for 4-class classification task
- Evaluated on same test set as baseline

---

## 📈 Results

### 🟢 Baseline Performance
- Accuracy: **1.00**
- All test samples correctly classified
- Note: Small dataset size may contribute to perfect baseline performance

### 🔵 Fine-Tuned Model Performance
- Accuracy: **0.933**

### Per-Class Metrics (Fine-Tuned Model)

| Label            | Precision | Recall | F1-score | Support |
|-----------------|----------|--------|----------|---------|
| Interpretation   | 1.00     | 1.00   | 1.00     | 8       |
| Reaction        | 1.00     | 1.00   | 1.00     | 8       |
| Review          | 0.78     | 1.00   | 0.88     | 7       |
| Recommendation  | 1.00     | 0.71   | 0.83     | 7       |

---

## 📉 Confusion Matrix (Fine-Tuned Model)

|                | Interpretation | Reaction | Review | Recommendation |
|----------------|---------------|----------|--------|----------------|
| Interpretation  | 8             | 0        | 0      | 0              |
| Reaction        | 0             | 8        | 0      | 0              |
| Review          | 0             | 0        | 7      | 0              |
| Recommendation  | 0             | 0        | 2      | 5              |

---


### ❌ Incorrect Prediction

**Example 1**
- Text: *"I recommend this to anyone who enjoys sci-fi world building."*
- True: Recommendation
- Predicted: Review
- Confidence: 0.26
- Reason: Model misinterprets suggestion as general opinion.

---

## 📌 Key Insights

- The model performs strongly across all classes (93%+ accuracy)
- Most classes are perfectly separable
- The only ambiguity lies between:
  - Recommendation vs Review

This suggests the boundary between **intent (suggestion)** and **opinion (evaluation)** is the hardest for the model to learn.

---

## 🧠 Reflection

The fine-tuned model captures semantic meaning effectively and generalizes well on unseen data. However, it struggles with subtle intent-based distinctions.

The dataset is well-structured, but Recommendation and Review overlap in language patterns, making them difficult to separate without explicit cue phrases like "I recommend" or "you should read".

---

## 🤖 AI Usage

AI tools were used for:
1. Debugging classification pipeline issues (Groq parsing and label alignment)
2. Refining evaluation analysis and identifying confusion patterns between labels

All final decisions regarding label definitions, dataset cleaning, and evaluation interpretation were manually verified.

---
