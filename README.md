# 🤖 FAQ Chatbot

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/NLP-TF--IDF-FF6F00?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="License">
</p>

<p align="center">
  <b>An NLP-based FAQ chatbot that matches user queries to relevant answers using text similarity techniques.</b><br>
  <sub>Built with Python, Flask, and scikit-learn. Interactive dark-themed web UI.</sub>
</p>

---

## ✨ Features

- Interactive chatbot interface with dark-themed modern UI
- NLP-based query processing using TF-IDF vectorization
- Cosine similarity matching against predefined FAQ database
- Automated response generation from structured JSON knowledge base
- Real-time query processing and response display

## 🛠️ Tech Stack

| Component | Technology |
|:----------|:-----------|
| **Backend** | Python, Flask |
| **NLP** | scikit-learn (TF-IDF, cosine similarity) |
| **Data** | JSON (structured FAQ database) |
| **Frontend** | HTML5, CSS3, JavaScript |

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/prafullmayanksingh/codealpha_chatbot
cd codealpha_chatbot
```

### 2. Create virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

### 5. Open in browser

Visit: `http://127.0.0.1:5000`

## 🧠 How It Works

```
User Query → TF-IDF Vectorization → Cosine Similarity → Best Match → Response
                                        ↓
                              FAQ Database (JSON)
```

1. User enters a question in the chat interface
2. Input is vectorized using TF-IDF (Term Frequency-Inverse Document Frequency)
3. Query vector is compared against all FAQ question vectors using cosine similarity
4. The highest-scoring match is returned as the answer
5. Response is displayed in the chat interface

## 📂 Project Structure

```
CodeAlpha_FAQs-Chatbot/
├── app.py               # Flask application and NLP logic
├── faqs.json            # Structured FAQ knowledge base
├── requirements.txt     # Python dependencies
├── templates/
│   └── index.html       # Chat interface template
├── static/
│   └── style.css        # Dark-themed styling
└── README.md
```

## 🎯 Project Objective

Build an intelligent FAQ chatbot that demonstrates NLP text similarity, TF-IDF vectorization, and web application development with Flask.

## 👨‍💻 Internship

This project was developed as part of the **Artificial Intelligence Internship at CodeAlpha**.

---

<p align="center">
  <sub>Built by <a href="https://github.com/prafullmayanksingh">Prafull Mayank Singh</a> · B.Tech CSE (AI/ML)</sub>
</p>
