#task-driven, #analysis-driven, #evaluation-driven

Kannon Bhattacharyya, Kruthi Gollapudi

# Abstract

Emotional classification is a common task in NLP literature, however, researchers often use different types of emotion classification models to address this. We are comparing five types of emotion classification models: a Vanilla RNN, a Forward LSTM, a Bidirectional LSTM, an Attention-Based RNN, and a pre-trained BERT on their performance classifying emotions from two types of datasets: Tweets and Reddit Comments. While BERT will act as a pre-trained control, we will train the other four models on each dataset, testing their emotion classification performance both within each dataset as well as how the models perform on the other respective dataset, and providing us with information on the emotion classification ability and cross-applicability of the different models. So far we have trained and evaluated the Twitter-trained models with accuracy, cross-entropy loss, F1-score, and McNemar's test. 

# What this project is about

The goal of this project is to further the knowledge of emotional classification models in NLP research. We will train four types of NLP models (Vanilla RNN, Forward LSTM, Bidirectional LSTM, Attention-Based RNN) independently on two different datasets, with one containing Tweets and the other containing Reddit comments. We will also use a fifth pre-trained BERT model as a baseline. This research will highlight the pros and cons of certain NLP models in emotional classification, providing to the literature reasons to use or not use them for similar tasks, as well as highlighting the interchangeability of these models with one another. Firstly, our work will demonstrate the relative performance of these models with one another in classifying emotions from a separate split of the dataset it was trained on. Second, we will test these models on the opposite dataset (Twitter to Reddit and Reddit to Twitter) to demonstrate the cross-applicability of each of these models. Finally, we will compare each of the model predictions to the actual emotions, analyzing which emotions were confused with one another, and analyzing the specific emotion overlaps for each model. We will also analyze specific test cases amongst both datasets, showing how their classifications under each model reflect the inner workings and differences between the types of models.  While we are interested in evaluating the performance of these models, we are also interested in how emotion is classified when it is in the form of online slang. Since Twitter and Reddit have very unique and distinct styles of speaking compared to one another and the rest of the internet, we are curious what trends each model will pick up on during training, and whether they will differ. 

# Progress Made So Far

Since our proposal, we have downloaded our datasets. We have preprocessed our datasets into Data Loaders, as well as separated them into positive and negative emotion labels. We then plotted the emotion label distributions to get a sense of our data. We then created the classes for our four types of models, and loaded the pre-trained BERT. We trained and validated the four types of models on the Twitter dataset. Finally, we calculated accuracy score, f1-score, cross-entropy loss, and McNemar's test on the Twitter model performances. 


# Approach

