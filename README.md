# AI Assistant with Flask

A lightweight AI personal assistant web application built with Python, Flask and the OpenAI API. It answers questions and summarizes email text through a simple browser interface.

## Features

- Ask questions and receive AI-generated answers.
- Summarize emails into two or three sentences.
- Responsive HTML/CSS interface with asynchronous JavaScript requests and loading indicators.
- Server-side API integration using an environment variable for the secret API key.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Python | Application logic |
| Flask | Web server and HTTP routes |
| HTML, CSS, JavaScript | User interface |
| OpenAI Python SDK | AI response generation |
| python-dotenv | Local environment configuration |

## How it works

Browser form → Flask endpoint → OpenAI Responses API → JSON response → Browser display.

| Method | Endpoint | Function |
| --- | --- | --- |
| GET | / | Render the interface |
| POST | /ask | Answer a submitted question |
| POST | /summarize | Generate a short email summary |

## Project structure

```text
AI_Assistant_withFlask/
├── main.py
├── .gitignore
├── README.md
├── static/style.css
└── templates/index.html
```

## Getting started

```bash
git clone https://github.com/SHAIKAMANBASHA/AI_Assistant_withFlask.git
cd AI_Assistant_withFlask
python -m venv .venv
pip install flask openai python-dotenv
```

Activate the virtual environment before installing the dependencies. Create a local .env file with your own API key:

```dotenv
OPENAI_API_KEY=your_api_key_here
```

Never commit real API keys or environment files. Run the application:

```bash
python main.py
```

Open http://127.0.0.1:5000 in your browser. You need internet access, a configured OpenAI API account and a compatible model. The code currently specifies gpt-5.4; model access and parameter compatibility may vary.



