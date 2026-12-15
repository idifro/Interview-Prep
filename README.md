# Interview Prep: 30-Week Study Plan

A structured, self-paced plan (Dec 2026 – Jul 2027) for preparing for senior **GenAI Engineer**, **Forward Deployed Engineer (FDE)** and **Computer Vision** roles. It combines interview fundamentals, deployment/MLOps skills, GenAI/agent systems, system design, and a public proof-of-work portfolio.

## Repository structure

```
.
├── interview-prep-plan/   # The plan itself (Markdown, Obsidian-friendly)
│   ├── 00 Hub.md                  # Entry point: overview, timeline, key decisions
│   ├── 01 30-week tracker.md      # Weekly tasks with status (used daily)
│   ├── 02 Week 1 plan and log.md  # Detailed Week 1 plan + log
│   ├── 02a Week by week.md        # Week-by-week breakdown
│   ├── 03 Curriculum.md           # Tracks, Gap 1 (D1–D13) and Gap 2 (G1–G13) modules
│   ├── 03a Topic map.md           # Topic map
│   ├── 03b Deep-ML map.md         # Deep-ML practice problem map
│   ├── 04 Proof of work.md        # GitHub repos, flagship projects, LinkedIn calendar
│   ├── 05 Resume and intros.md    # Resume rebuild, STAR/CARL stories, intros
│   ├── 06 Job search.md           # Target companies, compensation, search strategy
│   ├── 07 Routine and fitness.md  # Daily schedule and fitness goals
│   ├── 08 Resource tracker.md     # Books, courses and sources with status
│   ├── 09 Interviewer review.md   # Plan reviewed from a senior interviewer's view
│   ├── 10 Original list and review.md
│   └── 11 Syllabus gap analysis.md
└── Week-N/Day-N/          # Hands-on Jupyter notebooks per day
    ├── 00_python_gaps.ipynb
    ├── 01_dsa_week1_arrays_hashing.ipynb
    ├── 02_probability_week1.ipynb
    ├── 03_react_paper_and_loop.ipynb
    ├── 04_langgraph_agent_walkthrough.ipynb
    └── python-revision/   # Python revision notes (Jupyter Book)
```

## How to use

1. Start at [interview-prep-plan/00 Hub.md](interview-prep-plan/00%20Hub.md).
2. Each day, open the **30-week tracker**, find the current week, complete today's row and update its status.
3. Work through the matching notebooks under `Week-N/Day-N/`.

**Weekly cadence** (~75 min on weekdays, two 3-hour weekend build blocks):

| Day | Focus |
| --- | --- |
| Mon | Foundations (math, ML, CV, LLMs) |
| Tue | GenAI / agents (ReAct, MCP, RAG, evals, guardrails) |
| Wed | Deployment (serving, Docker, Triton, K8s/AKS, vLLM) |
| Thu–Fri | Distributed systems & ML system design |
| Weekend | Portfolio builds, resume, timed builds |

Buffer weeks: 7, 14, 21, 28.

## Running the notebooks

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter numpy pandas matplotlib langgraph
jupyter lab
```

Install additional packages per notebook as needed.

## Reference books

The plan draws on (not included in this repo — obtain your own copies):

- *AI Engineering* — Chip Huyen
- *Designing Machine Learning Systems* — Chip Huyen
- *Designing Data-Intensive Applications* — Martin Kleppmann
- *Inference Engineering*
- *Learning OpenCV 4 Computer Vision with Python* — Howse & Minichino

## License

Personal study material. Notes and notebooks are free to reuse for learning; third-party content belongs to its respective owners.
