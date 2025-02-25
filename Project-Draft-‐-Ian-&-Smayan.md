# Investigating Lexical and Syntactic Complexity in Language Models via Activation Patching 

`#Mechanistic Interpretability`, `#LLMs`

Smayan Khanna, Ian Zhang

# Abstract

Large Language Models have become increasingly prevalent in the modern world, but little is actually understood about how individual layers and blocks interact with each other and contribute to the generated outputs. The goal of our project is to shine some light on this black box, and attempt to understand where lexical richness and semantic complexity develop within a GPT-2 model. We also examine whether certain “vectors” may encode complexity: can we add a series of values to activations which output simple text and consequently increase output complexity (and vice versa)? Preliminary results suggest that linguistic complexity is influenced by specific activation layers, though the effects vary greatly depending on prompt structure and topic.

# What this project is about

The internal mechanisms that give rise to linguistic richness remain poorly understood in Large Language Models. In particular, it is unclear how different layers of a transformer encode and manipulate lexical richness (word variety and complexity) and syntactic complexity (sentence structure). Our project aims to shed light on these internal processes using **mechanistic interpretability (MI)** techniques, specifically **activation patching** - a method where we swap intermediate activations between different inputs to identify which layers or neurons contribute to specific model behaviors.

While existing work in interpretability has identified circuits responsible for individual tasks (e.g., factual recall, syntax parsing), little attention has been given to how models encode **linguistic complexity** itself. Do deeper layers contribute more to complex sentence formation? Can we intervene in a model's processing to deliberately make its outputs simpler or more sophisticated? 

To explore this, we analyze GPT-2’s internal activations to determine how linguistic complexity develops across layers. We use two datasets: **BabyLM**, which consists of child-directed speech, and **Wikipedia**, which represents formal adult text. Both are sourced from HuggingFace and were chosen because they naturally provide a clear contrast in complexity.

**Broadly, our methodology consists of two key experiments:**

1. **Activation Patching Experiment:** We swap activations between simple and complex text inputs at different layers of GPT-2 to determine where linguistic complexity is encoded. 

2. **Vector Addition Experiment:** We test whether a "complexity vector" can be identified and used to artificially modify text complexity. By adding or subtracting learned activation patterns, we investigate whether complexity is encoded in a structured, manipulable way.

# Progress made so far

Describe what you've accomplished since the original proposal and remaining tasks.

Note that depending on your project type, you might want to modify the order of the contents (e.g., talk about metrics first instead of models, if your project is proposing a new metric). Please consider this template as a guideline, not a hard requirement.

## Approach

**Experiment 2:**

In **Experiment 2**, we test the hypothesis that activations for simple language are consistently and distinctively different from those for complex language. We first estimate a "complexity difference vector" by computing the activation difference between complex ([ADULT]) and simple ([BABY]) prompts. We then add this vector to activations from simple prompts to see if it systematically increases the complexity of the generated outputs.
Specifically, we first take a random sample of 1000 Baby training examples, and 1000 Adult training examples, performing forward passes for each prompt. During the forward pass, we used TransformerLens to track the activations of each neuron across each layer. We then compute the average difference between neuron activations across Baby- and Adult-labeled prompts, for each layer of our model. We hypothesize that this “vector” may capture some data relevant to lexical richness of output.

To patch, we randomly choose 40 [Baby] prompts from our dataset, which we run forward passes on. During these forward passes, we utilize TransformerLens to edit the activations, “adding back” the previously calculated vector, before letting the model finish the forward pass and generate 50 tokens of text. We repeat this process with patching across all 12 layers of our GPT-2 model’s “residual stream post-attention” segment, which is located after self-attention, but before the MLP. (In the future, we plan to experiment with patching other locations as well). We then estimate lexical richness of the generations, using metrics such as TTR (type-token ratio) and MTLD (measure of textual lexical diversity) from the LexicalRichness library. We finally compute these metrics using the same prompts run on a completely un-patched model as a basis for comparison.

**Baselines**

However, we will use generated outputs from our unpatched, finetuned GPT2 model as a basis of comparison. This will provide outputs that incorporate all of the same data from fine-tuning, while also providing a control group for comparison when we do run our activation patching and vector addition experiments. 

**Novelty**

