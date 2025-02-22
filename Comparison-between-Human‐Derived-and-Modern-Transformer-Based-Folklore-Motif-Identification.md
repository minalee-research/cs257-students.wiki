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
Describe what you've accomplished since the original proposal and remaining tasks.

First, I identified and collected the data, before processing it.  Furthermore, all experiemntal results yielding quantitive values have been conducted for all three models used.

# Approach
Main approach: Clearly describe the techniques and models you are using. Include key equations, figures, or diagrams if helpful (though time-consuming figures can be deferred to the final report).

Baselines: Describe the baselines you are using for comparison. If it is a standard/common/well-established approach, you may reference existing work instead of providing extensive details.

Novelty: If any part of your approach is original, explicitly highlight what is new and how it differs from prior work. Provide proper citations for models or techniques that are not yours.

# Experiments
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

# Remaining Tasks
Outline the remaining work you plan to complete in the next one to two weeks.

Prioritize tasks that are essential for your final presentation and report.

If applicable, briefly mention any additional experiments, refinements, or analyses you intend to conduct.