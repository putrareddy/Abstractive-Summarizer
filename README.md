# Abstractive Text Summarization with Question-Answer-Based Verification

![image](https://github.com/putrareddy/Abstractive-Summarizer/assets/63699729/cee9f25f-c13e-42fd-bf1b-d1bbfc160697)

An end-to-end Natural Language Processing project combining transformer-based abstractive summarization, automated question generation, extractive question answering and named-entity analysis to identify and address potential factual inconsistencies in generated summaries.

**L&T Techgium Hackathon 2021 | Top 100 Finalist among 3,500+ Teams**

## Overview

Abstractive text summarization aims to generate concise representations of lengthy documents while preserving their essential information. Although transformer-based models can produce fluent summaries, they may introduce information that is inconsistent with or unsupported by the original source.

This project explores a question-answer-based verification approach to examine the factual consistency of generated summaries.

The system initially generates an abstractive summary using BART. It then generates questions from individual summary sentences using ProphetNet. A BERT-based extractive question-answering model answers these questions using both the original article and the generated summary. The extracted answers are compared to identify potential inconsistencies and support conditional corrections.

Additionally, Named Entity Recognition (NER) is used to examine entity overlap between the source article and the generated summary.

The project was independently designed and implemented as an end-to-end NLP proof of concept.

## Objectives

- Generate concise and readable abstractive summaries from lengthy articles.
- Identify potential factual inconsistencies in generated summaries.
- Generate questions automatically from summary sentences.
- Compare answers extracted from source documents and generated summaries.
- Analyse named-entity consistency between original articles and summaries.
- Explore question-answer-based verification as an additional mechanism for improving summary reliability.

## System Architecture

The project implements a multi-stage transformer-based NLP pipeline.

```text
                  Input Article
                       |
                       v
           BART Abstractive Summarization
                       |
                       v
                Initial Summary
                       |
                       v
               Sentence Segmentation
                       |
                       v
          ProphetNet Question Generation
                       |
                       v
               Generated Questions
                       |
              +--------+--------+
              |                 |
              v                 v
        Original Article   Initial Summary
              |                 |
              v                 v
        BERT Extractive    BERT Extractive
        Question Answering Question Answering
              |                 |
              v                 v
         Source Answers    Summary Answers
              |                 |
              +--------+--------+
                       |
                       v
             Answer Comparison
                       |
                       v
          Conditional Answer Replacement
                       |
                       v
                 Refined Summary
                       |
                       v
             Named Entity Recognition
                       |
                       v
             Entity Overlap Analysis
```

## Models and Methodology

### 1. BART – Abstractive Text Summarization

**Pretrained Model:** `facebook/bart-large-cnn`

BART is used to generate the initial abstractive summary from the input article.

The implementation uses:

- Pretrained BART encoder-decoder architecture.
- Hugging Face Transformers for model loading and inference.
- Beam search with five beams.
- Maximum generated sequence length of 100 tokens.
- Repetition penalty and no-repeat n-gram constraints to control repetitive generation.

### 2. ProphetNet – Automatic Question Generation

**Pretrained Model:** `microsoft/prophetnet-large-uncased-squad-qg`

ProphetNet is used to generate questions from individual sentences in the generated summary.

The generated questions provide a basis for examining whether the information expressed in the summary is consistent with the original article.

### 3. BERT – Extractive Question Answering

**Pretrained Model:** `bert-large-uncased-whole-word-masking-finetuned-squad`

BERT-based extractive question answering is applied to two contexts:

- The original source article.
- The generated summary.

For each generated question, the system extracts answers from both contexts and compares them.

Differences between the extracted answers are used to identify potentially inconsistent information. Conditional answer replacement is then applied as part of the summary refinement process.

### 4. Named Entity Recognition

**Library:** spaCy  
**Model:** `en_core_web_sm`

Named Entity Recognition is used to identify entities in the source article and generated summary.

The implementation calculates entity overlap to examine whether entities appearing in the summary are also represented in the original article.

This provides an additional exploratory measure of entity-level consistency.

## Datasets

The implementation uses two publicly available datasets:

| Dataset | Description |
|---|---|
| CNN/DailyMail 3.0.0 | News articles paired with human-written highlights |
| XSum | News articles paired with concise human-written summaries |

The notebook loads the training splits and processes the first 10 samples from each dataset.

Reference summaries are available within the datasets for qualitative comparison with generated summaries.

## Implementation Workflow

1. Load pretrained transformer models and their tokenizers.
2. Load the CNN/DailyMail and XSum datasets.
3. Generate initial abstractive summaries using BART.
4. Segment generated summaries into individual sentences.
5. Generate questions from summary sentences using ProphetNet.
6. Extract answers from the original articles using BERT.
7. Extract answers from the generated summaries using the same BERT model.
8. Compare extracted answers to identify potential inconsistencies.
9. Apply conditional answer replacement to refine the generated summaries.
10. Perform named-entity recognition on the source articles and refined summaries.
11. Calculate entity overlap and inspect the resulting summaries.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch, TensorFlow |
| Transformer Models | BART, BERT, ProphetNet |
| NLP Framework | Hugging Face Transformers |
| Datasets | Hugging Face Datasets, CNN/DailyMail, XSum |
| NLP Processing | NLTK, spaCy |
| Data Processing | Pandas |
| Development Environment | Jupyter Notebook, Google Colab |

## Repository Structure

```text
Abstractive-Summarizer/
│
├── Abstractive_Summarizer!!.ipynb
└── README.md
```

## Getting Started

### Prerequisites

- Python environment compatible with the notebook dependencies.
- Jupyter Notebook or Google Colab.
- Internet connectivity for downloading pretrained models and datasets.
- Sufficient system memory to load the transformer models.

### Running the Project

**1. Clone the repository**

```bash
git clone https://github.com/putrareddy/Abstractive-Summarizer.git
cd Abstractive-Summarizer
```

**2. Open the Jupyter Notebook**

```bash
jupyter notebook "Abstractive_Summarizer!!.ipynb"
```

Alternatively, upload the notebook to Google Colab.

**3. Execute the notebook**

Run the notebook cells sequentially to:

- Load the pretrained models.
- Load and process the datasets.
- Generate abstractive summaries.
- Generate verification questions.
- Extract and compare answers.
- Perform named-entity analysis.
- Inspect the refined summaries.

**Note:** The notebook reflects the original development environment. Depending on the installed library versions, some dependencies or pretrained model interfaces may require compatibility adjustments.

## Evaluation and Limitations

The implementation includes an exploratory entity-overlap calculation and qualitative inspection of generated summaries and extracted answers.

The current experiment processes 10 samples from each dataset. The entity-overlap calculation provides an indication of entity consistency but does not independently establish factual correctness.

The question-answer comparison mechanism is also heuristic. Differences in extracted answers can indicate potential inconsistencies, but they do not necessarily establish that a generated statement is factually incorrect.

Further evaluation would benefit from:

- Larger evaluation samples.
- ROUGE and BERTScore for summarization quality.
- Dedicated factual consistency benchmarks.
- Comparison against summaries generated without the verification stage.
- More robust entity alignment and answer-matching strategies.

## Future Enhancements

- Expand evaluation across larger portions of CNN/DailyMail and XSum.
- Integrate established summarization and factuality evaluation metrics.
- Improve answer alignment and entity-resolution mechanisms.
- Explore more robust factual consistency verification techniques.
- Evaluate the impact of verification and correction on summary quality.
- Investigate alternative transformer architectures for summarization and question generation.

## Acknowledgements

This project was independently developed for the **L&T Techgium Hackathon 2021**, where it achieved Top 100 finalist recognition among more than 3,500 participating teams.

The implementation uses pretrained transformer models and publicly available datasets from the Hugging Face ecosystem.

---

**Author:** Sabbella Sai Surya Putra Reddy

**GitHub:** https://github.com/putrareddy
