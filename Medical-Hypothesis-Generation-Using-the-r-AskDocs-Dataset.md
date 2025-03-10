#MedicalNLP #LLMEvaluation #HealthcareAI #Finetuning

Yusen Wu, Xiaopeng Zhang, Chenghong Hu

## Abstract:
Health is an important issue, but it is also impractical to visit the doctor for any minor discomfort. Therefore, access to reliable preliminary medical guidance could be very beneficial and large language models (LLMs) have the potential to bridge this gap by generating medical hypotheses and offering general guidance based on symptom descriptions. In this project, we investigate the feasibility of using LLMs for this purpose by training LLaMa-70B-Instruct-Turbo on r/AskDocs posts and responses from Reddit and comparing the instruction-tuned responses with out-of-box and original responses. We use a combination of quantitative metrics and LLM-based evaluations to analyze the responses. Our results show that instruction-tuned responses successfully learn some features from the original responses on r/AskDocs, but the current evaluation methods are not able to accurately assess quality of responses. Therefore, in future work, better evaluation approaches that include human ratings and judgements would be required. 

## What this project is about:
The goal of this project is to evaluate the ability of LLMs to generate medical hypotheses and general guidance based on symptom descriptions. Rather than providing formal diagnoses, the models aim to offer preliminary next-step advice, such as identifying potential conditions, assessing whether medical attention is necessary, and highlighting symptoms that may require urgent care. If effective, LLMs could serve as the foundation for AI-driven chatbots, improving healthcare accessibility—especially in regions with limited medical resources.

To achieve this, we leverage high-quality responses from the r/AskDocs community on Reddit, where users describe their symptoms and receive advice from others, including medical professionals. Responses that receive many upvotes are generally well-informed and serve as valuable training data.

Specifically, we load LLaMa-70B-Instruct-Turbo, which is a variant of Meta’s LLaMa 2 (Large Language Model Meta AI) 70B and is fine-tuned for instruction-following tasks, and fine-tune it on a dataset extracted from r/AskDocs. In this setup, the input consists of post titles and user descriptions, while the target output corresponds to high-quality responses. To evaluate model performance, we use a combination of numerical metrics (e.g., cosine similarity and ROUGE) and LLM-based assessments to compare generated responses with expert-written comments.

Ultimately, this project aspires to bridge the gap between medical expertise and public accessibility with AI tools. Through the thoughtful integration of high-quality community insights, our approach has the potential to significantly enhance healthcare accessibility and support early symptom assessment, particularly in underserved regions.

## Progress made so far
We successfully downloaded and cleaned the training data, completed the training of two models, and generated outputs. For the evaluations, we finalized the sections related to numerical metrics by calculating cosine similarities, ROUGE scores and BLEU scores and visualized the results using histograms and bar charts.

## Approach
### Main Approach: 
Our approach focuses on evaluating the effectiveness of language models in generating preliminary medical guidance based on patient-described symptoms. Specifically, we fine-tune models using instruction tuning techniques to improve response quality. We selected LLaMa-70B-Instruct-Turbo as our primary models and fine-tuned them using a dataset curated from the r/AskDocs community on Reddit.

To assess the performance of these models, we compare three types of responses: (1) out-of-the-box responses from the pretrained language models, (2) instruction-tuned responses trained on highly-rated expert replies from r/AskDocs, and (3) original responses provided by experienced patients or medical professionals on the platform. For instruction tuning, we formatted the dataset by combining the patient’s post title, symptom description, and the corresponding expert response into structured input-output pairs. This approach ensures that our models learn to interpret medical symptoms expressed in layman's terms while generating responses that align with the informative and accessible style of r/AskDocs experts.
For example, a typical input might look like: 

**Prompt**: You are a supportive community member on a health related forum like Reddit’s AskDoc. Your goal is to provide concise, accurate, and empathetic replies in a single paragraph, reflective of both experienced patient insights or professional medical perspectives. When crafting your response, 1) Offer well-researched, evidence-based information whenever possible, 2) Include practical suggestions or remedies, and recommend seeing a healthcare provider when necessary 3) Use clear, accessible language while being mindful not to overstep your level of expertise. 4) Your reply must be exactly one paragraph, containing 50-250 words in total.

