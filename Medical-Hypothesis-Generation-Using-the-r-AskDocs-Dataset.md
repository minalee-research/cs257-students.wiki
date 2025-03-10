#MedicalNLP #LLMEvaluation #HealthcareAI #Finetuning

Yusen Wu, Xiaopeng Zhang, Chenghong Hu

## Abstract:
Health is an important issue, but it is also impractical to visit the doctor for any minor discomfort. Therefore, access to reliable preliminary medical guidance could be very beneficial and large language models (LLMs) have the potential to bridge this gap by generating medical hypotheses and offering general guidance based on symptom descriptions. In this project, we investigate the feasibility of using LLMs for this purpose by training LLaMa-70B-Instruct-Turbo on r/AskDocs posts and responses from Reddit and comparing the instruction-tuned responses with out-of-box and original responses. We use a combination of quantitative metrics and LLM-based evaluations to analyze the responses. Our results show that instruction-tuned responses successfully learn some features from the original responses on r/AskDocs, but the current evaluation methods are not able to accurately assess quality of responses. Therefore, in future work, better evaluation approaches that include human ratings and judgements would be required. 

## What this project is about:
The goal of this project is to evaluate the ability of LLMs to generate medical hypotheses and general guidance based on symptom descriptions. Rather than providing formal diagnoses, the models aim to offer preliminary next-step advice, such as identifying potential conditions, assessing whether medical attention is necessary, and highlighting symptoms that may require urgent care. If effective, LLMs could serve as the foundation for AI-driven chatbots, improving healthcare accessibility—especially in regions with limited medical resources.

To achieve this, we leverage high-quality responses from the r/AskDocs community on Reddit, where users describe their symptoms and receive advice from others, including medical professionals. Responses that receive many upvotes are generally well-informed and serve as valuable training data.

Specifically, we load LLaMa-70B-Instruct-Turbo, which is a variant of Meta’s LLaMa 2 (Large Language Model Meta AI) 70B and is fine-tuned for instruction-following tasks, and fine-tune it on a dataset extracted from r/AskDocs. In this setup, the input consists of post titles and user descriptions, while the target output corresponds to high-quality responses. To evaluate model performance, we use a combination of numerical metrics (e.g., cosine similarity and ROUGE) and LLM-based assessments to compare generated responses with expert-written comments.

Ultimately, this project aspires to bridge the gap between medical expertise and public accessibility with AI tools. Through the thoughtful integration of high-quality community insights, our approach has the potential to significantly enhance healthcare accessibility and support early symptom assessment, particularly in underserved regions.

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

We fine-tune the LLaMa-3.3-70B-Instruct-Turbo model from Meta using full model tuning, with training conducted on Together AI API. The model is trained for two epochs using the AdamW optimizer, with batch size optimized based on memory constraints. During inference, we set the temperature to 0.7 to control response randomness, Top-P (nucleus sampling) to 0.7, and Top-K to 50. Overfitting is detected as shown by the gap between training and evaluation loss after the first epoch. For future fine-tuning, Low-Rank Adaptation could be a viable alternative to reduce computational costs while maintaining model performance.

