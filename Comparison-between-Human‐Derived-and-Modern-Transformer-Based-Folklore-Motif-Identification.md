`#task` `#application` `#analysis`

Jennifer Spinoglio

# Abstract
Your abstract should:

Motivate the problem (Why is this problem important?)
Describe your goals (What are you trying to achieve?)
Highlight key findings (What have you discovered so far?)

# What this project is about

This project aims to answer the question of how well modern transformer-based language models perform on motif recognition tasks on a corpus of international folktales.  The work of motif identification offers interesting insights into how modern language models designed for topic modeling perform on literary texts.  This project's secondary goal is to compare the motifs recognized by the model to that of the ATU Index, a human-generated catalog of motifs.  This analysis offers the opportunity to compare human and machine learning outcomes, which is relevant to cognitive science and computational linguistics. The modern model, BERTopic, will be compared to Labeled Latent Dirichlet Allocation (L-LDA) and a tf-idf model.  The data consists of a dataset originally developed by Ashliman and titled "Annotated Folk Tales" that contains the text of each folktale along with the associated ATU (Aarne-Thompson-Uther Index) codes for each motif present in it.  The performance of the models on the folktales will be quantitatively assessed using clustering accuracy metrics like homogeneity, completeness, and v-measure.  The performance of the models will be qualitatively assessed by taking the clusters of generated motifs and comparing them to the motifs that make up the ATU Index.  If large discrepancies should arise between the clusters created by any of the models and the motif categories described by humans in the ATU Index, they will be analyzed further.  


# Progress made so far

## Approach
This project aims to build upon the work conducted by Karsdorp and Bosch in their 2013 paper "Identifying motifs in folktales using topic models".

Main approach: Clearly describe the techniques and models you are using. Include key equations, figures, or diagrams if helpful (though time-consuming figures can be deferred to the final report).

The methods used as the baseline will be the tf-idf and the L-LDA model.  I will compute the evaluation metrics for the tf-idf model in addition to the new transformer-based model.  I believe that this model provides a good baseline as it uses more simple statistical methods.  The Karsdorp and Bosch paper established that modeling could be used for such a task, and I want to set a baseline that is a simple model.  The L-LDA model provides a good additional baseline as it was the previous standard of topic modeling when Karsdorp and Bosch conducted their research.  Tf-idf modeling presents another good baseline as it uses pure word frequency to determine topic relevance and does no learning. The two previous methods will be contrasted with the modern BERTopic model and its performance.  By doing so, I hope to gain a better understanding of how modern, more advanced models perform on motif identification and classification tasks.

Novelty: If any part of your approach is original, explicitly highlight what is new and how it differs from prior work. Provide proper citations for models or techniques that are not yours.

## Experiments
Data
* Describe the dataset(s) you are using.
* Provide references and explain why the dataset is appropriate for your task.
* Clearly describe the task associated with the dataset.

Evaluation method
* Define the evaluation metric(s) you are using.
* Provide any necessary details to understand your evaluation.

Experimental details
* Explain how you ran your experiments, including model configurations, hyperparameters, training setup, and hardware specifications if relevant.

Results
* Report quantitative or qualitative results collected so far.
* Use tables or plots to compare different results and baselines.
* If your results are preliminary, discuss what you expect to improve or refine.

## Remaining Tasks
In the remaining few weeks, I intend to further investigate the differences between the motifs identified by the models and those identified by humans in the ATU index.  This will likely include visualizations related to cluster similarity, and additional literature related to differences in human topic identification and machine topic identification.  I also hope to gain a better understanding of how motifs from different cultures are represented in the model.  For example, I intend to look into whether cultural aspects of a tale, including region-specific names or other proper nouns, affect the ways in which the model identifies motifs (i.e. assigning tales with German names to motifs more common in German folklore).  It would also be interesting to investigate if the model performs better on motifs from certain cultures.