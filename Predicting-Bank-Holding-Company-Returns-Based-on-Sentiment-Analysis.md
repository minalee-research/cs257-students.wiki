**Predicting Bank Holding Company Returns Based on Sentiment Analysis**

`#SentimentAnalysis`, `#TimeSeriesForecasting`, `#Transformers`

Emma Mignocchi

# Abstract

This project explores the predictive power of sentiment analysis in financial disclosures by analyzing bank holding companies’ Management’s Discussion and Analysis (MD&A), Risk Factors, and Quantitative and Qualitative Disclosures About Market Risk sections. Using sentence-based and word-based semantic analysis, we aim to compare their effectiveness in forecasting bank stock returns within one day of the release of annual reports. Comparing transformer-based sentence semantics with word-level semantics is crucial, as sentence embeddings can capture contextual nuance and phrase-level sentiment shifts that individual word-based methods may overlook, potentially leading to improving or simplifying current prediction models. To evaluate predictive performance, both traditional econometric models— ARMA and aggregated ARMA—and deep learning methods via Long Short-Term Memory (LSTM) networks are implemented. Results indicate that while sentence-level semantic analysis captures a wider range of sentiment variation, word-level models consistently deliver greater predictive stability and lower error rates across all modeling approaches, with aggregated ARMA outperforming LSTM.

# What this project is about

This project investigates the role of sentiment analysis in predicting bank holding company stock price movements following the release of annual reports. While prior research has explored textual sentiment’s impact on banks themselves, existing studies lack transparency regarding the specific banks used. To address this, we shift our focus to bank holding companies and analyze sentiment within key financial report sections.

We use data from 44 bank holding companies spanning 2007 to 2019, examining negative and net sentiment scores extracted from:

* MD&A (Management’s Discussion and Analysis)
* Risk Factors
* Quantitative and Qualitative Disclosures About Market Risk
Additionally, we incorporate bank closing prices (1-day, 5-day, and 30-day returns) post-earnings release to measure the market reaction.

The primary objectives are:
1. Compare word-level vs. sentence-level sentiment analysis and evaluate their statistical properties.
2. Examine whether sentiment scores offer predictive value in stock returns, particularly through ARMA, aggregated ARMA, and LSTM models. Although System GMM was initially considered, it was deemed unsuitable due to the limited dataset (~400 observations), leading to the implementation of ARMA(2,0,1) models as baselines. 

# Progress

**Data Analysis**
* Collected financial reports and stock return data for 44 bank holding companies (filtered to 33 companies with complete data).
* Conducted word-based vs. sentence-based sentiment analysis, identifying significant differences in sentiment variability.
* Identified key trends in sentiment over time, particularly around major financial events (e.g., 2010 downturn).

**Modeling & Experiments**
* Attempted System GMM, but the small dataset resulted in an unreliable Hansen J-statistic.
* Developed word-based and sentence-based ARMA(2,0,1) models for baseline analysis.
* Developed word-based and sentence-based Aggregated ARMA model
* Developed word-based and sentence-based LSTM model


**Preliminary Findings**
* Sentence-level sentiment scores exhibit greater variance, while word-level scores provide smoother and more stable trends.
* In the ARMA(2,0,1) models, neither word- nor sentence-based sentiment scores show strong statistical significance as predictors of returns.
* Aggregated ARMA models tend to produce more conservative predictions overall than LSTM, with sentence-based inputs being less responsive to extremes, whereas word-based inputs drive more pronounced predictions.
* In contrast, LSTM models exhibit the opposite behavior—sentence-based inputs lead to more extreme predictions, while word-based models remain more conservative. Overall, LSTM predictions are more volatile compared to the aggregated ARMA approach.
* Overall, the best-performing models across both approaches used word-based sentiment scores. Among all models tested, the aggregated ARMA model with word-based inputs performed best, followed by the LSTM with word-based inputs. Both of these models greatly outperformed the baseline ARMA(2,0,1) models in terms of predictive accuracy and error reduction.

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
- $X_t$ = Matrix of {MD&A Net Sentiment at time $t$, MD&A Negative Sentiment at time $t$, Risk Negative Sentiment Score at time $t$, Risk Net Sentiment Score at time $t$, Disclosures About Market Risk Negative Sentiment Score at time $t$, Disclosures About Market Risk Net Sentiment Score at time $t$}.
- $R_{t-1}, R_{t-2}$ = Lagged returns
- $\epsilon_t$ = Error term
- $\phi_1, \phi_2$ = Autoregressive (AR) coefficients
- $\theta_1$ = Moving Average (MA) coefficient

