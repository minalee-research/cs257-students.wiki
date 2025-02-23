#Application

Cayde Bruce

# Abstract
Bible translations differ in wording, which can subtly shape sentiment and tone, but there hasn’t been much research quantifying these differences. This project uses sentiment analysis to compare emotional trends across translations, looking at how shifts in language impact the way meaning is perceived. By combining lexicon-based and deep-learning methods, I analyze sentiment polarity, distribution changes, and key theological terms. Early results suggest that modern translations tend to tone down emotionally intense language, shifting sentiment distributions compared to older versions like the KJV. This project aims to shed light on how the language of religious texts evolves, even when they’re often seen as unchanging and to explore the challenges of applying NLP to texts with deep cultural and theological significance.

# What this project is about
Religious texts shape how people think about culture and theology, but the way they’re translated can subtly change their meaning—sometimes just through word choice and tone. This project looks at how sentiment shifts across different Bible translations, measuring the linguistic and emotional differences between older versions like the King James Version (KJV) and newer ones like the World English Bible (WEB). These shifts matter because translation choices can affect how readers interpret the text, what stands out emotionally, and even which theological ideas get emphasized.

The goal here is to use sentiment analysis to see how the overall emotional tone, whether positive, negative, or neutral, varies across translations. I’ll explore whether modern versions tend to soften emotionally intense language and track how key theological terms like “wrath,” “grace,” “sin,” and “salvation” change in sentiment over time. This study focuses on broad trends across multiple English Bible translations rather than debating theological accuracy.

To do this, I’ll use both lexicon based sentiment models (like VADER and SentiWordNet) and deep learning approaches (DistilBERT and fine-tuned DistilBERT). The dataset comes from publicly available Bible texts via Project Gutenberg, Open Bible APIs, and other sources. The analysis involves comparing sentiment scores for aligned verses, looking at how sentiment distributions shift across translations, and measuring sentiment polarity agreement (SPA) using KL divergence. I’ll also do some deep dives into key theological passages to get a richer understanding of the trends. Additionally, I will create a model to try and predict what translation a verse is from given random verse from a translation.

Early results suggest that modern translations tend to soften negative sentiment in certain passages, reflecting broader linguistic and cultural shifts. By blending quantitative and qualitative analysis, this project sheds light on how language in religious texts evolves and highlights the challenges of applying NLP to texts with deep cultural and theological weight.

# Progress made so far
TODO

# Approach
This project applies sentiment analysis and LLMs to quantify emotional tone differences across Bible translations. I use lexicon-based models, fine-tuned transformer models, and foundation LLMs to analyze sentiment polarity (positive, negative, neutral) and emotional intensity. The approach consists of the following steps:

#### Data Collection & Preprocessing
* I compile multiple Bible translations from Project Gutenberg, Open Bible APIs, and other sources.
* Verses are aligned across translations to ensure direct comparisons.
* The text is tokenized, lemmatized, and preprocessed to remove punctuation and special characters (replacing archaic language in some cases).

#### Sentiment Analysis Methods
* Lexicon-Based Models: I use VADER and SentiWordNet, which assign sentiment scores based on predefined dictionaries.
* Transformer Models: I use DistilBERT and RoBERTa on religious text sentiment datasets to find a sentiment score.
* I use GPT-4 (zero-shot and few-shot learning) to extract sentiment scores and analyze theological nuances.
* Sentiment scores are computed at the verse level and aggregated across chapters and books.

#### Evaluation Metrics
* Sentiment Polarity Agreement (SPA): Measures how often different translations assign the same sentiment polarity.
* Sentiment Distribution Shift (SDS): Uses KL divergence to quantify sentiment drift between translations.

#### Baselines
* Standard sentiment analysis models (VADER, TextBlob) as baselines for lexicon-based methods.
* Unsupervised embeddings (word2vec, GloVe) to track semantic drift in theological terms.
* Zero-shot and few-shot prompting with LLMs (e.g., GPT-4, Claude) to compare against fine-tuned sentiment models.

#### Novelty
While sentiment analysis has been applied to the Bible in previous studies, I want to focus on the general semantic drift of certain theologically relevant verses to see if there is any sort of trend in sentiment over time.

# Experiments
TODO

# Remaining tasks
TODO