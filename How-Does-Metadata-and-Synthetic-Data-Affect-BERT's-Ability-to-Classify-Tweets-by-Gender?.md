#application #task #dataset

Robert Wang, Olivia Joergens, & Margaux Reyl

# Abstract 

Our project aims to improve the accuracy of machine learning models in predicting user demographics, specifically gender, from Twitter data. By analyzing both tweet content and publicly available user information, we aim to build a model that can more accurately determine these demographic traits relative to pre existing methods. Our initial results indicate that the incorporation of certain additional user metadata, specifically profile descriptions and usernames, increases classification accuracy.  

# What this project is about

Social media profiles pose a valuable source for data from which demographic information can be extracted, supporting research across various fields. While many models rely solely on the tweets themselves, this project aims to explore how classification accuracy can be improved, bias reduced, and model robustness enhanced through the incorporation of additional data beyond tweet content. Using publicly available data, such as profile bios, tweet frequency, and engagement metrics, we explore how the incorporation of these further data points might further refine the accuracy of classification tasks and mitigate bias in providing a more extensive, comprehensive representation of users across demographic groups. 

In order to develop a model that enhances demographic classification, we integrate these features alongside textual content and review whether they improve classification accuracy and model robustness. We additionally explore how certain data augmentation techniques, specifically synthetic tweet generation, might further improve our model’s performance. 
To achieve this, we use publicly available Twitter datasets that contain labeled demographic information to train our model. Preceding analysis, we preprocess the data, removing irrelevant content and standardizing text, in order to ensure consistency and accuracy. Our approach involves fine-tuning transformer-based language model, BERT, incorporating an additional classification layer that integrates both tweet content and user profile data. 

The model's performance is evaluated using standard classification metrics such as accuracy, precision, recall, and F1-score. Additionally, we conduct an error analysis to identify patterns in misclassification and assess whether integrating metadata and synthetic data generation leads to meaningful improvements in prediction quality. Our findings will help determine whether language models can more effectively classify user demographics when provided with a richer set of features beyond just textual content. Ultimately, this project contributes to a better understanding of the relationship between language, online behavior, and demographic identity, with potential applications in a range of disciplines, including social science research, digital advertising, and content personalization.

# Progress Made So Far 
Since the original proposal, we have progressed in cleaning, training, and expanding our dataset and models. We first refined our dataset, isolating existing, complete profiles and excluding tweets in which the confidence level of gender classification fell below 100%. We then trained a BERT-based model for demographic classification. At this stage, we only used tweet texts. After establishing this baseline, we began to incorporate user metadata, including profile descriptions, names, and locations and repeated the training process on this enhanced dataset. We additionally generated synthetic tweets and profile metadata using the Meta-llama model, allowing us to create additional, diverse data for experimentation.

# Approach 

Our project utilizes BERT in two stages. We first fine-tune a tweet-only model, training BERT using only tweet content as input. The dataset is preprocessed, tokenized using the BERT tokenizer, and split into 80% training and 20% validation sets. The model is trained using a cross-entropy loss to classify tweets as either male, female, or brand. Tweets lacking a gender designation are removed during preprocessing. After establishing this initial model, we incorporated user metadata, including profile descriptions, names, and locations and repeated the training process on this enhanced dataset in order to assess whether additional features improve classification tasks. To enhance the model’s performance further, we generated synthetic tweets and profile metadata using OpenAI's gpt-4o-mini to create additional data points that align with the preexisting dataset and aid in addressing imbalances. In order to evaluate model performance, we compare results between two baselines. In the first experiment, the tweet-only BERT model serves as a benchmark to determine how well tweet text alone can classify demographics. In the second experiment, the tweet + metadata BERT model allows us to measure whether adding profile information improves classification accuracy. We are primarily evaluating the model’s performance using accuracy, but we also log the precision, recall, and F1-score.

# Experiment

## Dataset

This project uses the Twitter User Gender Classification, available publicly on Kaggle, containing 13,804 rows of labeled demographic information including gender classification (male, female, and brand), username, bios, location, and various engagement metrics. This dataset is appropriate for our task because it provides a wide-range of profile information (further information is not available in publicly available datasets due to privacy restrictions) that can serve to understand what kind of variables are most influential in improving classification accuracy. Using this dataset, we derive demographic classification using tweet content as our baseline, to which we compare additional profile metadata metrics in order to evaluate and further improve our model. For now, we only use 1000 rows of the dataset to train/validate the model and another 500 rows to test the model.

