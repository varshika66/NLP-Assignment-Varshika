# 📘 NLP Text Processing & NER Assignment

---

## 📝 Project Overview 

This repository contains solutions for two NLP coding tasks using Python:

1. **Text Preprocessing with NLTK**
   - Tokenization  
   - Stopword removal  
   - Lemmatization (no stemming)  
   - Keeping only **verbs and nouns** using POS tags  

2. **Named Entity Recognition (NER) & Pronoun Ambiguity Warning**
   - Extracting named entities from a sentence using an NLP model  
   - Detecting possible pronoun ambiguity based on the presence of *“he”*, *“she”*, or *“they”*  

These tasks demonstrate core NLP skills: preprocessing pipeline construction, basic linguistic analysis, and using modern NLP libraries for NER and simple ambiguity detection.

---

---

▶️ How to Run Both Scripts
1. Install Dependencies

In your project folder, create a requirements.txt like:

NLTK
spaCy


Then install:

pip install -r requirements.txt

2. Download spaCy Model (Optional if script already does it)

You can do this manually:

python -m spacy download en_core_web_sm

3. Run Task 1 Script
python nlp.py

4. Run Task 2 Script
python token.py

---
📚 Summary & Learning Outcomes

From these two tasks, we learn how to:

Build a basic text preprocessing pipeline (tokenization, stopword removal, lemmatization, POS-based filtering).

Use NLTK for classical NLP preprocessing.

Use spaCy for modern Named Entity Recognition (NER).

Implement a simple pronoun ambiguity warning based on pronoun presence.

These techniques are foundational building blocks for more advanced tasks like text classification, information extraction, question answering, and coreference resolution.

---

📂 **Project Structure**
| File/Folder                         | Description                        |
| ----------------------------------- | ---------------------------------- |
| `nlp.py`   | Code for tokenization, stopword removal, lemmatization & POS-based filtering|
|  `token.py`| Code for NER and pronoun ambiguity warning using an NLP model|
| `requirements.txt`     | Python dependencies (NLTK, spaCy, etc.) |
| `README.md`            | Documentation for the assignment (this file) |

---

## 🧑‍🎓 Student Information
- **Name:** Varshika Indukuri  
- **Student ID:** 700776627  
- **Course / Section:** CS 5710 
---

📜 **License**
This project is created for academic purposes and submitted as part of coursework. Unauthorized use, distribution, or modification is prohibited without permission.