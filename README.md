# Edward Obeng-Botah

## Data & AI | Machine Learning | Generative AI

This portfolio highlights two end-to-end projects covering **Machine Learning** and **Generative AI / Retrieval-Augmented Generation (RAG)**.

---

## Featured Projects

### 1. Bank Marketing Prediction

**Python | SQL | BigQuery | scikit-learn | pandas | Machine Learning | Git**

An end-to-end machine learning project exploring whether customer and campaign characteristics can be used to predict subscription to a bank term deposit.

The project covers the complete workflow from data preparation and exploratory analysis through to model training, evaluation and interpretation.

#### What I built

- Prepared and analysed banking marketing data using **SQL, BigQuery and Python**.
- Performed exploratory data analysis to understand customer, campaign and target-variable characteristics.
- Created a **leakage-safe modelling dataset**, separating information available at prediction time from information that could artificially inflate model performance.
- Built a reproducible preprocessing and modelling pipeline using **scikit-learn**.
- Developed and evaluated classification models, including **Logistic Regression**.
- Explored hyperparameter tuning, including the regularisation parameter **C** and class weighting.
- Assessed model performance using appropriate classification metrics rather than relying solely on accuracy.
- Used model outputs to understand which characteristics were associated with customer subscription behaviour.
- Used **Git and GitHub** for version control and project documentation.

#### Key concepts demonstrated

`Python` `SQL` `BigQuery` `pandas` `scikit-learn` `Machine Learning` `Classification` `Feature Engineering` `Model Evaluation` `Cross-Validation` `Data Leakage` `Git`

#### What I learned

This project strengthened my understanding of the complete machine-learning lifecycle and, importantly, the decisions surrounding the model itself.

Rather than treating modelling as simply fitting an algorithm, I considered:

- data quality
- target definition
- data leakage
- preprocessing
- class imbalance
- model selection
- hyperparameter tuning
- evaluation metrics
- generalisation
- business interpretation

This reinforced that a technically sophisticated model is not automatically the best solution. Model choice and evaluation need to reflect the underlying problem and the decision the model is intended to support.

[View the Bank Marketing Prediction repository]
https://github.com/edwardobengbotah/bank-marketing-ml.git

---

### 2. Banking Policy / Knowledge Assistant

**Python | Generative AI | RAG | Sentence Transformers | Ollama | Streamlit | NumPy | Git**

A Retrieval-Augmented Generation (RAG) prototype designed to answer natural-language questions against a controlled collection of synthetic banking-policy documents.

Rather than relying on an LLM's general knowledge, the application retrieves relevant policy evidence before generating an answer, allowing responses to remain grounded in the supplied documents.

#### Architecture

```text
Banking Policy PDFs
        |
        v
   Text Extraction
        |
        v
   Text Cleaning
        |
        v
      Chunking
        |
        v
Semantic Embeddings
        |
        v
   Vector Search
        |
        v
Relevant Policy Evidence
        |
        v
       LLM
        |
        v
Grounded Answer + Sources
```

#### What I built

- Created a Python ingestion pipeline for **unstructured PDF policy documents**.
- Extracted policy text while retaining document and page-level metadata for traceability.
- Split documents into overlapping chunks to create searchable units of information.
- Generated semantic embeddings using **Sentence Transformers**.
- Implemented vector similarity search to retrieve policy passages based on semantic meaning rather than exact keyword matching.
- Integrated a locally hosted **Large Language Model through Ollama**.
- Developed the user interface using **Streamlit**.
- Engineered prompts instructing the LLM to answer using only retrieved policy evidence.
- Returned the underlying source documents and page information alongside generated responses.
- Used **Git and GitHub** for version control, documentation and reproducibility.

#### Responsible AI and grounding

A key focus of the project was understanding how a GenAI application should behave when reliable evidence is unavailable.

I incorporated controls including:

- **evidence grounding** to restrict answers to retrieved policy information
- **source traceability** so users can inspect the evidence behind an answer
- **similarity-based abstention** when retrieval evidence is insufficient
- **low-temperature generation** to reduce unnecessary variation in factual responses
- **human verification** against the original source documents
- use of **synthetic policy data** rather than confidential banking information
- testing of unsupported and misleading questions to assess hallucination and refusal behaviour

#### Evaluation

The RAG pipeline is evaluated using a structured test set containing:

- direct factual questions
- paraphrased questions
- multi-part questions
- deliberately unanswerable questions
- misleading or adversarial questions

Evaluation considers:

- **Retrieval Hit Rate:** Does the correct supporting evidence appear in the top retrieved results?
- **Grounded Answer Rate:** Are material statements in the generated response supported by retrieved evidence?
- **Citation Accuracy:** Does the cited policy passage genuinely support the associated statement?
- **Abstention Accuracy:** Does the application correctly refuse questions that cannot be answered from the supplied documents?
- **Response Time:** How does local model inference perform under CPU and hardware constraints?

#### Key concepts demonstrated

`Python` `Generative AI` `RAG` `LLMs` `Sentence Transformers` `Embeddings` `Semantic Search` `Vector Similarity` `NLP` `Unstructured Data` `Prompt Engineering` `Streamlit` `Responsible AI` `Evaluation` `Git`

#### What I learned

The project demonstrated that the quality of a RAG application depends on considerably more than the LLM itself.

Important design decisions include:

- document quality
- text extraction
- chunk size
- chunk overlap
- embedding selection
- retrieval depth (`top-k`)
- similarity thresholds
- prompt design
- model selection
- latency
- grounding
- evaluation
- appropriate refusal behaviour

It reinforced the importance of evaluating **retrieval and generation separately**. An incorrect answer may result from retrieving the wrong evidence or from the LLM incorrectly interpreting relevant evidence, and the two problems require different solutions.

[View the Banking Policy / Knowledge Assistant repository]
https://github.com/edwardobengbotah/bank-policy-knowledge-assistant-ml.git

---

## How the Projects Complement Each Other

| Bank Marketing Prediction | Banking Policy Assistant |
|---|---|
| Structured data | Unstructured data |
| Machine Learning | Generative AI |
| Classification | Retrieval-Augmented Generation |
| SQL and BigQuery | PDF text processing |
| Feature engineering | Chunking |
| Model training | Semantic embeddings |
| Model evaluation | Retrieval evaluation |
| scikit-learn | Sentence Transformers |
| Predictive modelling | LLM-based question answering |
| Model generalisation | Grounding and hallucination control |

Together, these projects have allowed me to develop practical experience across the broader Data & AI lifecycle:

```text
              DATA & AI
                  |
        +---------+---------+
        |                   |
        v                   v
 Machine Learning      Generative AI
        |                   |
 Structured Data      Unstructured Data
        |                   |
 SQL / BigQuery       Document Processing
        |                   |
    Features             Embeddings
        |                   |
   Modelling         Semantic Retrieval
        |                   |
  Evaluation               LLM
        |                   |
 Interpretation       Grounded Answers
        +---------+---------+
                  |
                  v
       Responsible, evidence-based
              Data & AI
```

---

[GitHub Profile]
https://github.com/edwardobengbotah
