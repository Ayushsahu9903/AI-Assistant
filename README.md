# AI Personal Assistant

An AI-powered personal assistant built using **Python, Flask, and Google Gemini 2.5 Flash API**. The application helps users interact with an AI assistant, ask questions, and summarize lengthy emails through a simple web interface.

## Live Demo

[Try AI Personal Assistant](https://ai-assistant-u712.onrender.com/)

## Features

- **Ask Anything:** Ask questions and get AI-generated responses powered by Gemini 2.5 Flash.
- **Email Summarization:** Paste lengthy emails and generate concise summaries in 2–3 sentences.
- **Interactive Web Interface:** Simple interface with separate sections for asking questions and summarizing emails.
- **REST API Integration:** Flask endpoints handle user requests and return responses in JSON format.
- **AI-Powered Responses:** Uses customized system instructions and model parameters for different tasks.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| AI Model | Google Gemini 2.5 Flash |
| AI Integration | Google Gen AI SDK |
| Frontend | HTML, CSS, JavaScript |
| API Communication | REST API, JSON |
| Environment Management | Python dotenv |
| Deployment | Render |
| Server | Gunicorn |

## Project Structure

```text
AI-Assistant/
│
├── static/
│   └── style.css
│
├── templates/
│   └── index.html
│
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## How It Works

1. The user enters a question or pastes an email into the web interface.
2. JavaScript sends the form data to the Flask backend.
3. Flask processes the request and calls the Gemini 2.5 Flash model.
4. Gemini generates an AI-powered response.
5. The backend returns the result in JSON format.
6. JavaScript displays the response on the webpage.

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Loads the home page |
| `/ask` | POST | Processes user questions |
| `/summarize` | POST | Summarizes email content |

## Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/Ayushsahu9903/AI-Assistant.git
cd AI-Assistant
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure your Gemini API key**

Create a `.env` file in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/).

**5. Run the application**

```bash
python main.py
```

Open your browser at:

```text
http://127.0.0.1:5000/
```

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |

**Note:** Never upload your `.env` file or expose your API key publicly.

## Future Enhancements

- Conversation history and multi-turn chat.
- PDF and document summarization.
- Voice-based interaction.
- User authentication.
- Improved error handling and response streaming.

## Author

**Ayush Sahu**

- GitHub: [Ayushsahu9903](https://github.com/Ayushsahu9903)
- Project Repository: [AI-Assistant](https://github.com/Ayushsahu9903/AI-Assistant)