As mentioned above, our project is quite novel. However, we build upon substantial research and work of others to accomplish this project. We heavily utilize the [TransformerLens library](https://transformerlensorg.github.io/TransformerLens/) (Nanda et al., 2022) to perform our activation observation and patching tasks. We decide to prefix simple and complex language examples with corresponding [Baby] and [Adult] tokens with guidance from the CTRL model (Keskar et al., 2019). Our vector patching experiment takes inspiration from a (Arditi et al., 2024), which utilizes vector patching to bypass model refusal “filters” for ill-willed requests. Finally, we take large inspiration from other Mechanistic Interpretation works such as the ROME paper (Meng et al., 2022), which aimed to patch mid-layer MLPs to alter model knowledge, while retaining fluency and coherence.



## Experiments

Experiment 1 (Patching different layers):

Patching baby prompt with cache from the adult pass.

Topic 1: Politics

![image](https://github.com/user-attachments/assets/8b7479a4-7d41-4897-bb57-d246ab031a63)

![image](https://github.com/user-attachments/assets/3aeac720-13cf-4d84-9dde-c070e49b7a00)

![image](https://github.com/user-attachments/assets/3094ee2b-db82-4f50-a4b6-4a84acede02e)

![image](https://github.com/user-attachments/assets/6752c74d-add5-4e40-8867-d9e9fb9bbf9d)

Topic 2: Simple sentences

![image](https://github.com/user-attachments/assets/25124cd0-6404-4245-b822-f6251af4b5e6)

![image](https://github.com/user-attachments/assets/10ad1bb8-ad4a-40ac-a9aa-a1ac7aa216f7)

![image](https://github.com/user-attachments/assets/bce1336a-1f0d-40d8-b65a-930877b51817)

![image](https://github.com/user-attachments/assets/8c107419-545a-400a-9b55-b96d27e34f99)

Topic 3: Science

![image](https://github.com/user-attachments/assets/5f10f01a-2663-48ce-9245-791d946434a2)

![image](https://github.com/user-attachments/assets/d4a9196b-0337-48f0-b3aa-f6452250aeb2)

![image](https://github.com/user-attachments/assets/b57583df-5a8d-412b-8765-c3d0dd602821)

![image](https://github.com/user-attachments/assets/cbe23244-a2f4-42c1-a7f0-499ef624e187)


**Experiment 2: Vector Addition Patching**

The results for Baby-to-Adult patching are shown below. Each row denotes the layer being patched. The first column denotes TTR (Type-Token Ratio), and the second column denotes MTLD (Measure of Textual Lexical Diversity). The upper chart shows the unpatched baseline, and the lower chart shows the patched experimental results.

<img width="467" alt="image" src="https://github.com/user-attachments/assets/c00dd9df-99c6-47a9-94da-36018b361f9e" />

In the chart below, we can see that the lexical richness measures of the unpatched baseline baby prompts (orange) are usually lower than our patched outputs (blue). We can also see that patching in the first few layers has relatively little impact upon the lexical richness of output generated. Patching in layers 4-6 began to have a noticeable effect upon the output richness, but the largest differences were noticed in the latest layers, of 10-12. 

<img width="475" alt="image" src="https://github.com/user-attachments/assets/a82e81f8-5fec-45eb-aa22-eb9611b3773c" />

We then do the same thing, patching prompts starting with [Adult], and attempting to lower lexical richness of generation by subtracting the calculated vector during each forward pass. The results of Adult-to-Baby patching are shown below. Across our relatively small sample set (of 40 prompts), our TTL of patched generations is overall lower than the TTL of unpatched generations, showing that our “backwards” patching likely had some effect in decreasing the complexity of output.

<img width="380" alt="image" src="https://github.com/user-attachments/assets/88268587-8335-414f-8674-2b514d7a7e77" />

However overall, our results are not as distinctive as our results from the Baby-to-Adult patching. Although on average, TTR and MTLD decreased, there are certain layers in which the TTR and MTLD of generated output actually increased after patching. This might be because of our relatively small number of prompts, along with the random choice of prompts to begin with. Patching the central layers (3-6) with the Adult-to-Baby vector resulted in significantly lower TTR and MTLD. Patching earlier layers did not have much of an effect on either TTR or MTLD, and in some cases even increased these measures. Finally, patching later layers had a mixed effect: TTR slightly increased, whereas MTLD decreased with the addition of the Adult-to-Baby vector.

<img width="481" alt="image" src="https://github.com/user-attachments/assets/65ab0e62-e2e7-4951-a01d-91b30b1b31b9" />


## Remaining tasks

There are a few remaining tasks that we would like to accomplish for this project. Most of our code has already been implemented, but we would like to perform further experiments and gather more data.

Specifically for Experiment 2 we would like to perform further experimentation with different length of input prompts, as well as prompts that vary by topic. We think it may be interesting to see how these factors affect the magnitude of difference that patching vectors will make upon the lexical richness and complexity of generated outputs of GPT2.


(The content is based on Stanford CS224N’s Custom Final Project.)