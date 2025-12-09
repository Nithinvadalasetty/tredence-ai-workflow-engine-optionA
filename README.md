# tredence-ai-workflow-engine-optionA
Minimal workflow / graph engine using FastAPI. Demonstrates Option A: Code Review Mini-Agent with rule-based AST analysis and state-driven execution.
# AI Workflow Engine – Option A: Code Review Mini-Agent

## 📌 Overview
This project implements a **minimal workflow / graph engine** using **FastAPI**.  
Workflows are executed as a sequence of **stateful tool/nodes**, following directed edges and supporting loops.

As an example workflow, I implemented the assignment’s **Option A: Code Review Mini-Agent**, which performs a **rule-based code quality check** on Python code using AST analysis.

The focus of this assignment is:
✔ Clean structure  
✔ State → transitions → loop execution  
✔ Simple, easy-to-understand APIs  

---

## 🚀 How to Run

```bash
# Create environment (optional)
python -m venv .venv
# .venv\Scripts\activate   (Windows)

# Install dependencies
pip install -r requirements.txt

# Start the FastAPI server
python -m uvicorn app.main:app --reload
# AI Workflow Engine – Option A: Code Review Mini-Agent

## 📌 Overview
This project implements a **minimal workflow / graph engine** using **FastAPI**.  
Workflows are executed as a sequence of **stateful tool/nodes**, following directed edges and supporting loops.

As an example workflow, I implemented the assignment’s **Option A: Code Review Mini-Agent**, which performs a **rule-based code quality check** on Python code using AST analysis.

The focus of this assignment is:
✔ Clean structure  
✔ State → transitions → loop execution  
✔ Simple, easy-to-understand APIs  

---

## 🚀 How to Run

```bash
# Create environment (optional)
python -m venv .venv
# .venv\Scripts\activate   (Windows)

# Install dependencies
pip install -r requirements.txt

# Start the FastAPI server
python -m uvicorn app.main:app --reload
🧪 API Docs: http://127.0.0.1:8000/docs

🎨 UI for interactive code review: http://127.0.0.1:8000/ui

Or run a full example via:
python run_demo.py

This will:
1️⃣ Create the workflow graph
2️⃣ Run the code analysis
3️⃣ Print the final state + execution log

🧠 What the Engine Supports
Feature	Description
Tool Registry	Register nodes using decorator
Graph Definition	Nodes + directed edges
Execution Model	Shared state dict through nodes
Looping	_next_node dynamically controls transitions
Logging	Every step stored as ExecutionLogEntry
REST APIs	Create graph / run graph / check state

Available API Endpoints

GET / – service info

GET /tools – list registered nodes

POST /graph/create – define workflow graph

POST /graph/run – execute graph

GET /graph/state/{run_id} – inspect state + log

🧩 Example Workflow: Option A — Code Review Agent

All nodes are in app/workflows/code_review.py:

Node	Purpose
extract_functions	Parses code with ast and extracts function details
check_complexity	Computes simple complexity + line count
detect_issues	Rule-based checks (print, docstring, globals, etc.)
suggest_improvements	Recommendations based on complexity/issues
evaluate_quality	Produces quality_score; loops if below threshold
Looping Logic

The code keeps improving until:

quality_score >= threshold


This demonstrates state-based transitions + iterative refinement as required.

📂 Project Structure
.
├─ app/
│  ├─ main.py                  → FastAPI app + REST endpoints
│  ├─ engine/
│  │   ├─ registry.py          → Tool registration
│  │   ├─ models.py            → Graph + Run data models
│  │   └─ graph.py             → Graph execution logic
│  └─ workflows/
│      └─ code_review.py       → Code Review Mini-Agent nodes
├─ run_demo.py                 → Example programmatic execution
└─ requirements.txt

📈 Output Example

Final state returned after running on a sample function:

{
  "functions": [{ "name": "add", "arg_count": 2 }],
  "complexity_score": 0.02,
  "issue_count": 2,
  "suggestions": ["Review and fix the issues listed..."],
  "quality_score": 0.93
}


Execution log shows each step in the workflow.

🛠️ What I Would Improve With More Time
Area	Future Work
Persistence	Store graphs & runs in DB (instead of in-memory)
Branching	Better conditional edges instead of _next_node
UI	More detailed real-time progress (WebSockets)
Testing	Add automated unit tests
Static Analysis	Richer rules (unused vars, naming checks, cyclomatic complexity)
🤝 Final Notes

This project focuses on clean architecture over advanced features.
The core design demonstrates:

Thinking in state → transition → loop

Simple & clean API design

Modular workflow nodes

Basic async hygiene

Thank you for reviewing this assignment!


---

### ✔ This README satisfies every bullet from the assignment:

| Requirement | Covered |
|------------|:------:|
| How to run | ✔ |
| What engine supports | ✔ |
| Improvements with more time | ✔ |
| Clean structure explanation | ✔ |
| Code review workflow details | ✔ |

---

### Next steps  
Once you paste this to GitHub:

📌 Send me your **repo link**  
I will check & help you finalize presentation so you get shortlisted 🔥

If you want, I can also automatically generate:

- Architecture diagram for README  
- UI screenshot banner  
- GitHub badges (Python, FastAPI, License, etc.)  
- Best description & tags for the repo

Just send: **“Repo link ready”** when you’ve uploaded code 👍