* Title: "Persistent cough for three weeks"
* Question: "I've had a dry cough for almost a month now. No fever, but I do feel a bit fatigued. Should I see a doctor or try over-the-counter meds first?"
* Expert Response: "A cough lasting more than three weeks could be a sign of an underlying issue, such as a post-viral cough, allergies, or even acid reflux. It’s advisable to consult a healthcare professional if it persists, especially if you experience shortness of breath, chest pain, or blood in your sputum. In the meantime, staying hydrated and trying an over-the-counter cough suppressant might help.


### Baseline:

Since our task is the first of its kind, there is no direct baseline for comparison. However, to evaluate the effectiveness of our fine-tuning approach, as we mentioned above,  we would like to compare instruction-tuned responses with both out-of-the-box responses from pre-trained models and the original outputs on the platform. This comparison allows us to assess whether fine-tuning with expert-curated data improves response quality beyond what can be achieved through prompt engineering alone.


### Novelty:

The novelty of our approach lies in leveraging the r/AskDocs dataset as a high-quality, community-driven source of medical advice. Unlike traditional medical datasets like PubMed, which often consist of formalized and clinical texts, r/AskDocs provides a unique blend of layperson symptom descriptions with responses from medical professionals and knowledgeable community members. This setup allows our fine-tuned models to bridge the gap between professional medical guidance and approachable, understandable advice for everyday users. Our approach offers a fresh perspective on utilizing LLMs for preliminary medical guidance while maintaining a practical and empathetic tone in the generated responses.


## Experiments

### Data:

