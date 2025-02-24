#application

Siya Kalra, Dhirpal Shah, Anika Bansal

# Abstract

With more people turning to online forums like Reddit’s r/AskDocs for medical advice, it is crucial to understand whether AI can provide useful preliminary health assessments. This project explores the effectiveness of Natural Language Processing in identifying potential medical conditions from user-generated posts. We scraped and processed AskDocs data and are using a fine-tuned language model to generate two types of responses: a list of possible diagnoses with test recommendations and a Reddit-style physician reply. To evaluate accuracy, we compare these AI-generated responses to actual top-voted physician comments using a similarity metric. Our goal is to determine how well AI aligns with expert medical opinions and whether it can be a reliable tool for preliminary guidance. While our work is ongoing, early results will help assess the feasibility of AI-assisted symptom analysis, particularly for those with limited access to healthcare.

# What This Project Is About

Many people seek medical advice online before consulting a doctor, often turning to forums like Reddit’s r/AskDocs, where verified physicians respond to health-related questions. Our project explores whether Natural Language Processing (NLP) can help analyze these discussions and generate responses that align with expert medical opinions. Specifically, we aim to determine if a fine-tuned language model (LLM) can provide reliable preliminary diagnoses and recommendations based on user-generated symptom descriptions.

To achieve this, we scraped and processed posts from r/AskDocs, focusing only on those with at least one verified physician response. We designed two AI-generated responses using prompt engineering: one that lists possible diagnoses and recommended tests, and another that mimics a Reddit-style physician reply. We then compare these AI-generated responses to the top physician comment on each post using a similarity metric, helping us assess how closely the model’s recommendations align with real medical advice.

Our methodology involves leveraging the TogetherAI API to prompt an LLM (Llama 3.3-70B Instruct-Turbo) with user posts describing symptoms. The first prompt instructs the model to generate a list of potential diagnoses with justifications and recommended tests. The second prompt asks the model to write a response in the style of a verified physician on Reddit. We then use text similarity metrics, such as cosine similarity, BLEU score, and ROUCE score, to compare these responses to the top physician comment, providing insight into the AI’s ability to produce medically relevant and human-like answers.

By evaluating AI’s effectiveness in this context, we aim to understand whether NLP can play a role in improving healthcare accessibility, especially for those with limited access to professional medical advice. While our project is ongoing, this research contributes to discussions on AI’s reliability in medical contexts and the challenges of extracting meaningful insights from unstructured online discussions.

# Progress made so far

A significant portion of our project was dedicated to data collection and preprocessing, which proved to be more time-consuming than anticipated. The r/AskDocs dataset was originally in an unusable JSON format, requiring extensive parsing and restructuring before we could use it for analysis. Given these challenges, we also explored an alternative Hugging Face dataset designed specifically for fine-tuning medical advice models. While this dataset provided a potential backup, we ultimately succeeded in properly formatting the r/AskDocs dataset, allowing us to move forward with our original approach.

With the data in a usable state, we implemented and fine-tuned our prompt engineering process. We designed two AI-generated response formats—one listing possible diagnoses with recommended tests and another mimicking a physician’s Reddit reply. To evaluate these responses, we tested four similarity metrics that compares AI-generated answers to actual physician comments, helping us assess alignment with expert medical advice. The four metrics we have tested include cosine similarity, Jaccard similarity, BLEU score, and ROUGE score.

Currently, we have successfully run our model on 100 r/AskDocs posts, and the system is producing meaningful outputs. A preliminary chart displaying the four similarity metrics is displayed below.

![WhatsApp Image 2025-02-24 at 12 11 13_9ad26468](https://github.com/user-attachments/assets/ceaa8d22-8b99-481d-a9ae-d8a36b90942b)

## Approach
(~300 words, with subsections as needed; guideline, not a hard limit--adjust as necessary)

This section details your approach to the problem.

Main approach: Clearly describe the techniques and models you are using. Include key equations, figures, or diagrams if helpful (though time-consuming figures can be deferred to the final report).
Baselines: Describe the baselines you are using for comparison. If it is a standard/common/well-established approach, you may reference existing work instead of providing extensive details.
Novelty: If any part of your approach is original, explicitly highlight what is new and how it differs from prior work. Provide proper citations for models or techniques that are not yours.

## Experiments
(~300–800 words, with subsections as needed; guideline, not a hard limit--adjust as necessary)

Your experiments should cover the following:

Data
Describe the dataset(s) you are using.
Provide references and explain why the dataset is appropriate for your task.
Clearly describe the task associated with the dataset.
Evaluation method
Define the evaluation metric(s) you are using.
Provide any necessary details to understand your evaluation.
Experimental details
Explain how you ran your experiments, including model configurations, hyperparameters, training setup, and hardware specifications if relevant.
Results
Report quantitative or qualitative results collected so far.
Use tables or plots to compare different results and baselines.
If your results are preliminary, discuss what you expect to improve or refine.

## Remaining Tasks

In the next one to two weeks, our primary focus will be scaling up our analysis to a larger dataset. While we have tested our model on 100 r/AskDocs posts, we plan to expand this to 1,000 posts to ensure more robust and reliable evaluation. This will require additional computational resources and further optimization of our data pipeline to handle a larger volume efficiently.

We will also refine our similarity metric to improve the accuracy of our AI vs. physician response comparisons. Currently, our metric provides a useful quantitative measure, but we plan to explore additional text similarity techniques and qualitative assessments to ensure that AI-generated responses are not just statistically similar but also contextually appropriate and medically relevant.

Additionally, we aim to conduct manual evaluations where we review a subset of AI-generated responses to identify patterns of errors, potential hallucinations, and areas for improvement. This will help us assess how well the model balances accuracy, readability, and adherence to expert medical advice.

For our final presentation and report, we will focus on synthesizing key findings, visualizing results, and discussing the practical implications of our study. We plan to include case studies showcasing instances where the AI performed well and where it failed, along with recommendations for future improvements.

By the end of this phase, we expect to have a fully developed evaluation framework, comprehensive analysis of AI-generated medical responses, and well-documented insights into whether NLP models can reliably assist in preliminary health assessments.