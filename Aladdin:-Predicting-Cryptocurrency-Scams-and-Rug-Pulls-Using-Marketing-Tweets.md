#task, #application, #speculation 

Alex Fan, Alex Williams, Charlie Carvajal

# Abstract

The cryptocurrency sphere is a rapidly developing sub-sector of finance. Because of its decentralized and anonymous nature, cryptocurrency investors are particularly susceptible to fraud - such as “pump and dump” scams - where scammers artificially inflate ("pump") the perceived worth of a currency, to later sell ("dump") their holdings for high profit. Scammers take advantage of the speed and anonymity provided by social media platforms like Twitter to spread misleading information and hype about cryptocurrencies, artificially inflating a coin’s perceived worth. We aim to develop a model capable of detecting scams - particularly those utilizing the “pump and dump” scheme - purely based on the tweets from a crypto coin’s official Twitter account page. We have built an NLP model that uses the pre-trained embeddings from BERTweet and a transformer-based architecture to classify different crypto-tweets as coming from a scam or a legitimate coin. Our model achieves a 99% test accuracy and up to 0.99 f1-score on zero-shot data. We’ve found that our model performs similarly with and without masking coin names (substituting coin names with a generic token), suggesting that there are significant differences in scam tweets besides the coin names themselves.

# What this project is about

Over the past few years, the number of individual traders investing in the cryptocurrency market, leveraging its democratized and decentralized attributes to break into finance, has skyrocketed. Consequently, the number of crypto coins created annually has seen a proportional jump in quantity, relying on Twitter to perform their marketing. A large portion of new coins, however, are part of scams aiming to extort money from unsuspecting traders. Millions of dollars of equity can be lost from these scams, emphasizing the importance of detecting them at an early stage. Our project has built an NLP model that takes a corpus of tweets as the input, calculates the probability that the respective crypto coin is part of a scam, and classifies it as either a scam or legitimate based on a set threshold on the probability.

We obtained our data by web scraping Twitter accounts associated with known legitimate/scam coins using a Selenium-based webdriver. We then standardize the length of the tweets to 200 tokens by splitting long tweets and padding short tweets with zeros. Our model uses the pre-trained embeddings from BERTweet and a transformer-based architecture to classify different crypto-tweets as coming from a scam or legitimate coin. We have achieved a 99% test accuracy and up to 99% f1-score on zero-shot data. We've tested our model with masked coin name data and non-masked coin name data towards similar effects. We also tested this against a control classifier using a MLP structure architecture. Additionally, we conducted ablation tests to determine which tokens most heavily correlate with "scam-ness".

# Broad Overview of Our Work

Our project comes with several key steps: data collection/processing, coding the architecture, and analysis.
To briefly outline our progress with data collection/processing, we have collected a corpus of 16 distinct coins: 9 scam coins and 7 legitimate coins. In total, we have 5800 tweets. Due to the goal of having a more generalizable model, we will be continually scraping the internet for more coins to evaluate the zero-shot capabilities of our model. We project that this is sufficient as we are classifying by tweet and not by coin.

With regards to our architecture, we have created full transformer-based model as well as a control model. We are using the BERTweet pre-trained embeddings as it is trained more on the common vernacular of Twitter. We originally used FinBERT, however, it did not have embeddings for emojis and special characters commonly found in Tweets. We coded our own Transformer Encoder block to implement an attention mechanism in our classifier. We then appended an MLP decoder block to turn the mean pooled output of the Transformer Encoder block into a classification. In the case that our model didn’t perform very well, we would’ve looked to add more transformer blocks. 
Secondly, we created another model for control to test our model against a baseline model. This model is built on an MLP and is freely configurable to be either a standard neural network with multiple linear layers or one that mirrors normal logistic regression. 
Our model has proved surprisingly strong results with a single Transformer block and a two-layer MLP. We achieved up to 99% accuracy on test data. This was initially surprising to us as this strength in classification is incredibly rare, and may suggest overfitting due to associations we don’t perceive. To combat this, we have analyzed performance across different test settings and architecture hyperparameters. This includes within zero-shot settings, across different types of coins, and through an alternative data pre-processing mode. We also tried two additional control models, those being Bag-of-Words Logistic Regression and Naive Bayes, which exhibited limited success (~10% less accurate than our transformer encoder model). Out of curiosity, we also tried substituting our transformer encoder block for a decoder one, and we tried a max-pooling function after the transformer instead of a mean-pooling one, both of which we found were slightly worse (again, by around 10%).

# Approach

