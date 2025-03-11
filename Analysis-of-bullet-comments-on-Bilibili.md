`#NLP`, `#Bulletcomment`, `#Chinese`

Hank Zhong

# Abstract

This project studies bullet comment on Bilibili and aims to build a language model that generates bullet comments (also danmaku comments, may be used alternatively). Generated bullet comments are expected to match the environment sentiment, and it will also be trained to capture and create online Chinese slang/memes.

# Project Introduction

This project investigates the use of bullet comments (danmu) on Bilibili, a popular Chinese video-sharing platform. The primary objective is to analyze the lexical patterns, temporal dynamics, and metadata of bullet comments to develop a language model capable of generating contextually appropriate comments. It answers an interesting question: can language models talk with online slang?

The core task is to train the language model as a bullet comment expert. There are two major
requirements:
1. the output must fit the discussing environment, defined by matching the category of the video, or intended content of the video if given the video name;
2. the output should follow online Chinese slang habits, innovations are encouraged.

The dataset consists of bullet comments collected via the Bilibili API. The API provides
access to: Video metadata (title, uploader, category, engagement metrics) and Bullet comments
(timestamp, text, font size, color, position).

Ideally, the final model should not only generate readable short comments, but the generated texts should also meet the features of bullet comments and fits into the content of the video, as they are syncronous discussions of the video on which they are sent.

# Experiments

Two experiments are done in this project. The first one is a fine-tuning task on gpt-2 model. However, since the generation of the first task does not meet the expectation of this project. An alternative approach of prompt engineering is adpoted in the second experiment, where the gpt-4o-mini model is prompted to collect language features from the data and apply them while generating category-specific bullet comments.

## Experiment 1: fine-tuning on gpt-2

### Data Selection

