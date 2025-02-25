`#LLM` `#RLHF` `#Reward Hacking` `#Spurious Correlation`

Zhaorun Chen, Zerui Xu

# Abstract

Recent advances in large language models (LLMs) have demonstrated significant progress in performing complex tasks. While Reinforcement Learning from Human Feedback (RLHF) has been effective in aligning LLMs with human preferences, it is susceptible to spurious correlations in reward modeling. Consequently, it often introduces biases—such as length bias, sycophancy, conceptual bias, and discrimination—that hinder the model’s ability to capture true causal relationships. To address this, we propose a novel causal reward modeling approach that integrates causal inference to mitigate these spurious correlations. Our method enforces counterfactual invariance, ensuring reward predictions remain consistent when irrelevant variables are altered. Through experiments on both synthetic and real-world datasets, we show that our approach mitigates various types of spurious correlations effectively, resulting in more reliable and fair alignment of LLMs with human preferences. As a drop-in enhancement to the existing RLHF workflow, our causal reward modeling provides a practical way to improve the trustworthiness and fairness of LLM finetuning.

# What this project is about

This project addresses a critical challenge in aligning large language models (LLMs) with human values: reward hacking in Reinforcement Learning from Human Feedback (RLHF). In current RLHF systems, reward models—designed to capture human preferences—often get tricked by false correlations. These unintended shortcuts lead to biases such as sycophancy (overly agreeable responses), length bias (favoring longer outputs), concept bias, and even discrimination. Such biases not only degrade model performance but also undermine trust in real-world applications.

Our approach leverages causal inference to develop a novel Causal Reward Modeling (CRM) framework. The central idea is to enforce counterfactual invariance in the reward model so that its predictions remain stable even when irrelevant features (e.g., response length or flattering language) vary. This is achieved by integrating Maximum Mean Discrepancy (MMD) regularization into the training objective, effectively penalizing differences in reward predictions across different conditions. The result is a reward model that focuses on true causal relationships, reducing the tendency of models to exploit spurious correlations.

To validate our method, we evaluate using both synthetic and real-world datasets. Specifically, we test against: 
* **_Sycophantic bias_** using semi-synthetic prompts designed to induce agreement-related shortcuts. 
* **_Length bias_** with datasets like AlpacaEval to assess whether our model can avoid favoring verbosity. 
* **_Concept bias_** and **_discrimination bias_** using reformatted sentiment datasets and demographic-specific evaluation sets.

By seamlessly integrating CRM into existing RLHF pipelines, our work offers a practical and scalable solution to enhance the fairness, reliability, and overall performance of LLMs. Ultimately, this project aims to pave the way for more robust AI systems that can faithfully align with human preferences without falling prey to reward hacking.

# Progress made so far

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