Our model uses BERTweet embeddings, which it feeds to a encoder-only transformer block. The output of this block is then fed to a classifier block, which is composed of the following layers:

`self.classifier = nn.Sequential(nn.Linear(config.nhid, config.nhid // 2), nn.ReLU(), nn.Dropout(config.mlp_drop), nn.Linear(config.nhid // 2, config.nhid // 4), nn.ReLU(), nn.Dropout(config.mlp_drop), nn.Linear(config.nhid // 4, 1))`

Our primary baseline is a simple neural classifier, so essentially just the above classifier block by itself (without the transformer).

<img width="459" alt="Screenshot 2025-03-09 at 3 00 06 PM" src="https://github.com/user-attachments/assets/7565ed99-82fa-4138-9034-19e4b31e028d" />

Fig. 1: Model Architecture




<img width="514" alt="Screenshot 2025-02-24 at 9 12 15 PM" src="https://github.com/user-attachments/assets/083345c6-dcef-44cc-b67e-85d4bc2538ee" />

Fig. 2: Control classifier-only architecture

Our approach is novel in its specific focus on memecoins. Additionally, traditional methods have generally come in the form of identifying “red flags” that are based mostly on anecdotal or trend-based metrics rather than more probabilistic or heuristic evaluations. These “red flags” include characteristics such as skewed token allocation, a lack of audits, and unlocked liquidity: generally measuring the transparency of a coin’s governance. Our goal is to explore another possible method: to determine if a coin’s marketing, specifically on Twitter, can provide insights into the legitimacy of a coin.

# Experiments

## Data:
We are using a dataset composed of tweets that we web-scraped using Selenium and a custom scraper written in Python. The tweets are from the official accounts of various meme coins, with a roughly even split between scam/non-scam coins.
We tested this across different settings to test samples and splits for possible confounding variables that we didn’t consider. One such hypothesis was that the model was simply learning the names of the coins that were scams as these names would commonly be included in marketing tweets of the official coin accounts. 

## Evaluation:

We are using F1 score and accuracy score with BCE (with logits) loss. We also incorporated ROC-AUC scores where relevant.

Additionally, we were comparing our base model results against three different baseline tests. These baselines were 1. Pure MLP 2. Naive Bayes Classification, and 3. A Bag-of-Words Logistic Regression Model. Each of these baselines are to test the model's capabilities against pre-existing classification algorithms or as an ablation test. For example, our pure MLP model baseline was meant to test the effectiveness of a Transformer block in our architecture. We wanted to see how the addition or removal of the transformers, specifically our transformer-encoder block matched up against just a standard multi-layer perceptron. We came into this baseline with the hypothesis that the MLP would perform worse given its inability to grasp sequence or word positional relations without a self-attention system. 

Second, we chose to implement a version of the Gaussian Naive Bayes classifier that could be found in this textbook: https://probml.github.io/pml-book/book1.html on Probabilistic Machine Learning. The Naive Bayes Classifier is a strong statistically grounded method that people have been using to classify between spam/ham since the 1990s. It leverage word frequencies and maps them on an assumed normal distribution against each class. This is a more specialized form of a Gaussian Bayes Classifier. We also hypothesized that this would perform worse than our standard model given its reliance soley on word frequency, without any positional or relational encodings between word tokens.

Finally, we took a Bag-of-Words Logistic regression model as our final baseline. Logistic regression has been a very common form of classification that maps certain features against the probability of certain classes. We chose a Bag of words model as there was no way to encode positional information very readily in the encoding of bag of words. It did, however, allow us to find which words, based on pure frequency, contributed most to a tweet's "scamminess".

## Experimental Details:

Experiments were run in Google colab on NVIDIA T4 GPUs. The following hyperparameters were used in all models:

`config = SCConfig(block_size=200, drop_rate=0.3, nhid=768, nlayers=2, encoder_layers=1)`

The training setup used 10 epochs, a batch size of 32 tweets, an Adam optimizer (learning rate of 0.001), and BCE with logits loss.

