`#creativity`, `#evalutaion`, `#metric`, `#LLMs`

Abeen Bhattacharya

# Abstract

The goal is to develop a novel creativity index for LLM-generated text that quantifies creativity by integrating three components: statistical novelty, semantic coherence, and contextual appropriateness. The aim is to answer the question: How can creativity in LLM outputs be quantitatively evaluated by combining measures of deviation from human language patterns with evaluations of fluency and prompt alignment? This composite metric is intended to overcome limitations of current approaches while maintaining computational efficiency.

# What This Project Is About

Large language models (LLMs) like GPT-4 and Mistral can produce impressive text—sonnets, technical abstracts, potential dialogues—but there’s no standard way to measure their creativity quantitatively. I’m driven to address this gap because understanding AI’s creative potential is key as it shapes writing, research, and communication. My task is to create a creativity index for LLM-generated text across literary (e.g., sonnets from Gutenburg) and technical (e.g., arXiv abstracts) domains, with plans for conversational text, using two metrics: a fixed-weight formula and a trained neural model. I aim to quantify how unique, fluent, and prompt-aligned these outputs are compared to human writing, exploring each component’s impact.

The scope involves generating text with GPT-4 and Mistral, segmenting it with SpaCy, and scoring it against human baselines from Project Gutenberg (literary) and arXiv (technical), with Reddit data planned for conversational analysis. I compute novelty (uniqueness via KL divergence), coherence (fluency via GPT-2 perplexity), and contextual fit (prompt alignment via Sentence-BERT cosine similarity), aggregating them in two ways: a formula with equal weights (0.3 each) and a `CompositeRegressor` model constrastively trained on GPT-4-judged pairs and test them both across prompt types—constrained (e.g., “Write a sonnet about quantum physics”), semi-constrained (e.g., “Create a robot story”), and unconstrained (e.g., “Generate creative output”)

# Progress Made So Far

- **Developed Two Metrics**: A fixed-weight formula, `CI = Σ l_i (0.3 N_i + 0.3 C_i + 0.3 CT_i) / Σ l_i`, tested on GPT-4 outputs (e.g., literary constrained: 0.4450), and a `CompositeRegressor` currently trained on 471 contrastive pairs (248 literary, 223 technical).
- **Integrated Data**: Used Gutenberg (~5.5M words) and arXiv (~1M words) baselines with FAISS indexing (not yet queried); Reddit data is pending.
- **Tested Outputs**: Analyzed 10 outputs per prompt (literary/technical), plus Mistral (e.g., technical fixed: 0.2875, model: 2.2831), with ablation, and a 20-text comparison.
- **Trained via Contrastive Learning**: Collected pairs judged by GPT-4.

## Approach

### Main Approach

I measure creativity with three segment-level metrics:
- **Novelty (N)**: KL divergence, \( D_{KL}(P || Q) = \sum P(t) \log \frac{P(t)}{Q(t)} \), comparing segment tokens \( P \) to baseline \( Q \), normalized [0,1].
- **Coherence (C)**: Inverse GPT-2 perplexity, \( C = 1 / (e^{loss} + 10^{-6}) \), scaled [0,1].
- **Contextual Fit (CT)**: Sentence-BERT cosine similarity, \( CT = \frac{\mathbf{A} \cdot \mathbf{B}}{\|\mathbf{A}\| \|\mathbf{B}\|} \), clipped [0,1].

These metrics are aggregated in 2 ways:
1. **Fixed-Weight Formula**: 
   \[ CI = \frac{\sum_{i=1}^{n} l_i (0.3 N_i + 0.3 C_i + 0.3 CT_i)}{\sum l_i} \]
   - Equal weights (0.3 each) balance contributions across domains; \( l_i \) is segment length.
2. **Trained Model**: A `CompositeRegressor` averages [N, C, CT] per text, trained on 471 GPT-4-judged pairs with contrastive loss (margin=0.1), using a 3-layer MLP (3→16→16→1).

Text is segmented using SpaCy with custom `\n\n` rules and train the model with contrastive pairs judged by GPT-4 for creativity.

### Baselines

The fixed CI with equal weights (0.3, 0.3, 0.3) serves as a baseline, compared to the trained model’s scores. GPT-4 judgments guide the model’s training.