### Predictive Modeling: Aggregated ARMA Model
The aggregated ARMA model, developed by averaging coefficients from individual ARMA(2,0,1) models for each bank, provided a generalized understanding of sentiment impact on financial returns. Unlike the initial ARMA(2,0,1), this aggregated approach included a clear training/testing split, enabling more robust evaluation and comparison.

<p align="center">
<img width="480" alt="Screenshot 2025-03-10 at 7 03 11 PM" src="https://github.com/user-attachments/assets/26d415a8-56c5-46eb-a088-091baa5df93f" />
</p>

### Predictive Modeling: LSTM Model
To explore the potential of deep learning for predicting bank performance metrics, I implemented a Long Short-Term Memory (LSTM) network. The model was trained on sequential data where each input sample consisted of 3 consecutive time steps, with 6 features per time step (input shape: (3, 6)). The LSTM layer contained 32 hidden units, followed by a Dense output layer for the final prediction. The model was trained with 50 epochs, a batch size of 16, Adam optimizer, and mean squared error (MSE) as the loss function.

<p align="center">
<img width="277" alt="Screenshot 2025-03-10 at 7 03 53 PM" src="https://github.com/user-attachments/assets/d0ecebfe-c7fc-44cf-b133-f1438470bcc7" />
</p>


**Baselines:** 
To assess the effectiveness of sentiment scoring methods, I used Sum of Squared Residuals (SSR) and Log-Likelihood as evaluation metrics in ARMA regression results. The key comparison was between: Sentence-Based Sentiment Scores (Transformer-Based Semantics) and Word-Based Sentiment Scores (Lexicon Approach). To contrast the models themselves with one another I used Mean Sqaured Error (MSE) to compare across different test sizes.
Originally, I planned to replicate the analysis from Javid Iqbal & Khalid Riaz by using the same banks as in their study. However, their paper did not disclose the specific banks they used, which required me to compile my own dataset of bank holding companies.

**Novelty:** 
The novelty of this project is highlighted in two key ways. First, it provides a direct comparison between Transformer-based sentence-level sentiment analysis and traditional word-level sentiment scoring, addressing a gap in existing research that often emphasizes embeddings or prompt-based approaches without standardized, structured evaluations. By applying consistent sentiment scoring methodologies across both levels of analysis, this study offers a rigorous comparison of their effectiveness in predictive financial modeling. Second, the project focuses specifically on bank holding companies—a subset of financial institutions that has received limited attention in sentiment-driven forecasting research. By isolating sentiment impacts within this sector and examining key regulatory filings, such as MD&A and Risk Factor sections, the study yields more targeted insights. Additionally, by implementing and comparing multiple modeling approaches—including baseline ARMA, aggregated ARMA, and LSTM models—this research demonstrates the relative strengths of each method, highlighting the superior performance of aggregated ARMA and word-based sentiment scores.

## Experiments

**Data**
The first step of this project involved gathering financial report data from the JanosAudran/financial-reports-sec repository. However, the dataset was too large to load in its entirety, so I downloaded it in 10 separate JSONL files to facilitate import into Jupyter Notebook. Once the data was successfully loaded, I examined the filing data, which contained over 20 different sections. To focus on sections that reflected tone and sentiment rather than numerical or logical text, I selected the following three sections: Management’s Discussion and Analysis (MD&A), Quantitative and Qualitative Disclosures About Market Risk, and Risk Factors. Additionally, I compiled a list of 44 bank-holding companies through independent research, ensuring the dataset was specifically tailored to financial institutions. The dataset contained 1-day, 5-day, and 30-day return data, and I chose to use 1-day returns to capture the immediate market reaction to financial report disclosures. Additionally, the original list of 44 companies became 33 after filtering out those that had a removing section from the time period 2007-2019. 

**Evaluation method**
The effectiveness of sentiment analysis in predicting stock returns was evaluated using a time-series regression approach, specifically an ARMA model. The evaluation metrics include:
* Sum of Squared Residuals (SSR) & Mean Squared Error (MSE): Measures the goodness of fit of the model by evaluating the residual errors.
* Log-Likelihood: Evaluates the likelihood of the observed data given the model parameters.
* Statistical Significance (p-values): Determines whether sentiment variables have a meaningful impact on return prediction.

By comparing ARMA models trained on sentence-based sentiment scores (DistilRoberta model) versus word-based sentiment scores (Loughran & McDonald dictionary approach), this study examines whether transformer-based sentence semantics provide better predictive power than traditional lexicon-based methods.

**Experimental details**
Preprocessing and Sentiment Analysis
Once the dataset was collected and filtered, sentiment analysis was applied using two distinct methodologies:
* Sentence-Based Sentiment Analysis using DistilRoberta fine-tuned for financial sentiment analysis (mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis)
* Word-Based Sentiment Analysis using Loughran & McDonald’s financial sentiment dictionary

