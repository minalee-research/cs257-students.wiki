`#helpfulness`, `#ai-generated-text`, `#CoAuthor`

Authors: Esther Goldberg, Yuzhou Wang, Sophia North

Repository: [Helpfulness Repo](https://github.com/northofsophia/Helpfulness/blob/main/README.md)

# Abstract

Our project aims to explore whether it is possible to develop automatic metrics for helpfulness in ai-generated writing contexts. Existing methods rely heavily on human annotations, which are subjective, resource-intensive, and difficult to scale. We aim to design metrics that capture linguistic features of helpfulness.


For creative writing, AI models can assist with generating characters, world-building, brainstorming, and providing stylistic suggestions. In this context, helpfulness may involve coherence, creativity, and stylistic fit (tone and part-of-speech analysis). We aim to use pre-existing models built around these characteristics to develop metrics that capture helpfulness in creative writing. Our goal is to create a standardized metric or score that can measure helpfulness without relying solely on human evaluations.


In our project, helpfulness is defined by whether users accept or reject AI-generated suggestions. A suggestion is considered helpful if the user accepts it. The results indicate that syntactic complexity influences users' acceptance of ai-generated text, with simpler suggestions being preferred. While tone similarity does not significantly impact acceptance (p = 0.4448), part-of-speech similarity does (p = 0.0100), suggesting that users are more likely to accept AI-generated text when its lexical structure closely matches their own writing.


# What this project is about

In this project, we aim to measure the “helpfulness” of AI-generated text in collaborative writing scenarios, focusing on both fiction and nonfiction writing. As AI language models like GPT-3 and GPT-4 become increasingly integrated into writing tools, it is crucial to evaluate how helpful their suggestions are to human writers. However, assessing helpfulness is challenging because it is a subjective and multifaceted concept that varies depending on the context. For example, in creative writing, coherence, creativity, and stylistic fit are more important factors when considering helpfulness.


Our goal is to develop automatic, scalable metrics for evaluating helpfulness that align with human judgements. Current methods rely heavily on human annotations, which are time-consuming and difficult to scale. By designing metrics that capture key linguistic features of helpfulness, we aim to reduce that reliance on human evaluators and make AI writing assistants more practical for real-world applications. Automating the evaluation of helpfulness will help to improve the accuracy and consistency of AI-generated suggestions.


The task involves measuring the helpfulness of AI-generated suggestions in both fiction and nonfiction writing. We will assess key aspects of helpfulness, such as:
* Coherence: Measuring how well the suggestion fits within the broader context (Using a sentence embedding model and cosine similarity)
* Creativity: Evaluating the originality of the suggestion (Using metrics such as Exact-Match Analysis and Syntactical Complexity)
* Stylistic fit: Assessing whether the suggestion aligns with the tone and style of the existing text (Using Tone Analysis, JSD, and POS Analysis)
We will develop a composite helpfulness score that combines these factors to provide a standardized metric for evaluating AI-generated text.


Our main source of data will be the CoAuthor dataset. This is a dataset of interactions between 63 writers and GPT-3, containing both creative and argumentative writing tasks. We will segment the interleaved human and AI-generated text to compare AI suggestions with final human revisions.


Our methodology involves extracting linguistic features (e.g., lexical cohesion, grammaticality) and using embedding-based metrics in order to score the four key aspects of helpfulness. We will train a regressions model to predict helpfulness scores based on these features and evaluate the model using metrics like mean squared error and Spearman’s rank correlation to compare predicted scores with human judgements. 


# Progress made so far

## Approach

Main approach: 
- Our approach focuses on creating metrics for the four key aspects of helpfulness (coherence, creativity, and stylistic fit) and creating some sort of weighted average that will be our overall helpfulness score. We use the CoAuthor dataset as it captures the interactions between human writers and GPT-3 AI-generated suggestions to see what kind of suggestions are deemed “more helpful”.

Baselines: 
- We will compare our scores of helpfulness to the human judgements in the CoAuthor dataset by assessing whether the helpfulness score aligns with suggestions that were accepted. 

Novelty: 
- Unlike the metrics that focus on surface-level features (e.g., lexical overlap), our weighted helpfulness metric leverages semantic embeddings to capture deeper semantic relationships. This allows us to evaluate helpfulness in a more nuanced and context-sensitive manner.
- While metrics like tone, coherence, etc. have been widely studied in NLP, their application to human-AI collaborative writing is less explored. Our work builds an overall metric that combines multiple different features to evaluate AI-generated suggestions in real-world writing scenarios. 


## Experiments

#### Data  
For this experiment, we use the **CoAuthor: Human-AI Collaborative Writing Dataset**, which consists of 1,447 writing sessions. The analysis focuses specifically on the `currentDoc` and `currentSuggestions` fields, which contain human-authored prompts and AI-generated responses.  

This dataset is well-suited for evaluating helpfulness metrics, including coherence, creativity and stylistic fit, as it provides data where AI-generated text is intended to align with human-authored prompts. The dataset enables a structured comparison between human and AI text.  

- **Reference:** [CoAuthor Dataset](https://coauthor.stanford.edu/)  

### Experiment 1 - Coherence

#### Evaluation method
- We used the all-MiniLM-L6-v2 model which is a sentence embedding model that maps sentences and paragraphs to a 384 dimensional dense vector space and is intended to be used as a sentence and short paragraph encoder. Given an input text, it outputs a vector which captures the semantic information.
- We then used cosine similarity of the embeddings to calculate a coherence score. A low score means worse coherence while a high score means better coherence. 
- Once we had the scores for all suggestions (both accepted suggestions and rejected suggestions), we analyzed the scores for both groups to see if there were correlations between the score and acceptance status.
- **Reference:** [all-MiniLM-L12-v2 model](https://huggingface.co/sentence-transformers/all-MiniLM-L12-v2)

#### Experimental details
- Embedding model: all-MiniLM-L6-v2 from the Sentence Transformers Hugging Face library.
- Similarity metric: cosine similarity between embeddings.
- No training was required as the all-MiniLM-L6-v2 model is pre-trained.
- Hyperparameters:
  - Context: The current document as it is written up to the point where a suggestion is opened.
  - Suggestion: All suggestions generated by the AI are evaluated for coherence.
- We looped through every writing session and stopped at every point where the user opened the suggestions box, and calculated the coherence scores for every suggestion.

#### Results
- We found that the average coherence score tended to be about 0.392, where scores ranged from -0.089 to 0.998.

<html><head></head><body><p><strong>Coherence Score Statistics</strong></p>

count | mean | std | min | 25% | 50% | 75% | max
-- | -- | -- | -- | -- | -- | -- | --
3895.0 | 0.392417 | 0.214796 | -0.088527 | 0.229315 | 0.368402 | 0.534344 | 0.998474

</body></html>

*Table 1: The basic statistics of all coherence scores.*

![Coherence scores vs frequency](https://github.com/northofsophia/Helpfulness/blob/7a09cef65851f3f8685e92ce8e31b6f630b0124e/Visualizations/Coherence%20Graph.png)
*Figure 1: The distribution of coherence scores for both accepted AI suggestions (green) and rejected AI suggestions (red).*

- The average coherence of accepted suggestions were about 0.402 while rejected suggestions were about 0.354. So there seems to be correlation of higher coherence leading to an accepted suggestion.

<html><head></head><body><p><strong>Coherence Score by Acceptance Status</strong></p>

acceptance_status | count | mean | std | min | 25% | 50% | 75% | max
-- | -- | -- | -- | -- | -- | -- | -- | --
accepted | 3122.0 | 0.401851 | 00.216599 | -0.088527 | 0.235949 | 0.374242 | 0.546223 | 0.998474
rejected | 773.0 | 0.354315 | 0.203078 | -0.065787 | 0.201588 | 0.338742 | 0.480832 | 0.981411

</body></html>

*Table 2: The basic statistics of coherence scores split into accepted AI suggestions and rejected AI suggestions.*

### Experiment 2 - Creativity

To measure creativity, our evaluation framework integrates two complementary components:

#### Exact-Match Analysis via DJ_search_exact

We used the **DJ_search_exact** algorithm (Lu et al. 2025) to identify spans in AI-generated text that exactly match segments in a large reference corpus. This approach yields a score between 0 and 1, where:

- **0** indicates high novelty (no matching spans found in the corpus).
- **1** indicates low novelty (text completely matches corpus segments).

The script was customized for our specific use-case scenario.

#### Stylistic Creativity via Syntactic Similarity to Human Writing

Instead of measuring the raw syntactic complexity of AI-generated suggestions alone, we calculated how closely the syntactic complexity of AI-generated suggestions aligns with the user's own writing. The syntactic complexity was measured based on three linguistic features:

- **Average parse tree depth** (normalized by a maximum depth, `d_max=10`),
- **Average number of subordinate clauses per sentence** (normalized by a maximum of 2),
- **Proportion of sentences using passive voice**.

These metrics were individually normalized to a [0, 1] scale, and the final syntactic complexity score for each piece of text was computed as the average of these normalized values.

The similarity in syntactic complexity between the user's writing and AI-generated suggestions was calculated using:

```math
\text{syntactic\_similarity} = 1 - |\text{user\_score} - \text{ai\_score}|
```

This produces a similarity metric ranging from 0 (highly dissimilar complexity) to 1 (highly similar complexity).

### Experimental Details

- **Data:** The CoAuthor v1.0 dataset, featuring interactions between human authors and GPT-3-generated suggestions.
- **Approach:** For each AI-generated suggestion, we computed its exact-match score and syntactic similarity relative to human-written text, analyzing the relationship between these scores and whether suggestions were accepted or rejected by users.
- **Setup:** All parsing and linguistic feature extraction were conducted using Python and the spaCy library.

### Results

#### Syntactic Similarity Analysis

Overall syntactic similarity between AI-generated text and human-authored text was high (mean ≈ 0.802), indicating strong alignment across all suggestions (n=3895):

| Acceptance Status | Count | Mean Similarity | Std. Dev. | Min   | 25%   | Median | 75%    | Max |
|-------------------|-------|-----------------|-----------|-------|-------|--------|--------|-----|
| Accepted          | 3122  | 0.803           | 0.164     | 0.100 | 0.700 | 0.833  | 0.933  | 1.0 |
| Rejected          | 773   | 0.796           | 0.170     | 0.133 | 0.700 | 0.833  | 0.933  | 1.0 |

**Table 3:** Syntactic similarity statistics by acceptance status.

The slight difference in average syntactic similarity scores between accepted (0.803) and rejected suggestions (0.796) suggests minimal distinction based solely on syntactic complexity alignment. This highlights the need to integrate multiple creativity metrics to more accurately predict user acceptance.

![syn_similarity](https://github.com/user-attachments/assets/7a96923f-c966-429a-afe7-931d682d42d3)

*Figure 2: The distribution of syntactical similarity scores for both accepted AI suggestions (green) and rejected AI suggestions (red).*

#### Coverage Analysis

We analyzed coverage using a 6-gram approach, examining the degree to which AI-generated text matched segments in a large reference corpus. Coverage scores range from 0 (no matches in the corpus, indicating high novelty) to 1 (complete matches, indicating lower novelty).

##### Unfiltered Coverage Results

Across all AI-generated suggestions (n=3895), the average coverage was approximately **0.573**, with a broad distribution suggesting variability in novelty across suggestions:

| Acceptance Status | Count | Mean    | Std. Dev. | Min | 25%     | Median  | 75%     | Max |
|-------------------|-------|---------|-----------|-----|---------|---------|---------|-----|
| Accepted          | 3122  | 0.569   | 0.318     | 0.0 | 0.400   | 0.635   | 0.818   | 1.0 |
| Rejected          | 773   | 0.589   | 0.320     | 0.0 | 0.429   | 0.667   | 0.833   | 1.0 |

*Table 3: Coverage scores by acceptance status (unfiltered).*

![ai_coverage](https://github.com/user-attachments/assets/4d19309f-b6fa-4a08-b9c4-69566a7b8f53)
*Figure 3: The distribution of coverage scores for both accepted AI suggestions (green) and rejected AI suggestions (red).*

Interestingly, rejected suggestions had slightly higher coverage scores (mean=0.589) compared to accepted suggestions (mean=0.569). However, the differences were small, suggesting no strong overall correlation between coverage and acceptance status.

##### Filtered Coverage Analysis (Coverage ≥ 0.01)

When excluding suggestions with negligible coverage (scores below 0.01), the mean coverage increased to approximately **0.690**, indicating these remaining suggestions had greater overlap with the corpus:

| Acceptance Status | Count | Mean    | Std. Dev. | Min   | 25%     | Median  | 75%     | Max |
|-------------------|-------|---------|-----------|-------|---------|---------|---------|-----|
| Accepted          | 2588  | 0.686   | 0.204     | 0.200 | 0.538   | 0.698   | 0.857   | 1.0 |
| Rejected          | 646   | 0.705   | 0.201     | 0.207 | 0.547   | 0.727   | 0.867   | 1.0 |

*Table 4: Coverage scores by acceptance status (filtered: coverage ≥ 0.01).*

![ai_coverage_filtered](https://github.com/user-attachments/assets/142939ce-6c2c-42cc-8a01-0e77692713d0)
*Figure 4: The distribution of coverage scores when filtered out coverage that are larger than 0.9.*

After filtering, rejected suggestions showed slightly higher mean coverage (0.705) than accepted suggestions (0.686). This subtle difference suggests a minor tendency for users to prefer slightly more novel AI-generated suggestions.

Overall, these findings suggest that while coverage alone does not strongly predict acceptance, there may be a subtle preference for suggestions with lower coverage—indicating higher novelty—in collaborative writing contexts.

### Experiment 3 - Stylistic Fit  

#### Evaluation Method  

##### **RoBERTa GoEmotions (Tone Analysis)**  
- RoBERTa GoEmotions is used to analyze the emotional tone of human-authored prompts and AI-generated responses.  
- This model detects 27 distinct emotions and was selected due to its high granularity in tone detection and its status as the best-performing open-source deep learning model for emotion classification.  
- **Reference:** [Go Emotions Dataset](https://huggingface.co/datasets/google-research-datasets/go_emotions)  

##### **Jensen-Shannon Divergence (JSD) (Tone Similarity Measurement)**  
- JSD measures the similarity between the tone distributions of human and AI-generated text.  
- A higher JSD score indicates a closer alignment in tone between human-written prompts and AI-generated suggestions.  
- **Reference:** [Jensen-Shannon Divergence Overview](https://datascientest.com/en/jensen-shannon-divergence-everything-you-need-to-know-about-this-ml-model)  

##### **Part-of-Speech (POS) Sequence Analysis (Lexical Structure Alignment)**  
- POS tagging is performed using spaCy to analyze the syntactic structure of text.  
- This helps determine whether the AI-generated text follows a similar lexical structure as human-written prompts.  

##### **Cosine Similarity (POS Distribution Comparison)**  
- Cosine similarity is used to compare the frequency distribution of POS tags between human and AI-generated text.  
- A higher cosine similarity score suggests that the AI-generated text maintains a syntactic structure similar to human writing.  

#### Experimental Details  

The primary objective of this experiment is to assess whether AI-generated text aligns with human-authored prompts in terms of tone and lexical style. Stylistic fit is an important factor when quantifying helpfulness, and these metrics help measure the stylistic fit of AI-generated text in creative writing.  

##### **Tone Analysis**  
- RoBERTa GoEmotions extracts six prominent emotional tones from each text segment, assigning a score between 0 and 1 for each detected emotion.  
- The resulting tone distributions are then compared between human and AI text using JSD. The JSD scores are further analyzed based on whether AI-generated suggestions were accepted or rejected by users.  

##### **Lexical Structure Alignment**  
- POS is performed using spaCy, and cosine similarity is computed to measure structural alignment between human and AI text.  

##### **Significance Testing**  
- A t-test is conducted to determine whether the tone similarity of accepted AI-generated suggestions is significantly different from that of rejected suggestions.  

#### Results  

##### **Tone Similarity (Distribution Analysis)**  
- The distribution of JSD scores between human and AI-generated text is plotted separately for accepted and rejected AI suggestions.  
- Both distributions appear uniform, indicating a lack of normality in the data.
![tone](https://github.com/user-attachments/assets/fbd0e568-a82f-4938-9d59-3f8657560c7d)
*Figure 5: The distribution of tone similarity scores for both accepted AI suggestions (green) and rejected AI suggestions (red).*


##### **POS Similarity (Distribution Analysis)**  
- The distribution of POS similarity scores between human and AI-generated text is plotted separately for accepted and rejected AI suggestions.  
- Both distributions appear left-skewed, indicating that the model is generally good at matching the lexical structure of human writing.
![pos](https://github.com/user-attachments/assets/e7f17083-5751-4392-a877-d89aa990e460)
*Figure 6: The distribution of POS similarity scores for both accepted AI suggestions (green) and rejected AI suggestions (red).*


##### **Scatter Plot Analysis**  
- A scatter plot visualizes the relationship between tone similarity (JSD) and POS similarity (cosine similarity).  
- **Green points** represent accepted AI-generated suggestions, while **red points** represent rejected suggestions.  
- The distribution suggests that AI-generated text generally aligns well with human lexical structures, regardless of whether the suggestions are accepted.  
- There is no clear relationship between the two similarity scores.  
![scatter](https://github.com/user-attachments/assets/89631e07-90d9-4d52-b973-dc4a5c4d6503)
*Figure 7: The scatter plot of tone similarity scores vs. POS similarity scores for both accepted AI suggestions (green) and rejected AI suggestions (red).*


#### **T-Test Results**  

| Metric           | t-Statistic | p-Value | Interpretation |
|-----------------|------------|---------|---------------|
| **Tone Similarity** | 0.7651 | 0.4448 | No strong evidence that tone similarity influences acceptance. |
| **POS Similarity** | 2.5967 | 0.0100 | POS similarity significantly influences acceptance. |

*Table 5: The t-test statistics of the tone similarity and POS similarity scores.*

##### **Interpretation**  
- Tone similarity does not significantly impact whether a suggestion is accepted or rejected. This suggests that users might not strongly consider emotional alignment when accepting AI-generated suggestions.  
- POS similarity significantly affects acceptance, indicating that users prefer AI-generated suggestions that structurally align with their own writing style.  

### Experiment 4 – Weighted Sum of Helpfulness Metrics

We implemented a weighted sum approach to combine our helpfulness metrics (**coherence**, **creativity**, and **stylistic fit**) into a single composite measure. This approach allowed us to automatically determine the relative importance of each metric and provide individualized insights by calculating weights specific to each writer.

#### Methodology

We trained a logistic regression model using the following helpfulness metrics as input features:

- **Tone similarity**
- **Part-of-speech (POS) similarity**
- **Coherence score**
- **Syntactic complexity similarity**
- **AI coverage**

The logistic regression model was trained to predict whether an AI-generated suggestion would be accepted (**1**) or rejected (**0**) by the user. All features were standardized before training to ensure comparability of their coefficients.

We developed a Python function, `calculate_metric_weights`, that normalizes logistic regression coefficients to output weights reflecting the relative importance of each metric. This enabled us to conduct analyses both globally (across all writers) and individually (for specific writers).

#### Results

##### Overall Feature Importance

The overall weights derived from the logistic regression model are summarized below:

| Metric                         | Weight |
|--------------------------------|--------|
| Tone similarity                | 0.0626 |
| POS similarity                 | 0.3539 |
| Coherence score                | 0.4043 |
| Syntactical similarity.        | 0.0293 |
| AI coverage                    | 0.1498 |

The results indicate that **coherence score (40.4%)** and **POS similarity (35.3%)** are the strongest predictors of whether a user accepts AI-generated suggestions.

The following histogram shows that most users value the most about coherence and POS similarity, followed by AI coverage, tone similarity, and syntactical similarity.

![metric_weights_histogram](https://github.com/user-attachments/assets/e46884f0-3b41-4132-834b-b211f38b5a03)

*Figure 8: Histogram of Helpfulness Metrics*

##### Individual Writer Analysis

We further calculated weights individually for selected writers to observe variations in metric importance:

- **Worker A3DUPRZSMU9W5R** emphasized **syntactic complexity similarity (67.5%)**, with very low importance on coherance (0.091%).
- **Worker ASVRLMDNQBUD9** highly prioritized **POS similarity (63%)** and **syntactical similarity (17%)**.
- **Worker A118BQHK3S4UDV** valued **coherence (34%),** **tone similarity (33%)**, and **syntactical similarity (21%)**, but does not prioritize **POS similarity (5%) and AI coverage (8%)**.

These individual variations indicate significant differences in how users perceive the helpfulness of AI-generated suggestions, suggesting that personalized metrics could further improve the effectiveness of AI writing support systems.


![heatmap](https://github.com/user-attachments/assets/f9a52c27-358d-4ba2-9439-84c6bfec47bd)

*Figure 9: Heatmap of Helpfulness Metrics vs. Individual workers (deeper color represents more important)*

## Remaining tasks

Over the next two weeks, our goal is to integrate the various metrics we have analyzed (creativity, coherence, and stylistic fit) into a single, overarching measure of helpfulness. This will provide a more holistic evaluation of AI-generated suggestions.

We plan to develop a weighted sum model that combines these metrics by determining the relative importance of each based on user interactions. Specifically, we will analyze whether users accept or reject AI-generated suggestions, using this behavior as a proxy for helpfulness. This approach will help identify which aspects of helpfulness most influence user decision-making.

Additionally, we plan to analyze individual users’ writing sessions to examine variations in perceived helpfulness. By comparing the calculated helpfulness metrics across users, we aim to determine the relative importance of each metric for specific individuals. Since users may accept or reject different suggestions based on their unique needs, this analysis will help us understand how different aspects of helpfulness contribute to their decision-making.

These tasks will support our final presentation and report by providing a clearer picture of how AI-generated suggestions align with user needs and expectations. They will also help determine the most relevant metrics for predicting whether a user will accept a suggestion.

### Conclusions
Our project aimed to develop automatic metrics to assess the helpfulness of AI-generated suggestions during CoAuthor writing sessions, defining “helpfulness” as user acceptance of these suggestions. We evaluated individual metrics: creativity (via syntactic complexity and exact-match analysis), coherence (sentence similarity), and stylistic fit (tone similarity and part-of-speech analysis). Our findings from these metrics showed that both coherence and part-of-speech (POS) similarity significantly predicted user acceptance. 

Next, we combined these metrics to calculate the relative importance of each metric to users. Our analysis revealed the users prioritize different factors when accepting AI-generated suggestions, with coherence having the highest average importance, followed by POS similarity. Some users favored specific metrics more than others when determining whether to accept or reject a suggestion, while others considered a mix of all metrics. These findings highlight the variability among users and underscore the need for personalized AI suggestions to enhance helpfulness.


### Works Cited 

Lu, Ximing, et al. “AI as Humanity’s Salieri: Quantifying Linguistic Creativity of Language Models via Systematic Attribution of Machine Text against Web Text.” arXiv, 2025, https://arxiv.org/abs/2410.04265.
