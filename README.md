# CodeReview AI

A full-stack AI-powered code review application that analyzes
source code, identifies potential bugs, and recommends improvements
using a locally hosted language model.

## Features

- AI-generated code reviews
- Multiple programming language options
- Bug identification and code quality suggestions
- Local AI inference without a paid API
- Input validation
- AI service error handling
- Responsive web interface

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.13 | Backend programming |
| FastAPI | REST API |
| Uvicorn | Web server |
| Pydantic | Request validation |
| HTTPX | Communication with Ollama |
| Ollama | Local AI inference |
| Qwen2.5-Coder 3B | Pretrained coding model |
| HTML, CSS, JavaScript | Frontend |

## Architecture

User Interface
    |
    v
FastAPI Backend
    |
    v
Ollama API
    |
    v
Qwen2.5-Coder Model

The frontend submits source code and the selected programming
language to the backend. FastAPI validates the request, constructs
a prompt, and sends it to Ollama.

The generated feedback is returned as JSON and displayed in
the browser.

The submitted code is analyzed as text rather than executed.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Display frontend |
| POST | /review | Generate AI code review |
| GET | /docs | Interactive API documentation |

## Getting Started

Prerequisites:
- Python 3.13
- Ollama installed and running

Download the model:

```bash
ollama pull qwen2.5-coder:3b
```

Create and activate a virtual environment:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Start the application:

```bash
python -m uvicorn main:app --reload
```

Visit http://localhost:8000 in your browser.

## Example API Request

```bash
curl -X POST http://localhost:8000/review \
  -H "Content-Type: application/json" \
  -d '{"language":"Java","code":"public int divide(int a, int b) { return a / b; }"}'
```

The response contains the programming language, model name,
and generated review.

## Testing

Manually verified:

- Java code review
- Python code review through the API
- Frontend and backend integration
- HTTP 400 for whitespace-only code
- HTTP 503 when Ollama is unavailable

## Limitations

- AI-generated suggestions may be inaccurate.
- The model may misunderstand the submitted programming language.
- Response times depend on available hardware.
- The application integrates a pretrained model rather than
  training its own model.
- The application is a local prototype.

## What I Learned

- Building REST APIs with FastAPI
- Integrating a locally hosted AI model
- Prompt engineering
- Communication between services
- Request validation and exception handling
- Connecting a frontend to a Python backend

## Future Improvements

- Structured review results
- Automated integration tests
- Syntax analysis
- Review history
- Performance benchmarking
- Improved language detection

## Author

Imran Hamad

Computer Science student at The Ohio State University

