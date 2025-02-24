#application

Siya Kalra, Dhirpal Shah, Anika Bansal

# Abstract

With more people turning to online forums like Reddit’s r/AskDocs for medical advice, it is crucial to understand whether AI can provide useful preliminary health assessments. This project explores the effectiveness of Natural Language Processing in identifying potential medical conditions from user-generated posts. We scraped and processed AskDocs data and are using a fine-tuned language model to generate two types of responses: a list of possible diagnoses with test recommendations and a Reddit-style physician reply. To evaluate accuracy, we compare these AI-generated responses to actual top-voted physician comments using a similarity metric. Our goal is to determine how well AI aligns with expert medical opinions and whether it can be a reliable tool for preliminary guidance. While our work is ongoing, early results will help assess the feasibility of AI-assisted symptom analysis, particularly for those with limited access to healthcare.

# What This Project Is About

Many people seek medical advice online before consulting a doctor, often turning to forums like Reddit’s r/AskDocs, where verified physicians respond to health-related questions. Our project explores whether Natural Language Processing (NLP) can help analyze these discussions and generate responses that align with expert medical opinions. Specifically, we aim to determine if a fine-tuned language model (LLM) can provide reliable preliminary diagnoses and recommendations based on user-generated symptom descriptions.

To achieve this, we scraped and processed posts from r/AskDocs, focusing only on those with at least one verified physician response. We designed two AI-generated responses using prompt engineering: one that lists possible diagnoses and recommended tests, and another that mimics a Reddit-style physician reply. We then compare these AI-generated responses to the top physician comment on each post using a similarity metric, helping us assess how closely the model’s recommendations align with real medical advice.

Our methodology involves leveraging the TogetherAI API to prompt an LLM (Llama 3.3-70B Instruct-Turbo) with user posts describing symptoms. The first prompt instructs the model to generate a list of potential diagnoses with justifications and recommended tests. The second prompt asks the model to write a response in the style of a verified physician on Reddit. We then use text similarity metrics, such as cosine similarity, BLEU score, and ROUGE score, to compare these responses to the top physician comment, providing insight into the AI’s ability to produce medically relevant and human-like answers.

By evaluating AI’s effectiveness in this context, we aim to understand whether NLP can play a role in improving healthcare accessibility, especially for those with limited access to professional medical advice. While our project is ongoing, this research contributes to discussions on AI’s reliability in medical contexts and the challenges of extracting meaningful insights from unstructured online discussions.

# Progress made so far

Since our original proposal, we have made significant progress in data collection, preprocessing, prompt engineering, and evaluation metric development. Our work has focused on building an AI system capable of analyzing discussions from r/AskDocs to generate medically relevant responses. Below, we outline our approach and the experiments conducted so far.

## Approach

For our project, we designed two AI-generated response formats. The first, a diagnosis-based prompt, asks the model to list possible medical conditions based on symptoms and suggest diagnostic tests. The second, a Reddit-style physician reply, generates responses that mimic how a verified physician would reply to a post on the platform. These responses were generated using TogetherAI’s API, leveraging the Llama-3.3-70B-Instruct-Turbo model.

To assess AI-generated responses, we established a baseline comparison against real physician comments. Specifically, we only analyzed posts where a verified physician responded, selecting the top physician comment as our baseline. This allows us to measure how well our AI-generated responses align with expert medical advice.

Our project is novel in its application of AI-driven medical response generation within a real-world social media context. While prior research has examined NLP models for processing structured medical texts, our work extends this by exploring AI’s effectiveness in informal, user-generated discussions. Unlike traditional medical chatbots, which rely on controlled inputs, our model must adapt to diverse phrasing, incomplete symptom descriptions, and varying levels of medical literacy among Reddit users. This makes our study particularly valuable in assessing whether AI can serve as a scalable and accessible tool for preliminary health guidance in online forums.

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