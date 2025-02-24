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

**TODO: SUMMARIZE PROGRESS SO FAR**

## Approach

_(~300 words, with subsections as needed; guideline, not a hard limit--adjust as necessary)_

This section details your approach to the problem.

* **Main approach:** Clearly describe the techniques and models you are using. Include key equations, figures, or diagrams if helpful (though time-consuming figures can be deferred to the final report).
* **Baselines:** Describe the baselines you are using for comparison. If it is a standard/common/well-established approach, you may reference existing work instead of providing extensive details.
* **Novelty:** If any part of your approach is original, explicitly highlight what is new and how it differs from prior work. Provide proper citations for models or techniques that are not yours.

## Experiments

The dataset outlined above was used for all of our experiments. 

_(~300–800 words, with subsections as needed; guideline, not a hard limit--adjust as necessary)_

Your experiments should cover the following:

* **Data**
  * Describe the dataset(s) you are using.
  * Provide references and explain why the dataset is appropriate for your task.
  * Clearly describe the task associated with the dataset.
* **Evaluation method**
  * Define the evaluation metric(s) you are using.
  * Provide any necessary details to understand your evaluation.
* **Experimental details**
  * Explain how you ran your experiments, including model configurations, hyperparameters, training setup, and hardware specifications if relevant.
* **Results**
  * Report quantitative or qualitative results collected so far.
  * Use tables or plots to compare different results and baselines.
  * If your results are preliminary, discuss what you expect to improve or refine.

## Remaining tasks

The next phase of the project focuses on extending classification to predicting both primary and secondary types, requiring adaptation to multi-label classification methods. We will implement transformer-based models like BERT and sequence-aware architectures like BiLSTM with attention, comparing their performance in multi-label settings. Our final goal is to analyze model behavior, assess trade-offs, and classify 'em all! 

In the next 1-2 weeks we will:
 - Improve single-type classification accuracy (if possible).
 - Implement BERT and BiLSTM for multi-label classification
 - Continue to experiment with batch sizes, learning rates, and other hyperparameters to find the best-performing configurations
 - Evaluate the finalized models (i.e., using F1-score)
 - Complete the final comparisons and reporting