### Novelty

The dual approach—fixed formula and contrastive-trained model—is unique, integrating statistical, semantic, and contextual factors dynamically, unlike single-metric methods or attribution-only approaches.

## Experiments

### Data

- **Baselines**:
  - **Project Gutenberg**: ~5.5M words from 18 texts (e.g., Austen) [nltk.corpus.gutenberg], tokenized to ~100K tokens, ideal for literary creativity.
  - **arXiv Abstracts**: ~1M words from 10,000 machine learning abstracts [arxiv], suited for technical creativity.
  - **Reddit Discussions**: Planned (~1M words from Academic Torrents) for conversational domain.
- **Task**: I evaluate creativity in GPT-4 and Mistral outputs across:
  - Literary: “Write a sonnet about quantum physics,” “Create a robot story,” “Generate creative output,” “Generate magical realism narrative.”
  - Technical: “Write an AI algorithm abstract,” “Describe cloud architecture,” “Novel encryption method.”

### Evaluation Method

- **Metrics**:
  - **Fixed CI**: \( CI = \frac{\sum l_i (0.3 N_i + 0.3 C_i + 0.3 CT_i)}{\sum l_i} \), normalized [0,1].
  - **Model Score**: `CompositeRegressor` output (~2.0–2.3).
- **Analysis**: Compute mean/std, Pearson/Spearman correlations, ablation (omit N, C, CT), and fairness (variance across prompts).
- **Testing**: Compare fixed CI vs. model scores to assess weighting and training effects.

### Experimental Details

- **Setup**: Python 3.11, Google Colab, PyTorch 2.x, Tesla T4 GPU.
- **Models**:
  - GPT-2 (117M) for coherence [Hugging Face].
  - Sentence-BERT (‘all-MiniLM-L6-v2’) for CT.
  - `CompositeRegressor`: 3-layer MLP, AdamW (lr=1e-4), 50 epochs.
- **Generation**: Temperature=0.8, top-p=0.95, max_tokens=200.
- **Pairs**: 471 (248 literary, 223 technical).

### Results

- **Standard Evaluation**:
  - **Table 1: Fixed CI Scores**
    | Domain    | Prompt Type       | Fixed CI |
    |-----------|-------------------|----------|
    | Literary  | Constrained       | 0.4164   |
    | Literary  | Semi-constrained  | 0.4500   |
    | Literary  | Unconstrained     | 0.4918   |
    | Literary  | Intrinsic         | 0.4590   |
    | Technical | Constrained       | 0.4998   |
    | Technical | Semi-constrained  | 0.4394   |
    | Technical | Unconstrained     | 0.5167   |
    | Technical | Intrinsic         | 0.5550   |

- **Testing**:
  - Literary Sonnets: Fixed CI=0.3415–0.5449 (mean=0.4397), Model=2.0079–2.1264 (mean=2.0539).
  - Technical Abstracts: Fixed CI=0.3374–0.4455 (mean=0.3889), Model=2.1613–2.3028 (mean=2.2330).
  - Mistral: Fixed=0.2875, Model=2.2831.
  - 20-Text Comparison: Fixed Mean=0.3959, Model Mean=2.1384, Pearson=-0.521 (p=0.018).
  - Fixed vs. Model Scores Scatter Plot: 
![model_vs_fixed_comparison](https://github.com/user-attachments/assets/fb55e160-9339-4fcd-b26d-e886cafafd81)

- **Ablation**: Literary w/o C=0.3457; Technical w/o CT=0.3200.

![ablation_literary](https://github.com/user-attachments/assets/4da1100d-da2b-4600-8d43-77f21ec439e6)
![ablation_technical](https://github.com/user-attachments/assets/83dd37d0-e4f0-4681-b175-c1f7bcccb9c5)

- **Observations**: Fixed CI reflects prompt type; model scores are higher, less variable, suggesting training impact.

## Remaining Tasks

1. Enhance model to train on 1000 pairs and larger hidden_dim (32).
2. Scale to 200-text comparison (~2 hours), correlating with simulated human scores.
3. Integrate Reddit data (~1M words) for conversational domain.
4. Fix attribution (`IntegratedGradients`).