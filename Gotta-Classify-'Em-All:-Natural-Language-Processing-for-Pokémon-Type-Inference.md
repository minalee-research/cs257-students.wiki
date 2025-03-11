`#task`, `#analysis`, `#evaluation`

Alexander Bacro, Samuel Levine, Grant Harris

# Abstract

Predicting a Pokémon's type based on its Pokédex entry is a challenging single-label and multi-label text classification problem. This project explores various methods, including classical machine learning approaches, neural networks, and fine-tuned transformer models, to classify Pokémon into their respective types using descriptive flavor text from the games. 

Beyond just the mechanics, this problem is inherently fun: can we predict the types of newly leaked Pokémon before they're officially revealed? Can we take characters from TV shows, movies, or other media and classify them as if they were Pokémon? We aim to find the best approach while also exploring the creative and unexpected ways type classification can be applied beyond just the games. 

Thus far, our best model has achieved an accuracy of 60% - using a fine-tuned implementation of BERT.

# What this project is about

This project investigates natural language processing (NLP) techniques for predicting a Pokémon’s type based on textual descriptions from the Pokédex. Pokémon types (e.g., Fire, Water, Electric) influence their abilities and strengths, making type classification a fundamental aspect of Pokémon games. Our goal is to implement, evaluate, and compare multiple advanced NLP models to find the best approach for this task. 

