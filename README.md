# Clickbait-detection
Detecting Clickbait Headlines using a machine learning algorithm (SVM) and a Transformer-Base Model (RoBERTa)

The project uses both classical ML and deep learning approaches for clickbait detection.

TF-IDF + Lexicon Features:
Headlines are represented using a custom TF-IDF (with penalization of clickbait words) combined with lexicon-based features such as clickbait word counts, headline length, and punctuation patterns. These features are used with an SVM classifier.

RoBERTa:
A fine-tuned roberta-base model with a custom classification head and token-level attention is used to learn contextual representations directly from raw text, without manual feature engineering.
