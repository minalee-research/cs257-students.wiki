**Predicting Bank Holding Company Returns Based on Sentiment Analysis**

`#SentimentAnalysis`, `#TimeSeriesForecasting`, `#Transformers`

Emma Mignocchi

# Abstract

This project explores the predictive power of sentiment analysis in financial disclosures by analyzing bank holding companies’ Management’s Discussion and Analysis (MD&A), Risk Factors, and Quantitative and Qualitative Disclosures About Market Risk sections. Using sentiment scores and word-based semantic analysis, we aim to compare their effectiveness in forecasting bank stock returns. Comparing transformer-based sentence semantics with word-level semantics is crucial, as sentence embeddings can capture contextual nuance and phrase-level sentiment shifts that individual word-based methods may overlook, potentially leading to improving, or simplifying, current prediction models. Initial findings suggest that sentence-level semantic analysis has a larger range of sentiment variation than word-level analysis. However, while sentence-level sentiment scores appear to offer better predictive insights, neither method currently shows strong statistical significance in ARMA models to predict returns within 1 day. 

# What this project is about

This project investigates the role of sentiment analysis in predicting bank stock price movements following the release of annual reports. While prior research has explored textual sentiment’s impact on banks themselves, existing studies lack transparency regarding the specific banks used. To address this, we shift our focus to bank holding companies and analyze sentiment within key financial report sections.

We use data from 44 bank holding companies spanning 2007 to 2019, examining negative and net sentiment scores extracted from:

* MD&A (Management’s Discussion and Analysis)
* Risk Factors
* Quantitative and Qualitative Disclosures About Market Risk
Additionally, we incorporate bank closing prices (1-day, 5-day, and 30-day returns) post-earnings release to measure the market reaction.

The primary objectives are:
1. Compare word-level vs. sentence-level sentiment analysis and evaluate their statistical properties.
2. Examine whether sentiment scores offer predictive value in stock returns, particularly through an ARMA model.
Preliminary results indicate that sentence-level sentiment analysis exhibits greater variability, whereas word-level analysis provides a smoother trend. The sentiment trends in Risk Factors and MD&A sections show divergence, particularly from 2008 to 2012, where word-based sentiment captures an upward trend that sentence-based methods do not. Additionally, while System GMM was initially considered, it proved unsuitable due to the small dataset (~400 observations). Instead, ARMA(2,0,1) models were used as baselines, revealing potential but weak predictive power in sentiment scores.

# Progress made so far

**Data Analysis**
* Collected financial reports and stock return data for 44 bank holding companies (filtered to 33 companies with complete data).
* Conducted word-based vs. sentence-based sentiment analysis, identifying significant differences in sentiment variability.
* Identified key trends in sentiment over time, particularly around major financial events (e.g., 2010 downturn).

**Modeling & Experiments**
* Attempted System GMM, but the small dataset resulted in an unreliable Hansen J-statistic.
* Developed ARMA(2,0,1) models for baseline analysis.
* Evaluated autocorrelation (ACF) of model residuals, revealing some dependencies at lag 11.

**Preliminary Findings**
* Sentence-level sentiment scores show larger variance but stronger predictive signals.
* Negative sentiment trends align with market downturns, such as 2010 (high negative sentiment, low returns) and 2014 (declining negative sentiment, increasing returns).
* Neither word- nor sentence-based sentiment scores are statistically significant predictors under the current ARMA model.


## Approach

**Main approach:**
Once the dataset was prepared, I applied two different sentiment analysis methodologies:

**1. Sentence-Based Sentiment Analysis (Transformer-Based Approach)**
For sentence-level sentiment scoring, I utilized the DistilRoberta model, specifically the mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis model, which is fine-tuned on the Financial PhraseBank dataset. The model was trained with the following hyperparameters: Learning Rate: 2e-5, Training Batch Size: 8, Evaluation Batch Size: 8, Optimizer: Adam (betas = (0.9, 0.999), epsilon = 1e-8), LR Scheduler: Linear, Number of Epochs: 5.
This model was chosen for its ability to capture contextual nuance at the sentence level, providing more refined sentiment scoring than traditional word-based methods.

