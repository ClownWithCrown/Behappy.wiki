# **User emotion analysis model based on KoBERT**
## Introduction

This project implements a sentiment analysis model based on KoBERT (Korean Bidirectional Encoder Representations from Transformers). 
Sentiment analysis is a natural language processing task that involves extracting emotions from text data(sentences).

## Features
> *  Model: KoBERT (pre-trained and fine-tuned)  https://github.com/SKTBrain/KoBERT
> *  Programming Language: Python
> *  Libraries: Transformers(Hugging Face), PyTorch, mxnet,gluonnlp
> *  Dataset: 감정대화말뭉치(최종데이터)_training.xlsx  
> *  https://aihub.or.kr/aihubdata/data/view.do?currMenu=&topMenu=&dataSetSn=263&aihubDataSe=extrldata
> *  Performance: Provides key evaluation metrics such as accuracy(0.597)

## Model Training and Evaluation
> * Training Process: The model was fine-tuned on the 감정대화말뭉치(최종데이터)_training.xlsx dataset, which contains labeled sentences for various emotions. The training process involved splitting the dataset into training and validation sets, applying necessary preprocessing, and fine-tuning the KoBERT model using PyTorch.
> * Validation: The model's performance was validated using a separate validation set. Key metrics such as accuracy were computed to evaluate the model's effectiveness in sentiment analysis.
## Model Training Details
Hyperparameters
> 1. max_len = 64
> 1. batch_size = 64
> 1. warmup_ratio = 0.1
> 1. num_epochs = 7
> 1. max_grad_norm = 1
> 1. log_interval = 200
> 1. learning_rate =  5e-5
> 1. Optimizer: AdamW (with weight decay)
***




## Key Metrics
> * Accuracy=0.597
> * Other evaluation indicators including precision and recall could not be calculated.

***
