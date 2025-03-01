`#Interpretability`

Aditya Singh

# Abstract

Sparse autoencoder (SAE) circuits have emerged as a promising tool for understanding language model behavior. These are circuits where the components (called latents) correspond to human-interpretable features (ideally) and hence offer an improvement over traditional circuit analysis units such as neurons or attention heads, which can be difficult to interpret. The goal of this project is to better understand the basic science of SAE circuits -- how do different nodes in an SAE circuit relate to each other? In particular, there are three kinds of relationships in a circuit: latent-to-latent, latent-to-token, and latent-to-logit. Initial findings show that latent-to-latent and latent-to-token relationships are extremely sparse, while latent-to-logit relationships are substantially less sparse. We have also found that the plurality of significant latent-to-latent relationships occur when the latents share the same token position, followed by pairs of bigram latents (token positions differ by 1), and only in exceedingly rare cases do the token positions differ by more than 1.

# What this project is about

(First paragraph is some background needed to state the task of the project, plz skip if you are familiar with its contents)

Large language models are reaching human-level performance in many different areas, yet their inner working often remain opaque. The field of interpretability aims to better understand how large language models work. Prior interpretability work used units such as neurons or attention heads as the basic building blocks of reasoning about language model behavior. However, such units can be difficult to interpret, since they may respond to several different features in the data. On the other hand, sparse autoencoders (SAEs) have emerged as a technique to reconstruct a model's activations into a more interpretable "dictionary" of features. The SAE activations are called latents. The hope is then that each latent corresponds to exactly one human-interpretable feature (for example, a particular subject matter or grammatical structure). Over ~the past year, an attempt has been made to use SAE latents as the basic units of reasoning about language model behavior, since by construction they tend to be more interpretable. By an SAE circuit, we mean any arrangement of latents that seem to come together in a meaningful way to help the LLM perform a task.

That said, the basic science of SAE circuits is not entirely clear. The task of this project is to better understand three types of relationships within an SAE circuit:
- Latent‐to‐latent: How latents in earlier layers influence latents in later layers.
- Latent‐to‐token: How input tokens affect latents.
- Latent‐to‐logit: How each latent ultimately affects the model’s predicted vocabulary logits.

By understand, we mean general observations about the typical features of the three relationships, as well as in-depth case studies of relationships that can help explain the SAE circuit better.

The main technique we use is attribution patching. Attribution patching is an inexpensive way to measure the effect of earlier nodes on later nodes (made more precise in experiments) using only a single forward and single backward pass through the model. So far, all analysis has been made on the example input "The Eiffel Tower is in Paris". Attribution patching as a first step is a useful heuristic in that it gives a signal for all significant relationships in the SAE circuit, which can help guide further investigation like manually inspecting certain latent-to-latent relationships.

# Progress made so far
So far, we have built an efficient implementation for computing attributions (attribution patching) between all nodes in the SAE circuit (built off of code in ARENA, 2024). The implementation is geared towards the efficient computation and storage of sparse Jacobians. This basic tooling means that all that remains is to conduct analysis -- we can compute attributions between any SAE latents on any input example with this tooling.

After computing attributions on the example prompt of "The Eiffel Tower is in Paris," we have made initial plots of latent-to-latent, latent-to-logit, and latent-to-token relationships. These plots are the foundations of some of the high-level findings made so far on the sparsity of attributions and token positions of significant latent-to-latent relationships (as described in abstract).

As a second step, we have analyzed six case-studies of particularly interesting latent-to-latent relationships (namely, latent pairs that do NOT share the same token position).  Most of these relationships are "bigram relationships", in that the later latent's token position is exactly one greater than the earlier latent's token position. This analysis involves looking at the autointerp (LLM-generated) explanations of each of the latents, as well as their max activating examples via Neuronpedia dashboards. The findings here are mixed, where for some pairs the autointerp baseline supports the bigram 
relationship, while for others the bigram relationship comes across as surprising.

## Approach
# Activation Patching and Attribution Patching

## Activation Patching

Activation patching is an interpretability technique for identifying which model activations are most important for determining model behavior between two similar prompts that differ in a key detail.

Given:
- A clean prompt $x_{clean}$
- A patch prompt $x_{patch}$
- A model activation location $a$ to patch

We quantify the importance of activation $a$ on the pair of inputs $(x_{clean}, x_{patch})$ by:

$$\Delta m = m(x_{clean} | do(a = a_{patch})) - m(x_{clean})$$

Where $m$ is some metric (for example, the value of a logit) as described in sparse feature circuits research.