**2. Word-Based Sentiment Analysis (Lexicon-Based Approach)**
For word-level sentiment scoring, I implemented the Loughran and McDonald’s financial dictionary, following the same methodology as Javid Iqbal & Khalid Riaz in their research. This method involves counting occurrences of positive, negative, and neutral words within each financial report section. Both sentiment analysis methods resulted in counts of positive, negative, and neutral words for each company and year. To convert these counts into sentiment indices, I applied the widely used sentiment formulas:

$$
\text{Negative Sentiment Score} = \frac{\text{Negative Word Count}}{\text{Total Word Count}} \times 100
$$

$$
\text{Net Sentiment Score} = \frac{\text{Positive Count} - \text{Negative Count}}{\text{Positive Count} + \text{Negative Count}}
$$

These formulas assign two sentiment scores per section (MD&A, Market Risk Disclosures, Risk Factors) per company per year. Companies missing any of these three sections were removed from the analysis, reducing the dataset to 33 bank-holding companies.

### Predictive Modeling: ARMA Model
To analyze the relationship between sentiment scores and stock returns, I implemented an ARMA model (AutoRegressive Moving Average). The ARMA(2,0,1) model was chosen to account for lagged dependencies, capturing the effect of both previous sentiment scores and past stock returns. The mathematical representation of the ARMA(2,0,1) model used in this analysis is: 

$$
X_t = c + \phi_1 X_{t-1} + \phi_2 X_{t-2} + \theta_1 \epsilon_{t-1} + \epsilon_t
$$

where:
- $y_t$ = Company return at time t
- $X_t$ = Matrix of {MD&A Net Sentiment at time $t$, MD&A Negative Sentiment at time $t$, Risk Negative Sentiment Score at time $t$, Risk Net Sentiment Score at time $t$, Disclosures About Market Risk Negative Sentiment Score at time $t$, Disclosures About Market Risk Net Sentiment Score at time $t$}.
- $R_{t-1}, R_{t-2}$ = Lagged returns
- $\epsilon_t$ = Error term
- $\phi_1, \phi_2$ = Autoregressive (AR) coefficients
- $\theta_1$ = Moving Average (MA) coefficient

**Baselines:** 
To assess the effectiveness of sentiment scoring methods, I used Sum of Squared Residuals (SSR) and Log-Likelihood as evaluation metrics in ARMA regression results. The key comparison was between: Sentence-Based Sentiment Scores (Transformer-Based Semantics) and Word-Based Sentiment Scores (Lexicon Approach).
Originally, I planned to replicate the analysis from Javid Iqbal & Khalid Riaz by using the same banks as in their study. However, their paper did not disclose the specific banks they used, which required me to compile my own dataset of bank holding companies.

**Novelty:** 
The novelty of this project is highlighted in two key ways. First, it compares Transformer-based sentence semantics with word-level sentiment analysis, addressing a gap in existing research that primarily focuses on embeddings and prompt-based approaches. By utilizing standardized sentiment scoring formulas, this study provides a structured evaluation of these methodologies in financial forecasting. Second, the project specifically examines bank holding companies, a subset of financial institutions that have received relatively little attention in sentiment analysis research. Unlike general financial sentiment studies, this research isolates the impact of sentiment within a well-defined sector, allowing for more targeted insights. By analyzing both sentence-based semantic modeling and word-based sentiment scoring, this study assesses their relative effectiveness in predicting market returns. Future work will focus on refining feature engineering techniques and model specifications to improve predictive accuracy.

## Experiments

**Data**
The first step of this project involved gathering financial report data from the JanosAudran/financial-reports-sec repository. However, the dataset was too large to load in its entirety, so I downloaded it in 10 separate JSONL files to facilitate import into Jupyter Notebook. Once the data was successfully loaded, I examined the filing data, which contained over 20 different sections. To focus on sections that reflected tone and sentiment rather than numerical or logical text, I selected the following three sections: Management’s Discussion and Analysis (MD&A), Quantitative and Qualitative Disclosures About Market Risk, and Risk Factors. Additionally, I compiled a list of 44 bank-holding companies through independent research, ensuring the dataset was specifically tailored to financial institutions. The dataset contained 1-day, 5-day, and 30-day return data, and I chose to use 1-day returns to capture the immediate market reaction to financial report disclosures. Additionally, the original list of 44 companies became 33 after filtering out those that had a removing section from the time period 2007-2019. 