After computing sentiment scores for each company’s report sections, the following modeling approaches were implemented:

* ARMA(2,0,1) Model: Initially included sentiment scores and lagged returns (Return_t-1) as predictors. Lagged returns were excluded due to lack of predictive power.
* Aggregated ARMA Model: Individual ARMA models for each bank, with aggregated (averaged) coefficients to develop a generalized ARMA model.
* LSTM Model: Employed to address limitations observed in the ARMA models by capturing complex, non-linear temporal dependencies.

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

The preliminary statistics reveal that sentence-level semantic analysis exhibits a significantly higher standard deviation, primarily due to the smaller sample size. Additionally, the range of sentiment scores is much broader at the sentence level; for instance, the maximum negative sentiment in Risk Factors (Table 4) reaches 78.5, whereas the corresponding word-level analysis maxes out at just 2.6. Interestingly, while word-level analysis consistently categorizes all three sections as having an overall negative sentiment, sentence-level analysis identifies section 7 (MD&A) as having a net positive sentiment. Moreover, we can observe below that word-level semantic scoring exhibits distinct behavior across the Risk Factor Report and MD&A sections.
<p align="center">
<img width="714" alt="Screenshot 2025-03-10 at 7 06 11 PM" src="https://github.com/user-attachments/assets/f0f26a80-371f-41e7-b59f-1b205206d004" />
</p>

_Figure 3 presents a comparison between word-based and sentence-based semantic methods for sentiment analysis. Panels A and C display results using the word-based approach, while Panels B and D use the sentence-based approach. Additionally, Panels A and B focus on the negative sentiment scores from the MD&A sections, whereas Panels C and D represent the negative sentiment scores from the Risk Factor Reports._

As seen above, while the two techniques produce similar results in the Risk Factors section, they diverge significantly in the MD&A sections as well as the Disclosure sections. Although both methods capture a similar trend from 2015 to 2017, the upward trend observed between 2008 and 2012 appears exclusively in the word-based semantic analysis.

Additionally, the plots below display the Negative Sentiment Score and returns over time for the 33 companies with complete data. Notably, in 2010, when returns experienced a significant decline, the negative sentiment score was elevated, suggesting that risk factor sentiments were more negative on average across these companies. Similarly, in 2014, an increase in company returns coincided with a decline in negative sentiment within risk reports. However, the negative sentiment score exhibits a much smoother trend compared to the more volatile fluctuations in returns.
<p align="center">
<img width="801" alt="Screenshot 2025-03-10 at 7 10 05 PM" src="https://github.com/user-attachments/assets/0481e9e8-a452-48c8-a2eb-062057abae35" />
</p>

Next, shifting the focus to the performance metrics comparing both techniques. Initially, I considered using the System GMM; however, given the limited dataset—33 companies from 2007 to 2019, totaling approximately 400 observations—the Hansen J statistic was unusually low, suggesting potential misinterpretation of the data. As a result, I opted for individual ARMA models to establish a baseline performance for both metrics.

### ARMA(2,0,1) Results

First, I implemented an ARMA(2,0,1) model with the following ACFs:
<p align="center">
<img width="706" alt="Screenshot 2025-03-10 at 7 14 02 PM" src="https://github.com/user-attachments/assets/c887f9b1-7618-4fef-a31a-b2248a4df1cf" />
</p>

Both ACFs resemble random noise, with a slight autocorrelation observed at lag 11. The resulting coefficients are shown below:
<p align="center">
<img width="1100" alt="Screenshot 2025-03-10 at 7 17 47 PM" src="https://github.com/user-attachments/assets/2d8fe99c-ed15-4da8-9ad4-ed219ed354fa" />
</p>

These preliminary results indicate that word-based semantic scoring performed slightly better based on log-likelihood and sum of squared residuals (SSR). However, depending on the variations in AR and MA parameter choices, sentence-based scoring outperformed word-based scoring in some cases. This suggests that both scoring methods are comparable in their predictive capabilities for this model. Notably, neither scoring approach demonstrated statistically significant sentiment values, despite indications of meaningful predictive potential discussed below. A critical limitation of prior studies was the absence of a proper training/testing split, focusing instead on coefficient significance alone. To address this, analyses of the model below will incorporate comprehensive training/testing splits. This current model serves as an initial exploration into the effectiveness of these sentiment scoring methods in predictive modeling.

### Aggregated ARMA Model Results

Preliminary results seen in Tables 1 and 2 demonstrate that the word-based semantic scoring significantly outperformed the sentence-based approach, reflected by notably lower SSR values in testing. While these SSR values are not directly comparable to those from the initial ARMA(2,0,1) model (which lacked a training/testing split), they provide important insights into model effectiveness. A comprehensive table comparing average SSR per test is presented at the conclusion of this section.

