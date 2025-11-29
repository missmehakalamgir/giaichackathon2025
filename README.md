# GiaI Hackathon 2025

Short description
-----------------
This repository contains the submission for the GiaI Hackathon 2025. It includes source code, datasets (or example data), documentation, and instructions to reproduce the results.

Project overview
----------------
- Problem: Briefly describe the problem you are solving (e.g., "Automated image captioning for low-resource languages").
- Approach: Summarize your approach and key ideas (model architecture, data sources, main algorithms).
- Results: High-level summary of performance, demo link, or screenshots (if available).

Repository structure
--------------------
- /src — Source code and scripts
- /data — Example data or instructions to download datasets
- /notebooks — Jupyter notebooks for exploration and analysis
- /models — Saved model checkpoints (or instructions where to find them)
- README.md — This file
- LICENSE — License file (add if available)
- CONTRIBUTING.md — Contribution guidelines (optional)

Getting started
---------------
These steps get you a copy of the project running locally.

Prerequisites
- Python 3.8+ (or Node.js if applicable)
- pip or conda
- Git

Install and setup
1. Clone the repo:
   git clone https://github.com/missmehakalamgir/giaichackathon2025.git
2. Enter the project directory:
   cd giaichackathon2025
3. (Python example) Create and activate a virtual environment:
   python -m venv .venv
   source .venv/bin/activate   # macOS/Linux
   .venv\Scripts\activate      # Windows
4. Install dependencies:
   pip install -r requirements.txt
5. Download or place necessary data in the /data folder (see scripts or /data/README for specifics).

Running the project
-------------------
- Train a model:
  python src/train.py --config config/train.yaml
- Run inference:
  python src/infer.py --checkpoint models/best.ckpt --input data/example.jpg
- Launch a demo/local server:
  python src/app.py

Replace the example commands above with the actual scripts and flags your project uses.

Contributing
------------
Contributions are welcome! Please:
1. Open an issue describing the bug or feature request.
2. Fork the repo and create a branch: git checkout -b feature/name
3. Open a pull request describing your changes.

License
-------
Add a LICENSE file (e.g., MIT) or state the license here.

Contact
-------
Maintainer: @missmehakalamgir
Email: (add contact email if desired)

Requirements

You are required to complete a unified book project using Claude Code and Spec-Kit Plus. The core deliverables are:

1. AI/Spec-Driven Book Creation: Write a book using Docusaurus and deploy it to GitHub Pages. You will use Spec-Kit Plus ( https://github.com/panaversity/spec-kit-plus/ ) and Claude Code ( https://www.claude.com/product/claude-code ) to write the book.

2. Integrated RAG Chatbot Development: Build and embed a Retrieval-Augmented Generation (RAG) chatbot within the published book. This chatbot, utilizing the OpenAI Agents/ChatKit SDKs, FastAPI, Neon Serverless Postgres database, and Qdrant Cloud Free Tier, must be able to answer user questions about the book's content, including answering questions based only on text selected by the user.

3. Participants will receive points out of 100, for base functionality defined above.

4. Participants can earn up to 50 extra bonus points by creating and using reusable intelligence via Claude Code Subagents and Agent Skills in the book project.

5. Participants can receive up to 50 extra bonus points if they also implement Signup and Signin using https://www.better-auth.com/ At signup you will ask questions from the user about their software and hardware background. Knowing the background of the user we will be able to personalize the content.

6. Participants can receive up to 50 extra bonus points if the logged user can personalise the content in the chapters by pressing a button at the start of each chapter.

7. Participants can receive up to 50 extra bonus points if the logged user can translate the content in Urdu in the chapters by pressing a button at the start of each chapter.

Suggested commit message
------------------------
Add README

Notes
-----
- Replace placeholders (problem, approach, run commands) with project-specific details before final submission.
- If you want, I can include badges (build, license, coverage) or a short demo GIF at the top.
