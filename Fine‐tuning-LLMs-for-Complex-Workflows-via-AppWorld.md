#application, #task, #tool-calling

Preston Thiele

# Abstract

Large language models (LLMs) hold promise for automating complex, real-world tasks via programmatic APIs. In my project I evaluate how well the Llama-3.1-8B-Instruct model performs on the AppWorld benchmark which simulates real applications and provides a dataset consisting of tasks and unit tests for evaluation of model performance. I utilize a ReACT (Reasoning and Action) agent framework and explore how LoRA (Low-Rank Adaptation) fine-tuning on the AppWorld API documentation and distillation on output from a larger Llama-3.1-70B-Instruct model improves agent performance on the AppWorld benchmarks. Further, I experiment with various zero, one, and few-shot prompting techniques on the base Llama model to explore how they impact performance. Preliminary findings suggest that prompting techniques alone are insufficient for consistent success on complex tasks. However, both fine-tuning on AppWorld API documentation and distillation on the larger Llama model substantially improves model performance on tasks and reduce syntactic errors in the model's code output.

# What this project is about

The emergence of LLMs has led to people to begin to explore the ways that they can solve tasks via an “agent” framework. Some of these frameworks, such as OpenAI’s Operator, rely on automating browser automation similar to how a human would. Other frameworks involve giving these agents access to tools, functions, or APIs to interact over the internet. I am interested in exploring how LLMs can better utilize the vast number of APIs that currently exist. I believe this approach has latency, determinism, and simplicity advantages when compared to browser automation.\
\
My project takes advantage of the AppWorld task dataset. AppWorld provides APIs for simulated applications such as Venmo, Amazon, and Spotify. AppWorld also provides a dataset of tasks that come with unit tests to verify the agent successfully completed a given task by verifying against a mock database. Many current LLMs are proficient at answering questions or generating text but struggle to achieve a real-world goal (e.g., sending Venmo payment requests, gathering data from Spotify, etc.). By enabling the model to retrieve relevant API documentation and incrementally make progress towards a task, the agents are able to more accurately perform complex workflows. In this milestone I first develop a ReACT agent framework that allows an agent to generate code, view its output, and iteratively make progress towards a goal. I work with the Llama-3.1-8B-Instruct to see how different fine-tuning and prompting methods improve performance of the model. \
\
Experiments:\
1.     Zero-Shot Llama-3.1-8B-Instruct\
2.     One-Shot Llama-3.1-8B-Instruct\
3.     Few-Shot Llama-3.1-8B-Instruct\
4.     Llama-3.1-8B-Instruct (LoRA) Fine-Tuned on AppWorld API Documentation Dataset\
5.     Llama-3.1-8B-Instruct (LoRA) Fine-Tuned on Llama-3.3-70B-Instruct Task Outputs\
\
These models will be evaluated via the AppWorld environment to see how well they handle multi-step reasoning and tool usage. Outside of task completion/failure, I record statistics such as iterations to complete task, execution time, and code error occurrences.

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