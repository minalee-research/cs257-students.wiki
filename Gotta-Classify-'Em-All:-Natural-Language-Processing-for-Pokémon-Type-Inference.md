`#task`, `#analysis`, #evaluation

Alexander Bacro, Samuel Levine, Grant Harris

# Abstract

Predicting a Pokémon's type based on its Pokédex entry is a challenging single-label and multi-label text classification problem. This project explores various methods, including classical machine learning approaches, neural networks, and fine-tuned transformer models, to classify Pokémon into their respective types using descriptive flavor text from the games. 

Beyond just the mechanics, this problem is inherently fun: can we predict the types of newly leaked Pokémon before they're officially revealed? Can we take characters from TV shows, movies, or other media and classify them as if they were Pokémon? We aim to find the best approach while also exploring the creative and unexpected ways type classification can be applied beyond just the games. 

Thus far, our best model has achieved an accuracy of 60% - using 

# What this project is about

This project investigates natural language processing (NLP) techniques for predicting a Pokémon’s type based on textual descriptions from the Pokédex. Pokémon types (e.g., Fire, Water, Electric) influence their abilities and strengths, making type classification a fundamental aspect of Pokémon games. Our goal is to implement, evaluate, and compare multiple advanced NLP models to find the best approach for this task. 

Our dataset consists of all 1025 Pokémon, with text data gathered from [PokéAPI](https://pokeapi.co/). The Pokédex contains descriptive entries for each Pokémon across multiple game versions, often with variations in wording and phrasing. To create a comprehensive representation, we concatenate all unique English entries for each Pokémon into a single textual description. This ensures that our models have access to a more complete semantic profile of each Pokémon, rather than relying on a single game's entry. It's worth noting, however, that older Pokémon will have much longer concatenated descriptions as a result. Charizard (Fire/Flying) is one of the very first Pokémon to be released, for example, so we combine all of it's unique descriptions that have been used in the various Pokémon games (see image below). 

<img width="1158" alt="image" src="https://github.com/user-attachments/assets/a9419f4b-519f-4f7c-bb24-b6bcfbe54144" /> 

One challenge with this dataset is type imbalance, particularly for Flying type Pokémon. This occurs because many Pokémon classified as Flying are actually Normal/Flying dual-types, meaning that the Normal type dominates in raw counts. By swapping the order of Normal/Flying Pokémon to Flying/Normal, we allow our models to better learning Flying-type characteristics. And this still leaves the vast majority of Normal/Non-Flying Pokémon untouched. 

![download](https://github.com/user-attachments/assets/66522632-8cc1-4c1d-8675-6f08d1b6edfe)

```python
# Standardizing Normal/Flying Pokémon as Flying/Normal
df.loc[(df['type1']=='normal') & (df['type2']=='flying'), ['type1','type2']] = ['flying', 'normal']
```

![download (1)](https://github.com/user-attachments/assets/626e3fe3-7857-431c-806c-386608847ef1)

This is the finalized dataset we use for all of our experiments, with the goal of achieving a highly accurate classifier!

# Progress made so far

## Approach

For preprocessing, we clean and normalize the Pokédex text, removing formatting artifacts, special characters, and Pokémon names to reduce data leakage. We also address class imbalance as explained above.

Our goal is to classify Pokémon based on their Pokédex flavor text, with an 80% accuracy target for single-type classification. This problem is treated as a multi-class text classification task, with plans to extend to multi-label classification for dual-type Pokémon in later iterations. We are exploring various NLP-based feature extraction and classification models to identify the most effective approach. Our initial methods included one-hot encoding and GloVe embeddings, followed by BERT-based models, which showed significant improvements. Our best-performing model so far is a fine-tuned BERT implementation, achieving ~60% accuracy, with expectations of further optimization. 

## Experiments

The dataset outlined above was used for all of our experiments. 

1. One-Hot Encoding + Logistic Regression

## Remaining tasks

The next phase of the project focuses on extending classification to predicting both primary and secondary types, requiring adaptation to multi-label classification methods. We will implement transformer-based models like BERT and sequence-aware architectures like BiLSTM with attention, comparing their performance in multi-label settings. Our final goal is to analyze model behavior, assess trade-offs, and classify 'em all! 

In the next 1-2 weeks we will:
 - Improve single-type classification accuracy (if possible).
 - Implement BERT and BiLSTM for multi-label classification
 - Continue to experiment with batch sizes, learning rates, and other hyperparameters to find the best-performing configurations
 - Evaluate the finalized models (i.e., using F1-score)
 - Complete the final comparisons and reporting