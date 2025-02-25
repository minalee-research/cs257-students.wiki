**PLEASE DO NOT MODIFY THIS PAGE!**

`#Interpretability`

Aditya Singh

# Abstract

_(~3–5 sentences, max 150 words)_

Sparse autoencoder (SAE) circuits have emerged as a promising tool for understanding language model behavior. These are circuits where the components (called latents) correspond to human-interpretable features (ideally) and hence offer an improvement over traditional circuit analysis units such as neurons or attention heads, which can be difficult to interpret. The goal of this project is to better understand the basic science of SAE circuits -- how do different nodes in an SAE circuit relate to each other? In particular, there are three kinds of relationships in a circuit: latent-to-latent, latent-to-token, and latent-to-logit. Initial findings show that latent-to-latent and latent-to-token relationships are extremely sparse, while latent-to-logit relationships are substantially less sparse. We have also found that the plurality of significant latent-to-latent relationships occur when the latents share the same token position, followed by pairs of bigram latents (token positions differ by 1), and only in exceedingly rare cases do the token positions differ by more than 1.

# What this project is about

(First paragraph is some background needed to state the task of the project, plz skip if you are familiar with its contents)

Large language models are reaching human-level performance in many different areas, yet their inner working often remain opaque. The field of interpretability aims to better understand how large language models work. Prior interpretability work used units such as neurons or attention heads as the basic building blocks of reasoning about language model behavior. However, such units can be difficult to interpret, since they may respond to several different features in the data. On the other hand, sparse autoencoders (SAEs) have emerged as a technique to reconstruct a model's activations into a more interpretable "dictionary" of features. The SAE activations are called latents. The hope is then that each latent corresponds to exactly one human-interpretable feature (for example, a particular subject matter or grammatical structure). Over ~the past year, an attempt has been made to use SAE latents as the basic units of reasoning about language model behavior, since by construction they tend to be more interpretable. By an SAE circuit, we mean any arrangement of latents that seem to come together in a meaningful way to help the LLM perform a task.

That said, the basic science of SAE circuits is not entirely clear. The task of this project is to better understand three types of relationships within an SAE circuit:
   -- Latent‐to‐Latent: How latents in earlier layers influence latents in later layers.
   -- Latent‐to‐Token: How input tokens affect latents.
   -- Latent‐to‐Logit: How each latent ultimately affects the model’s predicted vocabulary logits.

By understand, we mean general observations about the typical features of the three relationships, as well as in-depth case studies of relationships that can help explain the SAE circuit better.

The main technique we use is attribution patching. Attribution patching is an inexpensive way to measure the effect of earlier nodes on later nodes (made more precise in experiments) using only a single forward and single backward pass through the model. So far, all analysis has been made on the example input "The Eiffel Tower is in Paris". Attribution patching as a first step is a useful heuristic in that it gives a signal for all significant relationships in the SAE circuit, which can help guide further investigation like manually inspecting certain latent-to-latent relationships.
_(~300 words; guideline, not a hard limit--adjust as necessary)_

# Progress made so far
So far, we have built an efficient implementation for computing attributions (attribution patching) between all nodes in the SAE circuit (built off of https://arena-chapter1-transformer-interp.streamlit.app/[1.3.2]_Interpretability_with_SAEs). The implementation is geared towards the efficient computation and storage of sparse Jacobians. This basic tooling means that all that remains is to conduct analysis -- we can compute attributions between any SAE latents on any input example with this tooling.

After computing attributions on the example prompt of "The Eiffel Tower is in Paris," we have made initial plots of latent-to-latent, latent-to-logit, and latent-to-token relationships. These plots are the foundations of some of the high-level findings made so far on the sparsity of attributions and token positions of significant latent-to-latent relationships (as described in abstract).

As a second step, we have analyzed six case-studies of particularly interesting latent-to-latent relationships (namely, latent pairs that do NOT share the same token position).  Most of these relationships are "bigram relationships", in that the later latent's token position is exactly one greater than the earlier latent's token position. This analysis involves looking at the autointerp (LLM-generated) explanations of each of the latents, as well as their max activating examples via Neuronpedia dashboards. The findings here are mixed, where for some pairs the autointerp baseline supports the bigram 
relationship, while for others the bigram relationship comes across as surprising.

## Approach
Activation patching is an existing interpretability technique for identifying which model activations are most important for determining model behavior between two similar prompts that differ in a key detail (https://www.neelnanda.io/mechanistic-interpretability/attribution-patching). Given a clean prompt $x$

_(~300 words, with subsections as needed; guideline, not a hard limit--adjust as necessary)_

This section details your approach to the problem.

* **Main approach:** Clearly describe the techniques and models you are using. Include key equations, figures, or diagrams if helpful (though time-consuming figures can be deferred to the final report).
* **Baselines:** Describe the baselines you are using for comparison. If it is a standard/common/well-established approach, you may reference existing work instead of providing extensive details.
* **Novelty:** If any part of your approach is original, explicitly highlight what is new and how it differs from prior work. Provide proper citations for models or techniques that are not yours.

## Experiments

All experiments so far have been done with two pretrained SAEs for the first and third layer residual streams of GPT-2 small. 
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