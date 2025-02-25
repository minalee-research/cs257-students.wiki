# Abstract
Policy makers are increasingly interested in pursuing societal wellbeing, not just GDP, as a policy priority (Graham 2021). Social media, where users often post their thoughts and feelings, can therefore serve as indicators. In this project, we hope to improve upon the existing method of predicting wellbeing from social media posts established by Jaidka et al., 2020 using word embeddings. Preliminary evidence shows a moderate correlation between our model's predictions and the state wellbeing indices.

# What this project is about

Existing methods of predicting wellbeing from social media posts uses dictionary methods and topic modelling to extract insight from text (Jaidka et al., 2020). There, the researchers obtained geolocated Twitter posts and the wellbeing index of every US county via national surveys. They conducted supervised learning on a county level, whereby for each country they combined Twitter posts located in that county, extracted the language features, and used ridge regression to predict that county's wellbeing index. 

With the advancement of transformers, however, we wish to improve upon this method by using contextualized embeddings as features – specifically BERT. As such, our overarching goal remains the same as Jaidka et al’s (2020). To keep our methods comparable, I will be conducting my analysis at the county level and use supervised learning via ridge regression. However, due to data privacy, the previous study did not post their data. I will be using a separate Twitter dataset and county level wellbeing indices from another national survey. As such, I will first replicate Jaidka et al.’s method on our data set to establish a baseline performance, and then move on to the embeddings method.

# Progress made so far

1. Obtained a comparable data set (more on this later) and preprocessed it.
2. Applied BERT transformer to the data set to obtain our features
3. Applied ridge regression for training and obtained predictions and correlations.


# Approach

## Main Approach
I will be conducting my analysis on the county level. Each county is labelled with a wellbeing index obtained from the University of Wisconsin Population Health Institute from 2010. I then obtain geolocated Twitter posts and users during the period of 2009 - 2010 (CITE). I match each user to their respective counties, and for each user, I encode a separate sentence embedding for each of their posts via SBERT. Afterwards, I average the embeddings for each user to obtain a user level embedding and then average again across all the users in a county to obtain a county level embedding. This 768 dimension embedding will serve as our features. Once we have the features and labels, we apply ridge regression to predict each county's wellbeing. We use a train-test split to obtain a set of test predictions which we will correlate with the true labels. 

## Baseline
For the scope of this study, we say that our method produces more accurate results if the correlation with the true labels is higher than the correlation produced by replicating the previous study's method. Note that, to show that our study is internally valid, the correlation which we will be using as a baseline is not the one reported in the reference paper, but rather the correlation we obtain by replicating the method on our new data set.



# Experiments

## Data
1. Geolocated twitter posts (Cheng et al., 2010). This data set contains a training set and a testing set. The training set contains 115,886 Twitter users and 3,844,612 posts. The test set contains 5,136 Twitter users and 5,156,047 posts. All posts were collected in the period of September 2009 to January 2010.

2. County Health Rankings & Roadmaps (CHR&R) from the University of Wisconsin Population Health Institute. This study contains physical and mental health indices from each county in the periods 2010 - 2024. We use the 2010 data in this study so that the population we are estimating matches with the twitter users. Specifically, we will be using the "Mental Health" index as our county label.

The study by Jaidka et al. 2020 aggregated the wellbeing indices for each county from 2009 to 2015 obtained via the Gallup national survey and used a 10% Twitter sample from 2009-2015. Neither of these are publicly available, so we use the above two data sets as substitutes.

## Evaluation method.
Since we are using supervised learning, the usual MSE loss applies when training our models. However, our main metric is the correlation between the predicted labels and the true labels for each county. We will be comparing the correlation obtain using our embedding method with the previous method to evaluate if the new method is an improvement. We use correlation rather than the typical validation loss metrics as it was used in the Jaidka et al. 2020 paper and seems to be the convention in the field; in the end, we are interested in whether or not our model has any explanatory power for wellbeing, and so correlation serves as a more intuitive metric.

## Experiment Details
To obtain the sentence embeddings, I used the SBERT python module and the mpnet-base model from Microsoft. For ridge regression, I use a penalty term alpha=1.0. I first run it on the training set, and then use the test set to obtain a set of predictions which I will correlate with the true labels. This is then compared with the correlation obtained from replicating the previous study's method.

# Remaining tasks
1. The first order concern currently is to replicate the previous study's method to serve as comparison for our model. Their library is outdated so we need to replicate by following the procedure in their supplement.
2. I mentioned that the previous study used ridge regression. That actually also use post-stratification to ensure that the Twitter and Gallup populations are comparable. In the study, the effect of adjusting for this was not significant, although we could also do this to add rigor.
3. I also hope to use more advanced models such neural networks for supervised learning as an extension.


#References
SBERT. https://sbert.net/index.html

Graham, Carol (2021). Making well-being a policy priority: Lessons from the 2021 World Happiness Report. https://www.brookings.edu/articles/making-well-being-a-policy-priority-lessons-from-the-2021-world-happiness-report/

Jaidka, K., Giorgi, S., Schwartz, H. A., Kern, M. L., Ungar, L. H., & Eichstaedt, J. C. (2020). Estimating geographic subjective well-being from Twitter: A comparison of dictionary and data-driven language methods. Proceedings of the National Academy of Sciences, 117(19), 10165-10171.

Z. Cheng, J. Caverlee, and K. Lee. You Are Where You Tweet: A Content-Based Approach to Geo-locating Twitter Users. In Proceeding of the 19th ACM Conference on Information and Knowledge Management (CIKM), Toronto, Oct 2010.

County Health Rankings. https://www.countyhealthrankings.org/