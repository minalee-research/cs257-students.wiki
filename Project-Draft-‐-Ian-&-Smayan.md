# Investigating Lexical and Syntactic Complexity in Language Models via Activation Patching 

`#Mechanistic Interpretability`, `#LLMs`

Smayan Khanna, Ian Zhang

# Abstract

_(~3–5 sentences, max 150 words)_

Your abstract should:

* Motivate the problem (Why is this problem important?)
* Describe your goals (What are you trying to achieve?)
* Highlight key findings (What have you discovered so far?)

Since your project is still in progress, it’s fine if your findings are incomplete. However, try to frame your work in a concise, high-level, and convincing way.

# What this project is about

_(~300 words; guideline, not a hard limit--adjust as necessary)_

Provide a clear, self-contained explanation of your project. While you can reuse parts of your project proposal (e.g., goal, task, data, methods, etc.), ensure the content is understandable by a broader audience.

* Explain the motivation for your project.
* Clearly define the task and scope.
* Outline the data and methodology at a high level.

Ideally, anyone in this class—or even those with limited exposure to NLP, outside of this class—would be able to understand your work.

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

Experiment 1 (Patching different layers):

Patching baby prompt with cache from the adult pass.

Topic 1: Politics

![image](https://github.com/user-attachments/assets/8b7479a4-7d41-4897-bb57-d246ab031a63)

![image](https://github.com/user-attachments/assets/3aeac720-13cf-4d84-9dde-c070e49b7a00)

![image](https://github.com/user-attachments/assets/3094ee2b-db82-4f50-a4b6-4a84acede02e)

![image](https://github.com/user-attachments/assets/6752c74d-add5-4e40-8867-d9e9fb9bbf9d)

Topic 2: Simple sentences

![image](https://github.com/user-attachments/assets/25124cd0-6404-4245-b822-f6251af4b5e6)

![image](https://github.com/user-attachments/assets/10ad1bb8-ad4a-40ac-a9aa-a1ac7aa216f7)

![image](https://github.com/user-attachments/assets/bce1336a-1f0d-40d8-b65a-930877b51817)

![image](https://github.com/user-attachments/assets/8c107419-545a-400a-9b55-b96d27e34f99)

Topic 3: Science

![image](https://github.com/user-attachments/assets/5f10f01a-2663-48ce-9245-791d946434a2)

![image](https://github.com/user-attachments/assets/d4a9196b-0337-48f0-b3aa-f6452250aeb2)

![image](https://github.com/user-attachments/assets/b57583df-5a8d-412b-8765-c3d0dd602821)

![image](https://github.com/user-attachments/assets/cbe23244-a2f4-42c1-a7f0-499ef624e187)


Experiment 2: Vector Addition Patching

The results for Baby-to-Adult patching are shown below. Each row denotes the layer being patched. The first column denotes TTR (Type-Token Ratio), and the second column denotes MTLD (Measure of Textual Lexical Diversity). The upper chart shows the unpatched baseline, and the lower chart shows the patched experimental results.

<img width="467" alt="image" src="https://github.com/user-attachments/assets/c00dd9df-99c6-47a9-94da-36018b361f9e" />

In the chart below, we can see that the lexical richness measures of the unpatched baseline baby prompts (orange) are usually lower than our patched outputs (blue). We can also see that patching in the first few layers has relatively little impact upon the lexical richness of output generated. Patching in layers 4-6 began to have a noticeable effect upon the output richness, but the largest differences were noticed in the latest layers, of 10-12. 

<img width="475" alt="image" src="https://github.com/user-attachments/assets/a82e81f8-5fec-45eb-aa22-eb9611b3773c" />

We then do the same thing, patching prompts starting with [Adult], and attempting to lower lexical richness of generation by subtracting the calculated vector during each forward pass. The results of Adult-to-Baby patching are shown below. Across our relatively small sample set (of 40 prompts), our TTL of patched generations is overall lower than the TTL of unpatched generations, showing that our “backwards” patching likely had some effect in decreasing the complexity of output.

<img width="380" alt="image" src="https://github.com/user-attachments/assets/88268587-8335-414f-8674-2b514d7a7e77" />

However overall, our results are not as distinctive as our results from the Baby-to-Adult patching. Although on average, TTR and MTLD decreased, there are certain layers in which the TTR and MTLD of generated output actually increased after patching. This might be because of our relatively small number of prompts, along with the random choice of prompts to begin with. Patching the central layers (3-6) with the Adult-to-Baby vector resulted in significantly lower TTR and MTLD. Patching earlier layers did not have much of an effect on either TTR or MTLD, and in some cases even increased these measures. Finally, patching later layers had a mixed effect: TTR slightly increased, whereas MTLD decreased with the addition of the Adult-to-Baby vector.

<img width="481" alt="image" src="https://github.com/user-attachments/assets/65ab0e62-e2e7-4951-a01d-91b30b1b31b9" />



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