**Evaluation method**
The effectiveness of sentiment analysis in predicting stock returns was evaluated using a time-series regression approach, specifically an ARMA model. The evaluation metrics include:
* Sum of Squared Residuals (SSR): Measures the goodness of fit of the model by evaluating the residual errors.
* Log-Likelihood: Evaluates the likelihood of the observed data given the model parameters.
* Statistical Significance (p-values): Determines whether sentiment variables have a meaningful impact on return prediction.

By comparing ARMA models trained on sentence-based sentiment scores (DistilRoberta model) versus word-based sentiment scores (Loughran & McDonald dictionary approach), this study examines whether transformer-based sentence semantics provide better predictive power than traditional lexicon-based methods.

**Experimental details**
Preprocessing and Sentiment Analysis
Once the dataset was collected and filtered, sentiment analysis was applied using two distinct methodologies:
* Sentence-Based Sentiment Analysis using DistilRoberta fine-tuned for financial sentiment analysis (mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis)
* Word-Based Sentiment Analysis using Loughran & McDonald’s financial sentiment dictionary

After computing sentiment scores for each section of each company’s report, an ARMA(2,0,1) model was implemented, where sentiment scores were used as predictors (refer to Approaches section for ARMA equation). Initially, sentiment scores were used as explanatory variables alongside lagged returns (Return_t-1) to assess their predictive power. However, in these models, Return_t-1 was ultimately excluded from X_t as it had no meaningful impact on the model’s parameters or outcomes. Notably, the returns from the previous year did not demonstrate significant predictive power for future returns, whereas many sentiment scores showed stronger associations. This finding aligns with the conclusions of Javid Iqbal and Khalid Riaz and additionally suggests that an ARMA model may not be well-suited for capturing the underlying trends in this financial data. 

While Javid Iqbal and Khalid Riaz used a System GMM model, my results with this approach were highly inconsistent, suggesting either an insufficient amount of data for the model to generate reliable estimates or potential issues with instrument validity. It is also possible that the structure of the data, such as multicollinearity among explanatory variables or weak instruments, contributed to the poor model performance. Further investigation into alternative model specifications or additional data preprocessing steps may be necessary to improve the robustness of the results.

Hardware Specifications
Experiments were conducted on a MacBook Pro M1 (16GB RAM) using Jupyter Notebook with Python libraries:
* pandas for data manipulation
* transformers for sentence-based sentiment analysis
* statsmodels for ARMA modeling
* matplotlib/seaborn for data visualization


**Results**
Firstly, for the quantitative comparison of word-level semantic analysis vs. sentence-level.

<img width="584" alt="Screenshot 2025-02-25 at 12 35 14 AM" src="https://github.com/user-attachments/assets/80377462-b923-4180-aa64-1bcb50383be4" />
<img width="594" alt="Screenshot 2025-02-25 at 12 33 06 AM" src="https://github.com/user-attachments/assets/6a43fe52-6087-4dd2-b9f0-7fe3175d665a" />

The preliminary statistics reveal that sentence-level semantic analysis exhibits a significantly higher standard deviation, primarily due to the smaller sample size. Additionally, the range of sentiment scores is much broader at the sentence level; for instance, the maximum negative sentiment in Risk Factors (Table 4) reaches 78.5, whereas the corresponding word-level analysis maxes out at just 2.6. Interestingly, while word-level analysis consistently categorizes all three sections as having an overall negative sentiment, sentence-level analysis identifies section 7 (MD&A) as having a net positive sentiment.
Interestingly, while word-level semantic indexing exhibits similar behavior within Risk Factor Reports, it demonstrates a distinct pattern within the MD&A sections, as observed below.
<p align="center">
<img width="920" alt="Screenshot 2025-02-25 at 1 10 58 AM" src="https://github.com/user-attachments/assets/38f5df61-8bfc-435f-a105-1ce3426aa1ee" />
</p>

