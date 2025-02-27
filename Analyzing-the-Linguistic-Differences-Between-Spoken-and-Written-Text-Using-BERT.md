# Analyzing the Linguistic Differences Between Spoken and Written Text Using BERT

Authors: 
Rhea Madhogarhia, Shivani Puli <br>
Mentor: Karen Zhao


---
#analysis #task
# Introduction

Understanding the differences between spoken and written language is a fundamental problem in NLP. Many NLP models are trained primarily on written text but are frequently deployed in spoken-language applications, leading to noticeable discrepancies in fluency and naturalness. This project aims to systematically analyze how the structural, lexical, and syntactic features of spoken language differ from written language. We hope to do this analysis and classification across formality levels and also investigate how formality of spoken and written speech affects our results.

Our main research question is: How well can a classifier differentiate spoken from written language, and what linguistic features contribute most to this distinction? We are particularly interested in how formality levels influence classification accuracy. We anticipate that interpretability testing of our model will reveal that formal language will be more often misclassified as written. We also expect that text with a more personal narrative will be commonly classified as spoken, but we remain open to whether the model will misclassify such cases. Furthermore, we are interested to see how our model performs on inputs of varying length and sentence structure. By building and evaluating an interpretable model, we aim to gain insights into the linguistic characteristics that distinguish spoken from written text. Our findings will contribute to improving NLP applications that rely on speech-text classification, particularly in areas where interpretability is crucial.

Hence, we will be exploring classifying and analyzing textual data to determine key linguistic differences between spoken and written language. Given a piece of text, our model should be able to classify the text as either originally spoken or written.

**Examples:** <br>
**Input text:** Climate change is a significant global issue that has progressively worsened over the years, as evidenced by rising temperatures and extreme weather events. <br>
**Classification Output:** Written <br>
**Input Text:** So, climate change is, like, this really big problem, and we’ve seen it getting worse over the years. <br>
**Classification Output:** Spoken <br>
Our further interpretability analysis then aims to identify features of both spoken and written text that allow our classifier to accurately categorize our inputs.

# Data and Preprocessing
To train and evaluate our model, we used publicly available datasets that include both spoken transcriptions and written text across different formality levels. We chose datasets with differing formality levels because we know that a common assumption is that spoken text is more informal than written text. We wanted to ensure that this wasn't the only distinction we were uncovering, so we found written AND spoken sources that ranged from informal to formal, with some being labeled as "educational". These educational sources are usually more neutral in tone as their aim is less to convey a certain tone, but more to objectively teach a topic.

As part of our preprocessing, we will assign categorical tags to each text sample to indicate its formality level. We will also add a second tag for our independent variable indicating whether or not the text is written or spoken. To ensure that our model does not develop biases based on dataset size or formality level, we will sample a roughly equal number of points from each dataset. This will prevent overfitting to larger corpora and ensure balanced representation across different spoken and written sources.

| **Category**                                | **Spoken/Oral Source**                                    | **Written Source**                                  |
|---------------------------------------------|-----------------------------------------------------------|-----------------------------------------------------|
| **Formal Speech vs. Formal Essays**         | UN General Assembly Speeches (7.5k speeches)             | Official UN Translated Documents (20m translations) |
| **Formal Speech vs. Formal Essays**         | Educational Podcast (around 116k words/ep)               | Medium Articles (190k articles)                     |
| **Business Speech vs. Business Text**       | Business Meeting Transcripts (5.17k train audio transcripts) | Enron Emails (250k emails)                  |
| **Conversational Speech vs. Informal Text** | Switchboard Dialog Corpus (122k utterances)              | SMS + Chat Dataset (5700 chats)                     |
| **Academic Lectures vs. Educational Writing** | Khan Academy Transcripts (7.73k transcripts)          | Educational Webpages/Textbooks (5.52m entries)     |

To create a balanced dataset, we selected a subset of data from each of these 10 datasets. Specifically, 300 samples are drawn from ds_un_docs, ds_edu, ds_medium, ds_enron, ds_khan_edu, ds_business_meetings,  ds_un_debates, and ds_telephone_convos . Since SMS messages are typically shorter, 400 samples are taken from ds_sms to ensure sufficient text volume. Conversely, only 100 samples are taken from ds_podcast_news because podcast transcripts are generally longer/contain an entire episodes worth of utterances.

Each dataset underwent preprocessing tailored to its specific content's quirks. For UN documents, only the English text was extracted. In Medium articles, the first and last sentences are removed to avoid author information, links, citations, or summaries. Enron emails are cleaned by removing the "Subject:" line, initial boilerplate text, and formatting symbols such as equals signs that we found showed up in some of the original dataset. In business meeting transcripts, speaker labels are stripped out. Khan Academy transcripts are cleaned by removing timestamps and all-caps speaker names. Overall, we wanted the context to exclude non-semantic formatting giveaways that made it clear that a piece of text was written or spoken.

