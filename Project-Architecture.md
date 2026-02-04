
---

#  Project Architecture

The system follows a modular pipeline architecture to ensure scalability and maintainability.

### System Workflow

1. **Data Ingestion:** Loads raw review data from CSV/JSON sources.
2. **Preprocessing:** Cleans text (stopword removal, stemming, tokenization).
3. **Feature Extraction:** Converts text to numerical format using TF-IDF vectorization.
4. **Model Inference:** Processes vectors through the trained SVM model.
5. **Classification:** Outputs the predicted rating (e.g., 1–5 stars).

---
