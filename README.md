# AI-Chatbot
# 💬 GenAI Chatbot using Google Gemini API

## 📌 Project Overview

GenAI Chatbot is an AI-powered conversational chatbot built using **Python, Streamlit, and Google's Gemini API**. It allows users to interact with Google's Generative AI model and receive intelligent, context-based responses through a simple and interactive web interface.

The application provides a chat interface where users can enter messages and view responses instantly.

## 🚀 Features

- Interactive chatbot interface using Streamlit.
- Integration with Google Gemini API.
- Real-time AI-generated responses.
- Chat history maintained using Streamlit Session State.
- User-friendly chat interface.
- Error handling for API-related issues.

## 🛠️ Technologies Used

- **Python** – Backend programming.
- **Streamlit** – Web application interface.
- **Google Gemini API** – AI-powered response generation.
- **Google GenAI SDK** – Communication with Gemini models.

## 📂 Project Structure

```text
GenAI-Chatbot/
│
├── Genai_chatbot.py
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd GenAI-Chatbot
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Get Google Gemini API Key

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account.
3. Generate an API key.
4. Copy the API key.

### Step 5: Configure API Key

Set your Gemini API key as an environment variable.

**Windows PowerShell:**

```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

### Step 6: Run the Application

```bash
streamlit run Genai_chatbot.py
```

The chatbot will open in your default web browser.

## 📦 Requirements

Create a `requirements.txt` file with the following dependencies:

```text
streamlit
google-genai
```

## 🔐 API Key Security

- A valid Google Gemini API key is required to run this application.
- Never upload your API key to GitHub.
- Store API keys using environment variables.
- Do not hardcode sensitive credentials in the source code.

## 💡 How It Works

1. The user enters a message in the Streamlit chat interface.
2. The application stores the message in Streamlit Session State.
3. The message is sent to the Google Gemini API.
4. Gemini processes the input and generates a response.
5. The generated response is displayed in the chatbot interface.
6. Previous messages remain visible during the active session.

## 🔮 Future Enhancements

- Maintain complete conversation context.
- Add voice input and output.
- Support PDF and document-based question answering.
- Improve chatbot UI and customization.
- Add user authentication and database integration.
<img width="815" height="481" alt="Screenshot 2026-12-10 142941" src="https://github.com/user-attachments/assets/93b887e3-57fa-44f2-9082-6f199ffa1dbc" />

<img width="600" height="413" alt="Screenshot 2026-12-10 143012" src="https://github.com/user-attachments/assets/47f60c4c-948d-4c56-be20-69d8fd93e7cf" />

<img width="618" height="449" alt="Screenshot 2026-12-10 143042" src="https://github.com/user-attachments/assets/059eccbd-b8ea-4c38-ae24-43494e25127e" />

GitHub: [ManikVaranasi](https://github.com/ManikVaranasi)