Our dataset is sourced from an open dataset on Hugging Face that compiles posts from r/AskDocs (https://huggingface.co/datasets/ju-resplande/askD). It consists of 24.3K rows, with each entry containing the post title, symptom description (used as training input), and high-quality responses ranked by upvotes (used as training output) and the upvotes itself. This spares us some time for web scraping and cleaning.

To further refine the dataset, we apply the following additional data cleaning steps:

* **Remove short responses**: We eliminate answers with fewer than 25 tokens to ensure sufficient content for training.
* **Filter out unwanted text patterns**: Responses containing URLs, HTML tags, or other extraneous elements are discarded.
* **Quality-based filtering**: We select the top 19,000 responses based on upvote scores to prioritize high-quality expert replies.
* **Train-test split**: The final dataset is divided into approximately 15,000 training samples and 4,000 test samples to ensure robust model evaluation.

By leveraging this preprocessed dataset and applying additional filtering, we ensure that our fine-tuning data consists of high-quality, well-structured input-output pairs, preventing the "garbage in, garbage out" issue and enhancing model reliability.

### Experimental Details:

We fine-tuned the LLaMa-3.3-70B-Instruct-Turbo model from Meta using full model tuning, with training conducted on Together AI API. The model was trained for two epochs using the AdamW optimizer, with batch size optimized based on memory constraints. During inference, we set the temperature to 0.7 to control response randomness, Top-P (nucleus sampling) to 0.7, and Top-K to 50. Overfitting was detected as shown by the gap between training and evaluation loss after the first epoch. For future fine-tuning, Low-Rank Adaptation could be a viable alternative to reduce computational costs while maintaining model performance.

![image](https://github.com/user-attachments/assets/09edbb33-c183-4433-835f-007581f61514)
![image](https://github.com/user-attachments/assets/e05acc2f-ead2-48ae-b0f3-7e311b7c189b)



### Evaluation method:

We would like to use a mix of quantitative and qualitative methods to evaluate the model outputs. Quantitative metrics included cosine similarity and ROUGE scores, which provide insights into the alignment of generated responses with both expert answers and the prompted input itself.

* **ROUGE Score** evaluates text overlap using ROUGE-1, ROUGE-2, and ROUGE-L, assessing unigram, bigram, and longest common subsequence matches. Higher scores reflect better structural and informational alignment with expert responses.
* **Cosine Similarity** measures the alignment between generated and reference responses by calculating the cosine of the angle between their text embeddings. We use OpenAI’s text-embedding-3-large model to generate high-quality text embeddings for response similarity evaluation. This model is a state-of-the-art embedding system designed for capturing nuanced semantic relationships in text.

While numerical metrics provide quantitative insights into model performance, these metrics have inherent limitations when evaluating medical guidance outputs. Numerical scores primarily measure surface-level similarities, such as token overlap or embedding proximity, but may fail to capture deeper semantic understanding, clinical relevance, or the nuanced quality of advice provided. 

To address these limitations, we also incorporate LLM-based evaluation techniques. By utilizing OpenAI’s GPT-4o-mini model, we designed a set of evaluation prompts to assess relevance, accuracy, clarity, usefulness, and confidence of the generated medical advice. This approach leverages the broader contextual understanding of LLMs and their ability to simulate human-like judgment in evaluating the quality of output from our model, offering a more holistic and reliable assessment of model performance. Below is an example prompt used to evaluate relevance, with similar structures applied to other evaluation criteria.

**Prompt**: Given the patient's self-description and the provided advice, rate the relevance of the advice on a scale from 1 to 10, where 1 means the advice is completely unrelated to the patient's description, and 10 means the advice is perfectly aligned with the patient's concerns and condition.

Patient's Self-Description:{patient_description}

Provided Advice: {generated_advice}

Provide your response in the following format:{{one sentence short explanation for reason}}\n{{numerical score from 1 to 10}}


### Results
As mentioned in Approach, we obtained 20 sets of output, with different models and generation settings. For each set of output, we compute the cosine similarity score between the generated output and the original high-quality comments. To demonstrate our results, we drew histograms to visualize the data. The vertical red line represents the mean value.

**Cosine Similarity**

GPT-2 without repetition penalty - Similarity
![image](https://github.com/user-attachments/assets/193f111e-ddfc-4ffa-aa6f-71c0fd1dcf3e)

GPT-2 with repetition penalty - Similarity
![image](https://github.com/user-attachments/assets/1210fc49-e359-4e60-a7e0-8d01a8b4e67b)

LlaMa without repetition penalty - Similarity
![image](https://github.com/user-attachments/assets/dec3dbd3-49e4-43ab-ab9a-1d5e69ad7002)

LlaMa with repetition penalty - Similarity
![image](https://github.com/user-attachments/assets/e93d2f8c-8c7e-4923-98c8-5a67719d982b)


We can see that lower temperature levels, adding repetition penalty to the model can significantly improve similarity scores. However, the gap closes as temperature increases. And at high temperature levels (1.0), adding repetition penalty can harm performance.

However, how different levels of temperature affect similarity scores within each model is still a bit unclear. So we proceed to draw bar charts to count the frequencies that each temperature level produces the highest score for a specific input symptom description. 

![image](https://github.com/user-attachments/assets/85d73341-2941-427f-a103-02aec45856cb)

When there is no repetition penalty, higher temperatures produce better output in terms of similarity and an obvious trend can be observed. The differences between different temperatures are large. On the other hand, when repetition penalty is included, such differences are much smaller. Lower temperatures can also achieve high scores and very high temperatures (1.0) produce low scores. 

In general, if we combine our observations from the two visualizations, we may imply that we need a balance between deterministic and creativity. Too much creativity would lead to randomness and worse performances. Too little would cause repetitions. The optimal choice here might be models that have repetition penalty and low temperatures or models that have high temperatures without repetition penalty. 

In addition to the cosine similarity score, we also calculate Rouge Score and BLEU Score. The results are displayed in the following graphs.

**ROUGE SCORE**

GPT-2 without repetition penalty - ROUGE
![image](https://github.com/user-attachments/assets/11574811-a913-451d-8c03-1e34854134b0)

GPT-2 with repetition penalty - ROUGE
![image](https://github.com/user-attachments/assets/f1712314-0d66-419d-ac7e-9662907f240d)

LlaMa without repetition penalty - ROUGE
![image](https://github.com/user-attachments/assets/18ae8a89-b4d0-4928-94ce-20d6e6fcd507)

LlaMa with repetition penalty - ROUGE
![image](https://github.com/user-attachments/assets/d5b3b40c-6c38-4c75-b2ee-ad890a9fb092)

**BLEU SCORE**

GPT-2 without repetition penalty - BLEU
![image](https://github.com/user-attachments/assets/57c68a6d-a157-4fb9-af47-a7733d60141d)

GPT-2 with repetition penalty - BLEU
![image](https://github.com/user-attachments/assets/bcea091d-a814-4c4d-947d-6866a012dd27)

LlaMa without repetition penalty - BLEU
![image](https://github.com/user-attachments/assets/99026c95-2f5a-4817-b2b2-b0990c7e6667)

LlaMa with repetition penalty - BLEU
![image](https://github.com/user-attachments/assets/921f78e8-b790-4d96-bdb1-f1a2ad87d30d)

The examination of sampled output is in accordance with our findings from the metrics. Repetition is a serious problem when there is no repetition penalty and low temperature. So increasing the temperature or adding a penalty is essential. However, some output receives low scores when compared to the original responses from the dataset because the original responses actually do not have ‘high-quality’ (e.g. very short responses, asking questions instead of providing suggestions). This might suggest that we should filter the data source for real “high-quality” comments (e.g. minimum upvotes threshold). The output that receive high scores generally do decent jobs.


![image](https://github.com/user-attachments/assets/dd9a13b1-0456-42a6-9dbb-989101488560)

**Comparison of Output Length:**
The output length comparison shows that the original model provides mostly short answers, the out-of-box model is overly long and inefficient, while the fine-tuned model reaches a balance between these two.

**Comparison of Numbers of Unique Tokens:**
The comparison of unique tokens shows that the original model has low vocabulary diversity, the out-of-box model has the highest number of unique tokens, and the fine-tuned model has fewer unique tokens, possibly due to repetitions, temperature settings or overfitting, which are very common in language models.

**Comparison of Average Sentence Length:**
The comparison of average sentence length shows that the out-of-box model produces the longest sentences, and the fine-tuned model’s sentence lengths closely match the original posts, indicating successful fine-tuning.

![image](https://github.com/user-attachments/assets/d43f0e5e-f239-45f8-94a2-d6b15cbe9eb9)

**Comparison of ROUGE L Score:**
The comparison of Rouge L scores shows that the out-of-box model has fewer outliers, indicating more stable text quality, while the fine-tuned model suggests that Rouge L may not be the best metric, though it performs better on a specific dataset.

**Comparison of Cos-Similarity with Prompt:**
The comparison of Cosine Similarity with the prompt shows that the original reply often diverges significantly from the question because human has various way to express their answers to the same question, the fine-tuned model maintains moderate relevance, and the out-of-box model has the highest relevance, indicating it most strictly adheres to the prompt.

### LLM-based Models

## Remaining Tasks
1. In addition to the visualizations, we still need to present statistical results to provide quantitative information. 

1. Although we have calculated three metrics (cosine similarity, ROUGE score and BLEU score) for evaluation, we believe that utilizing large-scale pre-trained LLMs for evaluation would be more beneficial, as they are trained on much larger corpora. Our current idea is to design an appropriate prompt for a large-scale LLM to evaluate the outputs generated by our four fine-tuned models.

1. We also aim to explore the use of large-scale pre-trained LLMs in their out-of-the-box form, without the need for fine-tuning. This would involve designing effective prompts to generate outputs directly from these models, leveraging their vast knowledge and capabilities learned from large, diverse corpora. By comparing the performance of these out-of-the-box models with our fine-tuned models, we seek to determine whether fine-tuning is necessary or if LLMs can generate competitive or even superior results without domain-specific adjustments.

1. We may fine-tune another medical domain-specific LLM using our dataset and explore the possibility that fine-tuning is indeed necessary for tasks within its specific domain by comparing its outputs from out-of-the-box model and fine-tuned model.



