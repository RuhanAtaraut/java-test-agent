# Java Test Agent

An AI-powered FastAPI application that analyzes legacy Java codebases and generates production-ready JUnit tests using Large Language Models (LLMs).

This project is being built as a learning journey to understand AI Engineering, FastAPI, static code analysis, and agent-based workflows while creating a real-world developer tool.

---

## Objectives

* Analyze legacy Java projects
* Parse Java source code using Abstract Syntax Trees (AST)
* Identify classes, methods, imports, and dependencies
* Generate JUnit 5 and Mockito test cases using an LLM
* Expose functionality through REST APIs
* Follow production-ready software architecture and engineering practices

---

## Tech Stack

### Backend

* Python 3.12+
* FastAPI
* Uvicorn

### AI

* Claude API / OpenAI API
* Prompt Engineering
* Agent Workflow

### Java Analysis

* Tree-sitter
* NetworkX (Dependency Graph)

### Utilities

* Pydantic
* Python Dotenv
* Rich (CLI Output)
* Logging

---

## Project Structure

```text
java-test-agent/
│
├── app/
│   ├── api/
│   ├── models/
│   ├── services/
│   ├── parsers/
│   ├── utils/
│   └── main.py
│
├── uploads/
├── generated_tests/
├── tests/
├── .env
├── requirements.txt
└── README.md
```

---

## Planned Features

* Project upload
* Java source code discovery
* AST parsing
* Dependency analysis
* Complexity scoring
* AI-powered JUnit test generation
* REST APIs
* Interactive API documentation (Swagger)
* Docker support
* Unit and integration testing

---

## API Endpoints (Planned)

| Method | Endpoint          | Description              |
| ------ | ----------------- | ------------------------ |
| GET    | `/`               | Welcome endpoint         |
| GET    | `/health`         | Health check             |
| POST   | `/analyze`        | Analyze Java project     |
| POST   | `/generate-tests` | Generate JUnit tests     |
| GET    | `/summary`        | Project analysis summary |

---

## Installation

Clone the repository.

```bash
git clone <repository-url>
cd java-test-agent
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate the virtual environment.

### Windows

```bash
.venv\Scripts\activate
```

### macOS/Linux

```bash
source .venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Run the application.

```bash
uvicorn app.main:app --reload
```

---

## API Documentation

Once the server is running, visit:

* Swagger UI: `http://127.0.0.1:8000/docs`
* ReDoc: `http://127.0.0.1:8000/redoc`

---

## Learning Goals

This project is focused on learning and implementing:

* FastAPI fundamentals
* REST API development
* Python project architecture
* Static code analysis
* AI Agent design
* Prompt engineering
* LLM integration
* Clean code principles
* Testing and deployment
* Docker and CI/CD

---

## Development Roadmap

### Phase 1

* FastAPI setup
* Project structure
* Basic APIs

### Phase 2

* Java project scanning
* File parsing
* AST generation

### Phase 3

* Dependency graph
* Complexity analysis

### Phase 4

* LLM integration
* Test generation

### Phase 5

* Multi-agent workflow
* Docker
* Deployment
* Performance improvements

---

## Status

🚧 This project is currently under active development as part of a step-by-step AI Engineering learning journey.

---

## License

This project is intended for educational and portfolio purposes.
