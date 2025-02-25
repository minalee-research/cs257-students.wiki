`#vector_quantization`, `#GAN`

James Yu, Simon Chong, Allie Yang <br />
Our code is here: https://github.com/jzyu96/nlp-vqgan

# Abstract

We aim to understand if GAN-type models can be used for the discrimination of machine-generated texts and machine generation of text that is non-discriminatable. There are a couple motivators underlying this goal; text generation and machine-generated text discrimination grow increasingly important with the rise of LLMs. Second of all, our specific encoder and loss function that uses vector quantization tackles the challenge of using discrete variables in current research. As seen by the dominance of continuous models in current research, discrete models are challenging to implement. But because the underlying modality of mediums like text/speech generation is inherently discrete, a successful discrete model could be better at capturing high-level meanings and removing noise than continuous models.


# What this project is about

Generative Adversarial Networks (GANs) are a machine learning model that consists of a generator and discriminator, where they work against each other for training. In our project, the generator gets better at generating human-sounding text because it sees what the discriminator can and can’t discriminate, and the discriminator gets better at discriminating AI-written text as the generator tests it with more sophisticated text. Specifically, the generator will be fed a human-written sentence and it will return a corresponding sentence that retains the same meaning as the original, and is not discriminable as AI-generated text. The motivation behind the project is to explore the potential of using discrete, grammatical representations of a sentence to reconstruct another version that retains all its original meaning. It will be interesting to see if discrete inputs can be as successful as continuous inputs in NLP models, and explore grammar rather than individual word embeddings for text generation and meaning retention.

The first step of the task is to generate a set of inputs, meaning a set of parallel human-written text and machine-generated text. This process is expanded upon in the data section, but at a high level we took the TripAdvisor hotel reviews dataset and passed each review into a ChatGPT query (via the API) and regenerated the review as machine-generated text. Both the review and the machine-generated versions were then added to a csv file. We then encode the inputs by using spaCy to extract their grammatical features. We need the grammatical features because rather than quantizing on each word’s token, we will deal with grammatical representations. 

For the generator, we need a model for generating sentences given a grammatical structure and group of words. We will use an existing, simple, rule-based generative model, such as NLTK-based templating to achieve this. The loss function will be a combination of two metrics: information loss and discriminability loss. Discriminability loss comes from the discriminator. Information loss is how much of the original input’s meaning was lost, and is computed via a BERT-based model fine-tuned with the STSB dataset, which contains pairs of sentences and a meaning similarity score.

We will use vector quantization to encode the inputs to the generator, focusing on grammatical features. Vector quantization is a technique where you can approximate a large dataset using a smaller representative dataset of fixed size called a codebook. Each tokenized input is quantized, or mapped to the nearest vector in the codebook. For our goal of generating AI text that retains all the original meaning of the human-written sample, our encodings will contain the sentence structure information of a sentence, and the codebook will contain the most common grammatical structures. The quantizer will be pre-trained on the text corpora to extract grammatical structures from sentences. Thus, we will have a fixed-size codebook of common grammatical structures that can be accessed using Vector Quantization on sentences. Then, we will have a Quantization model that can intake a sentence and output a sentence structure from the codebook, as well as a codebook of grammatical structures.

 The discriminator’s only goal is to differentiate between machine-generated text and human-written text - it has no job in understanding or computing the ‘information’ or ‘reconstruction’ loss. It will be a binary classifier pre-trained on a subset of the training corpora.

To measure success, we will have 2 baselines. First, we will compare our final GAN against a BERT model from a Pace University study on AI-generated text discriminator. We will compare our generator’s performance against the discriminator to the PACE model’s 93% accuracy. We use this as a baseline for both models we create, where we can directly compare our discriminator, and we can compare our generator via if it is more discriminated against than our original machine-generated inputs. Second, we will measure information loss from the generator’s paraphrased output of human text using our information loss model. Other qualitative measures to consider are using models like GPT2 to score the outputs for perplexity/semantic complexity, and separately considering the information loss score. These measures will help show how “natural-sounding” and information-retaining our generator is. 

# Progress made so far

## Approach

