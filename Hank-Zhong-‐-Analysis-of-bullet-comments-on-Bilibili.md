`#NLP`, `#Bulletcomment`, `#Chinese`

Hank Zhong

# Abstract

This project studies bullet comment on Bilibili and aims to build a language model that generates bullet comments (also danmaku comments, may be used alternatively). Generated bullet comments are expected to match the environment sentiment, and it will also be trained to capture and create online Chinese slang/memes.

# What this project is about

This project investigates the use of bullet comments (danmu) on Bilibili, a popular Chinese video-sharing platform. The primary objective is to analyze the lexical patterns, temporal dynamics, and metadata of bullet comments to develop a language model capable of generating contextually appropriate comments. It answers an interesting question: can language models talk with online slang?

The core task is to train the language model as a bullet comment expert. There are two major
requirements:
1. the output must fit the discussing environment;
2. the output should follow online Chinese slang habits, innovations are encouraged.

The dataset consists of bullet comments collected via the Bilibili API. The API provides
access to: Video metadata (title, uploader, category, engagement metrics) and Bullet comments
(timestamp, text, font size, color, position).

Ideally, the final model should not only generate readable short comments, but the generated texts should also meet the features of bullet comments and fits into the content of the video, as they are syncronous discussions of the video on which they are sent.

# Progress made so far

I have programmed a danmaku capturer that does the following:
1. capture the bullet comments of the target video via api and extract the text portion
2. while saving the comments separately by videos, integrate all comments to form an aggregate dataset for training
3. capture the categories of the video at the same time for further fine-tuning on context

## Approach

_(~300 words, with subsections as needed; guideline, not a hard limit--adjust as necessary)_

This section details your approach to the problem.

* **Main approach:** Clearly describe the techniques and models you are using. Include key equations, figures, or diagrams if helpful (though time-consuming figures can be deferred to the final report).
* **Baselines:** Describe the baselines you are using for comparison. If it is a standard/common/well-established approach, you may reference existing work instead of providing extensive details.
* **Novelty:** If any part of your approach is original, explicitly highlight what is new and how it differs from prior work. Provide proper citations for models or techniques that are not yours.

## Experiments


## Remaining tasks


