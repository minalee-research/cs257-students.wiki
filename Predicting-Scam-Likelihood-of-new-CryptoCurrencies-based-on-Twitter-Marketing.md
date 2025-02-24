`#tag1`, `#tag2`, ... _(Add relevant tags to categorize your project.)_

Alex Fan, Alex Williams, Charlie Carvajal

# Abstract

_(~3–5 sentences, max 150 words)_

Your abstract should:

* Motivate the problem (Why is this problem important?)
* Describe your goals (What are you trying to achieve?)
* Highlight key findings (What have you discovered so far?)

Since your project is still in progress, it’s fine if your findings are incomplete. However, try to frame your work in a concise, high-level, and convincing way.

The cryptocurrency sphere is a rapidly developing sub-sector of finance. The quantity of individual traders who invest in cryptocurrencies world-wide have skyrocketed, leveraging crypto's more democratized and decentralized characteristics to break into finance. However, the crypto currency sphere has increasingly seen bad actors enter the space, introducing rug-pulls, scams, and pump-and-dump coins. When millions of dollars of equity can be gained and lost by these bad actors, we strove to find a way to differentiate these scam coins from legitimate cryptocurrencies by looking purely at their marketing. Twitter has risen as the nexus of cryptocurrency discourse, where new coins and events are marketed, debated, and shared. We have built a NLP model that uses the pre-trained embeddings from BERTweet and a transformer-based architecture to classify different crypto-tweets as coming from a scam or a legitimate coin. At present, we've achieved a 97% test accuracy and up to 99% f1-score on zero-shot data. We've tested our model with masked coin name data and non-masked coin name data towards similar effects. We are currently testing this against a control classifier using an architecture of a single MLP structure. Additionally, we will conduct ablation tests to determine which tokens most heavily correlate with "scam-ness"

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