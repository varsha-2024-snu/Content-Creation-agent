# Content Creation Agent — Crayon'D GenAI Cohort (Week 3)

This project is a Content Creation Agent built using langchaina nd langraph frameworks. It autonomously researches, outlines, drafts, and reviews content through a structured pipeline involving agent workflows and evaluation checkpoints.

## Features

- Research Agent: Fetches and summarizes relevant information on a given topic.
- Outline Agent: Structures key ideas into a coherent outline.
- Drafting Agent: Converts the outline into a full draft using an LLM.
- Review Agent: Reviews the draft with LLM-as-Judge modules.
- Human-in-the-loop (HITL) support: Manual intervention/approval where needed.

## Tech Stack

- LangGraph for agent workflows
- Gemini API for content generation
- Python for orchestration
- LLM-as-Judge for output evaluation

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/your-username/content-creation-agent.git
cd content-creation-agent

# 2. (Optional) Create a virtual environment
python -m venv .venv
source .venv/bin/activate   # For Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the pipeline
python main.py
