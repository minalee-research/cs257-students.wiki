`#Creativity`

Authors: Illia Voloshyn, Miles Brown

Mentor: Karen Zhou

# Abstract

The debate over whether large language models (LLMs) can truly exhibit creativity or merely reproduce information from their training data has significant implications for the creative industry. We evaluate LLM creativity across two key dimensions: novelty — the ability to generate unique concept combinations beyond model’s training data — and effectiveness — its capacity to express ideas clearly and meaningfully. Using DJ-Search and LLM-based evaluation algorithms, we quantify these aspects to establish benchmarks. Then, we apply prompting techniques to enhance creativity across both dimensions. In both methods, we have found that there is not a large difference between the AI generated responses and human written text. In DJ-Search, AI had slightly higher scores on average compared to humans with the opposite occurring in the LLM-based evaluation. As we moved into preliminary prompting, we also did not find there to be a significant change in the results of our creativity metrics.

# What this project is about

LLMs have seamlessly integrated into everyday life, transforming how we tackle everything from crafting routine emails to pushing the boundaries of creativity in fields such as story composition, where AI is now a powerful collaborator. However, studies indicate that current models underperform in creativity-related tasks compared to humans. This raises a key question:  Are current LLMs' creativity limitations primarily attributable to suboptimal prompting (and thus remediable through improved techniques), or do they stem from inherent deficiencies requiring more advanced models? Our project explores this question by operationalizing creativity along two key dimensions: novelty — the ability to generate unique concept combinations beyond model’s training data — and effectiveness — its capacity to express ideas clearly and meaningfully. Creativity is not merely the novelty of text or ideas within; it also requires relevance, depth, and the ability to evoke thought. 

This definition naturally allows us to capture the creativity using two existing methods: DJ-Search and LLM-based evaluation algorithms.The first, DJ-Search, assesses novelty by comparing an LLM’s outputs to a broad reference corpus, measuring how much of its generated text consists of new ideas rather than memorized content. However, this approach alone cannot prevent the model from generating original but nonsensical content. This is where the second method comes into play. The LLM-based evaluation assesses short stories using a set of questions inspired by the Torrance Test for Creative Thinking (TTCT), which measures four key dimensions of creativity: Fluency, Originality, Elaboration, and Flexibility. By combining these two methods, we can evaluate both the novelty and the meaningfulness of the LLM’s outputs. The results serve as a benchmark for an iterative prompting process, where we refine input strategies to enhance both novelty and effectiveness. This exploratory approach will help determine whether current LLM creativity limitations are primarily due to prompting inefficiencies or fundamental architectural constraints.


# Progress made so far


## Approach

Our second approach employs an LLM-based evaluation inspired by the TTCT. We evaluate creativity by querying Deepseek v3 with the Torrance Test questions, providing it with stories without revealing the authors. Attached below are all 28 of the questions that we ask:

For the first 20 stories, Deepseek will provide brief reasoning combined with a Yes/No answer, and for the remaining stories, it simply answers with a Yes/No without the reasoning to reduce the resource cost of this prompting. For all the questions, a “yes” indicates higher creativity, so we can get the total score to be the sum of the “yes” responses across all the questions. Given established research showing AI text is less creative than human text, we pair human and AI responses to the same prompts to verify if our results align with this trend and thus distinguishes creativity successfully. 

While both methods draw from established practices in the literature albeit with variations in questions and dataset, the novelty of our approach lies in the designing of prompts and the synergistic combination of metrics. We craft prompts specifically tailored to address weaknesses identified in both evaluation methods ensuring a more robust and comprehensive assessment. This then captures a more holistic and nuanced understanding of creativity that bridges gaps that exist when relying on just one metric.

## Experiments
The dataset for our LLM-based evaluation is drawn from gpt-writing-prompts, a collection of prompts accompanied by responses from both GPT-3.5 and human authors. To maintain consistency across our metrics and to allow prompting to play a more influential role, we preserved the original prompts and human-crafted responses, but changed the GPT-3.5 responses. Instead, we use stories generated by the Llama 3.2 3B model for the same prompts. This then created a balanced dataset of 150 stories–75 crafted by humans and 75 by Llama 3.2 3B–each pair crafted from the same 75 prompts. This symmetry ensures a fair and insightful comparison allowing us to explore the nuanced interplay between human creativity and AI-generated text. All of the stories were about 500 words in size.


## Remaining tasks

_(~100–300 words)_

* Outline the remaining work you plan to complete in the next one to two weeks.
* Prioritize tasks that are essential for your final presentation and report.
* If applicable, briefly mention any additional experiments, refinements, or analyses you intend to conduct.

(The content is based on Stanford CS224N’s Custom Final Project.)