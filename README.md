<div align="center">

# CrewAI Multi-Agent

**Role-based LLM agents built with CrewAI and Groq-hosted Llama 3.1: a travel researcher and a three-agent career mentor crew.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-0.80.0-FF5A50)
![Groq](https://img.shields.io/badge/Groq-Llama%203.1%208B%20Instant-F55036)
![fpdf](https://img.shields.io/badge/fpdf-PDF%20export-informational)

</div>

---

## Overview

This repository is a hands-on exploration of multi-agent orchestration with [CrewAI](https://github.com/crewAIInc/crewAI). It contains a single Jupyter notebook that defines agents with a role, goal and backstory, assigns them tasks, and runs them as a sequential crew on top of the `llama-3.1-8b-instant` model served by Groq. The final output of each crew is exported to a PDF with `fpdf`.

Two crews are included:

1. **Travel Researcher** - a single agent that lists five popular tourist places in Goa and explains why people visit each one.
2. **AI Career Mentor** - three agents that work in sequence on a sample student profile (skills: Python, SQL, communication; interests: AI, data science):
   - **Skill Analyzer** assesses strengths and weaknesses.
   - **Career Advisor** recommends suitable career paths.
   - **Learning Mentor** builds a 6-month roadmap to become job-ready.

Sample outputs from these runs are committed as PDFs.

## Features

- Agent definitions using CrewAI's `Agent` (role, goal, backstory, LLM)
- Task definitions with explicit `expected_output` descriptions
- Sequential task execution with `Process.sequential`
- Groq-hosted Llama 3.1 8B Instant via `crewai.LLM`
- Verbose agent traces for following each step of the crew
- PDF export of the final crew result using `fpdf`

## How it works

```mermaid
flowchart LR
    P[Student profile] --> A1[Skill Analyzer]
    A1 -->|skill analysis| A2[Career Advisor]
    A2 -->|career options| A3[Learning Mentor]
    A3 -->|6-month roadmap| R[Final result]
    R --> PDF[PDF via fpdf]
    LLM[(Groq: llama-3.1-8b-instant)] -.-> A1 & A2 & A3
```

With `Process.sequential`, each task runs in order and later agents receive the output of earlier tasks as context. `crew.kickoff()` returns the final result, which is then written to a PDF.

## Tech stack

| Component | Used for |
| --- | --- |
| Python / Jupyter (Google Colab) | Runtime and notebook environment |
| `crewai==0.80.0` | Agents, tasks, crews, LLM wrapper |
| `langchain-groq==0.2.1` | Groq integration dependency |
| Groq API (`groq/llama-3.1-8b-instant`) | LLM inference |
| `fpdf` | Exporting results to PDF |

## Project structure

```
CrewAI_Multi_Agent/
├── crewai .ipynb          # Notebook: setup, Travel Researcher crew, Career Mentor crew, PDF export
├── crewai_result1.pdf     # Sample output: Goa tourist attractions (Travel Researcher)
├── crewai_results.pdf     # Sample output: 6-month learning roadmap (Career Mentor)
└── README.md
```

> Note: the notebook filename contains a space (`crewai .ipynb`), so quote it on the command line.

## Getting started

### Prerequisites

- Python 3.10+ with Jupyter, or a Google Colab account
- A Groq API key from the [Groq Console](https://console.groq.com/keys)

### Installation

```bash
git clone https://github.com/datrisaladi/CrewAI_Multi_Agent.git
cd CrewAI_Multi_Agent
pip install crewai==0.80.0 langchain-groq==0.2.1 fpdf jupyter
```

The first notebook cell also installs these packages with `!pip install`, so on Colab you can simply run it.

### Configuration

The notebook reads the key from a variable defined in its third cell:

```python
GROQ_API_KEY = "your_groq_api_key"
```

Replace the placeholder with your own key before running. Do not commit a real key; if you prefer, load it from an environment variable instead:

```python
import os
GROQ_API_KEY = os.environ["GROQ_API_KEY"]
```

### Usage

```bash
jupyter notebook "crewai .ipynb"
```

Run the cells top to bottom:

1. Install and import the dependencies.
2. Set `GROQ_API_KEY` and create the `LLM`.
3. Run the **Travel Researcher** crew.
4. Run the **AI Career Mentor** crew.
5. Run the PDF cells to save the latest `result` to a PDF file.

Each PDF cell writes whatever is currently stored in `result`, so run it right after the crew whose output you want to save.

## Roadmap

- Load the API key from environment variables or a `.env` file
- Take the student profile as user input instead of a hard-coded prompt
- Add tools (for example web search) to the travel research agent
- Try `Process.hierarchical` with a manager agent
- Move the crews into a reusable Python module

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request.

## License

No license has been chosen yet.

## Author

**Datri Saranya Saladi** - B.Tech CSE (AI/ML), VIT-AP

- GitHub: [@datrisaladi](https://github.com/datrisaladi)
- Portfolio: [datri.dev](https://datri.dev)
- LinkedIn: [datri-saranya-saladi](https://www.linkedin.com/in/datri-saranya-saladi/)
