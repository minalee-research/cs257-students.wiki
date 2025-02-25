_Riyush Thakur and Jerry Liu_ 


# Abstract

In traditional stock analysis, an individual must carefully analyze news articles, company reports, and other text data to predict the price of a stock in the future.  Consequential text data such as earnings reports and news events compel the market to immediately reprice a stock based on the nature of the news. If a language model is capable of understanding these text sources, then an algorithm could efficiently analyze newly revealed text data and swiftly reprice a stock. In this project, we attempt to use vector representations of news articles to predict the 3 day performance of a stock more efficiently than an analyst. Using a dataset of historical news articles and stock prices, we train a model to predict the 3 day price movement of a stock on the day a news article is released. 

# What This Project is About

The goal of this project is to create a stock trading algorithm capable of predicting a stock's price primarily using public news data. Prior attempts at using news articles to predict stock price fall short in either the magnitude of news data or the predictive power of the text data. For example, A sentiment score for a news article can be highly correlated with classical variables like earnings per share that nullify the predictive power of a sentiment score. To address these issues, we use the most comprehensive dataset on news data currently available: [FNSPID](https://arxiv.org/pdf/2402.06698) released in 2024. We also use a dataset of historical stock prices available on Yahoo finance. All data ranges from 2009 to 2020.
   
Specifically, we use word vector representations of articles in the above dataset as an input to predict the price movement of a stock 3 days after the article is released. We evaluate the predictions by measuring their accuracy in predicting future price movement compared to a classical ARIMA time series approach to price prediction. In addition, we test a variety of approaches to creating word vector representations of the articles such as BERT and Word2Vec. In each case, we use the word vector representations to estimate the parameters of a logistic model, LightGBM decision tree, and a feed forward neural network to predict stock price. By training a variety of model architectures on different word vector representations we optimize our prediction accuracy by selecting the best word vectors and architecture for the prediction task.

Finally, we create an algorithm to predict 3 day price movement in real time. This approach allows us to further validate our approach to using news data to predict stock price by trading on the open market rather than historical data. 

# Progress made so far


## Approach

We have successfully preprocesed the FNSPID news dataset by merging it with a dataset of historical stock prices. Each row of the dataset is formatted as follows:

<img width="976" alt="Screenshot 2025-02-23 at 7 39 16 PM" src="https://github.com/user-attachments/assets/c90e9b3a-dd5c-4f14-9daf-bb01189157e1" />

Our approach is to append 2 new columns called "Word2Vec Representation" and "Bert Representation" where each column is a word vector representation of the article title. We create the representation columns by training word vectors on a corpus of all the news article titles. This training approach is computationally efficient and serves as initial insight into the quality of the data towards the stock prediction tasks. After training, we create a Bert and Word2Vec representation for each article title by computing an average word vector of each word in the article title. For example, if a title reads: "Apple releases stunning iPhone Sales ahead of Christmas", we gather word vectors for each word in the title and take an average of the 8 word vectors. This average goes into the corresponding representation column. In addition, we create columns: 3 Day Price Change and 3 Day Price Direction. To be more exact, we're predicting the difference between the 3rd day's close price and the next day's open price. This is because we assume that when the news is released to day, we can buy it tomorrow at the market open. This ensures that our target is a logically reasonable one. This sign of this numerical difference (3 Day Price Direction) is the variable we want to predict using the particular word vector. 

We create a benchmark by training an ARIMA model to predict the 3 day closing stock price minus the 1 Day Open price for each row. ARIMA is the gold standard for quantitative price and trend prediction. By showing an improvement on the 3 day prediction accuracy of the ARIMA model, we validate our approach of using the news article sentiment to predict 3 day price movement. 

Finally we have trained a logistic model and a LightGBM decision tree model with the word vector representations to predict the 3 day price change and 3 day price movement of the stock. Accuracy, F1 Score, Precision, and Recall are used to evaluate predictions with each combination of word vector and model architecture. We also conducted hyper parameter tuning using grid search to ensure optimal training parameters such as learning rate, number of estimators, and number of leaves in the LightGBM approach. The prediction quality metrics across all approaches and configurations allow us to select the best approach to using sentiment for stock price prediction. The best approach is compared to the classical ARIMA model benchmark for final validation.

## Experiments

### Benchmarking with ARIMA Model

To validate the predictive value of our word vector approach, we establish a benchmark using an ARIMA (AutoRegressive Integrated Moving Average) model. The ARIMA model is trained to predict the 3-day closing stock price minus the 1-day opening price, using historical price data. Since ARIMA is a well-established method for time-series forecasting, it serves as a standard against which we can compare our approach that incorporates news article sentiment.

