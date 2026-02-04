

#  Model Explanation

### Algorithm: Support Vector Machine (SVM)

We utilize a **Linear Support Vector Classifier (LinearSVC)**. SVM was chosen for its high performance on high-dimensional sparse data, which is typical for text classification via TF-IDF.

### Feature Engineering

* **TF-IDF Vectorization:** We use Term Frequency-Inverse Document Frequency to weight the importance of words.
* **N-grams:** The model considers both unigrams and bigrams to capture context (e.g., "not good").

### Performance Metrics

The model is evaluated based on:

* **Accuracy:** Overall correctness.
* **F1-Score:** Crucial for handling potentially imbalanced rating classes.