Our dataset consists of all 1025 Pokémon, with text data gathered from [PokéAPI](https://pokeapi.co/). The Pokédex contains descriptive entries for each Pokémon across multiple game versions, often with variations in wording and phrasing. To create a comprehensive representation, we concatenate all unique English entries for each Pokémon into a single textual description. This ensures that our models have access to a more complete semantic profile of each Pokémon, rather than relying on a single game's entry. It's worth noting, however, that older Pokémon will have much longer concatenated descriptions as a result. Charizard (Fire/Flying) is one of the very first Pokémon to be released, for example, so we combine all of it's unique descriptions that have been used in the various Pokémon games (see image below). 

<img width="1158" alt="image" src="https://github.com/user-attachments/assets/a9419f4b-519f-4f7c-bb24-b6bcfbe54144" /> 

# Progress made so far

## Approach

For preprocessing, we clean and normalize the Pokédex text, removing formatting artifacts, special characters, and Pokémon names to reduce data leakage. One challenge with this dataset is type imbalance, particularly for Flying type Pokémon. This occurs because many Pokémon classified as Flying are actually Normal/Flying dual-types, meaning that the Normal type dominates in raw counts. By swapping the order of Normal/Flying Pokémon to Flying/Normal, we allow our models to better learning Flying-type characteristics. And this still leaves the vast majority of Normal/Non-Flying Pokémon untouched. 

![download](https://github.com/user-attachments/assets/66522632-8cc1-4c1d-8675-6f08d1b6edfe)

```python
# Standardizing Normal/Flying Pokémon as Flying/Normal
df.loc[(df['type1']=='normal') & (df['type2']=='flying'), ['type1','type2']] = ['flying', 'normal']
```

![download (1)](https://github.com/user-attachments/assets/626e3fe3-7857-431c-806c-386608847ef1)

Our goal is to classify Pokémon based on their Pokédex flavor text, with an 80% accuracy target for single-type classification. We are exploring various NLP-based feature extraction and classification models to identify the most effective approach. Our initial methods included one-hot encoding and GloVe embeddings, followed by BERT-based models, which showed significant improvements. Our best-performing model so far is a fine-tuned BERT implementation, achieving ~60% accuracy for single-type classification, with expectations of further optimization. 

## Experiments

The dataset outlined above was used for all of our experiments. 

1. One-Hot Encoding + Logistic Regression
 - **Setup:** Each Pokédex entry was tokenized, stemmed, and converted into a binary one-hot encoding, representing the presence or absence of words. The resulting vectors were used as input to a Logistic Regression model for type classification.
 - **Hyperparameters:** Minimal customization was done in terms of hyperparameters. We used NLTK’s `word_tokenize` and `SnowballStemmer` for stopwords and stemming respectively. And we used `RandomOverSampler` from `imblearn` to help with balancing the class distributions. 
 - **Results & Observations:** With an accuracy of 48%, this model performed significantly better than random guessing. It still struggled with some more context-dependent type cues. A t-SNE visualization of one-hot encoded representations showed some clustering of similar types, but separability was weak. This model is concerned more about token presence as opposed to semantic relationships—but that’s not necessarily a bad thing in this specific exercise! 

![newplot](https://github.com/user-attachments/assets/257b0fb5-6b46-40c0-9047-d6ff8c7931ff)

2. TF-IDF
 - **Setup:** Each Pokédex entry was processed using TF-IDF vectorization, where word importance was determined based on term frequency-inverse document frequency scores. The top five highest-scoring words were retained as features for classification. Given the relatively small dataset size, we used a Support Vector Machine (SVM) classifier, which performs well in high-dimensional spaces. To assess the effect of TF-IDF filtering, we trained two models: one using only the top five words per entry and another using the full, unfiltered Pokédex entries.
 - **Hyperparameters:** Like above, minimal hyperparameter customization was done here. 
 - **Results & Observations:** The TF-IDF-filtered model achieved 33% accuracy, while the unfiltered model performed better at 44%, suggesting that retaining all words provides a stronger signal for classification. This indicates that TF-IDF filtering may inadvertently remove critical context, particularly in generations with fewer Pokédex entries per Pokémon. Future improvements may involve adjusting the number of retained words or using n-gram features to preserve more meaningful phrases.

3. GloVe Embeddings + Classifier
 - **Setup:** Each Pokédex entry was tokenized, stemmed, and mapped to pre-trained 100D GloVe word embeddings. For each entry, the mean of all token embeddings was used as its final representation. A Bernoulli Naïve Bayes classifier was trained on these averaged embeddings. 
 - **Hyperparameters:** The word embeddings are `glove.6B.100d` (Stanford NLP GloVe). All other hyperparameters are the same aside from changing the classifier to a Bernoulli Naive Bayes. 
 - **Results & Observations:** Accuracy dropped 16% compared to one-hot encoding (down to 32%), suggesting that pre-trained GloVe embeddings may lack domain-specific knowledge for Pokémon-related terminology. The model struggled with contextual clues, likely because GloVe embeddings are static and do not adapt to sentence-level meanings. 

![newplot (3)](https://github.com/user-attachments/assets/3eccefa5-5881-429d-a256-ab814ed003d9)

4. BERT Fine-Tuning
**Setup:** We fine-tuned a BERT-based transformer model (bert-base-uncased) to classify Pokémon types using Pokédex flavor text. Entries were tokenized with a custom PyTorch dataset class, ensuring a structured pipeline for training and evaluation.
**Hyperparameters:** For training, we used bert-base-uncased with a maximum sequence length of 128. We set the batch size to 16 for both training and evaluation. The learning rate was `3e-5`, optimized using AdamW with a weight decay of 0.01. We trained the model for 10 epochs, evaluating and saving the best model at the end of each epoch. Accuracy was used as our evaluation metric. 
**Results & Observations:** With an accuracy of 60%, BERT outperformed earlier methods, showing that contextual embeddings provide a stronger signal for Pokémon type classification. The structured dataset and training pipeline were more scalable and reproducible compared to previous experiments. Code refactoring efforts in this experiment led to a more modular and efficient approach, and we plan to refactor our earlier experiments to align with this methodology. 

![newplot (6)](https://github.com/user-attachments/assets/09ab5aae-de62-4151-9c0e-e066b98e91a4)

5. BiLSTM for Dual-Type Classification
**Setup:** To investigate the model's ability to classify Pokémon by primary and secondary types, we implemented a bidirectional LSTM (BiLSTM) model with BERT embeddings for dual-type classification. The labels were transformed into one-hot vectors representing the primary and/or secondary types of each Pokémon. A thresholding approach was applied to the logits representing the model output, allowing the model to predict multiple types if the corresponding logits were above a certain threshold.
**Hyperparameters:** 
**Results & Observations:**

## Remaining tasks

The next phase of the project focuses on extending classification to predicting both primary and secondary types, requiring adaptation to multi-label classification methods. We will implement transformer-based models like BERT and sequence-aware architectures like BiLSTM with attention and compare their performance in multi-label settings. We will also fine-tune hyperparameters to optimize performance for our best-performing models. Our final goal is to analyze model behavior, assess accuracy vs. runtime trade-offs, and classify 'em all!

In the next 1-2 weeks we will:
 - Implement BERT and BiLSTM for multi-label classification
 - Continue to experiment with batch sizes, learning rates, and other hyperparameters to find the best-performing configurations
 - Evaluate the finalized models
   - In addition to validation set accuracy, we will use metrics including F1-score, precision, and recall. We will also identify patterns in classification failures to better understand which features of the dataset are more challenging for the model to interpret, allowing us to better understand which features are more important to the model in making predictions.
 - Complete the final comparisons and report strengths and weaknesses of each approach with appropriate visualizations

Using a fine-tuned version of BERT, we achieve our current highest validation accuracy of ~60%. By implementing these approaches in the coming weeks, our goal is to achieve single- and multi-type classification accuracy rates of over 80%. We anticipate that experimenting with approaches that extend upon our current successes, such as using other models in the BERT family (RoBERTa, SBERT), investigating the impact of sequence-aware architectures with bidirectional LSTMs, and tweaking hyperparameters, will contribute to the desired increase in accuracy.