* **Main Approach**
  * Starting with the “tripadvisor-hotel-reviews” dataset that was presented in a previous homework assignment, we have created a dataset of human writing samples and corresponding writing samples from the AI. We first took the dataset and siphoned off the human-generated reviews as a list of strings. Next, we had to generate their respective machine-generated texts. To do this, we leveraged OpenAI’s API to query ChatGPT with the following query: “[p]lease rewrite the following text so that the meaning is preserved, but the wording is changed: [INPUT TEXT]. Additionally, structure the sentence according to this pattern: "{sentence_structure}" ” where the input text is replaced with a review. The query results in a machine-generated version of said review which is added to a list. This list is finally appended to a csv file along with their respective original human-written reviews.
  * We created a quantizer that extracts the grammatical structure of a sentence and maps it to one of the grammar categories in its fixed length codebook made up of the n most common grammatical structures (via a K-means algorithm). Given a sentence, the quantizer uses spaCy to extract its relevant grammatical features and represents the sentence as a dynamically-sized vector of dependency-pos (part of speech) pairs. This vector is converted into a numerical vector using the quantizer; we map the pairs to a vector of integers, which we linearly transform into a fixed length vector (of dimension 1 * d) via a trained projection layer. The codebook is then learned through k-means clustering, where the number of clusters is the number of entries in the codebook, and sentences with similar grammatical structures are clustered together. When a new sentence is processed, its structure vector is compared to the codebook, and the quantizer outputs the nearest cluster using Euclidean distance.
  * We have a discriminator that discriminates between AI and human text. It’s a BERT-based binary classifier that is trained on a subset of our training data. 
  * We have an information loss model that takes in two sentences A and B, and evaluates how much of A’s original meaning B retained.  We created the model by downloading the pre-trained roBERTa model and fine-tuning it on the STS-B dataset, which contains pairs of sentences and their meaning similarity scores. 
  * We have combined our generator and quantizer to create a complete generator. First the trained quantizer takes in a human sentence and returns its closest sentence structure for its AI-counterpart. The generator takes in this structure and the original sentence to return an AI-written version of the sentence. While we have plans to expand upon the generator in the future, for now we have settled for leveraging the OpenAI API. As mentioned previously, the generator takes a sentence structure and a human-written sentence as input. This input is passed into a query requesting that the sentence be rewritten while maintaining the original sentence meaning while adhering to the inputted structure. We also pass in an example transformation as well as what the structure encodings pertain to (e.g. “‘[a]rticle’ means an article (a, an, the) must be used here”). The output is then a new sentence that has the structure and meaning from both inputs respectively.
* **Baselines**
  * We evaluate the success of our codebook in learning a fixed number of the most common sentence structures by visualizing the learned clusters and calculating its average silhouette score. The silhouette score is a score that ranges from -1 to 1 and shows how close each data point is to its cluster compared to how close it is to other clusters. A score of below 0 shows misclassification that the data points are closer to a cluster besides its assigned one, a score below 0.3 is considered weak clustering, and a score above 0.5 indicates strong clustering. The graph and the score will indicate whether our model learned distinct sentence structures for paraphrasing that correspond to specific sentence original structures.
  * We will evaluate the discriminability of our model against a BERT model in Detecting AI Generated Text Based on NLP and Machine Learning Approaches that was also trained for AI text discrimination on a similar but larger dataset and achieved 93% accuracy. 
