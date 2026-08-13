# 🤖 AI Chatbot Using Python

This project is a ChatGPT-style conversational AI chatbot developed using **Python and Streamlit**. It provides an interactive web-based interface where users can enter questions and receive AI-generated responses.

## 🚀 Features

* 💬 ChatGPT-style chat interface
* 🤖 AI-powered responses using OpenAI API
* 🐍 Developed with Python
* 🌐 Interactive web interface using Streamlit
* 💾 Maintains conversation history during the session
* 🔐 API key stored securely using environment variables
* ⚡ Simple and user-friendly interface

## 🛠️ Technologies Used

* Python
* Streamlit
* OpenAI API
* python-dotenv

## 📂 Project Structure

```text
AI-Chatbot/
│
├── app.py
├── .env
├── requirements.txt
└── README.md
```

## ▶️ How to Run

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the required packages.
4. Add your OpenAI API key to the `.env` file.
5. Run the Streamlit application.

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔐 Security

The OpenAI API key should **never be uploaded to GitHub**. Store it in a `.env` file and add `.env` to `.gitignore`.

## 🎯 Future Improvements

* User login and registration
* MySQL database integration
* Permanent chat history
* New Chat functionality
* PDF/document upload
* Question answering from uploaded documents
* Voice input and output
* Dark mode
* Improved ChatGPT-style UI

## 👩‍💻 Author

**Smrutimayee Mishra**

This project was developed as a Python/AI learning project to understand conversational AI, API integration, and web application development using Streamlit.
Technologies Use
Python

Streamlit

OpenAI API

python-dotenv

How It Works


The user enters a question in the chat input. The application sends the message to the OpenAI API, receives the generated response, and displays it in the chatbot interface. Previous messages are maintained during the session to provide a continuous conversation experience

Future Enhancements

Future versions can include user login and registration, MySQL database integration, permanent chat history, PDF and document upload, voice input, text-to-speech, dark mode, multiple chat sessions, and document-based question answering.

This project is designed as a practical learning project for understanding Artificial Intelligence, Python programming, API integration, conversational AI, and web application development
