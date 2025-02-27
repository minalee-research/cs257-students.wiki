#application, #task, #tool-calling

Preston Thiele

# Abstract

Large language models (LLMs) hold promise for automating complex, real-world tasks via programmatic APIs. In my project I evaluate how well the Llama-3.1-8B-Instruct model performs on the AppWorld benchmark which simulates real applications and provides a dataset consisting of tasks and unit tests for evaluation of model performance. I utilize a ReACT (Reasoning and Action) agent framework and explore how LoRA (Low-Rank Adaptation) fine-tuning on distillation on output from a larger Llama-3.1-70B-Instruct model improves agent performance on the AppWorld benchmarks. Further, I experiment with various zero, one, and few-shot prompting techniques on the base Llama model to explore how they impact performance. Preliminary findings suggest that prompting techniques alone are provide moderate performance increases on complex tasks. However, fine-tuning on a synthetic data distilled on from larger Llama model substantially improves model performance on tasks, reducing syntactic errors and hallucinations in the model's code output.

# What this project is about

The emergence of LLMs has led to the exploration of ways that tasks can be solved via “agentic” frameworks. Some of these frameworks, such as OpenAI’s Operator, rely on automating browser automation similar to how a human would. Other frameworks involve giving these agents access to tools, functions, or APIs to interact over the internet. I am interested in exploring how LLMs can better utilize the vast number of APIs that currently exist. I believe this approach has latency, determinism, and simplicity advantages when compared to browser automation.\
\
My project takes advantage of the AppWorld task environment. AppWorld provides APIs for simulated applications such as Venmo, Amazon, and Spotify. AppWorld also provides a set of tasks that come with unit tests to verify the agent successfully completed a given task by verifying against a mock database. Many current LLMs are proficient at answering questions or generating text but struggle to achieve real-world goals (e.g., sending Venmo payment requests, gathering data from Spotify, etc.). By enabling the model to retrieve relevant API documentation and incrementally make progress towards a task, the agents are able to more accurately perform complex workflows. In this milestone I first develop a ReACT agent framework that allows an agent to generate code, view its output, and iteratively make progress towards a goal. I work with the Llama-3.1-8B-Instruct to see how different fine-tuning and prompting methods improve performance of the model. \
\
Experiments:\
1.     Zero-Shot Llama-3.1-8B-Instruct\
2.     One-Shot Llama-3.1-8B-Instruct\
4.     Few-Shot Llama-3.1-8B-Instruct\
5.     Llama-3.1-8B-Instruct (LoRA) Fine-Tuned on Llama-3.3-70B-Instruct Task Outputs (Distilled Outputs)\
\
These models will be evaluated via the AppWorld environment to see how well they handle multi-step reasoning and tool usage. Outside of task completion/failure, I record statistics such as iterations to complete task, execution time, and code error occurrences.

# Progress made so far

## Approach

**ReACT Agent Framework**\
Tasks in the AppWorld framework often require multiple API calls, error handling, and mid-task corrections. To address this complexity, I employ a ReACT (Reasoning and Action) workflow, where the model receives an initial prompt describing the available APIs and is instructed to respond in Python code. This code is executed in the AppWorld environment, and the resulting output is appended to the model’s context before the next iteration. This iterative loop continues until the model either solves the task or reaches a predefined maximum number of iterations. By letting the model observe and refine its own outputs, ReACT improves interpretability and reliability on multi-step tasks.\
\
**Prompt Engineering**\
I test various prompt creation techniques on the Llama‑3.1‑8B‑Instruct model to see if prompting alone can improve task performance. Specifically, I provide examples of simple tasks and demonstrate correct execution flows and chain-of-thought reasoning. However, when provided with examples in one and few shot prompting, the model aims to generate its own code output which leads it astray.\
\
**Fine-Tuning**\
To improve performance, I apply LoRA (Low-Rank Adaptation) fine-tuning using two data sources. I distill knowledge from a larger model—Llama‑70B—by generating solution transcripts for selected AppWorld tasks via the Together API. From the successful task completions, I collect (task, output) pairs that demonstrate correct multi-step reasoning. Fine-tuning on these transcripts appears to reduce syntactic errors and improve the smaller model’s ability to call APIs accurately. Notably, all final evaluations occur on an evaluation subset of AppWorld tasks, avoiding any overlap that could cause data leakage from the distilled task executions.\
\
**Baselines**\
For benchmarking, I evaluate the original Llama‑3.1‑8B‑Instruct with zero‑shot, one‑shot, and few‑shot prompting. Although AppWorld provides a leaderboard of frontier models, they contain many more parameters than my 8B model, making comparisons with these models not very insightful. Nevertheless, the leaderboard results confirm that even very large models struggle with many AppWorld tasks.

