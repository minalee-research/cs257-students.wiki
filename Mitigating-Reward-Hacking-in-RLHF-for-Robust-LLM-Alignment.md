`#LLM` `#RLHF` `#Reward Hacking` `#Spurious Correlation`

Zerui Xu, Zhaorun Chen

# Abstract

Recent advances in large language models (LLMs) have demonstrated significant progress in performing complex tasks. While Reinforcement Learning from Human Feedback (RLHF) has proven effective in aligning LLMs with human preferences, it remains susceptible to spurious correlations in reward modeling. Consequently, this approach often introduces biases—such as length bias, sycophancy, conceptual bias, and discrimination—that hinder the model’s ability to capture true causal relationships. To address this issue, we propose a novel causal reward modeling approach that integrates causal inference to mitigate these spurious correlations. Our method enforces counterfactual invariance, ensuring that reward predictions remain consistent when irrelevant variables are altered. Through experiments on both synthetic and real-world datasets, we demonstrate that our approach effectively mitigates various types of spurious correlations, resulting in a more reliable and fair alignment of LLMs with human preferences. As a drop-in enhancement to the existing RLHF workflow, our causal reward modeling offers a practical means to improve the trustworthiness and fairness of LLM finetuning.

# What this project is about

This project addresses a critical challenge in aligning large language models (LLMs) with human values: reward hacking in Reinforcement Learning from Human Feedback (RLHF). In current RLHF systems, reward models—designed to capture human preferences—often get tricked by false correlations. These unintended shortcuts lead to biases such as sycophancy (overly agreeable responses), length bias (favoring longer outputs), concept bias, and even discrimination. Such biases not only degrade model performance but also undermine trust in real-world applications.

To address this issue, we introduce a simple but effective approach by leveraging causal inference to develop a novel Causal Reward Modeling (CRM) framework. The central idea is to enforce counterfactual invariance in the reward model so that its predictions remain stable even when irrelevant features (e.g., response length or flattering language) vary. This is achieved by integrating Maximum Mean Discrepancy (MMD) regularization into the training objective, effectively penalizing differences in reward predictions across different conditions. The result is a reward model that focuses on true causal relationships, reducing the tendency of models to exploit spurious correlations.

To validate our method, we evaluate using both synthetic and real-world datasets. Specifically, we test against: 
* **_Sycophantic bias_** using semi-synthetic prompts designed to induce agreement-related shortcuts. 
* **_Length bias_** with datasets like AlpacaEval to assess whether our model can avoid favoring verbosity. 
* **_Concept bias_** and **_discrimination bias_** using reformatted sentiment datasets and demographic-specific evaluation sets.

By seamlessly integrating CRM into existing RLHF pipelines, our work offers a practical and scalable solution to enhance the fairness, reliability, and overall performance of LLMs. Ultimately, this project aims to pave the way for more robust AI systems that can faithfully align with human preferences without falling prey to reward hacking.

# Progress made so far

Since the original proposal, we have successfully integrated causal inference into the RLHF pipeline by developing a Causal Reward Modeling (CRM) framework. Our approach centers on enforcing counterfactual invariance in the reward model using Maximum Mean Discrepancy (MMD) regularization. This regularizer penalizes variations in reward predictions when irrelevant features—such as response length or overly agreeable language—change, ensuring the model focuses on true causal relationships rather than false associations.

## Approach

### Main approach

We modified the standard RLHF reward model and propose causal reward modeling (CRM) which incorporats an MMD-based loss term into its training objective. This term minimizes the discrepancy between reward predictions across different bins of spurious factors, effectively reducing biases like sycophancy, length bias, concept bias, and discrimination.

Specifically, CRM leverages a causal diagram and represents the spurious factor as $Z$ (e.g., response length). The key insight is to enforce counterfactual invariance by making the learned reward model’s latent representation $f(T)$ independent of $Z$.

In practice, $T$ can be decomposed into the following three components, i.e., $T^{Z,\perp}$, $T^{Z\wedge L}$, and $T^{L,\perp}$ based on their causal relationships with $Z$ and the preference label $L$. Since $T^{L,\perp}$ does not causally affect $L$ and is independent of $Z$, the model must learn from these invariant features such that we can mitigate spurious correlations.

Therefore, we propose to employ Maximum Mean Discrepancy (MMD) to ensure distributional invariance across different values (or bins) of $Z$. Concretely, MMD measures the difference between distributions $P$ and $Q$:

$$
MMD(P, Q, H_k) = sup_{f ∈ F} (E_{x∼P} [f(x)] - E_{y∼Q} [f(y)])^2
$$

By penalizing discrepancies in reward predictions across bins of $Z$, the model is guided toward an invariant representation. The overall objective combines a Bradley–Terry–type reward loss with the MMD penalty:

$$
-E_{(x,y_w,y_l)∼D}[log\sigma(r_\phi(x,y_w)-r_\phi(x,y_l))]+\lambda\sum_{m,m'\in[M]}MMD(p_m(r(x,y)),p'_m(r(x, y)))
$$

where $\sigma(x) = 1 / (1 + e^{-x})$ and $p_m$ is the conditional distribution of $r(x,y)$ within the $m$-th bin of $Z$. This framework enforces counterfactual invariance, reducing biases caused by spurious factors.

We evaluated this method for RLHF reward modeling on three bias-related tasks. Experiments on both synthetic and real-world datasets validate that CRM significantly reduces these biases while preserving overall model performance.

### Baselines

For comparison, we use the vanilla RLHF reward model that lacks any causal regularization. Our experimental results indicate that both unconditional and conditional variants of CRM outperform the baseline in mitigating reward hacking. For instance, our tests on semi-synthetic sycophantic prompts, AlpacaEval for length bias, and reformatted sentiment datasets for concept and discrimination biases consistently show lower bias metrics and improved alignment with human preferences.

### Novelty

The originality of our work lies in directly addressing spurious correlations through causal regularization—a strategy not commonly applied in RLHF. By enforcing counterfactual invariance, our approach focuses the reward model on true causal relationships, leading to more reliable and fair model alignment. This innovative integration of causal inference into reward modeling paves the way for creating AI systems that align more faithfully with human values.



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

Over the next one to two weeks, our focus will be on finalizing the presentation and analysis of our experimental results as described in the paper. We will refine our evaluation of the CRM framework by consolidating the findings from our experiments on both synthetic and real-world datasets. In particular, we plan to:

* Finalize the analysis of sycophantic bias using our semi-synthetic prompts to clearly demonstrate how CRM reduces the tendency toward overly agreeable responses.

* Consolidate the results from our length bias experiments with the AlpacaEval dataset, ensuring that the impact of the MMD-based regularization on mitigating verbosity is clearly quantified.

* Refine the presentation of our results on concept bias and discrimination bias obtained from reformatted sentiment and demographic-specific evaluation sets, highlighting the improved alignment with human preferences.

* Polish the key visualizations and tables (e.g., performance curves and bias metrics) to clearly illustrate how the integration of causal inference via counterfactual invariance enhances the overall reliability and fairness of the reward model.

These tasks will help ensure that our final report and presentation effectively capture the progress made and the impact of our causal reward modeling approach in mitigating reward hacking in RLHF.

(The content is based on Stanford CS224N’s Custom Final Project.)