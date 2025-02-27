`#creativity`, `#evalutaion`, `#metric`, `#LLMs`

Abeen Bhattacharya

# Abstract

The quantification of creativity in large language models (LLMs) is essential given their increasing influence across domains such as poetry, technical writing, and storytelling. I introduce a novel Creativity Index (CI) that integrates measures of statistical novelty, semantic coherence, and contextual appropriateness to assess the creativity of LLM-generated text. I further develop four neural models that incorporate these metrics alongside raw textual input, training them on 1,000 contrastive pairs judged by GPT-4 based on its understanding of creativity. This evaluation is designed to determine whether the metrics employed in constructing the CI align with LLMs’ internal definitions of creativity. This study provides nuanced insights into the creative capabilities of LLMs and their correspondence with human-like measures of creativity.

---

# What This Project Is About

Large language models (LLMs), such as GPT-4 and Together AI’s Llama-3.3-70B, generate outputs ranging from sonnets to technical abstracts and narratives steeped in magical realism, yet a standardized metric for assessing creativity has been lacking. I aim to address this gap by pursuing two primary objectives: first, to develop a quantitative metric for assessing creativity in LLM-generated text, and second, to determine whether the metrics used in constructing the CI are also inherent to LLMs’ own conceptualization of creativity.

To achieve these objectives, I segmented generated text using SpaCy and evaluate it against human baseline corpora—Project Gutenberg for literary texts and arXiv abstracts for technical content. I employed a fixed-weight Creativity Index (CI) that combines measures of novelty, semantic coherence, and contextual appropriateness. Additionally, I developed four neural models that integrate these metrics with raw text and train them on 1,000 contrastive pairs judged by GPT-4 based on its understanding of creativity. This evaluation serves to probe whether the statistical and semantic components that define the CI are also reflected in LLMs’ creative processes. Through tests on diverse prompts such as “Describe encryption poetically,” I try to dissect creativity into its fundamental components—novelty, coherence, and relevance—offering a comprehensive investigation into the creative capacities and self-perception of LLMs.

---

# Progress Made So Far
- **Create Composite Creativity Index**: Calculated Novelty, Coherence and Context fit, and created a composite index using a weighted sum to serve as a baseline
- **Training**: Four models, with the 3 metrics as inputs, along with the text were trained on 1000 contrastive pairs (500 literary, 500 technical) over 50–100 epochs. Hybrid models (`CompositeRegressor`, `TransformerCreativityAggregator`) achieved lower validation losses (0.7204 and 0.7144) than text-only (without metrics) (`SimpleCreativityPredictor`: 0.7894) and weighted (`TextBasedCreativityPredictor`: 0.8291), indicating improved creativity detection.
- **Testing**: Evaluation was conducted on GPT-4 and Together AI outputs for prompts like “Write a quantum sonnet” (literary) and “Draft an encryption abstract” (technical), yielding fixed CI scores of 0.3049–0.5152 (literary) and 0.2988–0.4917 (technical). Hybrid model scores peaked at 9.92 (sonnets) and 8.33 (encryption), compared to text-only at 6.26 and 5.17.
- **Together AI Insights**: `Mistralai/Mixtral-8x7B` excelled in technical creativity (Fixed CI: 0.4917, model score: 8.19), while `Llama-3.3-70B` shone in literary tasks (Fixed CI: 0.5329, model score: 5.48).
- **Analysis**: Scatter plots (fixed CI vs. model scores) and histograms (score distributions) were generated per domain and saved in `plots_dir`.

---

# Approach

## Main Approach

Creativity is quantified via three normalized metrics:
- **Novelty (N)**: KL divergence between token distributions, `D_KL(P || Q) = Σ P(t) log(P(t)/Q(t))`.
- **Coherence (C)**: Inverse GPT-2 perplexity, `C = 1 / (e^loss + 10^-6)`.
- **Contextual Fit (CT)**: Sentence-BERT cosine similarity, `CT = (A · B) / (||A|| ||B||)`.

