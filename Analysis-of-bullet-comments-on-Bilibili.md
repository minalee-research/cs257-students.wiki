`#NLP`, `#Bulletcomment`, `#Chinese`

Hank Zhong

# Abstract

This project studies bullet comment on Bilibili and aims to build a language model that generates bullet comments (also danmaku comments, may be used alternatively). Generated bullet comments are expected to match the environment sentiment, and it will also be trained to capture and create online Chinese slang/memes.

# What this project is about

This project investigates the use of bullet comments (danmu) on Bilibili, a popular Chinese video-sharing platform. The primary objective is to analyze the lexical patterns, temporal dynamics, and metadata of bullet comments to develop a language model capable of generating contextually appropriate comments. It answers an interesting question: can language models talk with online slang?

The core task is to train the language model as a bullet comment expert. There are two major
requirements:
1. the output must fit the discussing environment, defined by matching the category of the video, or intended content of the video if given the video name;
2. the output should follow online Chinese slang habits, innovations are encouraged.

The dataset consists of bullet comments collected via the Bilibili API. The API provides
access to: Video metadata (title, uploader, category, engagement metrics) and Bullet comments
(timestamp, text, font size, color, position).

Ideally, the final model should not only generate readable short comments, but the generated texts should also meet the features of bullet comments and fits into the content of the video, as they are syncronous discussions of the video on which they are sent.

# Progress made so far

Since there are no great dataset for bullet comments so far, I have programmed a danmaku capturer that does the following:
1. capture the bullet comments of the target video via api (I also get the categories at the same time - the categories are determined officially by Bilibili and could potentially be used for improving model's generation based on context)
2. extract the text portion from the raw xml files
3. while saving the comments separately by videos, integrate all comments to form an aggregate dataset for training

After building the dataset for bullet comments, I have trained a primary version of the bullet comment language model using Jieba (adpated to gpt2tokenizer) as tokenizer and gpt2 transformer.

## Current status of the dataset

### Data Selection Criteria

For the sample, videos with massive number of bullet comments are preferred (usually >=5000), and videos come from a range of categories, including music, kichiku (funny re-cut and creation of video contents), technology, food, etc. (Currently, there's a small problem - I can only capture what are stored as 'recent bullet comments' - for performance efficiency, when number of bullet comments exceed certain amount, which depends on the played times of the video, older bullet comments are stacked into another file called 'history_danmaku'. While that file is difficult to access, I am trying to get them to get more data).

### Data Size
Current model is trained on around 70k unique bullet comments for the purpose of quality check, which is not sufficient for a well-trained model. There are more data in the complete dataset, and I am still collecting more representative samples from each category.

## Primary Model Performance
Currently, the primary model works well on produce very short bullet comments. For instance, given the prompt "哈哈" (laughter), it is able to produce something like "哈哈嗯啊嗯" (continous laughter with no solid semantic meaning). However, given punctuations, it started to produce some strange patterns. For instance, given "!" as a prompt, it will generate something like "！～￼ﾟ﹁ SimHeiﻏ��", which I assume to be some patterns or Japanese kanas that fail to be coded correctly (I'll try to fix this problem).

The performance of the model on longer texts is expectedly bad. For instance, if the model is given prompt "我们"（we），it started to produce some fragemented sentences such as "我们这个视频，或者以为是自己" (our video, or think it is ourselves). While this is not good news for normal language models, I pretty much anticipated this, since most bullet comments rely on the video content as its context, thus it's hard to produce long chunks of texts without refering to the original video content. No great improvements are expected on this end.

A surprising fact is that the model seems to capture some simple features for bullet comments. For instance, given the prompt "1" and a short length limit, it could produce response such as "1.5倍速通" (watch with 1.5x speed)， which usually refers to music or fun videos that gains a better visual effect when the speed is adjusted. Though it's highly suspicious that there have been similar texts of large quantity in the training data, the model's ability to generate such featured comments indicates that, with improvement, the model might be able to generate more samples that give senior bilibili users senses of bullet comments.

For sentiment analysis, the model is able to produce the sentence with the expected sentiment via loops, but it seems that the model has not understand to fit into the context - it just received the negative feedback that prevent it from producing ones with the wrong mood.

Parameters: the training batch size is 8, the number of training epochs is 3, and current loss of the model on the traning data is 0.855100.

## Remaining tasks
On the one hand, the current bullet comment model is still far from well-trained. I aim for around 50k bullet comments as the final size of my dataset. For model architecture, I will seek to improve my model via either a better training device or fine-tuning on existing pre-trained models.
On the other hand, I haven't started work on training the model in the direction of meme detection and context recognition. I will probably analyze patterns of some common bullet comment features (e.g., typing with space between each character or special usage of punctuation marks) and see whether this language model could capture the features with suitable instructions.

## Appendix
### Source Code
Source code for the bullet comment capturer and the primary bullet comment model trainer (under revision, so a bit messy): https://github.com/HankDUMPLINGZhong/danmaku_finder

### Some sample bullet comments:

发量令人羡慕……！

2024年11月11日

我只能说nb！！！

up主一直在陪笑

[ohh] [ohh] (probably an emoji symbol)

这是他们生活了一辈子的家园啊。。。谁愿意自己的家园变成这样呢

花西子币时代烤糊

2023年底回来考古，真结局，动画基本按照漫画拍的

说低，你跟刚才2.5甚至树林里5-10的比，0.26肯定算低，相对的

23年新人准备了解一下这两个比我大的老古董

不是，过分了哦，打人不打脸，骂人不揭短。。

这比九出十三归还厉害

"[0.1,0.01,""1-1"",9,"".     .::ivVOmU,           :c;:.   ,..c.,,::,.. :KqU5vzscz:.,::;::::.,zCGz,.i        ;sc1qqgL;s$Z             "",0,0,0.1,0.47,500,0,true,""黑体"",1]" (the square brackets indicates that it is a list object, which means it's a styled bullet comment with special font and size)

【伪装学渣】一起去啊，去更远的地方！


