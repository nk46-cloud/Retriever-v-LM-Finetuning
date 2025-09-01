# Dynamic RADIT: Retrieval-Augmented Dual Instruction Tuning

## Project Overview
This project explores the effectiveness of combining retrieval-augmented generation (RAG) with instruction tuning for language models. The goal is to improve model performance by dynamically incorporating relevant information during both training and inference.

## Key Components

### 1. Retriever Finetuning
- Custom retriever model training for improved context selection
- Focus on semantic similarity and relevance scoring
- Implementation in `Retriever-Finetuning.ipynb`

### 2. Language Model Finetuning
- Instruction tuning with retrieved contexts
- Dynamic integration of retrieved information
- Implementation in `Language-Model-Finetuning.ipynb`

## Project Structure
```
.
├── Retriever-Finetuning.ipynb     # Retriever model training notebook
├── Language-Model-Finetuning.ipynb # Language model finetuning notebook
└── README.md                      # Project documentation
```

## Getting Started
1. Review the notebooks to understand the implementation details
2. Execute the Retriever-Finetuning notebook first
3. Proceed with Language-Model-Finetuning after retriever training

## Methodology
The project implements a dual instruction tuning approach:
1. First phase focuses on retriever optimization
2. Second phase integrates the improved retriever with language model finetuning
3. Both components are trained using instruction-based datasets

## Expected Outcomes
- Improved context selection accuracy
- Better response generation quality
- More reliable information incorporation
- Enhanced overall model performance 