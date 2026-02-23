# Natural Language Processing – Simple Text Preprocessing & Analysis  
**Alice's Adventures in Wonderland** by Lewis Carroll

## Overview

This project demonstrates foundational NLP techniques by applying standard text preprocessing and basic statistical analysis to the full public-domain text of *Alice's Adventures in Wonderland* (1865) by Lewis Carroll.

The workflow transforms raw plain text into clean, tokenized data and frequency-based representations suitable for downstream NLP tasks (frequency analysis, keyword extraction, topic modeling, vectorization, etc.), while extracting key corpus statistics and linguistic insights.

## Project Structure
alice-nlp-analysis/
├── README.md                  # This file
├── alice_analysis.ipynb       # Main Jupyter notebook with all steps & results
├── requirements.txt           # Python dependencies
└── data/                      # (optional – if you save local copies)
└── alice_in_wonderland.txt
text## Requirements

- Python 3.8+
- Jupyter Notebook / JupyterLab
- Libraries:
  - `nltk`
  - `matplotlib` (for visualizations, if included)
  - `collections` (built-in)

## Installation

1. **Clone the Repository**

   ```bash
   git clone https://github.com/<your-username>/alice-nlp-analysis.git
   cd alice-nlp-analysis

Create & Activate Virtual Environment (recommended)Bashpython -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate
Install DependenciesBashpip install nltk matplotlib
Download required NLTK data (run once in Python / Jupyter)Pythonimport nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')

Dataset

Title: Alice's Adventures in Wonderland
Author: Lewis Carroll
Year: 1865
Source: Public domain full text
URL:
https://raw.githubusercontent.com/Explore-AI/Public-Data/master/Data/classification_sprint/alice_in_wonderland.txt
Format: Plain text (.txt)
Encoding: ISO-8859-1
Approximate size: ~28,000–30,000 tokens (after cleaning)

Key Results & Insights

Unique words (case-sensitive, stop words removed): 2,749
3rd most frequent word: little (reflects central theme of size, wonder & transformation)
Words appearing exactly 8 times: 49 (mid-frequency band with secondary characters, objects & motifs)

Running the Notebook

Open alice_analysis.ipynb in Jupyter
Run cells sequentially
Explore preprocessing steps, frequency analysis, and interpretations

Next Steps & Extensions

Apply stemming or lemmatization → compare vocabulary impact
Visualize Zipf’s law (rank–frequency plot)
Experiment with TF-IDF or word clouds
Analyze per-chapter differences or sentiment trends

Resources

NLTK Documentation
Project Gutenberg – Alice
Explore-AI Public Data (text source)