![Screenshot 2025-02-25 at 1 48 46 AM](https://github.com/user-attachments/assets/a4f05540-7bc4-4f57-afcc-f5b1bdafc96f)

## Experiments

### AppWorld Tasks
The AppWorld environment provides a benchmark for evaluating LLMs’ ability to use tools to complete complex workflows. It contains 750 tasks across three difficulty levels that require agents to interact with simulated applications through API calls. Thus, these tasks are comparable to real-world scenarios that agents might be assigned such as sending emails, scheduling appointments, or transferring money. Each task in AppWorld has a specific goal and validation criteria that is checked by unit tests. It is reasonable to assume that success in AppWorld tasks translates to success in completing real-world tasks. I selected a subset of 15 tasks as the evaluation set for my initial experimentation that comes from a variety of difficultly levels. This subset is relatively small due to the high average token generation (5000+) per task. After tuning hyperparameters listed below I move to evaluate my models on a larger set of tasks.\
### Synthetic Data Generation
Since AppWorld does not provide a dataset for training but rather an evaluation environment, I had to develop my own synthetic dataset for fine-tuning. To do this I used the Together API with the Llama-3.3-70B-Instruct-Turbo model. The larger Llama is able to generate high-quality examples that can be used to teach my smaller model. Thus, my smaller model distills the information from the larger model. Note that I generate synthetic data from the training tasks to avoid leakage to the evaluation dataset.\
\
The generation process works as follows:
1. For each AppWorld training task, I prompt Llama-3.3-70B with the task description
2. The model generates Python code to solve the task
3. The code is executed in the AppWorld environment
4. The execution output is captured
5. The process continues for multiple iterations until task completion or a maximum # of iterations reached
6. If the task is successfully executed, I append to my dataset.\
 
### Pre-training on Synthetic Data
Using the synthetic data, I implemented Parameter-Efficient Fine-Tuning (PEFT) with Low-Rank Adaptation (LoRA) on my Llama-3.1-8B-Instruct model. I chose this combination due to compute limitations and the relatively large size of my Llama model.\
 \
The pre-training configuration included:\
- GPU: gpu_1x_gh200
- LoRA rank: 16
- LoRA alpha: 32
- Learning rate: 2e-4
- Training epochs: 3
- Batch size: 4
 
### Benchmark Evaluations
For baseline evaluations, I tested several models on the AppWorld tasks:
1. Llama-3.1-8B-Instruct (zero-shot)
2. Llama-3.1-8B-Instruct (one-shot)
3. Llama-3.1-8B-Instruct (TBA)
3. Fireact-Llama-2-7B (TBA)
4. AgentLM-7B (TBA)

The primary metric I use to evaluate model performance is task completion percentage. However, I also look at a variety of other factors including token usage and number of iterations. The zero-shot baseline experiments with Llama-3.1-8B-Instruct showed a completion rate of 0% on the initial 15 tasks, highlighting the difficulty of these tasks without specific fine-tuning. This is not surprising compared with the leaderboard shown above. One-shot shows a significant advantage (53%) due to being able to see an example using the APIs provided by AppWorld. This aligns with expectations as the AppWorld tasks require specialized knowledge of API interactions and complex reasoning that isn't captured in general instruction tuning.

| Model | Completion Rate | Avg. Iterations | Avg. Tokens per Task |
|-------|----------------|-----------------|----------------------|
| Llama-3.1-8B-Instruct (zero-shot) | 0.0% | 10.0 | 5088.0 |
| Llama-3.1-8B-Instruct (one-shot) | 60.0% | 7.86 | 1989.5 |
| Llama-3.1-8B-Instruct (few-shot) | - | - | - |
| Fireact-Llama-2-7B | - | - | - |
| AgentLM-7B | - | - | - |

### Fine-tuned Model Evaluations
The fine-tuned model (Llama-3.1-8B-Instruct with LoRA fine-tuning on synthetic data) was initially evaluated on a variety AppWorld tasks. Preliminary results show a modest improvement over the zero-shot and few-shot baselines.\
Qualitative observations from the fine-tuned model:
- Knowledge of API endpoints
- Decreased hallucinations where the LLM acts as both the “User” and “Assistant”
- Less instances of calling API endpoints that do not exist
- Decreased hallucinations of code output.

I aim to test this fine-tuned model on a larger dataset. I am putting this off until the hyperparameters are tuned and benchmarks are evaluating on a larger task set to preserve compute resources.

## Remaining tasks

The remaining task I still need to complete is model evaluation on a large sets of tasks. I have generated code to build ReACT agents, evaluate agent performance on AppWorld tasks, generate synthetic data from Llama 70B outputs, and I have fine-tuned my model. Next, I need to evaluate both the benchmark models and my model on a larger set of tasks. I have avoided this until satisfaction with my fine-tune model, hyperparameters, and prompts. Thus, I will run my model evaluation code on relevant models and collect more detailed performance heuristics.

(The content is based on Stanford CS224N’s Custom Final Project.)