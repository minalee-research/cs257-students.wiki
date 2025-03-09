#MedicalNLP #LLMEvaluation #HealthcareAI #Finetuning

Yusen Wu, Xiaopeng Zhang, Chenghong Hu

## Abstract:
Health is an important issue, but it is also impractical to visit the doctor for any minor discomfort. Therefore, access to reliable preliminary medical guidance could be very beneficial and large language models (LLMs) have the potential to bridge this gap by generating medical hypotheses and offering general guidance based on symptom descriptions. In this project, we investigate the feasibility of using LLMs for this purpose by training GPT2-large and LLaMa-1B-Base on r/AskDocs posts and responses from Reddit. For further exploration, we also compare and evaluate the output of models under various generation parameters. We find that while LLMs can generate decent output, we still need to find a balance between deterministic and creativity in order to achieve optimal results and setting repetition penalty and temperature can be helpful. 

## What this project is about:
The goal of this project is to evaluate the ability of LLMs to generate **medical hypotheses and general guidance** based on symptom descriptions. Rather than providing formal diagnoses, the models aim to offer **preliminary next-step advice**, such as identifying potential conditions, assessing whether medical attention is necessary, and highlighting symptoms that may require urgent care. If LLMs perform well, they could serve as the foundation for AI-driven chatbots, improving healthcare accessibility—especially in regions with limited medical resources.

The task defined above greatly aligns with high-quality responses found in the r/AskDocs community on Reddit where users post descriptions of their symptoms to seek for advice and other users write comments in response. The responses that receive many upvotes have high quality and are good learning sources. Therefore, r/AskDocs posts are chosen as the data source to train our LLMs. Specifically, we fine-tuned two pretrained LLMs, **GPT2-large and LLaMa-1B-Base**, on a dataset of **symptom descriptions and high-quality responses** extracted from r/AskDocs. We evaluate model performance using a combination of **numerical metrics like cosine similarity & ROUGE and LLM-based assessments** to compare the generated responses with expert-written comments. 

Ultimately, this project aspires to bridge the gap between medical expertise and public accessibility by leveraging AI tools. Through the thoughtful integration of high-quality community insights, our approach has the potential to significantly enhance healthcare accessibility and support early symptom assessment, particularly in underserved regions.

## Progress made so far
We successfully downloaded and cleaned the training data, completed the training of two models, and generated outputs. For the evaluations, we finalized the sections related to numerical metrics by calculating cosine similarities, ROUGE scores and BLEU scores and visualized the results using histograms and bar charts.

## Approach
### Main Approach: 
Our approach involves fine-tuning language models to generate preliminary medical guidance based on symptom descriptions, specifically leveraging instruction tuning techniques. We selected GPT2-large and LLaMa-1B-Base as our primary models. The fine-tuning process utilized a specialized dataset extracted from the r/AskDocs community on Reddit.

To conduct instruction tuning, we formatted the dataset by concatenating the patient's post title, detailed symptom descriptions, and the highly-rated expert response as the training input-output pairs. This approach ensures that the models are trained not only to understand medical symptoms described in layman's terms but also to generate responses that mirror the informative yet approachable style of r/AskDocs experts.

For example, a typical input might include:

* Title: "Persistent cough for three weeks"
* Question: "I've had a dry cough for almost a month now. No fever, but I do feel a bit fatigued. Should I see a doctor or try over-the-counter meds first?"
* Expert Response: "A cough lasting more than three weeks could be a sign of an underlying issue, such as a post-viral cough, allergies, or even acid reflux. It’s advisable to consult a healthcare professional if it persists, especially if you experience shortness of breath, chest pain, or blood in your sputum. In the meantime, staying hydrated and trying an over-the-counter cough suppressant might help.


### Baseline:

Since our task is the first of its kind, there is no direct baseline for comparison. However, to evaluate the effectiveness of our fine-tuning approach, we can compare the performance of our fine-tuned models against other LLMs with out-of-the-box prompt engineering. This comparison allowed us to assess whether fine-tuning offers significant advantages over using generalized models with carefully crafted prompts. 

### Novelty:

The novelty of our approach lies in leveraging the r/AskDocs dataset as a high-quality, community-driven source of medical advice. Unlike traditional medical datasets like PubMed, which often consist of formalized and clinical texts, r/AskDocs provides a unique blend of layperson symptom descriptions with responses from medical professionals and knowledgeable community members. This setup allows our fine-tuned models to bridge the gap between professional medical guidance and approachable, understandable advice for everyday users. Our approach offers a fresh perspective on utilizing LLMs for preliminary medical guidance while maintaining a practical and empathetic tone in the generated responses.

## Experiments

### Data:

The data source that will be used is an open data set on hugging face that collects posts from r/AskDocs (https://huggingface.co/datasets/ju-resplande/askD). It contains 24.3k rows. Each row of the data set contains the title of the post, the description of symptoms (used as training input), and high-quality answers ranked by the number of upvotes (used as training output)). The texts in this dataset have already been cleaned and preprocessed. Directly using this dataset saves time for web scraping and data cleaning.

### Experimental Details:

We leverage the transformer and Pytorch package to finetune our model on a NVIDIA A100 GPU. We fine-tuned both GPT2-large and LLaMa-1B-Base on the r/AskDocs dataset with a train-test split of 0.95/0.05. Both models are trained with one epoch, with a start learning rate of 5e-5 using AdamW optimizers. Because of memory-limit, both models are trained with a batch size of 8.

During the inference stage, to explore how model outputs vary with different levels of creativity and diversity, we set the temperature parameter to 0.1, 0.3, 0.5, 0.7, and 1.0 (larger value indicates greater randomness). We obtained and analyzed the corresponding results from each temperature setting. Additionally, we applied repetition penalties to both models and presented the results from these penalized models. 

In the end, we obtain 2(two models)*2(penalty or not)*5(five temperature levels) = 20 sets of output. Subsequently, we calculated cosine similarities, ROUGE scores, and BLEU scores for each output generated at different temperatures and using different models, and extracted the top 5 and bottom 5 outputs. 

### Evaluation method:

We would like to use a mix of quantitative and qualitative methods to evaluate the model outputs. Quantitative metrics included cosine similarity and ROUGE scores, which provide insights into the alignment of generated responses with expert answers from the dataset.

* Cosine Similarity: This metric measures the similarity between two text embeddings by calculating the cosine of the angle between them in a multi-dimensional space. Higher cosine similarity scores indicate a stronger alignment between the generated response and the reference response.

* ROUGE Score: This metric evaluates the overlap between the generated text and the reference text using metrics like ROUGE-1, ROUGE-2, and ROUGE-L. These metrics assess the precision, recall, and F1-score of overlapping unigrams, bigrams, and longest common subsequences, respectively. A higher ROUGE score implies that the model-generated text closely matches the structure and key information of the expert responses.

* BLEU Score: This metric evaluates the quality of model-generated texts against the reference texts. We calculated BLEU scores with different weightings for 1-gram, 2-gram, 3-gram, and 4-gram matches and then added their averages as final BLEU scores. A smoothing function is applied to avoid zero scores for missing n-grams, ensuring more stable results. Higher BLEU scores represent the higher quality of model-generated texts.

While numerical metrics provide quantitative insights into model performance, these metrics have inherent limitations when evaluating medical guidance outputs. Numerical scores primarily measure surface-level similarities, such as token overlap or embedding proximity, but may fail to capture deeper semantic understanding, clinical relevance, or the nuanced quality of advice provided. 

To address these limitations, we would like to incorporate LLM-based evaluation techniques. By utilizing SOTA LLMs like GPT-4o, we can design evaluation prompts that allow the models to assess the appropriateness, safety, and helpfulness of the generated medical advice. This approach leverages the broader contextual understanding of LLMs and their ability to simulate human-like judgment in evaluating the quality of AI-generated responses, offering a more holistic and reliable assessment of model performance.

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


<div style="text-align: center;">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/cf2009b3-0a45-4851-81df-8f0690dfcb08" style="display: inline-block; margin: 10px;">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/c9327939-f357-4441-8c7e-ba21d25b5240" style="display: inline-block; margin: 10px;">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/713589ef-7f37-4d28-bf49-a7904e9c42b0" style="display: inline-block; margin: 10px;">
</div>


**Comparison of Output Length:**
The output length comparison shows that the original model provides mostly short answers, the out-of-box model is overly long and inefficient, while the fine-tuned model reaches a balance between these two.

**Comparison of Numbers of Unique Tokens:**
The comparison of unique tokens shows that the original model has low vocabulary diversity, the out-of-box model has the highest number of unique tokens, and the fine-tuned model has fewer unique tokens, possibly due to repetitions, temperature settings or overfitting, which are very common in language models.

**Comparison of Average Sentence Length:**
The comparison of average sentence length shows that the out-of-box model produces the longest sentences, and the fine-tuned model’s sentence lengths closely match the original posts, indicating successful fine-tuning.

<div style="display: flex; justify-content: center; gap: 30px;">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/52fd6fb3-670b-4f74-9e38-7229df3b114e">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/2192a9d0-8563-494c-8609-ae07efca1c93">
</div>


**Comparison of ROUGE L Score:**
The comparison of Rouge L scores shows that the out-of-box model has fewer outliers, indicating more stable text quality, while the fine-tuned model suggests that Rouge L may not be the best metric, though it performs better on a specific dataset.

**Comparison of Cos-Similarity with Prompt:**
The comparison of Cosine Similarity with the prompt shows that the original reply often diverges significantly from the question because human has various way to express their answers to the same question, the fine-tuned model maintains moderate relevance, and the out-of-box model has the highest relevance, indicating it most strictly adheres to the prompt.


## Remaining Tasks
1. In addition to the visualizations, we still need to present statistical results to provide quantitative information. 

1. Although we have calculated three metrics (cosine similarity, ROUGE score and BLEU score) for evaluation, we believe that utilizing large-scale pre-trained LLMs for evaluation would be more beneficial, as they are trained on much larger corpora. Our current idea is to design an appropriate prompt for a large-scale LLM to evaluate the outputs generated by our four fine-tuned models.

1. We also aim to explore the use of large-scale pre-trained LLMs in their out-of-the-box form, without the need for fine-tuning. This would involve designing effective prompts to generate outputs directly from these models, leveraging their vast knowledge and capabilities learned from large, diverse corpora. By comparing the performance of these out-of-the-box models with our fine-tuned models, we seek to determine whether fine-tuning is necessary or if LLMs can generate competitive or even superior results without domain-specific adjustments.

1. We may fine-tune another medical domain-specific LLM using our dataset and explore the possibility that fine-tuning is indeed necessary for tasks within its specific domain by comparing its outputs from out-of-the-box model and fine-tuned model.