## Evaluation Method

We use standard metrics of classification in measuring model performance: accuracy (reflective of correct classifications across total predictions), precision (reflective of the proportion of correctly predicted positive cases out of all predicted positive cases), recall (reflective of the proportion of actual positive cases correctly identified by the model), and F1-score (reflective of the harmonic mean of precision and recall, balancing both measures).

## Experimental Setup

Our project utilizes BERT (Bidirectional Encoder Representations from Transformers) in two stages in order to classify user demographics based on Twitter data. We first fine-tune a tweet-only model, training BERT using only tweet content as input. The dataset is preprocessed, tokenized using the BERT tokenizer, and split into 80% training and 20% validation sets. The model is then tested on a separate set of tweets outside of training or validation data to obtain further OOS results. Following preprocessing, the model is then trained using a cross-entropy loss function to classify tweets into one of three categories: male, female, or brand (tweets without no gender designation specified are removed during preprocessing). We fine-tuned pretrained BERT using the following specifications:
- Batch Size: 16
- Epochs: 5
- Learning Rate: 2e-5
- Optimizer: AdamW with weight decay
- Loss Function: Cross-entropy loss 
- Training/Validation: 80% training/20% validation
- Hardware: GPU-enabled environment

## Metadata Analysis

For our metadata analysis, 

# Results

## Metadata Analysis

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-2c06763c-7fff-6c1a-e6ee-89b3edbf3024"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:3pt 0pt 0pt 0pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">
Metadata Included | In-Sample Accuracy | Out-of-Sample Accuracy
-- | -- | --
Base (no metadata) | 55.10% | 58.00%
All Metadata (username, bio, location) | 79.00% | 60.70%
Username | 71.30% | 74.10%
Bio | 71.00% | 76.00%
Username and Bio | 79.50% | 81.20%
Location | 59.80% | 62.30%
</div></b>

![image](https://github.com/user-attachments/assets/3c2c7203-756c-40ab-8a3a-4042f04ec7c2)


- The base model, which relies solely on tweet text, performs modestly—only slightly better than chance for a three-class problem.
- When used individually, both username and bio improve accuracy noticeably compared to the base model. More importantly, when these two metadata fields are combined, they work synergistically, and improve the out-of-sample accuracy to over 80%. This suggests that the linguistic patterns or personal identifiers in usernames and bios are strong indicators of gender in the dataset.
- In contrast, location metadata performs poorly, performing only slightly above the base model. This implies that location either has a weak or non-existent correlation with gender in the dataset or that its signal is too noisy. Moreover, when location is added to username and bio (resulting in "All Metadata"), the in-sample accuracy is decent (79.0%) but the out-of-sample accuracy drops dramatically to 60.7%. This deterioration strongly suggests that location introduces noise.

## Synthetic Tweets Analysis

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-2c06763c-7fff-6c1a-e6ee-89b3edbf3024"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:3pt 0pt 0pt 0pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">
Metadata Included | In-Sample Accuracy | Out-of-Sample Accuracy
-- | -- | --
Base Model (No metadata) | 65.00% | 61.00%
All Metadata (username, bio, location) | 85.50% | 61.00%
Name | 78.20% | 72.00%
Bio | 78.70% | 74.30%
Name and Bio | 76.90% | 69.60%
Location | 64.60% | 63.30%

![IMG_4570](https://github.com/user-attachments/assets/b753c131-138e-49a1-9842-db57f06397c2)

- In the base model and the model with location metadata, the model with fake tweets included performed performed a few percentage points better. However, 

# Future Steps

The next phase of our work will concentrate on retraining the model using a significantly larger dataset. Initially, we validated our pipeline by training on 1,000 tweets; however, for the final report, we plan to expand our training set to 10,000 tweets, with an additional 3,000 tweets reserved for out-of-sample testing. This increase in data is expected to enhance the model’s generalizability and overall performance.


Furthermore, a key component of the upcoming work involves generating a larger set of synthetic tweets for the second portion of the project. Once these synthetic tweets are produced, we will incorporate them into the existing training data. The model will then be retrained using this augmented dataset and evaluated using the same metrics and methods applied to the original model. This approach aims to assess the impact of synthetic data on model performance and further refine our predictive capabilities.


