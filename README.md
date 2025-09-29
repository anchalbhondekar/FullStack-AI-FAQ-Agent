***FullStack-AI-FAQ-Agent***

# 🤖 Full-Stack Voice-Enabled Q&A Chatbot

## Project Overview

This is a complete, full-stack application for a conversational AI chatbot that handles text and voice queries. It's designed to take a simple Q&A knowledge base (like a company's FAQ list) and turn it into an interactive, speaking customer service agent accessible via a web browser.

The project demonstrates proficiency in Python for AI/NLP, web server creation with Flask, and modern front-end integration for audio I/O.

## 🌟 Key Features

* **🎙️ Bidirectional Voice I/O:** Accepts user questions via **microphone input** and provides instant, **spoken responses** (Text-to-Speech).
* **🧠 Semantic Understanding:** Utilizes **TF-IDF** and **Cosine Similarity** to match user intent accurately, even with varied phrasing, against the knowledge base (`data.csv`).
* **🌐 Full-Stack Web App:** Hosted on a lightweight **Flask** server with a responsive HTML/CSS/JS frontend.
* **🗂️ Named Entity Recognition (NER):** Integration with **SpaCy** allows the bot to identify key entities (like dates, locations, or names) for future feature development (e.g., booking or scheduling).

## 💻 Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend Framework** | `Python`, `Flask` | Application routing, handling API calls (`/voice_chat`, `/speak`), and orchestration of AI components. |
| **NLP/Machine Learning** | `scikit-learn` | Used for `TfidfVectorizer` and `cosine_similarity` to power the semantic Q&A matching. |
| **NLP Processing** | `SpaCy` (`en_core_web_sm`) | Named Entity Recognition (NER) and advanced text tokenization. |
| **Voice-to-Text (STT)** | `SpeechRecognition` | Transcribes the user's audio input into text for processing. |
| **Text-to-Voice (TTS)** | `pyttsx3` | Converts the bot's text response back into clear, synthetic speech. |
| **Data Handling** | `pandas` | Efficiently loads and preprocesses the Q&A dataset (`data.csv`). |
| **Frontend** | `HTML`, `CSS`, `JavaScript` | Provides the user interface, including the voice recording logic via the **Web Audio API**. |

## 🚀 Installation and Setup

### Prerequisites

* Python 3.x
* Pip (Python package installer)

### Step-by-Step Guide

1.  **Clone the Repository:**
    ```bash
    git clone [Your Repository URL Here]
    cd [repository-name]
    ```

2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    # Note: You may need to create a requirements.txt file with: 
    # flask pandas scikit-learn spacy pyttsx3 SpeechRecognition
    ```
    *Ensure you also download the necessary SpaCy model:*
    ```bash
    python -m spacy download en_core_web_sm
    ```

3.  **Run the Flask Application:**
    ```bash
    python app.py
    ```

4.  **Access the Chatbot:**
    Open your web browser and navigate to `http://127.0.0.1:5000/`.

## 🛠️ Usage

1.  **Text Chat:** Type a question (e.g., "What is your return policy?") into the input box and press Enter.
2.  **Voice Chat:** Click the **"🎤 Voice Input"** button, speak your question clearly, and click the button again to stop recording and send the query. The bot will respond both on-screen and audibly.

## 📄 File Structure

| File | Description |
| :--- | :--- |
| `app.py` | The main Flask application, containing all routing, voice I/O logic, and NLP functions. |
| `chatbot.ipynb` | Jupyter Notebook containing the initial development and core NLP logic (preprocessing, TF-IDF). |
| `data.csv` | The Q&A knowledge base used to train and power the chatbot's responses. |
| `index.html` | The frontend template for the web chat interface. |
| `style.css` | Stylesheet for the web application's modern look and feel. |
| `README.md` | This file. |
