<div align="center">

# 📚 AdaptivePlan

### An Autonomous Study Planner for Engineering Students

An LLM-powered multi-agent system that plans, audits and reschedules your study timetable.<br>
Built with Google Gemini, ReAct tool calling and deterministic scheduling algorithms.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Gemini](https://img.shields.io/badge/Google%20Gemini-Flash--Lite-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev/)
![Tests](https://img.shields.io/badge/Tests-51%20passing-brightgreen)
![License](https://img.shields.io/badge/License-MIT-purple)

[Screenshots](#-screenshots) • [Features](#-features) • [Architecture](#-architecture) • [How It Works](#-how-it-works) • [Getting Started](#-getting-started) • [Testing](#-testing)

</div>

---

## 🎯 Overview

Engineering students often juggle 4 to 6 technical subjects, with fixed exam dates, uneven syllabus difficulty and limited study hours. When a session is missed or a topic takes longer than expected, a static timetable breaks down.

**AdaptivePlan** builds a schedule, checks it against hard constraints and re-plans when things change.

### Why not just ask a chatbot?

| Limitation of a chat-only planner | AdaptivePlan's approach |
| :--- | :--- |
| Can make date and arithmetic errors, such as overlapping slots | Dates and time slots are computed by deterministic Python tools |
| Has no structured record of completed and missed tasks | Progress is stored in SQLite |
| Re-planning means prompting again | One-click re-planning keeps completed work intact |

**Core design principle:** the LLM orchestrates, the code calculates. The model decides which tool to call (`create_schedule`, `calculate_priority`, `check_conflicts`, `compress_plan`) and never writes to the calendar directly.

---

## 📸 Screenshots

*Captured in Mock mode with the demo student data.*

![Dashboard with exam readiness and coach review](docs/screenshots/dashboard.png)

| Plan & calendar | Agent activity |
| :---: | :---: |
| ![Month view of the study plan](docs/screenshots/calendar.png) | ![Planner agent tool-call timeline](docs/screenshots/agent.png) |
| **Today's checklist** | **Setup & syllabus** |
| ![Daily check-in and checklist](docs/screenshots/today.png) | ![Subjects, topics and study preferences](docs/screenshots/setup.png) |

---

## ✨ Features

| Feature | Description | Module |
| :--- | :--- | :--- |
| 🧠 **Planner Agent** | Multi-step ReAct agent that fetches free slots, prioritizes topics, schedules and verifies | `app/agents/planner.py` |
| 🔁 **Self-Correction** | Audits overloads, overlaps and missing revision buffers, then fixes them (up to 8 iterations) | `app/tools/scheduling.py` |
| 🎓 **AI Coach** | Reviews pace, subject balance and burnout risk (more than 5 consecutive heavy days) | `app/agents/coach.py` |
| 💡 **Concept Explainer** | Explains any scheduled topic with definitions, formulas and examples | `app/tools/quiz.py` |
| 📝 **Remedial Quizzes** | Generates and grades 3 targeted MCQs per topic | `app/tools/quiz.py` |
| 🔄 **Dynamic Re-planner** | Redistributes unfinished tasks while preserving completed ones | `replan_internal` |
| 🚨 **Panic Mode** | When time is short, drops low-yield units and focuses on high-weightage topics | `compress_plan_internal` |
| 📊 **Exam Readiness** | Per-subject score from syllabus, quiz mastery, revisions and time buffer | `app/services/readiness.py` |
| 📴 **Offline Mode** | Mock LLM provider and locally bundled Alpine.js, FullCalendar and Chart.js | `static/vendor/` |

---

## 🏗 Architecture

```mermaid
flowchart TD
    User["Student (Browser UI)"] -->|HTTP / SSE| FastAPI["FastAPI Backend (app/main.py)"]
    FastAPI -->|StaticFiles| UI["Single-Page App (Alpine.js + Tailwind + FullCalendar + Chart.js)"]
    
    subgraph MultiAgentSystem["Multi-Agent Reasoning & Execution"]
        FastAPI --> Planner["Planner Agent Loop (app/agents/planner.py)"]
        FastAPI --> Coach["Coach Agent (app/agents/coach.py)"]
        
        Planner -->|Function Calling| Tools["Tool Registry (app/tools/registry.py)"]
        Tools --> Sched["Deterministic Scheduler (app/tools/scheduling.py)"]
        Tools --> Syl["Syllabus Extractor (app/tools/syllabus.py)"]
        Tools --> Prog["Progress & Spaced Repetition (app/tools/progress.py)"]
        Tools --> Quiz["Quiz & Remediation (app/tools/quiz.py)"]
        
        Planner --> LLMProv["LLMProvider Interface"]
        Coach --> LLMProv
        LLMProv --> Gemini["GeminiProvider (google-genai SDK)"]
        LLMProv --> Mock["MockLLMProvider (Deterministic Offline Fallback)"]
    end
    
    Sched --> DB[("SQLite Database (app/db.py)")]
    Planner -->|Live Tool Timeline SSE| SSE["/api/agent/stream/{run_id}"]
    SSE --> UI
```

---

## ⚙ How It Works

### Topic prioritization

Topics are ranked by urgency, difficulty, past-paper weightage and mastery deficit:

$$\text{Priority} = \frac{1}{\max(1, \text{Days Until Exam})} \times \text{Difficulty} \times \text{Weightage} \times \left(1 + \max(0.0, 1.0 - \text{Mastery})\right)$$

- **Urgency:** an exam 2 days away gets 5× the priority of one 10 days away, all else being equal.
- **Mastery deficit:** an unmastered topic (0.0) gets twice the priority of a fully mastered one (1.0).

### Scheduling rules

- **Back-to-back filling:** long free slots are packed with consecutive tasks.
- **Energy matching:** difficult topics (4/5 and above) are placed in peak-energy slots where possible.
- **Interleaving:** topics are interleaved to reduce mental fatigue.
- **48-hour revision buffer:** the last 2 days before each exam are reserved for 1-hour revision tasks, ordered by weightage.
- **Rest intervals:** a 15-minute break follows every 90 minutes of continuous study.

### Spaced repetition

A wrong quiz answer lowers topic mastery. Revision intervals grow as:

$$I_n = I_1 \times (\text{EF})^{n-1}$$

where $I$ is the interval in days and $\text{EF}$ is an easiness factor derived from quiz performance.

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.10+, FastAPI, Uvicorn, Pydantic v2, AnyIO |
| **Database** | SQLite3 |
| **AI / LLM** | Google Gemini 2.5 Flash / 3.1 Flash-Lite (`google-genai` SDK), custom `MockLLMProvider` fallback |
| **Frontend** | HTML5, custom CSS, Alpine.js, FullCalendar, Chart.js |
| **Testing** | Pytest, Pyflakes |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- *(Optional)* A Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/DipeshNawani/AdaptivePlan-An-Autonomous-Study-Planner.git
cd AdaptivePlan-An-Autonomous-Study-Planner

# 2. Create a virtual environment
python -m venv venv          # use python3 on Linux/macOS
.\venv\Scripts\activate      # Windows
source venv/bin/activate     # Linux/macOS

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure the environment
copy .env.example .env       # Windows
cp .env.example .env         # Linux/macOS

# 5. Run the app
python run.py
```

Then open **http://127.0.0.1:8000**.

> **Note:** add `GEMINI_API_KEY` to `.env` to use live Gemini. Leave it blank to run in deterministic **Mock Mode** with no external API calls.

---

## 🧪 Testing

```bash
pytest tests/ -v
```

The suite has **51 tests**, which pass with or without `GEMINI_API_KEY`. They cover:

- Priority calculations, scheduling math and energy-window matching
- Conflict detection (overloads, overlaps, buffer violations)
- Agent self-correction loops
- MCQ grading edge cases
- Task preservation during re-planning, and Panic Mode pruning
- Offline and live fallback behaviour

---

## 📁 Project Structure

<details>
<summary>Click to expand</summary>

```
AdaptivePlan/
├── app/
│   ├── agents/               # Autonomous agent loops
│   │   ├── coach.py          # Burnout and balance analysis
│   │   ├── planner.py        # ReAct planner with self-correction
│   │   └── prompts.py        # Agent prompts
│   ├── llm/                  # LLM provider abstraction
│   │   ├── gemini.py         # Google Gemini integration
│   │   ├── mock.py           # Deterministic mock provider
│   │   └── provider.py       # Abstract provider interface
│   ├── services/             # Export and exam readiness
│   ├── tools/                # Deterministic tools used by agents
│   │   ├── progress.py       # Check-ins and spaced repetition
│   │   ├── quiz.py           # MCQs, grading and explanations
│   │   ├── registry.py       # Tool definitions and schemas
│   │   ├── reminders.py      # Reminders
│   │   ├── scheduling.py     # Scheduler, auditor and re-planner
│   │   └── syllabus.py       # Syllabus parser
│   ├── config.py             # Environment configuration
│   ├── db.py                 # SQLite schema and seed data
│   ├── main.py               # FastAPI app, REST and SSE endpoints
│   └── models.py             # Pydantic models
├── data/
│   └── demo_seed.json        # Demo student curriculum
├── docs/                     # Diagram and screenshots
├── static/                   # Single-page application
│   ├── vendor/               # Local JS libraries
│   ├── app.js                # Frontend state and SSE consumer
│   ├── index.html            # Main UI
│   └── styles.css            # Styles and dark mode
├── tests/                    # Automated test suite
├── .env.example
├── pytest.ini
├── requirements.txt
└── run.py                    # Entry point
```

</details>

---

## 🔒 Security & Privacy

- `.env` and API credentials are excluded from version control.
- Study plans and progress are stored locally in SQLite (`data/adaptiveplan.db`).
- Uploaded syllabus files are sanitized against path traversal, renamed with UUIDs and cleaned up automatically.
- In live mode, content needed for AI features is sent to the Gemini API.

---

## 📄 License

Released under the MIT License.