![image](https://github.com/user-attachments/assets/2671d918-fa76-4a43-a123-e56cf90ef254)


### Evaluation method:

We would like to use a mix of quantitative and qualitative methods to evaluate the model outputs. Quantitative metrics included cosine similarity and ROUGE scores, which provide insights into the alignment of generated responses with both expert answers and the prompted input itself.

* **ROUGE Score** evaluates text overlap using ROUGE-1, ROUGE-2, and ROUGE-L, assessing unigram, bigram, and longest common subsequence matches. Higher scores reflect better structural and informational alignment with expert responses.
* **Cosine Similarity** measures the alignment between generated and reference responses by calculating the cosine of the angle between their text embeddings. We use OpenAI’s text-embedding-3-large model to generate high-quality text embeddings for response similarity evaluation. This model is a state-of-the-art embedding system designed for capturing nuanced semantic relationships in text.

While numerical metrics provide quantitative insights into model performance, these metrics have inherent limitations when evaluating medical guidance outputs. Numerical scores primarily measure surface-level similarities, such as token overlap or embedding proximity, but may fail to capture deeper semantic understanding, clinical relevance, or the nuanced quality of advice provided. 

To address these limitations, we also incorporate LLM-based evaluation techniques. By utilizing OpenAI’s GPT-4o-mini model, we designed a set of evaluation prompts to assess relevance, accuracy, clarity, usefulness, and confidence of the generated medical advice. This approach leverages the broader contextual understanding of LLMs and their ability to simulate human-like judgment in evaluating the quality of output from our model, offering a more holistic and reliable assessment of model performance. Below is an example prompt used to evaluate relevance, with similar structures applied to other evaluation criteria.

**Prompt**: Given the patient's self-description and the provided advice, rate the relevance of the advice on a scale from 1 to 10, where 1 means the advice is completely unrelated to the patient's description, and 10 means the advice is perfectly aligned with the patient's concerns and condition.

* Patient's Self-Description:{patient_description}

* Provided Advice: {generated_advice}

* Provide your response in the following format:{{one sentence short explanation for reason}}\n{{numerical score from 1 to 10}}


### Results of Numerical Metrics

We firstly compared (1) **output length**, (2) **the number of unique tokens** and (3) **the average sentence length** of original posts, outputs of the out-of-box model and our fine-tuned model.


![image](https://github.com/user-attachments/assets/dd9a13b1-0456-42a6-9dbb-989101488560)

**Comparison of Output Length:**
The output length comparison shows that the original model provides mostly short answers, the out-of-box model is overly long and inefficient, while the fine-tuned model reaches a balance between these two.

**Comparison of Numbers of Unique Tokens:**
The comparison of unique tokens shows that the original model has low vocabulary diversity, the out-of-box model has the highest number of unique tokens, and the fine-tuned model has fewer unique tokens, possibly due to repetitions, temperature settings or overfitting, which are very common in language models.

**Comparison of Average Sentence Length:**
The comparison of average sentence length shows that the out-of-box model produces the longest sentences, and the fine-tuned model’s sentence lengths closely match the original posts, indicating successful fine-tuning.

Then we drew the boxplots of ROUGE L Scores and Cosine Similarities of them shown as following:

![image](https://github.com/user-attachments/assets/d43f0e5e-f239-45f8-94a2-d6b15cbe9eb9)

**Comparison of ROUGE L Score:**
The comparison of Rouge L scores shows that the out-of-box model has fewer outliers, indicating more stable text quality, while the fine-tuned model suggests that Rouge L may not be the best metric, though it performs better on a specific dataset.

**Comparison of Cos-Similarity with Prompt:**
The comparison of Cosine Similarity with the prompt shows that the original reply often diverges significantly from the question because human has various way to express their answers to the same question, the fine-tuned model maintains moderate relevance, and the out-of-box model has the highest relevance, indicating it most strictly adheres to the prompt.

### LLM-based Models

![image](https://github.com/user-attachments/assets/75da0422-354c-4c66-96c9-5c2731c10b05)
![image](https://github.com/user-attachments/assets/852e77bf-0331-4d64-82e7-7be9f9c341b5)


The plots above display the LLM-based evaluation results for three response generation methods: (1) fine-tuned model, (2) out-of-box model, and (3) original responses. The distributions appear highly similar across all four evaluation criteria—accuracy, usefulness, confidence, and relevance—with only slight variations.

Both the fine-tuned model and original expert responses exhibit a wide distribution of scores, indicating variability in the quality and style of the advice provided. In contrast, the out-of-box model consistently receives high but tightly clustered scores, suggesting that its responses are more stable but potentially less diverse.

The similarity in distributions across different evaluation criteria raises concerns about the effectiveness of LLM-based evaluation. The model does not appear to differentiate well between different quality dimensions (e.g., accuracy vs. usefulness) . To assess the validity of LLM-based evaluation scores, we tested their predictive power by using them to estimate the upvotes of original posts, which serve as a proxy for response quality. Ideally, a meaningful evaluation metric should correlate with human judgment to some extent, reflected in higher upvote counts. However, regression analysis revealed that all LLM-generated scores were statistically insignificant. This suggests that the evaluation method may lack the granularity needed to provide meaningful distinctions, highlighting the need for human validation or improved evaluation prompts to enhance the reliability of scoring.

![image](https://github.com/user-attachments/assets/1b62bfd4-dcf9-498d-917e-23f75067f28c)

## Future Works

A major challenge in our project is the lack of reliable evaluation metrics for assessing the quality of model-generated medical responses. Both numerical metrics and LLM-based evaluation failed to provide meaningful distinctions. This makes it difficult to accurately determine the true impact of fine-tuning.

To address this limitation, future work should focus on developing more robust evaluation methodologies. One approach is to integrate human expert annotations, where medical professionals assess responses based on key quality criteria such as accuracy, clarity, and usefulness. These expert ratings could serve as a gold standard for evaluating AI-generated medical advice.

Another promising direction is to develop a machine learning-based evaluation model, trained on human-labeled responses. By collecting a large dataset of expert-annotated medical responses, we could fine-tune an evaluation model that predicts response quality with greater reliability than general-purpose LLMs. Such a model could capture subtle variations in medical relevance and accuracy that standard LLM-based scoring overlooks.
With that said, both of these approaches require some level of human involvement, which is reasonable given that the model provides medical advice to patients. Ensuring that evaluation methods align with human judgment is essential for maintaining trust and reliability in AI-assisted medical guidance.

With that said, both of these approaches require some level of human involvement, which is reasonable given that the model provides medical advice to patients. Ensuring that evaluation methods align with human judgment is essential for maintaining trust and reliability in AI-assisted medical guidance.