If $\Delta m$ is large, this provides causal evidence that the activation location $a$ matters significantly for the metric on $x_{clean}$ (more precisely, it is **necessary**).

A priori, it is not entirely clear which activation locations will matter the most. Hence, a direct approach is to iterate over all activations in the model (or more generally, the circuit one is analyzing), and patch in the activation from the patch run. However, the computational cost of this approach is high, as each data point for activation patching requires a separate forward pass.

## Attribution Patching

One solution to the computational cost issue is attribution patching. Attribution patching (Nanda, 2023) is a technique that uses a first-order Taylor expansion to approximate activation patching.

Viewing the metric $m$ as a function of the activation location $a$, we approximate:

$$m(x_{clean} | do(a = a_{patch})) - m(x_{clean}) \approx (\nabla_{a = a_{clean}}m)(a_{patch} - a_{clean})$$

## Zero Ablation

A special case of activation patching is zero ablation, where we intervene on a forward pass by simply replacing activations with a zero vector. The goal of this intervention is to simulate the effect of the activation not being active.

Often, a more appropriate ablation would be mean ablation (setting the activation to its mean over some set of training examples), since that better simulates the activation not responding to the input. However, in the case of Sparse Autoencoder (SAE) latents, their activations are extremely sparse by design (a latent having a non-zero activation more than 1% of the time would be considered a very high frequency latent), so setting a latent activation to zero is most principled for simulating the activation not responding to the input.

The attribution patching approximation for zero ablation is:

$$m(x_{clean}) - m(x_{clean} | do(a = 0)) \approx (\nabla_{a = a_{clean}}m)(a_{clean})$$

All attributions done in this project follow the above equation, where $x_{clean}$ is the prompt "The Eiffel tower is in Paris," and $m$ and $a$ vary depending on what we are analyzing. Observe that all this requires is a single forward and backward pass on $x_{clean}$!

## What We are Looking At

So far, we have looked at the SAE circuits obtained from placing two SAEs on the layer 1 and layer 3 residual streams of GPT-2 small. These SAEs reconstruct residual stream activation vectors as 
$$x = \sum_{i = 0}^{d_{sae}}f_id_i + x_0$$,
where the $f_i$ are the latent activations, the $d_i$ are their corresponding directions in the residual stream, and $x_0$ is a bias. The dimension $d_{sae}$ is much larger than the dimension of the residual stream, so we can expect the reconstruction to be sparse in that the vast majority of the $f_i$ will be zero. 

We perform very high-level circuit analysis by attribution patching, where the metric $m$ is the activation of a layer $3$ SAE latent (downstream latent) and the gradient is being taken with respect to a layer $1$ SAE latent (downstream latent). This gives all latent-to-latent attributions.

The second attribution we perform is logit-to-latent where the metric $m$ is the activation of a logit, while the gradient is taken with respect to latents in a layer 9 residual stream SAE. 

The third and final attribution we perform is latent-to-token. The metric $m$ is the activation of the latent. Here, the question we are trying to answer is which tokens are most important for a latent to fire? Hence, it does not make sense to directly differentiate the latent activation with respect to the token embedding vector, since the components of the Jacobian vector will be meaningless. What does it mean that the latent activation has a large attribution with respect to the $i$-th component of a token's embedding vector. Hence, we instead multiply token embedding vectors by a scale vector $s$ of all ones, and then differentiate with respect to $s$.

The main baseline we compare our findings to are autointerp explanations provided by Neuronpedia. These are explanations generated by GPT 3.5 -- GPT 3.5 is given the top activating examples for a latent over the dataset, and GPT 3.5 then provides a natural language explanation for what feature the latent responds to. Example autointerp explanations we have come across with the Eiffel Tower prompt are:
- "words related to electronic devices specifically starting with the letter "E""
- "names or terms with the letters "inn" in them"
- "references to different geographical locations"

For example, if we find two latents that appear to be performing a bigram circuit, we cross-reference with their autointerp explanations. Does the bigram circuit make sense from the autointerp explanations? Autointerp is a limited baseline, so we also manually inspect top activating examples of latents to better understand our findings.

No techniques used in this paper are novel. Attribution patching is credited to (Nanda 2023), while the idea of using attribution patching at scale on circuits of SAE latents was done in (Mars et al., 2024). However, Marks et. al. look at circuits where SAEs are placed on every single layer of a model, which is a very expensive approach. One unique feature about our approach is that the circuits only involve two SAEs placed apart on residual stream layers of a model, and hence allows us to explore whether less expensive circuit analysis with only a few SAEs can be an effective tool to understand model behavior. The goal of the project is to better understand the basic science of SAE circuits, and this aspect is relevant: do we really need an SAE on every single layer of the model, or are less expensive set-ups such as just a few SAEs placed far apart a viable alternative?