We will evaluate the meaning retention of our model against the average 0.9 score of some manual samples we put into our information loss model (reworded sentences with the exact same meaning) . Our information loss model is learned simply with regression, so we can calculate an MSE against the expected score of 1 for all the generator’s outputs against the original sentences.
* **Novelty**
  * The use of vector quantization to learn text generation is novel because it allows for discrete representations of grammatical structures, while most NLP models use continuous representations. Instead of giving every sentence a unique encoding, the encodings are limited by the number of clusters and each sentence gets mapped to its nearest encoding. We based our quantizer off of the quantizer used in the paper Neural Discrete Representation Learning, which used [vector quantization] (https://arxiv.org/abs/1711.00937) and discrete instead of continuous variables to avoid posterior collapse and learn just as well as continuous models. 
Below is a visualization of VQ, where each datapoint is mapped to its closest representation (the red dot in the same blue frame) from the fixed codebook (the set of red dots) .

![VQ image](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS26X8mC22H7IAaotcmZ0lMaYnwBqqF24IBnA&s)

## Experiments

* **Data**
  * For the data, we wanted a csv file containing a large number of human-written text and machine-generated versions of the same text. Because of the nature of the project (discriminating between human and machine-generated text), we wanted a dataset that was written with voice and style. Therefore, we didn’t want a dataset like the Wikipedia one as the texts in the data don’t have any human quirks such as voice. We believed the TripAdvisor hotel reviews dataset had the human voice and style that we required along with ample volume to train on. From there, we took the dataset and siphoned off the human-generated reviews as a list of strings. Next, we had to generate their respective machine-generated texts. To do this, we leveraged OpenAI’s API to query ChatGPT with the following query: “[p]lease rewrite the following text so that the meaning is preserved, but the wording is changed: [INPUT TEXT]” where the input text is replaced with a review. The query results in a machine-generated version of said review which is added to a list. This list is finally appended to a csv file along with their respective original human-written reviews.
  * We used the [STS-B dataset] (https://huggingface.co/datasets/sentence-transformers/stsb) to train the information loss model. This dataset is ideal for training information loss, because each sample is a pair of sentences labelled with a meaning similarity score between 0 and 1. For example, (“A plane is taking off.”, “An airplane is taking off.”) scores 1, but the slightly different pair (“A man is playing a large flute.”, “A man is playing a flute.”) scores 0.76. This data is used for the task of training an information loss model, which will be used to evaluate our generator’s text for meaning retention.
​​
* **Evaluation method**
  * To compare against the BERT 93% baseline, we will set aside part of our dataset as evaluation data, and for every test sample, we will feed the generator the human writing and have it generate the AI version. Then we will calculate the percentage of generated text the discriminator marks as AI.
  * To check for information loss, we will run the test output through the information loss model and compare against the baseline average score of 0.9 (calculated from our manual rewritings of sentences with the exact same meaning but different structures). 
  * We will also provide/report the average perplexity score from our generated samples, which can be used to understand how “natural-sounding” our generator’s text is. 

* **Experimental details**
  * For the quantizer, we created a SentenceStructureQuantizer model that takes in 2 hyperparameters: codebook size/number of clusters and number of dimensions for the encoded vectors. Each sentence is first encoded as its spacy-extracted sentence structure (example: “I am cold” - ['nsubj-PRON', 'ROOT-AUX', 'acomp-ADJ']), then converted to a numerical vector. We trained a projection layer to reduce the vectors to the dimension hyperparameter and use k-means clustering to get the final clusters. This becomes our fixed codebook that will map a quantized sentence (its projected numerical vector) to its best sentence structure for a paraphrase. We adjusted the hyperparameters by testing 11 different configurations of (clusters/codebook size,dimensions) tuples ranging from (16,8) to (256,32). The quantizers were trained on the TripAdvisor dataset. Each model was trained for 2 epochs with a 1e-3 learning rate and the Adam optimizer. 
  * We trained the information loss model using Google Colab’s T4 GPU. We started with the pre-trained roBERTa-large model, which is a transformer-based language model with 24 layers, 16 attention heads, vocabulary size 50,265, and the gelu activation function. We used 3 training epochs, batch size of 8, and weight decay 0.01.
  * We trained the discriminator using Google Colab’s T4 GPU and the TripAdvisor dataset. We used an 80/20 split of all the human and AI-generated sentences. We started with the pre-trained BERT-based-uncased model, which is also a transformer-based language model with 12 layers, 12 attention heads in each layer, vocabulary/token size 30,522. We used 3 training epochs, batch size of 8, and weight decay 0.01. 

* **Results**
  * The information loss model has an evaluation loss MSE score of 0.0758. Since the similarity scores are on a scale of 0 to 1, the MSE indicates decent performance. Below is a comparison of the improvement before and after fine-tuning. These sentence pairs are arranged in order of expected similarity, and are presented with their similarity scores before and after fine-tuning. 
    + ("The dog chased the cat.", "The cat was chased by the dog") | 0.01862064152956009 | 0.899785041809082

    + ("The dog chased the cat.", "The dog was chased by the dog") | 0.017950563132762908 | 0.5314149379730224

    + ("My name is Allie.", "My name is Alex.") | 0.022851869463920593 | 0.24938662052154542

    + ("My name is Allie.", "His name is Alex.") | 0.16397514343261718 | 0.022809723019599916
  * The discriminator has an evaluation loss MSE score of 0.000191.
  * For the quantizer, the (16,8) model ended up having the best silhouette score of 0.301, which makes sense because fewer clusters and lower dimensionality will avoid overfitting the best. This score indicates weak clustering. Interpreted alongside the graph, we can see that there is significant overlap between clusters, which is why some points may be closer to other clusters.
    + Silhouette Score for quantizer_n16_d8: 0.30076608061790466
    + Silhouette Score for quantizer_n16_d16: 0.18706172704696655
    + Silhouette Score for quantizer_n16_d32: 0.11842822283506393
    + Silhouette Score for quantizer_n16_d64: 0.05619918555021286
    + Silhouette Score for quantizer_n16_d128: 0.03889497369527817
    + Silhouette Score for quantizer_n32_d16: 0.17034225165843964
    + Silhouette Score for quantizer_n32_d32: 0.07735659927129745
    + Silhouette Score for quantizer_n32_d64: 0.03266051039099693
    + Silhouette Score for quantizer_n64_d32: 0.06313733011484146
    + Silhouette Score for quantizer_n128_d32: 0.05521371588110924
    + Silhouette Score for quantizer_n256_d32: 0.042372141033411026

Below, we used PCA with 2 dimensions to visualize the resulting 16 clusters. Even though they’re not well-separated, each cluster’s points are tightly packed, so the graph seems to show good, distinct clustering.

<img width="356" alt="Screenshot 2025-02-24 at 11 48 40 PM" src="https://github.com/user-attachments/assets/12323aa3-1765-4e18-b72c-a43b76f00b17" />

  * We have a completed generator (quantizer + generator). In our linked [Github repository] (https://github.com/jzyu96/nlp-vqgan) the README provides instructions on using the generator demo to test out your own sentences.  It consists of a trained quantizer and generator that can take in a human sentence. The quantizer takes in the original sentence and returns a sentence structure for the paraphrasing, the generator generates a new sentence based on that sentence structure, and returns its information loss score and the discriminator’s evaluation of it. It still remains to evaluate its performance against the discriminator, which we plan to do before the final report. Below is an example:
We feed this sentence into the quantizer: Hospitals have systems of clinics around the Midwest.
The quantizer maps this sentence to its closest cluster center for paraphrase structures: 
    + Cluster ID: 8
    + Cluster structure: ['quantmod-NUM', 'punct-SYM', 'nummod-NUM', 'dep-NOUN', 'mark-SCONJ', 'det-DET', 'nsubj-NOUN', 'aux-AUX', 'ROOT-VERB', 'amod-ADJ', 'dobj-NOUN', 'prep-ADP', 'pobj-NOUN', 'prep-ADP', 'pcomp-VERB', 'punct-PUNCT']
    + The generator takes in the original sentence and the given sentence structure and rewrites the sentence to: "Three hospitals are equipped with a variety of clinics throughout the Midwest."
    + We also run the sentences through our discriminator and information loss model: The discriminator says the rewritten text is human-generated. The rewritten text's information retention score from its original sentence is 0.626161003112793.

## Remaining tasks

Our remaining tasks are
  * Combining our generator and discriminator into a GAN so that we can evaluate the discriminability of our generator.
  * Evaluating and reporting our generator’s performance on the discriminator, the information loss model, and a pre-trained model like GPT-2 to check for perplexity.
  * If time allows, creating a generator that doesn’t rely on the OpenAI API. We originally explored training a generator using pre-trained models like BERT, but all of them were very unsuccessful so we temporarily fell back on the OpenAI API.

