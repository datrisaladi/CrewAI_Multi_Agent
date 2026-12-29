<div align="center">

# CrewAI Multi-Agent

**A notebook with two small CrewAI crews on Groq: a Goa travel researcher and a three-agent career mentor**

[![Follow @datrisaladi](https://img.shields.io/badge/Follow-@datrisaladi-181717?style=for-the-badge&logo=github)](https://github.com/datrisaladi)
[![Star this repo](https://img.shields.io/badge/Star-this%20repo-e3b341?style=for-the-badge&logo=github)](https://github.com/datrisaladi/CrewAI_Multi_Agent)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![CrewAI](https://img.shields.io/badge/CrewAI-0.80.0-FF5A50)](https://github.com/crewAIInc/crewAI)
[![Groq](https://img.shields.io/badge/Groq-Llama%203.1%208B%20Instant-F55036)](https://console.groq.com/)

[Features](#features) •
[How it works](#how-it-works) •
[Quick start](#quick-start) •
[Limitations](#limitations)

</div>

## Overview

This is a learning project about splitting a job between several LLM agents. One Jupyter notebook defines agents with a role, goal and backstory, gives each one a task, and runs them in order with [CrewAI](https://github.com/crewAIInc/crewAI) on Groq's `llama-3.1-8b-instant` model. The final answer can be saved as a PDF.

> **Bottom line:** both crews ran from start to finish, and their outputs are saved in the notebook and as PDFs. The agents have no web search or other tools, so every fact comes from the model's memory, and nobody has scored the answers.

## Features

- **Travel Researcher:** one agent lists five tourist places in Goa and says why people visit each.
- **AI Career Mentor:** three agents work in sequence on a sample student (skills: Python, SQL, communication; interests: AI, data science).
- **Visible steps:** `verbose=True` prints each agent's task and answer as the crew runs.
- **PDF export:** the last result is written to a file with `fpdf`.

### Example output

| Crew | What the saved run produced | File |
|---|---|---|
| Travel Researcher | Baga Beach, Fort Aguada, Dudhsagar Waterfalls, Old Goa Church, Palolem Beach, with reasons | [crewai_result1.pdf](crewai_result1.pdf) |
| AI Career Mentor | A 24-week plan, from career research in month 1 to job applications in month 6 | [crewai_results.pdf](crewai_results.pdf) |

## How it works

```mermaid
flowchart LR
    P["Student profile"] --> A1["Skill Analyzer"]
    A1 -->|"skill analysis"| A2["Career Advisor"]
    A2 -->|"career options"| A3["Learning Mentor"]
    A3 -->|"6-month roadmap"| R["Final result"]
    R --> PDF["PDF via fpdf"]
    LLM[("Groq: llama-3.1-8b-instant")] -.-> A1 & A2 & A3
```

The diagram shows the career crew. The travel crew has the same shape with a single agent.

1. **Skill Analyzer:** lists the student's strengths and weaknesses.
2. **Career Advisor:** suggests careers, with the earlier analysis as context.
3. **Learning Mentor:** writes a 6-month roadmap to become job-ready.
4. **Export:** `crew.kickoff()` returns the last task's answer, and a later cell writes it to a PDF.

`Process.sequential` runs the tasks in the order they are listed. Each task has an `expected_output` line that tells the agent what to return.

## Quick start

**You need:** Python 3.12 with Jupyter (the saved run used 3.12 on Google Colab), and a Groq API key from the [Groq Console](https://console.groq.com/keys).

```bash
git clone https://github.com/datrisaladi/CrewAI_Multi_Agent.git
cd CrewAI_Multi_Agent
python -m venv venv
```

Activate the environment:

```bash
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

Install the packages and open the notebook. Its filename has a space in it, so keep the quotes.

```bash
pip install crewai==0.80.0 langchain-groq==0.2.1 fpdf jupyter
jupyter notebook "crewai .ipynb"
```

In the third cell, replace the placeholder with your key:

```python
GROQ_API_KEY = "your_groq_api_key"
```

Do not commit a real key. You can read it from an environment variable instead:

```python
import os
GROQ_API_KEY = os.environ["GROQ_API_KEY"]
```

You should see each agent's task and answer, then a `FINAL RESULT:` block for each crew.

On Colab, upload the notebook and run the first cell, which installs the three packages.

## Usage

Both crews store their answer in the same `result` variable, and each PDF cell saves whatever is in it at that moment. To get the right content in each file, run the cells in this order:

1. The setup cells and the Travel Researcher crew.
2. The PDF cell that writes `crewai_result1.pdf`.
3. The AI Career Mentor crew.
4. The last PDF cell, which writes `crewai_result2.pdf`.

To try another student, edit the skills and interests in `analysis_task`.

## Project structure

```
CrewAI_Multi_Agent/
├── crewai .ipynb          Setup, both crews and PDF export, with saved outputs
├── crewai_result1.pdf     Sample output: Travel Researcher
├── crewai_results.pdf     Sample output: AI Career Mentor
└── README.md
```

Running the PDF cells overwrites `crewai_result1.pdf` and creates `crewai_result2.pdf` in the working folder.

## Limitations

- The agents cannot look anything up. Check places, history and career advice before relying on them.
- The Skill Analyzer gives scores such as 8/10 for Python from a three-word skill list. Treat them as the model's guess.
- The student profile and the Goa request are written into the code.
- PDFs contain the raw Markdown, so `**` marks show up in the text.
- Output quality was not measured, and answers can change between runs.

## Troubleshooting

| Problem | Fix |
|---|---|
| `crewai_result1.pdf` is titled "Travel Researcher Results" but contains the career roadmap | You ran the notebook straight through. Follow the order in [Usage](#usage). |
| pip reports that `langchain-groq 0.2.1` conflicts with a newer `langchain-core` | The saved Colab run shows the same message and still finished. The crews call Groq through `crewai.LLM`; `langchain_groq` is only imported as a check. |
| `UnicodeEncodeError` while writing a PDF | The built-in Arial font in `fpdf` covers Latin-1 characters only. Remove or replace symbols such as `₹` and curly quotes. |

## Next steps

- [ ] Take the student profile as user input
- [ ] Give the travel agent a web search tool
- [ ] Try `Process.hierarchical` with a manager agent

## Author

**Datri Saranya Saladi** ([@datrisaladi](https://github.com/datrisaladi)), [datri.dev](https://datri.dev)

## Acknowledgements

- [CrewAI](https://github.com/crewAIInc/crewAI) for the agents, tasks and crews
- Llama 3.1 8B Instant by Meta, served by [Groq](https://groq.com/)
- [fpdf](https://pypi.org/project/fpdf/) for the PDF export

## License

No license chosen yet. Please ask before reusing it.
