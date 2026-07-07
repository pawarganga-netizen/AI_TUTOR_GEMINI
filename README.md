# AI Tutor using Google Gemini

## Features
- Interactive AI Tutor
- Subject & difficulty selection
- Practical examples
- Quiz generation
- Markdown lesson download

## Setup

python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

Rename .env.example to .env

GOOGLE_API_KEY=YOUR_API_KEY

Run:
streamlit run app.py
# 🎓 AI Tutor using Google Gemini

An AI-powered Tutor application built with **Streamlit**, **LangChain**, and **Google Gemini API**. The application provides personalized learning support by answering user questions based on the selected subject, topic, and difficulty level.

## 🚀 Features

- 🤖 AI-powered tutoring using Google Gemini
- 📚 Subject and topic-based learning
- 🎯 Adjustable difficulty levels
- 💬 Interactive question-answer interface
- ⚡ Fast and user-friendly Streamlit web app
- 🔒 Secure API key management using `.env`

## 🛠️ Tech Stack

- Python
- Streamlit
- LangChain
- Google Gemini API
- Python Dotenv

## 📂 Project Structure

```
AI_Tutor_Gemini_Lab3/
│── app.py
│── tutor.py
│── prompt.py
│── requirements.txt
│── .env.example
│── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/AI_Tutor_Gemini_Lab3.git
cd AI_Tutor_Gemini_Lab3
```

### 2. Create a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Key

Create a `.env` file in the project root and add your Google Gemini API key.

```env
GOOGLE_API_KEY=YOUR_API_KEY
```

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open in your browser at:

```
http://localhost:8501
```

## 📸 Application Workflow

1. Select a subject.
2. Enter the topic.
3. Choose the difficulty level.
4. Ask your question.
5. Receive an AI-generated explanation powered by Google Gemini.

## 📦 Requirements

Install all required packages using:

```bash
pip install -r requirements.txt
```

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repository, improve the project, and submit a pull request.

## 📄 License

This project is intended for educational and learning purposes.

---

⭐ If you found this project helpful, consider giving it a star on GitHub!
