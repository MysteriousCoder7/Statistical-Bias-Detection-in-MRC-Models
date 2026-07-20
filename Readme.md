# Statistical Bias Detection in Machine Reading Comprehension Models

An adversarial evaluation framework for analyzing statistical bias in Transformer-based Machine Reading Comprehension (MRC) models using semantic distractor ("magnet") attacks.

## Overview

This project investigates whether modern MRC models rely on statistical shortcuts instead of genuine language understanding by injecting carefully selected irrelevant answer options into multiple-choice questions.

The framework evaluates robustness on the DREAM dataset across seven Transformer architectures.

## Models

- RoBERTa-Large
- RoBERTa-Base
- BERT-Base
- ELECTRA-Base
- DeBERTa-v3-Small
- DistilBERT
- ALBERT-Base

## Methodology

- Fine-tune all models on the DREAM benchmark.
- Construct an irrelevant answer pool from unique training answers.
- Identify high-interference "magnet" options using adversarial screening.
- Categorize 19,500 answer options into 9 semantic categories using Llama-3.1.
- Perform category-guided adversarial attacks and evaluate model robustness.

## Evaluation Metrics

- Accuracy Drop
- Magnet Selection Rate
- Conditional Flip Rate

## Results

- Evaluated **7 Transformer models** ranging from **12M–355M parameters**
- Classified **19,500** answer options into **9 semantic categories**
- Observed up to:
  - **52.3% Accuracy Drop**
  - **96.8% Magnet Selection Rate**
  - **95.4% Conditional Flip Rate**

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Llama-3.1
- NumPy
- Pandas
- Matplotlib

## Repository Structure

```
.
├── deeplearning-proj.ipynb
├── README.md
└── figures/
```

## Citation

This project was developed as part of a Deep Learning course project on adversarial robustness in Machine Reading Comprehension.