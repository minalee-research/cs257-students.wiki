#MedicalNLP #LLMEvaluation #HealthcareAI #Finetuning

Yusen Wu, Xiaopeng Zhang, Chenghong Hu

## Abstract:
Health is an important issue, but it is also impractical to visit the doctor for any minor discomfort. Therefore, access to reliable preliminary medical guidance could be very beneficial and large language models (LLMs) have the potential to bridge this gap by generating medical hypotheses and offering general guidance based on symptom descriptions. In this project, we investigate the feasibility of using LLMs for this purpose by training GPT2-large and LLaMa-1B-Base on r/AskDocs posts and responses from Reddit. For further exploration, we also compare and evaluate the output of models under various generation parameters. We find that +findings

## What this project is about:
The goal of this project is to evaluate the ability of large language models (LLMs) to generate medical hypotheses and general guidance based on symptom descriptions. Rather than providing formal diagnoses, the models aim to offer preliminary next-step advice, such as identifying potential conditions, assessing whether medical attention is necessary, and highlighting symptoms that may require urgent care. If LLMs perform well, they could serve as the foundation for AI-driven chatbots, improving healthcare accessibility—especially in regions with limited medical resources.
The task defined above greatly aligns with high-quality responses found in the r/AskDocs community on Reddit where users post descriptions of their symptoms to seek for advice and other users write comments in response. The responses that receive many upvotes have high quality and are good learning sources. Therefore, r/AskDocs posts are chosen as the data source to train our LLMs. Specifically, we train two pretrained LLMs, GPT2-large and LLaMa-1B-Base, on a dataset of symptom descriptions and high-quality expert responses extracted from r/AskDocs. The trained models generate medical guidance for symptom descriptions in a test set, with different generation settings controlling the balance between deterministic and creative outputs.
We evaluate model performance using a combination of NLP metrics (e.g., cosine similarity, ROUGE), LLM-based assessments, and manual qualitative analysis to compare the generated responses with expert-written comments. This study explores the feasibility of LLMs in medical guidance and compares performances across different models and generation parameters.
Progress made so far


We finished the training of two models and produced outputs. Regarding the evaluations, we finished the parts involving metrics. We calculated cosine similarities and ROUGE scores and visualized the results with histograms.

## Approach
### Main Approach: 
We fine-tuned both GPT2-large and LLaMa-1B-Base on a specialized dataset consisting of symptom descriptions and high-quality expert responses extracted from r/AskDocs. This dataset includes diverse health-related queries paired with responses that demonstrate expert-level knowledge. To explore how model outputs vary with different levels of creativity and diversity, we set the temperature parameter to 0.1, 0.3, 0.5, 0.7, and 1.0. Each temperature setting affects the randomness of the generated text, with lower values producing more deterministic and conservative responses, while higher values result in more varied and creative outputs. We obtained and analyzed the corresponding results from each temperature setting.Additionally, we applied repetition penalties to both models and presented the results from these penalized models. 
In the end, we obtain 2(two models)*2(penalty or not)*5(five temperature levels) = 20 sets of output. Subsequently, we calculated cosine similarities, ROUGE scores, and BLEU scores for each output generated at different temperatures and using different models, and extracted the top 5 and bottom 5 outputs. 

Interestingly, we found that outputs with the lowest scores do not necessarily correspond to poor-quality answers. In fact, some of these outputs may still be high-quality responses, challenging the assumption that lower scores always indicate worse answers.
(example!)(example!)(example!)(example!)(example!)(example!)(example!)(example!)(example!)

### Baseline:
To evaluate the performance of our fine-tuned models, we use ChatGPT 4o, the state-of-the-art pre-trained large language model, as our baseline. We aim to evaluate whether fine-tuning is essential by comparing the performance of ChatGPT 4o with our fine-tuned language models. Specifically, we want to investigate whether LLMs can produce competitive or even superior results without requiring domain-specific fine-tuning, which in our cases is medical-specific fine-tuning.
Novelty:




Keyfindings! Keyfindings! Keyfindings! Keyfindings! Keyfindings! Keyfindings!
 
 
 
## Experiments
### Data:
The data source that will be used is an open data set on hugging face that collects posts from r/AskDocs (https://huggingface.co/datasets/ju-resplande/askD). It contains 24.3k rows. Each row of the data set contains the title of the post, the description of symptoms (used as training input), and high-quality answers ranked by the number of upvotes (used as training output)). The texts in this dataset have already been cleaned and preprocessed. Directly using this dataset saves time for web scraping and data cleaning.

### Evaluation method:
1. 	Cosine Similarity: We firstly used cosine similarity between the embeddings of two text sequences: output and temperature values.  For each temperature column in our four datasets generated by four fine-tuned models, we calculated the cosine similarity between the output embeddings and the temperature embeddings, added them as new columns in the datasets and found the best temperature for each row.And after calculating these similarities for all temperature columns, we extracted the diagonal of this similarity matrix (which represents the similarity between each output and its corresponding temperature) and stacked them together in the final similarity matrix.

2. 	Rouge Score: We then calculated ROUGE scores for each temperature column in our four datasets generated by four fine-tuned models between each prediction (from our fine-tuned models) and the corresponding reference (from the dataset we used). The ROUGE scores calculated include precision, recall, and F1-score for ROUGE-1, ROUGE-2, and ROUGE-L. After calculating the individual ROUGE scores (precision, recall, and F1-score) for each temperature, we computed the average ROUGE score for each temperature and stores it in the avg_rouge column. This represents an overall evaluation of the model’s performance with respect to the reference texts in that column.

3. 	Double Accuracy Evaluation Check Using Large-Scale LLMs:

### Results
As mentioned in Approach, we obtained 20 sets of output, with different models and generation settings. For each set of output, we compute the cosine similarity score between the generated output and the original high-quality comments. To demonstrate our results, we drew histograms to visualize the data.

GPT-2 without repetition penalty
![image](https://github.com/user-attachments/assets/6f9a2b43-234e-42f4-8303-b3a54d73c05c)

GPT-2 with repetition penalty
![image](https://github.com/user-attachments/assets/20cb3764-9274-43d2-adaf-36d4ac71b7d9)

LlaMa without repetition penalty
![image](https://github.com/user-attachments/assets/64d2e727-2720-4187-b611-8d4463248ec7)

LlaMa with repetition penalty
![image](https://github.com/user-attachments/assets/6bb8c192-4556-4545-a722-185d7af9207e)

We can see that adding repetition penalty to the model output generally improves the similarity score. However, how different levels of temperature affect similarity is a bit unclear. So we proceed to draw bar charts to count the frequencies that each temperature level produces the highest score within the model. 

GPT-2 without repetition penalty &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; GPT-2 with repetition penalty &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LlaMa without repetition penalty &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; LlaMa with repetition penalty
![image](https://github.com/user-attachments/assets/8019dbcf-eeb0-434f-8235-71285e0d9070)



 
## Remaining Tasks
1. 	Although we have calculated Cosine Similarity and ROUGE scores for evaluation, we believe that utilizing large-scale pre-trained LLMs for evaluation would be more beneficial, as they are trained on much larger corpora. Our current idea is to design an appropriate prompt for a large-scale LLM to evaluate the outputs generated by our four fine-tuned models.

2. 	We also aim to explore the use of large-scale pre-trained LLMs in their out-of-the-box form, without the need for fine-tuning. This would involve designing effective prompts to generate outputs directly from these models, leveraging their vast knowledge and capabilities learned from large, diverse corpora. By comparing the performance of these out-of-the-box models with our fine-tuned models, we seek to determine whether fine-tuning is necessary or if LLMs can generate competitive or even superior results without domain-specific adjustments.

3.  We may fine-tune another medical domain-specific LLM using our dataset and explore the possibility that fine-tuning is indeed necessary for tasks within its specific domain by comparing its outputs from out-of-the-box model and fine-tuned model.



