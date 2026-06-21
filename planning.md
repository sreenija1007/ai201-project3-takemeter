# TakeMeter Planning Document

## Community

For this project, I chose the Reddit community r/books. I selected this community because it has a high volume of active text-based discussions where users engage in book reviews, literary interpretations, recommendations, and emotional reactions. This makes it an ideal classification task because the discourse varies significantly in purpose, structure, and tone.

Unlike communities focused on a single style of communication, r/books contains multiple distinct forms of discussion. Some users evaluate books critically, some analyze deeper meanings, some recommend books to others, and some simply react emotionally after finishing a book. These distinctions make the dataset rich and interesting for fine-tuning a classifier.

---

## Labels

### 1. Review

A review is a post or comment that evaluates the quality of a book based on writing, pacing, characters, or overall enjoyment.

Examples:

* “The Alchemist felt overrated and too simplistic.”
* “Circe had beautiful prose and excellent character development.”

---

### 2. Interpretation

An interpretation is a post or comment that analyzes themes, symbols, meanings, or literary devices in a book.

Examples:

* “The fire in Fahrenheit 451 symbolizes both destruction and renewal.”
* “Crime and Punishment explores guilt as a form of internal punishment.”

---

### 3. Recommendation

A recommendation is a post or comment where a user suggests books based on genre, themes, or similarities to other books.

Examples:

* “If you liked The Name of the Wind, try The Lies of Locke Lamora.”
* “Looking for sci-fi with strong worldbuilding? Read Hyperion.”

---

### 4. Reaction

A reaction is an emotional or immediate response to a book, usually without deep analysis or structured evaluation.

Examples:

* “I just finished A Little Life and I am emotionally destroyed.”
* “That ending in The Song of Achilles broke me.”

---

## Hard Edge Cases

The hardest edge case in this dataset will be distinguishing between Review and Interpretation.

Example:
“1984 is brilliant because it shows how surveillance destroys individuality.”

This post could be classified as Review because it evaluates the book as “brilliant,” but it could also be Interpretation because it discusses the book’s themes.

Decision Rule:
I will classify based on primary intent:

* If the main focus is judging the quality of the book, it will be labeled Review.
* If the main focus is analyzing meaning or themes, it will be labeled Interpretation.

This rule will help reduce ambiguity during annotation.

---

## Data Collection Plan

I will collect at least 200 public posts and comments from Reddit’s r/books community. Data will be manually collected by copying comments and posts into a CSV file.

Target distribution:

* Review: 50 examples
* Interpretation: 50 examples
* Recommendation: 50 examples
* Reaction: 50 examples

This balanced distribution will help reduce class imbalance.

If one category is underrepresented after collecting 200 examples, I will specifically search for posts related to that label using Reddit keywords (for example, “recommend,” “thoughts,” or “finished reading”) to gather additional examples.

The final dataset will have:

* text
* label
* notes (optional)

---

## Evaluation Metrics

I will use the following evaluation metrics:

### Accuracy

Accuracy measures the overall percentage of correct predictions. This provides a general understanding of performance.

### Precision

Precision is important because it tells me how often a predicted label is actually correct. This matters especially for Recommendation and Interpretation, where confusion may be common.

### Recall

Recall measures how many true examples of a label the model captures. This is important because some categories like Reaction may be easier to miss.

### F1 Score

F1 score balances precision and recall and gives a better understanding of performance for each class.

### Confusion Matrix

The confusion matrix will help identify which labels are most frequently confused with each other, especially Review vs Interpretation.

Accuracy alone would not be enough because it does not show class-specific weaknesses.

---

## Definition of Success

I will consider this project successful if:

* Overall accuracy is at least 75%
* Each class has an F1 score of at least 0.70
* The fine-tuned model performs better than the zero-shot Groq baseline by at least 10%
* The confusion matrix shows clear class separation with limited overlap

For deployment in a real community tool, I would consider the classifier good enough if it can consistently distinguish emotional reactions from structured reviews and deeper interpretations.

---

## AI Tool Plan

### Label Stress-Testing

I will use ChatGPT to generate 5–10 ambiguous book-related posts that sit between two labels, such as Review vs Interpretation or Reaction vs Review. This will help me test if my label definitions are clear enough.

### Annotation Assistance

I may use ChatGPT to pre-label a small batch of examples before reviewing them manually. If I do this, I will track those examples in the notes column and disclose this in my README.

### Failure Analysis

After training, I will provide my model’s incorrect predictions to ChatGPT and ask it to identify patterns such as confusion between specific labels, emotional phrasing, or short text limitations. I will verify these patterns myself before including them in the final evaluation.
