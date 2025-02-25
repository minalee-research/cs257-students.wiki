`#helpfulness`, `#ai-generated-text`

Esther Goldberg, Yuzhou Wang, Sophia North

### Turning in Late, but we will identify areas that we are still adding to

# Abstract

Our project aims to explore whether it is possible to develop automatic metrics for helpfulness in ai-generated writing contexts. Existing methods rely heavily on human annotations, which are subjective, resource-intensive, and difficult to scale. We aim to design metrics that capture linguistic features of helpfulness.


For creative writing, AI models can assist with generating characters, world-building, brainstorming, and providing stylistic suggestions. In this context, helpfulness may involve coherence, creativity, and stylistic fit. We aim to use models built around these characteristics to develop metrics that capture helpfulness in creative writing. Our goal is to create a standardized metric or score that can measure helpfulness without relying solely on human evaluations.


Need to mention key findings!!!! {In progress}


# What this project is about

In this project, we aim to measure the “helpfulness” of AI-generated text in collaborative writing scenarios, focusing on both fiction and nonfiction writing. As AI language models like GPT-3 and GPT-4 become increasingly integrated into writing tools, it is crucial to evaluate how helpful their suggestions are to human writers. However, assessing helpfulness is challenging because it is a subjective and multifaceted concept that varies depending on the context. For example, in nonfiction writing, factual accuracy is critical, while in creative writing, coherence, creativity, and stylistic fit are more important.


Our goal is to develop automatic, scalable metrics for evaluating helpfulness that align with human judgements. Current methods rely heavily on human annotations, which are time-consuming and difficult to scale. By designing metrics that capture key linguistic features of helpfulness, we aim to reduce that reliance on human evaluators and make AI writing assistants more practical for real-world applications. Automating the evaluation of helpfulness will help to improve the accuracy and consistency of AI-generated suggestions.


The task involves measuring the helpfulness of AI-generated suggestions in both fiction and nonfiction writing. We will assess key aspects of helpfulness, such as:
* Factuality: Ensuring the suggestion is factually accurate
* Coherence: Measuring how well the suggestion fits within the broader context
* Creativity: Evaluating the originality of the suggestion
* Stylistic fit: Assessing whether the suggestion aligns with the tone and style of the existing text
We will develop a composite helpfulness score that combines these factors to provide a standardized metric for evaluating AI-generated text.


Our main source of data will be the CoAuthor dataset. This is a dataset of interactions between 63 writers and GPT-3, containing both creative and argumentative writing tasks. We will segment the interleaved human and AI-generated text to compare AI suggestions with final human revisions.


Our methodology involves extracting linguistic features (e.g., lexical cohesion, grammaticality) and using embedding-based metrics in order to score the four key aspects of helpfulness. We will train a regressions model to predict helpfulness scores based on these features and evaluate the model using metrics like mean squared error and Spearman’s rank correlation to compare predicted scores with human judgements. 


# Progress made so far {IN PROGRESS}

Describe what you've accomplished since the original proposal and remaining tasks.

Note that depending on your project type, you might want to modify the order of the contents (e.g., talk about metrics first instead of models, if your project is proposing a new metric). Please consider this template as a guideline, not a hard requirement.

## Approach

_(~300 words, with subsections as needed; guideline, not a hard limit--adjust as necessary)_

This section details your approach to the problem.

* **Main approach:** Clearly describe the techniques and models you are using. Include key equations, figures, or diagrams if helpful (though time-consuming figures can be deferred to the final report).
* **Baselines:** Describe the baselines you are using for comparison. If it is a standard/common/well-established approach, you may reference existing work instead of providing extensive details.
* **Novelty:** If any part of your approach is original, explicitly highlight what is new and how it differs from prior work. Provide proper citations for models or techniques that are not yours.

## Experiments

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

_(~100–300 words)_

* Outline the remaining work you plan to complete in the next one to two weeks.
* Prioritize tasks that are essential for your final presentation and report.
* If applicable, briefly mention any additional experiments, refinements, or analyses you intend to conduct.

(The content is based on Stanford CS224N’s Custom Final Project.)