<p align="center">
<img width="900" alt="Screenshot 2025-03-10 at 2 31 30 PM" src="https://github.com/user-attachments/assets/f02df05a-9c13-497e-90fd-f63001c068a6" />
</p>

These findings highlight the effectiveness of word-level semantic scoring in predictive financial modeling, suggesting potential directions for further enhancement of the model's predictive capabilities. Additionally, the word-based sentiment has a high coefficient value for negative and net disclosures sentiment that is not seen in the sentence-based model coefficients. This indicates that the sentence-based model fails to extract meaningful sentiment information from company disclosure sections compared to word-based. Finally, the prediction outputs are shown below using the word-based and sentence-based models:

<p align="center">
<img width="823" alt="Screenshot 2025-03-10 at 7 20 07 PM" src="https://github.com/user-attachments/assets/3db02c21-3936-4dcd-8fd5-88fae7fd8bf0" />
</p>

These predictions indicate that sentence-based aggregated ARMA predicts more consistent values, as is reflected in the small coefficients associated with net and negative sentiment scoring in Table 2 above. In contrast, word-based aggregated ARMA has much more variability.

### LSTM Model Results

Recall, the models were trained over 50 epochs with a batch size of 16, using the Adam optimizer and Mean Squared Error (MSE) as the loss function. The training process demonstrated stable convergence with no strong evidence of overfitting, as seen in Figures 10 and 11.

<p align="center">
<img width="733" alt="Screenshot 2025-03-10 at 7 20 29 PM" src="https://github.com/user-attachments/assets/4e7d1ec4-dd92-409c-9c51-0d8890d22b75" />
</p>

The Sum of Squared Residuals (SSR) was computed for the training sets to quantify the model's predictive performance:
* Word-based LSTM: .02126
* Sentence-based LSTM: .04474

The Word-Based LSTM Model demonstrated stronger overall predictive performance compared to the Sentence-Based LSTM Model, achieving a testing SSR approximately half that of the sentence-based model. However, closer examination of the prediction outputs reveals important trade-offs between the two approaches. Figures 12 and 13 below illustrate the predicted versus actual values for both models over the test indices. The Word-Based LSTM closely follows the general trend but lacks polarity and the ability to under-predict. In contrast, the Sentence-Based LSTM captures a wider variety of predictions, although with higher variance and less consistent accuracy.

<p align="center">
<img width="786" alt="Screenshot 2025-03-10 at 7 21 41 PM" src="https://github.com/user-attachments/assets/4e3ec580-102d-4d85-8618-3f4c9ceb212a" />
</p>

The Word-Based LSTM produces generally accurate and stable predictions but tends to generate less variation in its outputs. As a result, it captures the central trend of the target variable effectively but may fail to fully reflect extreme fluctuations in bank performance. The Sentence-Based LSTM, on the other hand, produces predictions with a wider range and greater variability. While this allows the model to reflect stronger positive and negative shifts, it also results in higher overall prediction errors, contributing to its larger SSR.

### Cross-model Comprison Results

Below, we can observe the MSE for each model showing the word-based Aggregated ARMA model had the lowest MSE.

<p align="center">
<img width="393" alt="Screenshot 2025-03-10 at 7 25 33 PM" src="https://github.com/user-attachments/assets/c41680da-e563-44ca-ba6b-a8463c2c1c87" />
</p>


## Summary of Results

This study compared word-level and sentence-level semantic sentiment analysis techniques in the context of predicting bank-holding company performance, using both traditional time series models and deep learning architectures. Across ARMA models and LSTM networks, the word-based sentiment indices consistently demonstrated stronger overall predictive performance, reflected by lower Sum of Squared Residuals (SSR) in both training and testing sets. Specifically, in the LSTM model, the word-based approach achieved a testing SSR approximately half that of the sentence-based model. However, while the word-based models offered more stable and accurate forecasts of general performance trends, they lacked variation and tended to underrepresent extreme positive or any negative shifts in financial outcomes. Sentence-based models, in contrast, produced a wider range of predictions that captured more pronounced changes, though this variability led to higher residual errors overall.

These findings suggest a trade-off between predictive stability and sensitivity to sentiment extremes. Word-level semantic analysis provides reliable and consistent predictions suitable for modeling overall financial performance, particularly in periods of stability. However, sentence-level sentiment analysis may offer complementary insights, particularly in capturing periods of financial stress or volatility, where nuanced language could signal significant shifts. Future research could explore hybrid approaches or incorporating continuous scoring of sentence-based sentiment to mitigate the variability caused by the smaller number of sentences in each section.



(The content is based on Stanford CS224N’s Custom Final Project.)