~10k bullet comments are selected from 126 videos across a range of categories. Number of videos by category are shown as follows:
![Figure_1](https://github.com/user-attachments/assets/99ccfd70-d42a-4329-a791-0a5d2fb03d55)

Half of the videos are selected from the category 'Kichiku', because the category incoporates linguistic features that are most similar to what was defined as online slang in bullet comments. In categories such as 'technology', where people tend to discuss more seriously in the bullet comment, the texts show little difference from formal language, which might harm the model's learnability on bullet chat languages.

### Model Parameters and training data
| Parameter | Value |
|----------|----------|
| Model | GPT2 |
| Tokenizer | Jieba |
| Traning Epoch | 3 |
| Batch Size | 8 |
| Training Step | 23616 |
| Training Loss | 0.997 |

### Model Performance
The model works well on produce very short bullet comments. For instance, given the prompt "哈哈" (laughter), it is able to produce something like "哈哈嗯啊嗯" (continous laughter with no solid semantic meaning). However, given punctuations, it started to produce some strange patterns. For instance, given "!" as a prompt, it will generate something like "！～￼ﾟ﹁ SimHeiﻏ��", which I assume to be some patterns or Japanese kanas that fail to be coded correctly.

The performance of the model on longer texts is expectedly bad. For instance, if the model is given prompt "我们"（we），it started to produce some fragemented sentences such as "我们这个视频，或者以为是自己" (our video, or think it is ourselves). While this is not good news for normal language models, I pretty much anticipated this, since most bullet comments rely on the video content as its context, thus it's hard to produce long chunks of texts without refering to the original video content. No great improvements are expected on this end.

A surprising fact is that the model seems to capture some simple features for bullet comments. For instance, given the prompt "1" and a short length limit, it could produce response such as "1.5倍速通" (watch with 1.5x speed)， which usually refers to music or fun videos that gains a better visual effect when the speed is adjusted. Though it's highly suspicious that there have been similar texts of large quantity in the training data, the model's ability to generate such featured comments indicates that, with improvement, the model might be able to generate more samples that give senior bilibili users senses of bullet comments.

For sentiment analysis, the model is able to produce the sentence with the expected sentiment via loops, but it seems that the model has not understand to fit into the context - it just received the negative feedback that prevent it from producing ones with the wrong mood.


## Experiment 2: prompt engineering on gpt-4o-mini
Since the training result in Experiment 1 is not ideal, I was inspired to use prompt engineering to see if the model could get the features and correctly apply them.

### Basic Idea
![PE](https://github.com/user-attachments/assets/39a98696-bb90-41e7-a093-03c55f6cfd0f)

As shown in the figure above, the prompt engineering primarily consist of three steps:
1. Prompt the model to collect features, in chunks due to size limit, from the sample comments, including memes, usage of punctuation, and other linguistic features

***PROMPT USED***

`I am providing you with a file, which includes collections of danmaku from the platform Bilibili
Your task is to analyze the language features of the comments and capture memes that you have identified
Do not show the process of analysis.
Instead, just show the memes you have collected, together with: 
an example sentence where this meme is contained; 
meaning of the meme; 
possible source of the meme
Sometimes, the memes are not expressed semantically. 
They might be expressied via syntactic structure. 
For instance, repetition of a phrase, special usage of punctuations, etc..
Please include these special usage as well. Try collect as many memes as possible.
Formate your response in a JSON format that can be readily saved as a JSON file, example:
[
{{
"meme": "It's over 9000!",
"example_sentence": "My workload this week? 'It's over 9000!'",
"meaning": "Used to exaggerate a large number or overwhelming situation.",
"source": "Dragon Ball Z (Vegeta's famous line, 1997 English dub)"
}}
]
File to be analyzed: {content}`

***END OF PROMPT***

2. Merge the feature chunks into a whole JSON file, remove features considered repetitive. For instance, "hahaha" and "hahahaha", other pairs considered equivalent after going through a tokenizer.

3. Prompt the model to generate comments using the feature lists for reference, with key words of intended video category and an optional video name (the content of the video is asked to be inferred given the name).

***PROMPT USED***

`Imagine you are a virtual user on Bilibili.
You will receive a JSON file {json_text} containing various memes, their meanings, and common usage scenarios.
You will also be given a category: {zone}, which indicates the type of video you are commenting on.
Additionally, you may receive a video title: {video_name}. Based on the category and title, try to infer the video's content.
If the title is empty, assume you're commenting on a variety of videos within the given category.
Your task is to generate 100 bullet comments (danmaku) that viewers might post on Bilibili under the specified video or category.
Ensure that the provided memes are incorporated while fitting into the zone and inferred video content.
Output only the generated comments without extra explanations.
Do not number the comments.
Avoid repetitive comments.
Do not end every comment with exclamation mark '!' - end some comments with no punctuations
Be sure to include some short comments with 2 or 3 characters.
Format your output so that each comment appears on a new line.`

***END OF PROMPT***

### Collected features
About 1300 unique features are recognized and collected by the model. To avoid human bias, only repetitive features are removed. For some features, although they are not considered features of online Internet slang or bullet comments (for example, '可怕', whose formal meaning is 'intimidating', is detected in a context where it is not used for other semantic purposes), they are kept in the feature list.
On the other hand, the model do captured some notable features or memes used on Bilibili, a few iconic examples are selected as follows:

`{ 
        "meme": "牛逼",
        "example_sentence": "饼叔厉害！！牛逼",
        "meaning": "A term of praise for someone who has done something impressive or remarkable.",
        "source": "Widely used in Chinese internet slang."
}
{
        "meme": "前方高能",
        "example_sentence": "前方高能，前方高能，前方高能",
        "meaning": "A warning that something exciting or intense is about to happen.",
        "source": "Popularized in online videos and streams to hype viewers."
}
{
        "meme": "666",
        "example_sentence": "666听到队内语音了",
        "meaning": "A way to express approval or admiration, often used to compliment someone's actions.",
        "source": "Originates from gaming culture, popularized in Chinese live-streaming communities."
}
`

### Example Generations
Note that despite lacking an efficient evaluating metrics, the following generations are considered possible and reasonable bullet comments for native speakers of Mandarin Chinese. The keyword for category is 'Kichiku', which refers to a category of videos that featured highly-edited content for humorous effects. Translations are provided, but be noticed that they do not accurately reflect the original meaning.

`我靠，这段真绝了 [wtf this is insane]
  
666，真是个鬼畜视频 [lol this is really sick]
 
哈哈哈哈，太搞笑了 [hahahaha funny]
  
高斯真的好可爱  [Gauss is cute]

这也太魔幻了 [this is fantastic]
  
我飞起来了  [I am flying]

卧槽，剧情反转太强 [wow how big the tide turns] 

这就是鬼畜的力量 [This is the power of Kichiku]
 
我超，真是个天才 [omg this is genius]
 
飞飞飞，感觉要飞起来了 [fly fly fly, feel like flying]
 
这段剪辑绝了  [unbelievable editing]

心里一颤，太刺激 [heart shock, so exciting]
 
真香，没想到这么好 [never thought it is that good]
 
我来晚了，错过了精彩 [I'm late, miss something fatanstic]

这就是不正常的啊 [this is so strange]

哇，这个效果太牛了 [wow, this effect is insane]

233333333333，笑死我了 [lol lmao]

# Challenges and Reflections
## Lack of effective evaluation metrics
Though generations by experiment 2 are reasonable and, from my perspective, capabale of being recognized as bullet comments. Existing evaluation metrics are having problems while evaluating the generations. If the generations are evaluated as a whole, most evaluation metrics will give 0 or a very small positive value, indicating no similarity between the generation and the original text. However, the generations are fragmented comments that could be randomly sequenced, and the style does not, after all, have to be similar to the original content. This generation task is special compared to generating financial suggestions or responses to mathematic questions.
On the other hand, when individually compared, a lot of pairs do show high scores in similarity, but the criteria on which pair to choose is potentially debatable. Thus, future works might include an effective and unified evaluation metric on such generation tasks, so that similarity between groups of fragmented texts could be effectively evaluated.

## Technical Problems
Other minor problems are mostly involved with technology. There are no ideal training datasets online for bullet comments, and all data are extracted by myself via Bilibili api. However, Bilibili stack history bullet comments when the number of bullet comments grows too large for a video. For instance, if a video has 10k bullet comments, only 3k bullet comments are in the current 'pool' of bullet comments, which I was able to extract. Thus, currently collected comments might not be representative of the video's all bullet comments, and limited number of bullet comments from each video increased the pressure for collecting sufficient number of bullet comments for training.

# Appendix
## Source Code 
https://github.com/HankDUMPLINGZhong/NLP-Final-Project-bullet-comment-analysis

The repository contains:
1. the bullet comment crawler
2. model training code for experiment 1
3. prompt engineering code for experiment 2
4. generated separate / merged JSON file for experiment 2
5. generate bullet comments for sample videos

Please refer to README for more detailed instructions on getting files and repeating the experiment.

