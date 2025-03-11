#application, #task, #tool-calling

Preston Thiele

[Github Repo](https://github.com/preston-thiele/NLP-Final-Project)

# Abstract

Large language models (LLMs) hold promise for automating complex, real-world tasks via programmatic APIs. In my project I evaluate how well the Llama-3.1-8B-Instruct model performs on the AppWorld benchmark which simulates real applications and provides a benchmark consisting of tasks along with unit tests for evaluation of model performance. I utilize a ReAct (Reasoning and Action) agent framework and explore how LoRA (Low-Rank Adaptation) fine-tuning on a dataset of outputs from a larger Llama-3.1-70B-Instruct model improves agent performance on the AppWorld benchmark. Further, I experiment with zero and one-shot prompting techniques on the base Llama model to explore how they impact performance. My findings suggest that prompting techniques alone provide insignificant performance increase on AppWorld tasks. However, fine-tuning on synthetic data distilled from the larger Llama mode substantially improves model performance on tasks, reducing syntactic errors and hallucinations in the model's code outputs.

# What this project is about

The emergence of LLMs has led to the exploration of ways that tasks can be solved via “agentic” frameworks. Some of these frameworks, such as OpenAI’s Operator and Anthropic's Computer Use, rely on automating browser interactions. They provide LLMs the ability to click through interfaces and webpages similar to how a human would. Other frameworks involve giving these agents access to tools, functions, or APIs, allowing them to interact with tools programmatically. I am interested in exploring how LLMs can better utilize the vast number of APIs that currently exist. I believe this approach has latency, determinism, and simplicity advantages when compared to the browser automation approach.\
\
![overview-engine-benchmark](https://github.com/user-attachments/assets/a23aac3d-3f8c-4ff4-966c-9dc778d9d44a)
\
My project takes utilizes the [AppWorld](appworld.dev) environment and benchmarks. AppWorld provides simulates APIs for real-world applications such as Venmo, Amazon, and Spotify. AppWorld also provides sets of tasks that require the agent to interact with the various AppWorld apps. Here is an example of a task in AppWorld: _I am going for a half-hour walk without internet. Play a playlist from my Spotify library that already has enough downloaded songs for it, so I do not have to repeat_. Each task comes with unit tests to check whether the task was successfully completed by verifying against a mock database. LLMs currently excel in areas such as text summarization and translation but struggle when applied to more practical real-world tasks (sending Venmo payment requests, gathering data from Spotify, sending emails, etc.). By enabling an AI agent to retrieve relevant API documentation and incrementally make progress towards a task, agents are able to more accurately perform complex workflows. In this project I first develop a ReACT agent framework that allows an agent to generate code, view its output, and iteratively make progress towards a goal. I work with the Llama-3.1-8B-Instruct to see how different fine-tuning and prompting methods improve performance of the model. \

Experiments:
1. Zero-Shot Llama-3.1-8B-Instruct
2. One-Shot Llama-3.1-8B-Instruct
4. One-Shot THUDM/agentlm-7b
5. Llama-3.1-8B-Instruct (LoRA) Fine-Tuned on Llama-3.3-70B-Instruct Task Outputs (Distilled Outputs)

I evaluate the performance of these selected models via the AppWorld environment to see how well they handle multi-step reasoning and API usage. Outside of task success/failure, I record statistics such as the number of iterations to complete a task, average number of tokens to complete a tasks, and the agent's perceived completeness of the task. 

# Progress

## Approach

**ReAct Agent Framework**\
Tasks in the AppWorld environment often require multiple API calls, error handling, and mid-task corrections. To address this complexity, I employ a ReACT (Reasoning and Action) workflow, where the model receives an initial prompt describing the available APIs and is instructed to respond in Python code. This code is executed in the AppWorld environment, and the resulting output is appended to the model’s context before the next iteration. This iterative loop continues until the model either completes the task or reaches a predefined maximum number of iterations. By letting the model observe and refine its own outputs, ReACT improves interpretability and reliability on multi-step tasks. In the AppWorld Leaderboard shown below the most successful framework varies by LLM. However, the ReAct GPT-4o model is currently the most successful model-framework combination.
<img width="1040" alt="Screenshot 2025-03-08 at 3 52 00 PM" src="https://github.com/user-attachments/assets/70308df3-d2a8-45b7-a7fa-7a025f706b00" />
\
**Prompt Engineering**\
I test two different prompting techniques on the Llama-3.1-8B-Instruct model to determine if prompting alone can improve task performance. Specifically, I test zero-shot and one-shot prompts. Both prompts provide the LLM with an overview of the AppWorld APIs available to the agent and what tools to call for more documentation. After experimentation, I ended up having to add more specific guidance to the model to mitigate errors such as the model not outputting Python code and generating the output of the code itself. Initially I had aimed to test a few-shot prompt as well. However, due to the amount of tool overview information required for the model to understand the AppWorld enviorment, I was unable to fit a few-shot prompt into the context window. \
\
**Fine-Tuning**\
In order to determine if the performance of a smaller model can be improved to the level of larger models I apply LoRA (Low-Rank Adaptation) fine-tuning. To preserve the validity of the benchmark, AppWorld tries to limit the amount of information available online about its benchmarks. Thus, there are no publicly available datasets of AppWorld task interactions. Further, as agent tool use is relatively novel, I was unable to find any comparable datasets online that I could use for fine-tuning. Thus, I chose to create my own dataset by distilling the outputs from the larger Llama-3.3-70B-Instruct model. From the successful task completions, I collect (task, iterations) pairs that demonstrate correct progression towards task task completion. Fine-tuning on this data appears to reduce syntactic errors and improve the smaller model’s ability to call APIs accurately. Importantly, all synthetic data is generated using the training and dev sets of AppWorld tasks, avoiding any overlap that could cause data leakage from the distilled task executions.\
\
**Baselines**\
For benchmarking, I evaluate the original Llama‑3.1‑8B‑Instruct with zero‑shot and one‑shot prompting. I also benchmark on the agentlm-7b model which is comparable in size and was instruction-tuned for agent tasks. Although AppWorld provides a leaderboard of frontier models, they contain many more parameters than the Llama‑3.1‑8B‑Instruct model, making comparisons with these models not very insightful. Nevertheless, the leaderboard results shows the difficulty of complex task solving for LLMs. Even the SOTA models achieve less than 50% success on the AppWorld tasks.

![Screenshot 2025-02-25 at 1 48 46 AM](https://github.com/user-attachments/assets/a4f05540-7bc4-4f57-afcc-f5b1bdafc96f)

## Experiments

### AppWorld Tasks
The AppWorld environment provides a benchmark for evaluating LLMs’ ability to use APIs to complete complex workflows. It contains 750 tasks across three difficulty levels that require agents to interact with simulated applications through API calls. Thus, these tasks are comparable to real-world scenarios that agents might be assigned such as sending emails, scheduling appointments, or transferring money. Each task in AppWorld has a specific goal and validation criteria that is checked by unit tests. It is reasonable to assume that success in AppWorld tasks translates to success in completing real-world tasks. This is because many of the AppWorld applications mimic apps like Amazon and Spotify that are found in the real world. I select a subset of 15 tasks from the test_normal task subset for my experimentation. I initially intended to use a larger set of tasks for my evaluation. However, I ran into compute and memory limitations when trying to evaluate on a larger set of tasks. The authors of the AppWorld paper noted that they spent approximately $10K on their experimentation! 

### Synthetic Data Generation
Since AppWorld does not provide a dataset for training but rather an evaluation environment, I had to develop my own synthetic dataset for fine-tuning. To do this I used the Together API with the Llama-3.3-70B-Instruct-Turbo model. I hypothesized the larger Llama model would be generate higher-quality examples that could be used to train the smaller model. It is worth noting that the Llama-3.3-70B with a similar ReAct framework only has a 20.8% completion rate on the AppWorld test_normal benchmark. Thus, I made sure to remove unsuccessful task iterations from my synthetic dataset. To generate the outputs I use the same ReAct setup as I do for evaluation with the hyperparameters shown below. Note that I set iterations to 20 for data generation rather than 10 to have more tokens in my dataset.    

The generation process works as follows:
1. For each AppWorld training and dev task, I prompt the Llama-3.3-70B with the task description
2. The model generates Python code to solve the task
3. The code is executed in the AppWorld environment
4. The execution output is captured and appended to the model's context
5. The process continues for multiple iterations until task completion or a maximum # of iterations reached
6. If the task is successfully executed, I append it to my dataset.

Hyperparameters:
- 20 iterations per task
- 512 tokens per iteration

### Fine-Tuning on Synthetic Data
Using the synthetic data, I implemented Parameter-Efficient Fine-Tuning (PEFT) with Low-Rank Adaptation (LoRA) on my Llama-3.1-8B-Instruct model. I chose this combination due to compute limitations and the relatively large size of my Llama model.\
 \
Fine-tuning configuration:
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
3. AgentLM-7B (one-shot)

The primary metric I use to evaluate model performance is task success rate. However, I also look at a variety of other factors including token usage and number of iterations. The zero-shot baseline experiments with Llama-3.1-8B-Instruct showed a success rate of 0% on the initial 15 tasks, highlighting the difficulty of these tasks without specific fine-tuning. This is not surprising when one considers both the performance of the larger SOTA models and the lack of examples in zero-shot prompting. This aligns with expectations as the AppWorld tasks require specialized knowledge of API interactions and complex reasoning that isn't captured in general instruction tuning.

### Fine-tuned Model Evaluations
The fine-tuned model (Llama-3.1-8B-Instruct with LoRA fine-tuning on synthetic data) and benchmark models were all tested on the same set of 15 AppWorld tasks from the test_normal task subset. As shown and discussed further below, the fine-tuned model shows a significant improvement over the zero-shot and few-shot baselines as well as the agentlm-7b model.

| Model | Success Rate | Completion Rate | Avg. Iterations (max 10) | Avg. Tokens per Task |
|-------|--------------|-----------------|-----------------|----------------------|
| Llama-3.1-8B-Instruct (zero-shot) | 0% | 0.067% | 10 | 4972.53 |
| Llama-3.1-8B-Instruct (one-shot) | 0.067% | 0.2% | 9.93 | 3397.4 |
| THUDM/agentlm-7b (one-shot)| 0% | 0% | 10 | 2151.73 |
| Llama-3.1-8B-Instruct Fine-Tuned (one-shot) | 0.2% | 0.4% | 9.53 | 4759.33 |

#### Success Rate

<img width="413" alt="image" src="https://github.com/user-attachments/assets/126e6009-29f2-4f89-b543-195477ac78af" />

#### Completion Rate

<img width="413" alt="image" src="https://github.com/user-attachments/assets/d5651ed2-f833-49dc-9ee5-697b92d2f7ae" />

#### Average Iterations per Task

<img width="439" alt="image" src="https://github.com/user-attachments/assets/6f4a892a-85ef-4978-ad8c-5140512d3d1d" />

#### Average Tokens per Task

<img width="314" alt="image" src="https://github.com/user-attachments/assets/d55157fe-0439-4f10-a6e1-d58c31fdda96" />


## Future Work

The remaining task I still need to complete is model evaluation on a large sets of tasks. I have generated code to build ReACT agents, evaluate agent performance on AppWorld tasks, generate synthetic data from Llama 70B outputs, and I have fine-tuned my model. Next, I need to evaluate both the benchmark models and my model on a larger set of tasks. I have avoided this until satisfaction with my fine-tune model, hyperparameters, and prompts. Thus, I will run my model evaluation code on relevant models and collect more detailed performance heuristics.

## References
@inproceedings{appworld-acl24,
  title={App{W}orld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents},
  author={Harsh Trivedi and Tushar Khot and Mareike Hartmann and Ruskin Manku and Vinty Dong and Edward Li and Shashank Gupta and Ashish Sabharwal and Niranjan Balasubramanian},
  booktitle={ACL},
  year={2024}
}

(The content is based on Stanford CS224N’s Custom Final Project.)