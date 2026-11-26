# IMDb Movie Reviews — NLP Preprocessing & Text Embeddings

## Overview

This project applies a Natural Language Processing (NLP) pipeline to the IMDb Movie Reviews dataset, which contains 50,000 movie reviews labeled as either positive or negative.

The goal is to explore and preprocess the text data, apply different NLP techniques, and convert movie reviews into numerical representations using a Sentence Transformer model.

## Dataset

- **Dataset:** IMDb Dataset of 50K Movie Reviews
- **Source:** [Kaggle — IMDb Dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- **Original size:** 50,000 reviews
- **Columns:** `review`, `sentiment`
- **Labels:** Positive and Negative

### Files

The dataset and generated embeddings are available on Google Drive:

- [Download Text Embeddings](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

## Project Workflow

### 1. Data Loading & Exploration
- Loaded and inspected the dataset.
- Checked missing values and duplicate reviews.
- Explored sentiment distribution.
- Analyzed review length and word count.
- Created visualizations to understand the dataset.

### 2. Data Cleaning
- Converted text to lowercase.
- Decoded HTML entities and removed HTML tags.
- Removed URLs.
- Removed unnecessary punctuation and special characters.
- Normalized extra whitespace.
- Preserved negation words and the original review text.

### 3. NLP Preprocessing
- **Word Tokenization:** Split reviews into individual tokens.
- **Stopwords Removal:** Removed common English stopwords while preserving negation words.
- **Stemming:** Applied PorterStemmer.
- **Lemmatization:** Applied WordNetLemmatizer.
- Compared the results of different preprocessing techniques.

### 4. Text Embeddings
Used the Sentence Transformer model:

`sentence-transformers/all-MiniLM-L6-v2`

Each cleaned review was converted into a 384-dimensional embedding vector.

### 5. Cosine Similarity
Calculated cosine similarity between three selected review embeddings to explore their semantic similarity.

## Results

- Original dataset: 50,000 reviews.
- Reviews after duplicate removal: 49,582.
- Positive reviews: 25,000.
- Negative reviews: 25,000.
- Embedding dimensions: 384.
- Embeddings shape: `(49582, 384)`.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Sentence Transformers
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
IMDb-Sentiment-Analysis/
│
├── IMDb_NLP_Assignment.ipynb
├── README.md
```

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn nltk sentence-transformers scikit-learn
```

3. Download the IMDb dataset from the provided Google Drive or Kaggle link.
4. Place the CSV file in the notebook's working directory.
5. Open and run `IMDb_NLP_Assignment.ipynb`.

**Note:** The Sentence Transformer model may need to be downloaded the first time it is loaded.

## Acknowledgments

Dataset provided by Kaggle. The Sentence Transformer model is available through [Hugging Face](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2).
