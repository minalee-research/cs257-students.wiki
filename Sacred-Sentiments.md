#Application

Cayde Bruce

# Abstract
Bible translations vary in wording, which may influence sentiment and tone, yet little research quantifies these differences. This project applies sentiment analysis to compare emotional trends across translations, exploring how linguistic shifts impact perceived meaning. Using lexicon-based and deep-learning methods, I analyze sentiment polarity, distribution shifts, and key theological terms. Preliminary results suggest that modern translations often neutralize emotionally charged language, altering sentiment distributions compared to older versions like the KJV. This project aims to provide insights into the evolving language of religious texts, which are often regarded as unchanging, and to explore the challenges of applying NLP to such texts.

# What this project is about
Religious texts shape cultural and theological perspectives, but different translations of the same text can subtly shift meaning through word choice and tone. This project explores how sentiment varies across Bible translations, quantifying linguistic and emotional differences between older versions like the King James Version (KJV) and modern translations like the New International Version (NIV). Understanding these shifts is important because translation choices can influence interpretation, reader perception, and even theological emphasis.

The goal of this project is to apply sentiment analysis to Bible translations to measure how sentiment polarity (positive, negative, neutral) and emotional intensity differ across versions. I will analyze whether modern translations neutralize emotionally charged language and track how key theological terms like “wrath,” “grace,” "sin," and “salvation” evolve in sentiment over time. The scope of this study includes multiple English Bible translations and focuses on broad sentiment trends rather than theological correctness.

To achieve this, I will use lexicon-based sentiment models (VADER, SentiWordNet) and deep learning based approaches (fine-tuned DistilBERT). The dataset consists of publicly available Bible texts from Project Gutenberg, Open Bible APIs, and other online sources. The analysis involves computing sentiment scores for aligned verses, comparing sentiment distributions across translations, and evaluating sentiment polarity agreement (SPA) and distribution shifts using KL divergence. I will also conduct qualitative case studies on key theological verses to provide deeper insight.

Preliminary findings suggest that modern translations tend to soften negative sentiment in certain passages. This reflects linguistic and cultural shifts. By combining quantitative and qualitative analysis, this study contributes to understanding how language in religious texts evolves and highlights the challenges of applying NLP to texts with deep cultural and theological significance.

# Progress made so far
TODO

# Approach
This project applies sentiment analysis and LLMs to quantify emotional tone differences across Bible translations. I use lexicon-based models, fine-tuned transformer models, and foundation LLMs to analyze sentiment polarity (positive, negative, neutral) and emotional intensity. The approach consists of the following steps:

#### Data Collection & Preprocessing
* I compile multiple Bible translations from Project Gutenberg, Open Bible APIs, and other sources.
* Verses are aligned across translations to ensure direct comparisons.
* The text is tokenized, lemmatized, and preprocessed to remove punctuation and special characters.

#### Sentiment Analysis Methods
* Lexicon-Based Models: I use VADER and SentiWordNet, which assign sentiment scores based on predefined dictionaries.
* Fine-Tuned Transformer Models: I fine-tune DistilBERT and RoBERTa on religious text sentiment datasets to improve domain-specific accuracy.
* I use GPT-4 (zero-shot and few-shot learning) to extract sentiment scores and analyze theological nuances.
* Sentiment scores are computed at the verse level and aggregated across chapters and books.

#### Evaluation Metrics
* Sentiment Polarity Agreement (SPA): Measures how often different translations assign the same sentiment polarity.
* Sentiment Distribution Shift (SDS): Uses KL divergence to quantify sentiment drift between translations.
* Sentiment Classification Accuracy (SCA): Evaluates how well each model performs on manually labeled sentiment data.

#### Baselines
* Standard sentiment analysis models (VADER, TextBlob) as baselines for lexicon-based methods.
* Unsupervised embeddings (word2vec, GloVe) to track semantic drift in theological terms.
* Zero-shot and few-shot prompting with LLMs (e.g., GPT-4, Claude, LLaMA-2) to compare against fine-tuned sentiment models.

#### Novelty
While sentiment analysis has been applied to the Bible in previous studies, I want to focus on the general semantic drift of certain theologically relevant verses to see if there is any sort of trend in sentiment over time.

# Experiments
TODO

# Remaininn tasks
TODO