We first started by performing an 80/20 train/test split on the entire dataset (not segregating by account). This performed well, and we found that these scores were incredibly robust to changes in the classification threshold. We were able to achieve comparable scores with the threshold set to 0.05 and 0.95 (1 is scam, 0 is legit). We suspected that this was because the model was outputting extreme logit values (either very close to 0 or 1), due to the binary nature of the sigmoid activation function we utilized in the neural classifier block. We confirmed that this was the case by examining the raw logit outputs of the model. Though we were pleased with these results, we found them to be suspiciously impressive. Our first hypothesis was that perhaps the model was picking up on the names of the accounts if they were present in a tweet, and then classifying the tweet based on this, since it knew which accounts were scam accounts from the training stage. We examined our data, finding that 55% of all tweets across the dataset contained a reference to the name of the account from which they were made. To address this, we tried two forms of ablation studies. First, we used regexes to mask self-references wherever they appeared, replacing them with a [NAME] token (importantly, we did not mask the name of other accounts if mentioned in the tweet, since this could be potentially valuable information). In this experiment, we were able to achieve the same accuracy and F1 scores, implying that our model was actually picking up on the language differences between accounts and not just the names. To further investigate and verify this, we tried another approach: zero shot learning. We retrained the model, removing all tweets from certain scam/nonscam accounts (specifically, DOGE and PARA) and reserved them for testing. This way, the model would have never seen tweets from these accounts before and thus could not have learned their names. We maintained high accuracy and F1 scores with this strategy, further cementing our belief that the model was effectively picking up on linguistic trends within the tweets. Finally, we tried testing a control classifier with the transformer encoder block removed, effectively feeding the mean-pooled embeddings of the tweets into the neural classifier block. Somewhat surprisingly, this also yielded very high accuracy and F1 scores (in both the name-masked and unmasked versions of the dataset). It is somewhat difficult to determine exactly why this is the case, but we hypothesize that it could be a combination of the quality of BERTweet embeddings and the large linguistic differences between accounts, making our classification task inherently easier.

## Results:

**Table 1: Accuracy and F1 Scores of Various Ablation Tests**

| Dataset Type                                | 80/20 on entire set | Zero Shot on DOGE and PARA | 80/20 on entire set (masked names) | Control (classifier only) | Logistic Regression BoW | Naive Bayes | Max-pooling function model | Decoder Swapped Model |
|---------------------------------------------|---------------------|----------------------------|-------------------------------------|---------------------------|-------------------------|-------------|----------------------------|-----------------------|
| **Accuracy**                                | 99.22%              | 99.57%                     | 99.40%                              | 96.72%                   | 89.57%                  | 89.91%      | 90.43%                     | 96.03%                |
| **F1**                                      | 0.9883              | 0.9936                     | 0.9932                              | 0.9544                   | 0.8954                  | 0.8963      | 0.8618                     | 0.9375                |
| **ROC-AUC**                                 | 0.997               | 0.9931                     | 0.9931                              | N/A                      | N/A                     | N/A         | 0.9370                     | N/A               |



Confusion Matrices for Unmasked Model and Control MLP

<img width="1073" alt="Screenshot 2025-03-09 at 3 01 42 PM" src="https://github.com/user-attachments/assets/22478062-743c-492f-ad35-ccfd5e143b1d" />



Confusion Matrices for Naive Bayes and BoW-LR

<img width="1046" alt="Screenshot 2025-03-09 at 3 02 46 PM" src="https://github.com/user-attachments/assets/1b87af73-95ac-43be-afb7-313b6b3efc26" />



Confusion Matrices for Max Pooling and Decoder Ablation Tests

<img width="1060" alt="Screenshot 2025-03-09 at 3 03 21 PM" src="https://github.com/user-attachments/assets/986730be-18d6-4860-8ed5-388b6a8ff520" />



**Table 2: False Negative and False Positive Examples**

| Error Type      | Example                                                                                                                                      |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| False Positive  | Are we running out of time?                                                                                                                  |
| False Negative  | Decentralized, as always. Although the simple one-click yield might remind you of the old CEX days, this new feature is just as decentralized as any on-chain transactions. |


# Conclusions

We are satisfied with the quantitative performance of our encoder-only model. Qualitatively, the false positives seemed vague and "scammy" to the human eye, and the false negatives seemed trustworthy. However, some of the misclassified tweets implied that our masking was not fully effective.​ For example, take this false positive from WIF: "RIP Peanut". PNUT is the name of a scam account​, and this tweet is in reference to the events that inspired the creation of the PNUT coin. Further supporting this, we found that some words in our BoW-LR control model with strong correlations to scams (eg, squirrel) seemed to also be biased towards certain accounts. This may contribute to our model’s extremely high accuracy, suggesting it may be overfit to a degree. If time permitted, it would be beneficial to manually remove all possible references to coin names instead of masking them with a single regex per account. The model's zero shot success insinuates that our high accuracy doesn’t fully stem from this, though. Since our model can handle unseen coins with high accuracy, it must be relying on some linguistic patterns other than just names. We are confident that this is the majority of what the model is doing due to the extensive amount of zero shot tests we carried out and saw success in.

# Code

https://github.com/agwilliams200/aladdin