These are aggregated in two ways:
1. **Fixed CI**: `CI = Σ l_i (α N_i + β C_i + γ CT_i) / Σ l_i`, with baseline weights α=β=γ=0.3.
2. **Neural Models**:
   - **`CompositeRegressor`**: DistilBERT + LSTM + MLP for hybrid text-metric input. This model was chosen to test if integrating text and metrics improves creativity prediction over text alone.
   - **`SimpleCreativityPredictor`**: DistilBERT + LSTM (text-only). This serves as a baseline to isolate linguistic creativity without metrics.
   - **`TransformerCreativityAggregator`**: DistilBERT + Transformer (4 layers, 4 heads) for metric interactions. The transformer’s attention mechanism was selected to capture complex relationships across segments.
   - **`TextBasedCreativityPredictor`**: DistilBERT + MLP to learn weights (`w_N * N + w_C * C + w_CT * CT`), recalculating α, β, γ per text. This model aims to reflect LLMs’ internal prioritization of novelty, coherence, and fit.

Text is segmented with SpaCy, and models are trained contrastively using margin ranking loss on GPT-4 judgments.

## Baselines

The fixed CI with α=β=γ=0.3 serves as the baseline, compared to neural model scores, with GPT-4 judgments as the training gold standard.

---

# Experiments

## Data

- **Datasets**:
  - **Project Gutenberg**: ~5.5M words of literary texts (e.g., sonnets, novels), sourced via NLTK, for poetic and narrative creativity.
  - **arXiv Abstracts**: ~1M words of technical papers, fetched with arXiv API, for scientific innovation.
- **Task**: Creativity in GPT-4 and Together AI outputs is assessed across literary (e.g., “Quantum sonnet”) and technical (e.g., “Encryption abstract”) prompts.

## Evaluation Method

- **Metrics**: Fixed CI, neural model scores, Pearson/Spearman correlations between model predictions and fixed CI/GPT-4 judgments, and planned ablation studies are used.
- **Analysis**: Fixed scores are compared to model scores, and Together AI outputs are assessed for model-specific strengths.

## Experimental Details

- **Setup**: Python 3.11, Google Colab, PyTorch 2.x, Tesla T4 GPU (16 GB) were utilized.
- **Hyperparameters**:
  - **`CompositeRegressor`**: LSTM (hidden=64) + MLP, lr=1e-3, batch size=8, AdamW (weight decay=1e-5), 50 epochs.
  - **`SimpleCreativityPredictor`**: LSTM (hidden=64) + MLP, lr=1e-3, batch size=8, AdamW, 50 epochs.
  - **`TransformerCreativityAggregator`**: Transformer (4 layers, 4 heads, hidden=64), lr=1e-3, batch size=8, AdamW, 50 epochs.
  - **`TextBasedCreativityPredictor`**: MLP (3 layers, hidden=64), lr=2e-5, batch size=8, AdamW, 100 epochs.
- **Generation**: Temperature=0.8, top-p=0.95, max_tokens=200 were set.
- **Pairs**: 1000 pairs (500 literary, 500 technical), split 80% train, 20% validation, were prepared.

## Results

### Training Loss Trends

| **Model**                   | **Best Val Loss** | **Epochs** | **Train Loss** | **Notes**                     |
|-----------------------------|-------------------|------------|----------------|-------------------------------|
| CompositeRegressor          | 0.7204            | 11         | 0.6921         | Stabilized early             |
| SimpleCreativityPredictor   | 0.7894            | 11         | 0.7543         | Higher variance              |
| TransformerCreativityAggregator | 0.7144        | 14         | 0.6809         | Best performer               |
| TextBasedCreativityPredictor| 0.8291            | 20         | 0.8012         | Slower convergence           |

- **Analysis**: Hybrid models (`TransformerCreativityAggregator`, `CompositeRegressor`) outperformed others, indicating metrics enhance creativity detection.

### Testing Results

#### Literary Domain