## Experiments

All experiments so far have been done with two pretrained SAEs for the first and third layer residual streams of GPT-2 small. 
So far, the only data used is the single training example "The Eiffel Tower is in Paris".

After computing attributions as describe in Approach, we create 3 plots for latent-to-latent, latent-to-token, and logit-to-latent. Visual inspection of these plots suggests methods for further evaluation. For example, we observe a "staircase" pattern in the latent-to-latent attributions plot where the vast majority of attributions are between latents with the same token position. Hence, we filter for latent-to-latent attributions above an attribution theshold between pairs of latents with different token positions. By appropriately choosing the attribution threshold, we are able to isolate just a few interesting examples of off-token latent pairs. We then compare these pairs with their autointerp explanations and top activating examples. 

For latent-to-token and logit-to-latent, we expect them both to have distinct evaluation methods as suggested by their plots (TO-DO).

## Experimental Details
### Exploratory Analysis
We use the sae_lens library with its HookedSAETransformer class for GPT-2 small to run experiments. The SAEs are pre-trained residual stream SAEs for GPT-2 small, available within sae_lens. The architecture of the SAEs is the standard SAE architecture, while the width is $d_{sae} = 24567 = 32\cdot 768 = 32\cdot d_{model}$. We also use Neuronpedia dashboards to visualize features, which provide important information such as autointerp explanations, top activating examples, top/bottom logits (given by unembedding matrix applied to latent's decoder direction), and activation density for all latents in our pre-trained residual stream SAEs. 

Attribution patching is done via the `torch.func.jacrev` wrapper, which allows us to take custom Jacobians with respect to activations (not parameters!) in the model and SAEs. While the direct approach for computing latent to latent activations would be a $d_{sae}xd_{sae}$ Jacobian, we utilize the fact that if either the upstream or downstream latent has a zero activation, the derivative between them will be zero. Since activations are almost always zero, this means the Jacobian will be highly sparse and computing the entire Jacobian would be wasteful. Hence, we implement this with a SparseTensor class, which stores a sparse tensor as a triple `(nonzero_activations, nonzero_indices, shape)`. 

## Results
Here is the latent-to-latent attributions plot:
![image](https://github.com/user-attachments/assets/efac17bf-bd33-4ff9-b80e-ad81d382e09c)

The dominant observation is that almost all large attribution pairs are between latents in the residual stream of the same token. What is more interesting to look at is large attribution pairs between latents in residual streams of different tokens. By using an attribution threshold of 2, we filter down to exactly 6 such pairs:
``- ([2, 16911], [3, 15266])``
``- ([3, 2124], [4, 2562])``
``- ([3, 15033], [4, 8922])``
``- ([2, 16911], [4, 15266])``
``- ([3, 2124], [4, 18588])``
``- ([7, 11786], [8, 20822])``
The first index is the token position (the `<bos>` token is prepended, so the prompt is tokenized as `['<|endoftext|>', 'The', ' E', 'iff', 'el', ' tower', ' is', ' in', ' Paris']`), while the second index is the id of the SAE latent. Our first observation is that all of these token positions are offset by one, with the exception of the fourth example, and so they seem to be forming bigram circuits for ` E` and `iff`, `iff` and `el`, as well as ` in` and ` Paris`. In fact, the fourth example is redundant, in that the two latents form a bigram circuit for `The` and ` E` in the first example. 

In some cases, the autointerp explanations concur with the attributions. For example, for the pair `([2, 16911], [3, 15266])` implementing an ` E` and `iff` bigram circuit according to the attributions, we have the following Neuronpedia dashboards:

Latent 16911:
<img width="593" alt="image" src="https://github.com/user-attachments/assets/5c53abe9-1a44-4a05-a7ab-6387a29cfb44" />

Latent 15266:
<img width="593" alt="image" src="https://github.com/user-attachments/assets/cbdeffaf-2ea3-4d6f-92bd-9ff90e3f0e68" />

From the autointerp explanations (top left of dashboard), we see one activates on starting tokens ` E`, while the other activates on the token following a starting ` E` token (according to GPT 3.5, of course this may not tell the whole story). Makes sense! On the other hand, sometimes the autointerp explanations do not seem to concur. For example, for the pair `([3, 15033], [4, 8922])` that seems to be implementing a bigram circuit for `iff` and `el` according to the attributions, we have the following Neuronpedia dashboards:

Latent 15033:
<img width="594" alt="image" src="https://github.com/user-attachments/assets/bb5c0bd2-c055-40db-83be-5de746c48b28" />

Latent 8922:
<img width="596" alt="image" src="https://github.com/user-attachments/assets/eaac3e5f-9a57-4427-8af0-12a48800da63" />

From the top activating examples of latent 8922, we see it activates a lot on the token `el` (hence the autointerp description mentions of the artist "Mandela" -- this is a good example of autointerp not really capturing the whole story). For latent 15033, its autointerp explanation is "technical terms and computer programming syntax." Hence, it seems to be mistakenly firing on `iff` because it may interpret that in the mathematical (if and only if) sense, despite that not at all being the correct interpretation. An important consideration in the analysis of latent 15033 is that it is extremely high density (activation density 5%). Hence, we form the hypothesis that high-density latents which fire on a variety of prompts form parts of miscellaneous bigram circuits due to quirks of tokenization, and this may be a potential explanation for why their activation density is so high compared to other tokens. We hope to investigate this motif further.

Here is the latent-to-token gradients plot:
![image](https://github.com/user-attachments/assets/7ac16ec6-3f5a-40e8-90bd-b13b20e62777)

Further analysis is needed on this plot. However, preliminarily we see that it is extremely sparse, just like the latent-to-latent plot.

Here is the logit-to-latent attributions plot:
![image](https://github.com/user-attachments/assets/f575cf19-704c-4707-8a24-979296302317)

Further analysis is needed on this plot. However preliminarily we see that the attributions are less sparse than in the first two cases. This point is driven home if we (somewhat unprincipled) look just at the gradients rather than the latents: 

Here is the logit-to-latent gradients plot:
![image](https://github.com/user-attachments/assets/ecc86220-aed0-4680-957a-b623ef63eb77)

Inspired by the initial visual findings, we quantitatively measure sparsity for each of the three relationships by computing the number of nonzero attribution pairs over the total number of pairs. We average this sparsity rate over 1000 examples taken from the activation store for the SAEs involved (activations the SAEs were trained on), and obtain the following average sparsity rates:
- Latent-to-latent: 1.7893e-05
- Token-to-latent: 0.0054
- Latent-to-logit: 0.0154

Thus, latent to logit relationships are clearly the least sparse by attribution. This is likely due to the SAE's cost function. 

### Starts with E Detection Circuit
From the perspective of the above findings, the idea of sparse feature circuits working is rather surprising, since the dictionary learning is optimized for SAEs to be sparse as activations on the input (sparse activations), rather than actions on the output (sparse attributions). The second part of this project is to investigate how sparse feature circuits might fail...

## Remaining tasks

So far, we have obtained high level findings on what one can expect when looking at various attributions in an SAE circuit. However, post-attribution investigation of autointerp explanations of latents has primarily focused on latent-to-latent relationships. We intend to repeat this analysis but on the latent-to-token and logit-to-latent attributions. Additionally, it may be useful to take the high-level findings from the Eiffel Tower prompt as a baseline, and see if the results replicate by aggregating statistics over say 10,000 prompts.

The above paragraph can be thought of as answering the question of what does cheap, high-level circuit analysis look like? While this is one way of answering our original goal of the basic science of SAEs, the next step that would add value to this project is doing an in-depth case study on a particular latent to see if we can better understand it. This is more geared towards answering the question: does this even work at all? This likely will involve looking at more interesting metrics that target specific model behaviors. For example, in their March 2024 monthly update, Anthropic discussing the following example of detecting important features with attribution (https://transformer-circuits.pub/2024/march-update/index.html#feature-heads): they begin with the example text "Fact: Michael Jordan plays the sport of", and then compute attributions where the metric $m$ is the logit difference between basketball and golf, and gradients are taken with respect to latents. They find a clear top latent by attribution, which then opens up further insight on that latent.

## References
- Nanda, N. (2023). Attribution Patching. Retrieved from https://www.neelnanda.io/mechanistic-interpretability/attribution-patching
- Anthropic. (2024, March). March 2024 Monthly Update: Feature Heads. Retrieved from https://transformer-circuits.pub/2024/march-update/index.html#feature-heads
- Marks, S. et al. (2023). Sparse Feature Circuits: How Local Feature Interactions Enable Creative Problem Solving. arXiv preprint.
- Anthropic. (2023). Neuronpedia. [Dashboard for visualizing neural network features and their explanations].
- SAE Lens. (2023). HookedSAETransformer class for GPT-2 small. [Software library]. 
- ARENA (2024). Retrieved from https://arena-chapter1-transformer-interp.streamlit.app/[1.3.2]_Interpretability_with_SAEs. [code]