We are using basic PyTorch implementations of our models in Google Colab, since we want the models to mainly differ in their type and be relatively controlled beyond that. Though this may change, we are planning on using the following parameters in our models (adjusting for the type of model accordingly, as in some numbers will be doubled in the bi-directional LSTM): batch size = 128, word and hidden embedding dimensions = 256, model layers = 2, dropout rate = 0.5, gradient clipping value = 0.25, and backpropagation through time = 50. Each model will be trained on a "training" split from the datasets. For our BERT model, we will use Hugging Face’s BERT-Emotions-Classifier, which includes the Twitter dataset labels in its pre-trained classification. Since the models learn different emotions, we will also further simplify the labels into positive and negative: the Reddit dataset is already divided as such, and we will subset the Twitter dataset’s sadness, fear, and anger as negative, and joy and love as positive. Therefore, we can use statistical analyses to successfully predict the classification of Tweets and Reddit comments as positive or negative in the across-dataset predictions, providing us with scores on the cross-applicability of each of the five models.  The creator of the datasets used pre-trained tokenizers to analyze emotional classification. As a result, we have access to the performance of these pre-trained models on this dataset. We can compare these results to the results of our models as a baseline, using them to further analyze the successes and shortcomings of our four RNNs. Our model-evaluation metrics will be cross-entropy loss (H(p,q) = -Σp(x) log q(x), F1-score, and McNemar's test, along with confusability-matrices to analyze emotion overlap. 


# Experiments

**Data:**

The first dataset we plan to use is the Twitter Emotion Classification dataset from Kaggle by Andrey Shtrauss (https://kaggle.com/code/shtrausslearning/twitter-emotion-classification). This dataset contains many Tweets, each classified by the big five emotional labels listed above. The training dataset contains 16,000 tweets. The validation and testing dataset each contain 2,000 tweets. The total number of tweets in the dataset is therefore 20,000. Each dataset is stored as a csv containing the Tweets (strings) in the first column and the classification labels (integers) in the second column. The dataset is positively reviewed for its clarity and presentation with no overt problems. Additionally, the vocabulary size is 30,522. Second, we plan to use the Go Emotions: Google Emotions dataset from Kaggle by Shivam Bansal (https://www.kaggle.com/datasets/shivamb/go-emotions-google-emotions-dataset/data). This dataset contains Reddit comments classified by a scheme containing 28 total emotion labels. The training dataset contains 43,410  Reddit comments, the testing set contains 5,427, and the validation set contains 5,426. So the entire dataset consists of 58,009 items. Each dataset is downloadable from [Github](https://github.com/google-research/google-research/tree/master/goemotions) as .tsv files, where each row corresponds to a single rater’s annotation of a comment, including the text, unique-id, and metadata about each text entry. Each dataset was designed with emotion classification in mind. 

**Evaluation Method:**

At a basic level, we can use the percentage of correctly classified Tweets per model. Furthermore, we can also examine the percentage of correctly classified Tweets per emotion. Our main metric of loss will be Cross-Entropy Loss, which is the industry standard for calculating the success of a classification model. We will calculate Cross-Entropy Loss with the equation H(p,q) = -Σp(x) log q(x) where p(x) is our true probability distribution and q(x) is the model’s predicted probability distribution. By comparing the Cross-Entropy Loss of each model, we will be able to tell which of our four models most effectively classified the emotions portrayed in the Tweets. In addition, we will also calculate the F1-Score for each of our models in each of the types of analysis, providing a measure of successful classification in both within-dataset analysis and across-dataset analysis. We will finally use McNemar’s test, which allows us to find the comparative significance value of each model, using it to determine whether the performance differences between the models are significant. 

**Experimental Details:**

To run our experiments, so far, we have trained four new models (Vanilla RNN, LSTM, BiLSTM, Attention-based RNN) through PyTorch on the Twitter dataset using the following parameters: epochs = 10, batch size = 48, word and hidden embedding dimensions = 256, model layers = 1 for RNNs and 2 for LSTMs, dropout rate = 0.5, gradient clipping value = 0.25, and backpropagation through time = 50. We also used the default settings of the Adam optimizer and Cross Entropy loss and trained the models on a Tesla T4 GPU through Google Colab. The same parameters will be used when training the models on the Reddit dataset to maintain consistency. The training process involves: initializing the correct vocab size, initializing the hidden state per batch, passing the input batch through model, compute loss, backpropogate and update weights, and then validate the performance every epoch. The models were also saved locally to allow for later use.


**Results:**

As mentioned earlier, we plotted the emotion label distributions from the two datasets:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/7499164e-5916-433a-9bc3-f8d8f7e17aa2" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/5a947da9-9d35-4b71-b810-cc6d27b6c674" />


For preliminary results, we set up the four models and trained them on the twitter training set. We evaluated their performance against the test set using cross entropy loss and f1 score, shown here:

<img width="369" alt="image" src="https://github.com/user-attachments/assets/e8ae42c7-c8fd-4e48-8f03-c83a5d03d6e7" />

These results indicate that the Vanilla RNN performs slightly worse at emotion classification than LSTMs, Bi-Directional LSTM, and Attention-Based RNNs. They also indicate that the bi-directionality of the LSTM does not improve its classification ability, but the attention mechanism within the RNN does improve its classification ability. 

We also compared the models performance with a McNemar's test, shown here:

<img width="389" alt="image" src="https://github.com/user-attachments/assets/a8f7cf3c-0712-4bc9-bbe4-ac699385be1e" />

These results make sense given that the Vanilla RNN was the only model with a significantly different outcome. 

Since we only used epochs=10 for this training scheme, our results are very low. Since we already have our training-evaluation pipeline configured, this won't be a big fix for the future. We hope that a more comprehensive training scheme with a greater number epochs will improve our accuracy scores.


# Remaining Tasks

For the remainder of our project, in addition to training our models with a greater number of epochs, we will replicate the steps from above with the Reddit dataset. This will not take long, since we already have the Reddit Data Loaders prepared, as well as the model classes established. We will also evaluate the performance of a pre-trained BERT classifier on both datasets, as well. Finally, we will evaluate the cross-applicability of the models by introducing them to each others test sets, measuring which models cross-apply from dataset to dataset better than the others. We will use this information to calculate emotion similarity across dataset between the different label types. 