Model Setup: We use a simple ARIMA(1,0,1) model to predict the 3-day price movement for each day or row in the dataset. 

Performance Metric: ARIMA’s predictive accuracy is measured by the number of times it correctly predicts the direction of price movement with -1 mapping to down and 1 mapping to up. 

Comparison Results: We find that the ARIMA model correctly predicts the price movement on 60% of days when a news article is released. Here, the ARIMA doesn't take in any news data: we're just testing its performing on the subset of dates that follows news release.

Next, we train BERT and Word2Vec embeddings on a corpus of article titles. This step allows us to transform unstructured text data into numerical inputs for our Logistic and LightGBM models. We employ two machine learning models to predict the 3-day price change and 3-day price direction based on article title representations. We take a random 80-20 train-test split of the processed data table for each model architecture. 

### Logistic Regression

We fit separate logistic regression models using Word2Vec and BERT representations as features. The trained models make predictions on the test data, and evaluation metrics are computed. The training procedure finds the best estimates of w and B for the equation:
 
<img width="400" alt="Screenshot 2025-02-23 at 8 28 19 PM" src="https://github.com/user-attachments/assets/370b3109-c4a4-4474-a131-baa454e3b72d" />

If P(Y = 1) > 0.5, the model predicts an upward price movement.
If P(Y = 1) < 0.5, the model predicts a downward price movement.

Then, we come up with predictions of 3 day price direction and evaluate the prediction accuracy on the test split. We report an accuracy rate of .503 using Word2Vec vectors on a logistic model and .511 using BERT vectors on a logistic model.

### LightGBM Classifier

LightGBM is a gradient boosting framework optimized for speed and efficiency. We initialize two separate LightGBM classifiers using Word2Vec and one using BERT. Model hyperparameters such as learning rate, number of estimators, and number of leaves are set using GridSearch 5 fold cross validation. We arrived at hyper parameters: learning_rate: 0.05, number of estimators: 100, and number of leaves: 50. 

Similar to the Logistic model, we trained on an 80-20 train-test split, ensuring that we evaluate generalization performance on unseen data. Then, we come up with predictions of 3 day price direction and evaluate the prediction accuracy on the test split. We report an accuracy rate of .531 using Word2Vec vectors on a LightGBM model and .552 using BERT vectors on a LightGBM model.

In the above training, Grid Search was performed to optimize the parameters.

## More Detail on Progress Report, using Code Output:

We've already completed all of the above experiments, and basically 100% of what we set as our primary goal in the project proposal. Though we see more room for improvement in our performance metrics, and that is what we will be working on next.

To begin, we plotted some data distributions.

![image](https://github.com/user-attachments/assets/725f6ba3-2ebd-4dc8-9bcb-a69d27ab3dc5)

![image](https://github.com/user-attachments/assets/06dcec8c-a676-4bd4-b4d0-1bcce8078235)

We can see that the up and downs are mostly even, but not completely, therefore to negate some of this bias, we downsampled the larger set using random sampling without replacement to match the smaller set. This ensures that our binary classification model doesn't just uniformly predict the larger class's label. 

Then we did some conversion of the price dataset's Date type, from utc to US Eastern time, then merged it with the news dataset which already had Date in Eastern time.

Then we successfully generated bert and word2vec embeddings for each word and used average method to obtain embedding for each sentence. Then we have trained and finetuned the Logistic and LightGBM model for each embedding type. Here are their performance metrics, according to what we outlines in the proposal:

Logistic:

![image](https://github.com/user-attachments/assets/7e082c74-a18c-4901-bdff-349176c88162)

LightGBM:

![image](https://github.com/user-attachments/assets/12f81c53-4711-40d7-a203-021b9cf640c0)

ARIMA:
![image](https://github.com/user-attachments/assets/e7a9d7b6-aaae-4f96-a64b-26e1f0a00794)

And yes, while our model does better than random guessing (0.54 > 0.5), it false short of the ARIMA model which has 0.6 accuracy. Therefore, although we've done 100% of the work outlined in our original proposal, we see room for more improvements as we completed our experiments.

Remaining tasks

Next, we plan to implement an approach using the sentiment scores along with previous stock price in a prediction algorithm for 3 day price performance. This approach augments the power of the ARIMA model with our sentiment based approach. Specifically, the LSTM would capture statistical trends in the price movement as well as the sentiment of news articles. We hope that this approach produces a prediction accuracy better than the benchmark ARIMA model. Finally, we plan to create visualizations for our accuracy metrics that best convey the performance of our sentiment based approaches.

Here's a repo of our code:
https://github.com/JerryChinaL/nlp-final-code/tree/main