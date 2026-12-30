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

## Limitations

This is a development prototype, not a production service. The debug server is for local use only. No authentication, persistent chat history, rate limiting or comprehensive API error handling is implemented. Submitted text is sent to the OpenAI API, so avoid private or sensitive information. API calls may incur charges. Live API functionality has not been tested as part of this import.

## Attribution

Original project: [shradha-khapra/AI_Assistant_withFlask](https://github.com/shradha-khapra/AI_Assistant_withFlask), by Shradha Khapra. This standalone repository is maintained by [SHAIKAMANBASHA](https://github.com/SHAIKAMANBASHA); the application source is based on the original project. No new license is granted by this README.