After preprocessing, the datasets are combined into two main categories (as demonstrated by the table above): written and spoken. Written datasets include UN documents, Medium articles, textbooks, SMS messages, and Enron emails, labeled with the "type" value of "written." Spoken datasets consist of podcasts, UN debates, Khan Academy transcripts, telephone conversations, and business meetings, labeled as "spoken." These two categories are merged into a single dataset called full_dataset, which is shuffled to ensure randomness.

The combined dataset undergoes additional general preprocessing steps which removes empty rows that resulted from preprocessing, eliminating HTML tags, removing filler words (like "umm" and "oh"), converting text to lowercase, stripping out URLs, retaining only basic punctuation, and reducing multiple spaces to a single space. We decided to keep in basic punctuation because it seems as like it has become standard practice to preprocess as little as possible when it comes to training context dependent models. We also thought that formality and written vs. spoken classification may be aided by punctuation patterns or, but we didn't want unique punctuation (that may only show up in a written context) to make classifying an example as written too easy for our model. Similarly, we didn't want some of the most common filler words to be a dead giveaway for spoken text. Essentially, we wanted to see whether or not there were more interesting differences between spoken and written text than punctuation that is only noticeable visually or filler words that are less likely to be typed out. Thus, we kept in punctuation that you could possibly "hear" -- question marks, exclamation marks, parentheses for side comments... etc, and removed filler words like "umm". 

Once preprocessing was complete, the final dataset was saved as a CSV file.

Overall, these preprocessing steps were designed to standardize the text for consistency of volume across datasets, remove noise such as HTML tags and filler words, and prepare the data for baseline and BERT modeling. In total, the combined dataset consists of 2886 samples, organized into written and spoken categories to facilitate effective training and analysis.

# I. Model 1: Baseline Linear Regression Classifier

We first created a baseline linear regression classifier using a simple bag of words embedding model. 

### a. Additional Preprocessing
For this bag of words model, we conducted additional preprocessing, including removing all punctuation and stopwords using NLTK's stopwords list. We chose to follow more standard preprocessing techniques, like removing stopwords and all punctuation, in the baseline model context to make sure that our baseline model served as a strong comparison benchmark. In our class assignments, it was common practice to only rely on semantic meaning of words rather than features like punctuation. Furthermore, in a bag of words embedding model, embeddings are created by counting the frequency of a word in the context. Because frequency mattered in these embeddings, removing stopwords and decreasing the amount of stopwords in the dataset from around 44% to around 5% was crucial to making sure the classifier didn't focus on stopwords. 
### b. Results


| **Category**      | **Precision** | **Recall** | **F1-Score** | **Support** |
|------------------|------------|--------|----------|---------|
| **Spoken**       | 0.98       | 0.87   | 0.92     | 254     |
| **Written**      | 0.91       | 0.99   | 0.95     | 325     |
| **Accuracy**     |            |        | 0.94 | 579     |
| **Macro Avg**    | 0.94       | 0.93   | 0.93     | 579     |
| **Weighted Avg** | 0.94       | 0.94   | 0.94     | 579     |

# II. Model 2: BERT Embedding Model 

### a. Embedding & Training
We then used Together AI's m2-bert-80M-32k-retrieval pretrained embedding model to create embeddings for the combined dataset. Then, using Wandb.AI's training interface, we created a bert embeddings classifier model using the following parameters:
1. Learning Rate: 5e-5
2. Weight Decay: 0.01
3. Batch Size: 16
4. Embedding Size: 128
5. Hidden Layer Size: 768
6. Training Data Size: 400
7. Evaluation Data Size: 100
8. Epochs: 3

