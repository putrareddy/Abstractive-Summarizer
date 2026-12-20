# Abstractive Text Summarization with Question-Answer-Based Verification

![image](https://github.com/putrareddy/Abstractive-Summarizer/assets/63699729/cee9f25f-c13e-42fd-bf1b-d1bbfc160697)

An end-to-end NLP project that combines abstractive text summarization with question-answer-based consistency checks to identify and refine potential factual inconsistencies in generated summaries.

## Overview

Abstractive summarization generates concise summaries by understanding and reconstructing the meaning of source text rather than simply extracting existing sentences. However, generated summaries can omit important information or introduce details that are not adequately supported by the original document.

This project explores a multi-stage approach that combines pre-trained transformer models for summarization, question generation, and question answering. The generated summary is examined against the original article, and answer comparisons are used as a heuristic to identify potential inconsistencies.

The system was independently designed and implemented as an end-to-end proof of concept.

## Objectives

- Generate abstractive summaries from long-form articles.
- Use question generation to derive questions from generated summaries.
- Compare answers obtained from the original article and the generated summary.
- Explore answer-based refinement of potentially inconsistent summary content.
- Examine named-entity overlap as an additional exploratory consistency signal.

## System Architecture

```text
                 Input Article
                       |
                       v
              BART Summarization
                       |
                       v
                Generated Summary
                       |
                       v
             Sentence-level Processing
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
       Original Article   Generated Summary
              |                 |
              v                 v
        BERT Question      BERT Question
           Answering          Answering
              |                 |
              +--------+--------+
                       |
                       v
                Answer Comparison
                       |
                       v
             Conditional Refinement
                       |
                       v
               Refined Summary
                       |
                       v
           Named-Entity Overlap Analysis
```

## Models and Approach

The implementation uses three pre-trained transformer models, each serving a distinct role.

| Model | Pre-trained checkpoint | Purpose |
|---|---|---|
| BART | `facebook/bart-large-cnn` | Generates abstractive summaries from input articles. |
| ProphetNet | `microsoft/prophetnet-large-uncased-squad-qg` | Generates questions from sentences in the summary. |
| BERT | `bert-large-uncased-whole-word-masking-finetuned-squad` | Extracts answers from the original article and generated summary. |

### 1. Abstractive Summarization

The input article is passed through the BART model to generate a concise abstractive summary.

### 2. Question Generation

The generated summary is processed sentence by sentence. ProphetNet generates questions based on the information expressed in those sentences.

### 3. Question Answering and Comparison

Each generated question is evaluated against two contexts:

- The original source article.
- The generated summary.

BERT extracts an answer from each context. The extracted answers are then compared to identify potential discrepancies.

### 4. Conditional Summary Refinement

The implementation uses answer comparisons to conditionally refine summary content when discrepancies are identified. This is a heuristic refinement approach; it does not guarantee factual correctness.

### 5. Named-Entity Analysis

The project also uses spaCy's `en_core_web_sm` model to identify named entities in the source article and generated summary.

Entity overlap is calculated as an additional exploratory signal for examining whether important entities are retained during summarization. Entity overlap alone is not a measure of factual accuracy.

## Datasets

The experiments use samples from:

- **CNN/DailyMail 3.0.0** – news articles paired with human-written summaries.
- **XSum** – news articles paired with concise, abstractive summaries.

The notebook loads the datasets and processes the first 10 samples from each dataset as an initial proof-of-concept experiment.

## Technology Stack

- **Programming Language:** Python
- **Deep Learning Frameworks:** PyTorch, TensorFlow
- **NLP and Transformer Models:** Hugging Face Transformers
- **Datasets:** Hugging Face Datasets
- **Text Processing:** NLTK, spaCy
- **Data Handling:** Pandas
- **Development Environment:** Jupyter Notebook / Google Colab

## Implementation Workflow

1. Load the CNN/DailyMail and XSum datasets.
2. Preprocess and select article samples.
3. Generate summaries using BART.
4. Generate questions from summary sentences using ProphetNet.
5. Run question-answering inference using BERT against both source and summary contexts.
6. Compare extracted answers and apply the implemented conditional refinement logic.
7. Perform named-entity extraction and overlap analysis.
8. Examine the generated and refined summaries.

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/putrareddy/Abstractive-Summarizer.git
cd Abstractive-Summarizer
```

### Set Up the Environment

Create and activate a Python virtual environment:

```bash
python -m venv venv
```

On macOS/Linux:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

Install the required libraries:

```bash
pip install torch tensorflow transformers datasets nltk spacy pandas
```

Download the spaCy English model:

```bash
python -m spacy download en_core_web_sm
```

### Run the Project

Open the Jupyter notebook included in the repository:

```bash
jupyter notebook
```

Run the notebook cells sequentially to load the datasets, generate summaries, perform question-answer comparisons, and examine the resulting outputs.

The pre-trained transformer checkpoints are downloaded through the Hugging Face Transformers library when required.

## Evaluation and Limitations

This implementation is an exploratory proof of concept rather than a benchmarked factuality-detection system.

The experiments demonstrate how summarization, question generation, question answering, and named-entity analysis can be combined in a single pipeline.

The current implementation has several limitations:

- Experiments are limited to the first 10 samples from each dataset.
- Answer matching is a heuristic and may not capture semantic equivalence or contextual differences.
- Question-answering models can produce incorrect or incomplete answers.
- Named-entity overlap does not establish whether a statement is factually supported.
- No formal benchmark results using ROUGE, BERTScore, or established factual-consistency metrics are reported.

These limitations leave scope for more systematic evaluation and improvement.

## Potential Future Improvements

- Evaluate summarization quality using ROUGE and BERTScore.
- Incorporate established factual-consistency evaluation methods.
- Improve semantic answer comparison beyond direct answer matching.
- Expand experiments to larger dataset samples.
- Investigate more robust methods for identifying and correcting unsupported claims.
- Compare different summarization and question-generation models.

## Author

**Sabbella Sai Surya Putra Reddy**

- GitHub: [putrareddy](https://github.com/putrareddy)
- Project Repository: [Abstractive-Summarizer](https://github.com/putrareddy/Abstractive-Summarizer)
- LinkedIn: [Profile](https://www.linkedin.com/in/putra-reddy/)

---

*An independent NLP proof of concept exploring the integration of transformer-based summarization, question generation, and question answering for summary consistency analysis.*
