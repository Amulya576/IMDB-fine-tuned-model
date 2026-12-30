# Hugging Face NLP & Transformer Practicals

## Project Overview

This project is a hands-on practice notebook exploring **Natural Language Processing (NLP), Hugging Face Transformers, tokenization, sentiment analysis, text generation, model fine-tuning, and research paper summarization**.

The notebook demonstrates how pretrained Transformer models can be used for different NLP tasks through Hugging Face pipelines and how BERT can be fine-tuned for text classification using a custom training workflow.

## Objectives

- Understand different NLP tasks using Hugging Face.
- Perform sentiment analysis on individual and multiple text inputs.
- Explore pretrained Transformer models.
- Understand tokenization, encoding, and decoding.
- Fine-tune BERT on the IMDB movie review dataset.
- Evaluate and save a trained classification model.
- Retrieve AI research papers from arXiv.
- Generate summaries of research paper abstracts using BART.

## Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- Hugging Face Datasets
- PyTorch
- Pandas
- arXiv Python Library

## Practicals Covered

### 1. Hugging Face NLP Pipelines

Exploration of common NLP tasks:

- Text Classification
- Sentiment Analysis
- Token Classification
- Named Entity Recognition
- Question Answering
- Text Generation
- Summarization

### 2. Sentiment Analysis

Using pretrained Transformer models to classify text sentiment.

Examples include:
- Movie reviews
- Opinions about products
- General text and statements

Models explored:
- Default Hugging Face sentiment pipeline model
- `facebook/bart-large-mnli`
- `SamLowe/roberta-base-go_emotions`
- `nlptown/bert-base-multilingual-uncased-sentiment`

### 3. Batch Sentiment Analysis

Perform sentiment analysis on multiple text inputs simultaneously using Hugging Face pipelines.

### 4. Text Generation

Generate text from a user-provided prompt using:

`distilbert/distilgpt2`

### 5. Tokenization

Explore how text is converted into model-readable representations using pretrained tokenizers.

Topics covered:
- Tokenization
- Token IDs
- Encoding
- Decoding
- `bert-base-uncased`
- `bert-base-cased`
- Attention masks
- Token type IDs
- Padding and truncation

### 6. BERT Fine-Tuning on IMDB Dataset

Fine-tune a pretrained BERT model for binary sentiment classification using the IMDB movie review dataset.

**Dataset:** [Stanford IMDB Dataset on Hugging Face](https://huggingface.co/datasets/stanfordnlp/imdb)

Workflow:

1. Install required libraries.
2. Load the IMDB dataset.
3. Inspect dataset samples.
4. Tokenize movie reviews.
5. Configure training arguments.
6. Load pretrained BERT for sequence classification.
7. Train the model using Hugging Face Trainer.
8. Evaluate the fine-tuned model.
9. Save the trained model and tokenizer.

**Model:** `bert-base-uncased`

**Task:** Binary sentiment classification

**Labels:** Positive and Negative

### 7. arXiv Research Paper Retrieval

Retrieve AI and machine learning research papers from arXiv using Python.

Information extracted:
- Paper title
- Publication date
- Abstract
- Research categories

The retrieved paper information is organized into a Pandas DataFrame.

### 8. Research Paper Summarization

Generate summaries of research paper abstracts using the pretrained BART model.

**Model:** `facebook/bart-large-cnn`

Workflow:

1. Load the pretrained BART tokenizer.
2. Load the sequence-to-sequence summarization model.
3. Retrieve a research abstract.
4. Tokenize the abstract.
5. Generate a summary using beam search.
6. Decode the generated tokens into readable text.
7. Compare the original abstract with the generated summary.

## Learning Outcomes

- Gained practical experience with Hugging Face Transformers.
- Understood how pretrained NLP models perform different tasks.
- Learned text tokenization and Transformer input preparation.
- Practiced batch inference using pretrained pipelines.
- Fine-tuned BERT for sentiment classification.
- Learned model training and evaluation using Trainer.
- Retrieved research papers programmatically using arXiv.
- Applied pretrained sequence-to-sequence models for text summarization.

## Author

**Amulya Bhogyam**

Computer Science Student | NLP & Generative AI Learner

---

*This notebook was developed as part of hands-on learning and experimentation with Hugging Face NLP tasks and Transformer models.*