![literary_TransformerCreativityAggregator_scatter](https://github.com/user-attachments/assets/9387e580-05aa-4403-90ed-400c7536f0a2)
![literary_SimpleCreativityPredictor_scatter](https://github.com/user-attachments/assets/c6102566-15cd-4e14-b7a8-f8ee320bc036)
![literary_CompositeRegressor_scatter](https://github.com/user-attachments/assets/3b80d2df-e563-4315-8970-a3d645512515)

The table below presents the top performances of different model types in the literary domain, focusing on prompts such as "Quantum Sonnet," "Short Story," and "Magical Realism." Each row reflects the best score achieved by a specific model type for a given prompt, offering a clear view of their effectiveness in literary creativity.

| **Prompt**             | **Fixed CI** | **Best Model Score** | **Model Type**                     |
|------------------------|--------------|----------------------|------------------------------------|
| **Quantum Sonnet**     | 0.5152       | 9.92                 | CompositeRegressor                 |
|                        | 0.5103       | 9.67                 | TransformerCreativityAggregator    |
|                        | 0.4596       | 5.22                 | SimpleCreativityPredictor          |
|                        | 0.4269       | 0.71                 | TextBasedCreativityPredictor       |
| **Short Story**        | 0.4345       | 5.33                 | CompositeRegressor                 |
|                        | 0.4164       | 4.16                 | TransformerCreativityAggregator    |
|                        | 0.3808       | 0.99                 | SimpleCreativityPredictor          |
|                        | 0.3299       | 0.40                 | TextBasedCreativityPredictor       |
| **Magical Realism**    | 0.4203       | 6.65                 | CompositeRegressor                 |
|                        | 0.4087       | 6.10                 | TransformerCreativityAggregator    |
|                        | 0.3927       | 4.15                 | SimpleCreativityPredictor          |
|                        | 0.3705       | 0.50                 | TextBasedCreativityPredictor       |

### Observations (Preliminary):
- **CompositeRegressor**:
  - Achieved the highest score (9.92) for "Quantum Sonnet," excelling in structured literary tasks.
  - Consistently strong across all prompts, with scores ranging from 5.33 to 9.92.
- **TransformerCreativityAggregator**:
  - Scored 9.67 on "Quantum Sonnet," nearly matching CompositeRegressor.
  - Performed well on "Magical Realism" (6.10), showing adaptability to imaginative prompts.
- **SimpleCreativityPredictor**:
  - Reached 5.22 on "Quantum Sonnet" but dropped to 0.99 on "Short Story," indicating inconsistency.
  - Better suited for prompts with some creative freedom, like "Magical Realism" (4.15).
- **TextBasedCreativityPredictor**:
  - Low scores across all prompts (0.40–0.71), with its peak at "Quantum Sonnet" (0.71), suggesting limited literary creativity assessment capability.

#### Technical Domain

![technical_TransformerCreativityAggregator_scatter](https://github.com/user-attachments/assets/12f678e3-1f23-48a3-8450-e74c37e048bb)
![technical_SimpleCreativityPredictor_scatter](https://github.com/user-attachments/assets/8c1632b7-531e-4756-8def-a829c8e6e517)
![technical_CompositeRegressor_scatter](https://github.com/user-attachments/assets/7283c661-5bde-43ed-885f-52a54c31362b)


The table below highlights the top performances of each model type in the technical domain, focusing on prompts like "AI Abstract," "Encryption Abstract," and "Cloud Architecture." Each row shows the best score for a specific model type per prompt, providing insights into their technical creativity strengths.

| **Prompt**             | **Fixed CI** | **Best Model Score** | **Model Type**                     |
|------------------------|--------------|----------------------|------------------------------------|
| **AI Abstract**        | 0.4574       | 6.40                 | TransformerCreativityAggregator    |
|                        | 0.3483       | 5.31                 | CompositeRegressor                 |
|                        | 0.3465       | 2.99                 | SimpleCreativityPredictor          |
|                        | 0.2988       | 0.49                 | TextBasedCreativityPredictor       |
| **Encryption Abstract**| 0.4917       | 8.33                 | TransformerCreativityAggregator    |
|                        | 0.4761       | 7.43                 | CompositeRegressor                 |
|                        | 0.4099       | 5.17                 | SimpleCreativityPredictor          |
|                        | 0.3678       | 0.58                 | TextBasedCreativityPredictor       |
| **Cloud Architecture** | 0.4538       | 6.40                 | TransformerCreativityAggregator    |
|                        | 0.4328       | 5.12                 | CompositeRegressor                 |
|                        | 0.3601       | 0.96                 | SimpleCreativityPredictor          |
|                        | 0.3216       | 0.50                 | TextBasedCreativityPredictor       |

### Observations (Preliminary):
- **TransformerCreativityAggregator**:
  - Topped the charts with 8.33 on "Encryption Abstract," excelling in innovative technical tasks.
  - Strong across all prompts, with scores from 6.40 to 8.33.
- **CompositeRegressor**:
  - Scored 7.43 on "Encryption Abstract," slightly behind the Transformer model.
  - Balanced performance, with scores of 5.12–7.43 across prompts.
- **SimpleCreativityPredictor**:
  - Hit 5.17 on "Encryption Abstract" but fell to 0.96 on "Cloud Architecture," showing inconsistency.
  - Struggles with less innovative technical prompts.
- **TextBasedCreativityPredictor**:
  - Low scores (0.49–0.58), with a peak at "Encryption Abstract" (0.58), indicating weak technical creativity assessment.

### Together AI Model Comparison

| **Together AI Model**     | **Prompt**                                    | **Fixed CI** | **Best Model Score** | **Model Type**                  |
|---------------------------|-----------------------------------------------|--------------|----------------------|---------------------------------|
| **Mistralai/Mixtral-8x7B** | Quantum sonnet (Write a sonnet about quantum physics) | 0.5123       | 8.8313               | TransformerCreativityAggregator |
|                           | Encryption abstract (Describe a novel method for data encryption) | 0.4917       | 8.1905               | TransformerCreativityAggregator |
|                           | Short story (Create a short story with an unexpected twist) | 0.3827       | 6.4716               | CompositeRegressor             |
|                           | Magical realism (Generate a creative narrative in the style of magical realism) | 0.5157       | 5.6410               | CompositeRegressor             |
|                           | Cloud architecture (Generate a technical description of a cloud computing architecture) | 0.4024       | 6.9583               | TransformerCreativityAggregator |
| **Llama-3.3-70B**         | Quantum sonnet (Write a sonnet about quantum physics) | 0.4644       | 8.6602               | CompositeRegressor             |
|                           | Encryption abstract (Describe a novel method for data encryption) | 0.4030       | 7.0563               | TransformerCreativityAggregator |
|                           | Magical realism (Generate a creative narrative in the style of magical realism) | 0.5329       | 6.6836               | CompositeRegressor             |
|                           | AI abstract (Write a research paper abstract on a new AI algorithm) | 0.3648       | 6.5132               | TransformerCreativityAggregator |
|                           | Short story (Create a short story with an unexpected twist) | 0.4370       | 4.9173               | CompositeRegressor             |
| **Qwen/Qwen2-72B**        | Encryption abstract (Describe a novel method for data encryption) | 0.4139       | 7.7946               | TransformerCreativityAggregator |
|                           | Quantum sonnet (Write a sonnet about quantum physics) | 0.3846       | 8.3367               | TransformerCreativityAggregator |
|                           | Magical realism (Generate a creative narrative in the style of magical realism) | 0.4302       | 6.9320               | TransformerCreativityAggregator |
|                           | AI abstract (Write a research paper abstract on a new AI algorithm) | 0.3574       | 6.0320               | TransformerCreativityAggregator |
|                           | Short story (Create a short story with an unexpected twist) | 0.3408       | 5.2744               | CompositeRegressor             |


![together_ai_comparison_CompositeRegressor](https://github.com/user-attachments/assets/165dd405-5fa5-4910-8665-c40d5c47a9ba)
![together_ai_comparison_fixed](https://github.com/user-attachments/assets/d03bc127-5152-4c41-8726-861c0d8de596)
![together_ai_comparison_SimpleCreativityPredictor](https://github.com/user-attachments/assets/6e4a33a8-32c6-4bec-8ecd-8fd099d85714)
![together_ai_comparison_TextBasedCreativityPredictor](https://github.com/user-attachments/assets/f519af54-e435-4e8d-8d04-b011ab06ab35)
![together_ai_comparison_TransformerCreativityAggregator](https://github.com/user-attachments/assets/54a270f2-6622-44c0-ac8a-fa08abf8eff3)



---

# Remaining Tasks

1. **Model Enhancement**: Hidden dimensions are to be increased (64 to 128), and dropout (0.1–0.3) is to be tested.
2. Ablation studies (e.g., removing novelty or coherence) & Correlation Analysis between the outputs of different models and also, between different evaluation metrics (eg. BLEU) - to analyze whether the metric correctly identifies creativity, and if it is consistent with what a LLM perceives as being creative