_Figure 1 presents a comparison between word-based and sentence-based semantic methods for sentiment analysis. Panels A and C display results using the word-based approach, while Panels B and D use the sentence-based approach. Additionally, Panels A and B focus on the negative sentiment scores from the MD&A sections, whereas Panels C and D represent the negative sentiment scores from the Risk Factor Reports._

As seen above, while the two techniques produce similar results in the Risk Factors section, they diverge significantly in the MD&A sections. Although both methods capture a similar trend from 2015 to 2017, the upward trend observed between 2008 and 2012 appears exclusively in the word-based semantic analysis.

Additionally, the plots below display the Negative Sentiment Score and returns over time for the 33 companies with complete data. Notably, in 2010, when returns experienced a significant decline, the negative sentiment score was elevated, suggesting that risk factor sentiments were more negative on average across these companies. Similarly, in 2014, an increase in company returns coincided with a decline in negative sentiment within risk reports. However, the negative sentiment score exhibits a much smoother trend compared to the more volatile fluctuations in returns.
<p align="center">
<img width="1000" alt="Screenshot 2025-02-25 at 12 37 31 AM" src="https://github.com/user-attachments/assets/6785772d-6cbf-4f45-ad26-b0c9960cc0ef" />
</p>

Next, shifting focus to the performance metrics comparing both techniques. Initially, I considered using the System GMM; however, given the limited dataset—33 companies from 2007 to 2019, totaling approximately 400 observations—the Hansen J statistic was unusually low, suggesting potential misinterpretation of the data. As a result, I opted for individual ARMA models to establish a baseline performance for both metrics.

Ultimately, I implemented an ARMA(2,0,1) model with the following ACFs:
<p align="center">
<img width="800" alt="Screenshot 2025-02-25 at 1 16 46 AM" src="https://github.com/user-attachments/assets/1783e175-d05c-4f31-a209-5bebac07f4a9" />
</p>

Both ACFs resemble random noise, with a slight autocorrelation observed at lag 11. The resulting coefficients are shown below:
<p align="center">
<img width="1185" alt="Screenshot 2025-03-05 at 10 10 47 PM" src="https://github.com/user-attachments/assets/10cdfd98-b36d-4d73-b0f6-7f0dcd18b462" />
</p>


While these results are preliminary, the significantly higher log-likelihood and the lower sum of squared residuals suggest that sentence-level semantics serve as a stronger predictor in predictive models. However, both models indicate a lack of statistical significance for these sentiment values. While I believe these values hold meaningful predictive power (as discussed below), the current models may not be effectively capturing the full extent of their influence. It is important to note, one key critique I had of the previous paper was the authors' lack of a proper training/testing split, as they focused solely on coefficient significance. I intend to avoid this issue; however, before implementing larger training/testing splits, I plan to further explore whether a better-fitting model can be identified for this dataset. This current model serves as an initial indicator of the value of these sentiment scoring methods in predictive models.

## Remaining tasks

In the next phase of this project, I am considering incorporating the 5-day and 30-day return data instead of only using 1-day returns. While 1-day returns capture the immediate market reaction to financial disclosures, longer time horizons may provide a more comprehensive view of how sentiment impacts stock performance. By analyzing 5-day and 30-day returns, I aim to determine whether sentiment effects persist beyond the short term and whether longer-term trends in financial markets are better captured through extended periods.

Additionally, I plan to experiment with a Recurrent Neural Network (RNN) for predictive modeling. Given that RNNs have been widely used for time-series forecasting, they may be particularly well-suited for capturing sequential dependencies in stock returns and sentiment trends. This approach will allow for a more dynamic modeling of financial sentiment’s impact on returns, potentially improving predictive accuracy compared to the ARMA model. Over the next two weeks, I will focus on implementing and training the RNN model, comparing its performance to the ARMA results, and refining feature selection to enhance model effectiveness. These refinements will be essential for finalizing my analysis and preparing a comprehensive evaluation of sentiment’s role in financial forecasting.

(The content is based on Stanford CS224N’s Custom Final Project.)