![IMG_7086](https://github.com/user-attachments/assets/ef032767-8e5a-4b16-84d1-f31c3f1fe23b)

### c. Model Performance

The resulting training valuation we received was the following:

| **Loss** | **Accuracy** | **Precision** | **F1-Score** |
|--------|--------|--------|--------|
| 0.293    | 0.93    | 0.938     | 0.929     |

Here are visual representations of these results:
![W B Chart 2_25_2025, 4_16_36 AM](https://github.com/user-attachments/assets/7a9a9caa-f9d0-4280-8d91-cc711e836087)
![W B Chart 2_25_2025, 4_16_46 AM](https://github.com/user-attachments/assets/bc4488b4-2edc-44e0-ab0e-71214e68b321)
![W B Chart 2_25_2025, 4_16_54 AM](https://github.com/user-attachments/assets/6875d1d2-0f11-45df-aa0b-e0269dfe98b0)


# II. Model Interpretation

### a. Example Sentences
**Text:** Divorce, or judicial separation, is governed by the Matrimonial Causes Act and the Subordinate Courts (Maintenance and Separation) Act, but these acts are only applicable to civil, Christian and Hindu marriages.
**Predicted Class:** written

**Text:** Our delegation worked very closely with Mr. Deiss, and we can testify to his exceptional commitment to the United Nations and his immense capacity for work
**Predicted Class:** spoken

Potential TODO: Continue to tweak our preprocessing/possibly run a comparison of preprocessing out all punctuation and stopwords even for the BERT model. 

### b. SHAP Interpretation
<img width="1109" alt="Screenshot 2025-02-25 at 5 03 46 AM" src="https://github.com/user-attachments/assets/84d06ebf-a4b5-4a00-9fba-ea6e8af44bbf" />
<img width="1110" alt="Screenshot 2025-02-25 at 5 04 22 AM" src="https://github.com/user-attachments/assets/30a931eb-5f46-4da8-8bba-15536cdf8237" />
The two images above show extracted SHAP values for two pieces of text. The top example is a written example from the UN documents dataset and the bottom example is a spoken example from the UN Debates dataset. Our model was not trained on this part of the dataset and our model correctly classified each as either spoken or written. SHAP values help us take a look into how the model reached its classification decision by measuring each word in the text's contribution to the model's decision. In the plots above, the blue left pointing graphics show words that had a negative contribution to the classification. Conversely, the pink/red words are words that positively contributed to the classification decision

Preliminarily creating these SHAP visualizations on just a few examples, we have already begun to make a few hypotheses about differences in spoken and written text. 

If we look at the top example (Written Text), we see that the red highlighted words are "Divorce", "acts", "are, and "applicable" whereas the most impactful blue highlighted words are "but", "these", and "or". The red highlighted words seem to be words that carry more meaning with them, rather than being structural words. If more structural or segue words like "but", or "or", were detrimental to the classification decision, then, an initial hypothesis in this finding is that this example was correctly classified as written because it had less words that could act as filler, transition, or a pronoun. In contrast, the positively contributing words seemed to be nouns, like divorce, and verbs -- with the most impactful verb being an action verb.

If we take a look at the bottom spoken example we see this trend again - pronouns (our, mr, we) and transitions (and) positively impacted the clasification as spoken whereas action verbs (work, worked) made the classification lean more towards written. Interestingly, in this example, "very closely" is highlighted blue which advances another question/hypothesis: does written language generally use more adjectives/ is written language more descriptive than spoken language?

TODO: We will conduct this SHAP value analysis across the entire dataset to extract more widespread trends and difference between written and spoken text and confirm or deny some of our current hypotheses that were exposed in the above example.  

# Remaining Tasks
While we have listed a few TODO's in the previous sections, here is a consolidated list of remaining tasks that we plan or hope to finish for this final project. 

- Expanding SHAP analysis to the entire dataset to validate preliminary hypotheses and create new hypotheses

- Experimenting with additional preprocessing techniques and how it effects our results

- Conducting a more detailed error analysis to understand misclassifications.

- In preparation for the final submission we hope to create more visualizations that can summarize our key findings in an easily digestible way! For example, there are a few different ways to visualize SHAP values (waterfall plots, dependence plots, force plots etc). We will experiment with different visualizations to see which one is the most interpretable.

- Potentially comparing to more baseline/benchmark models as Research Paper #1 in our project proposal did

# III. Conclusion
In this project, we explored linguistic differences between spoken and written text using BERT and a baseline linear regression classifier. Our goal was to accurately distinguish between spoken and written language and then analyze and identify the key features that contribute to this distinction. By leveraging datasets spanning various formality levels and doing extensive and tailored preprocessing to each dataset, we were able to create a diverse dataset of labeled written and spoken texts.

Our baseline bag-of-words model achieved an accuracy of 94%, while the BERT-based classifier achieved 93% accuracy, demonstrating the robustness of both approaches. Since this was a preliminary run of the BERT-based classifier, we believe that with some finetuning of the dataset preprocessing and longer training on the dataset, we can achieve greater accuracy. Our preliminary SHAP analysis provided valuable insights into the model's decision-making process which align with our initial hypotheses and highlight some of the more subtle differences (than formality) between spoken and written language

Moving forward, we plan to expand our SHAP analysis to the entire dataset, refine preprocessing techniques, and conduct a detailed error analysis to further validate and refine our results. These steps will help us uncover additional linguistic patterns and improve the interpretability of our model.

Our Kaggle website with our project draft:
https://www.kaggle.com/code/spuli2002/nlpfin
