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

## Data preprocessing steps
> * Tokenization: Used the tokenizer provided by KoBERT to tokenize the input sentences.
> * Padding: Padded sentences to the maximum sequence length of 128 tokens.
> * Truncation: Truncated sentences longer than 128 tokens.
> * Special Tokens: Added special tokens such as [CLS] and [SEP] as required by the BERT model.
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
## Environments
Hardware
```Google Colab with NVIDIA T4 GPU```
***
Software
```requirements.txt```
```gluonnlp==0.8.0
numpy>=1.23.5
pandas==1.5.3
scikit_learn==1.2.1
tensorflow==2.15.0
tensorflow_intel==2.15.0
torch==1.12.1
tqdm==4.66.1
transformers==4.24.0
kobert-tokenizer @ git+https://github.com/SKTBrain/KoBERT.git@47a69af87928fc24e20f571fe10c3cc9dd9af9a3#subdirectory=kobert_hf
mxnet==1.5.0
sentencepiece==0.1.99
typing_extensions==4.0.1
packaging==23.2
huggingface-hub==0.19.4
six==1.16.0
filelock==3.13.1
requests==2.31.0
PyYAML==6.0.1
regex==2023.6.3
tokenizers==0.15.0
absl-py==1.4.0
astunparse==1.6.3
flatbuffers==23.5.26
gast==0.5.4
google-pasta==0.2.0
grpcio==1.59.3
h5py==3.9.0
keras==2.15.0
libclang==16.0.6
ml-dtypes==0.2.0
opt-einsum==3.3.0
tensorboard==2.15.0
tensorflow-estimator==2.15.0
tensorflow-io-gcs-filesystem==0.31.0
termcolor==2.3.0
wrapt==1.14.1
pytz==2023.3.post1
python-dateutil==2.8.2
openpyxl==3.1.2
scipy==1.11.4
joblib==1.3.2
threadpoolctl==3.2.0
```