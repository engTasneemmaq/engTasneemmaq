# Hi, I'm Tasnim 👋

### Software Engineer | AI Code Evaluation, LLMs & RAG | Go & Python

I'm Tasnim Ali Makableh, a software engineer based in Amman, Jordan. I build benchmarks for AI coding agents and develop applications that retrieve information, cite sources, and help people review AI-generated answers.

[LinkedIn](https://www.linkedin.com/in/tasneem-maqableh-1b9515249/) · [Email](mailto:engineer.ai.developer78@gmail.com) · [Featured projects](#featured-projects)

## Current work at G2i

**Software Engineer – AI Code Quality & Evaluation** · Contract · 2026–Present

I turn feature requests in open-source Go repositories into tasks for AI coding agents. Two examples are scheduling jobs that depend on one another and letting users save a restore plan and apply it later.

- **Design the task.** I define expected behavior, write a reference implementation, and identify edge cases that could break existing workflows.
- **Test the solution.** I build offline Docker environments and run integration tests, API contract checks, and static analysis with `golangci-lint`. I verify that the new tests fail on the original code and pass on the reference solution.
- **Review the patch.** I check AI-generated changes for race conditions, goroutine leaks, missed errors, and backward compatibility issues.
- **Calibrate the evaluator.** I compare LLM judge scores with human reviews, investigate disagreements, and refine the scoring criteria.

## Featured projects

### [EvalGate](https://github.com/engTasneemmaq/evalgate) · [Live demo](https://evalgate.onrender.com/)

Compare two versions of an AI system before release. EvalGate runs the same checks on both sets of responses, flags regressions, and lets reviewers export decisions as JSON. The demo uses fictional, prerecorded responses.

**Go · React · PostgreSQL · Docker**

### [Hybrid RAG Knowledge Assistant](https://github.com/engTasneemmaq/hybrid-rag-knowledge-assistant)

Combines BM25 keyword search and semantic search using Reciprocal Rank Fusion. Answers include source citations and line references so readers can check the evidence. The project includes retrieval evaluation and automated tests.

**Python · FastAPI · BM25 · Docker · pytest · GitHub Actions**

### [LLM Evaluation & Red-Team Lab](https://github.com/engTasneemmaq/llm-evaluation-red-team-lab)

Tests English and Arabic responses for factual accuracy, instruction following, valid JSON, and robustness to prompt changes. Generates HTML and JSON reports with scores, latency, and estimated cost.

**Python · pytest · Docker · CI**

### [QueuePilot](https://github.com/engTasneemmaq/queuepilot)

Classifies support tickets and leaves uncertain cases for human review. This local prototype saves corrections and includes API smoke tests and a small held-out evaluation.

**Next.js · TypeScript · Python · Naive Bayes · SQLite · Docker**

## Technical focus

- **Go systems programming** — CLI tools, concurrency, dependency graphs (DAGs), and atomic file operations
- **AI evaluation** — coding benchmarks, LLM-as-a-judge calibration, hallucination testing, and Arabic language quality, including Levantine Arabic
- **AI applications** — prompt design, hybrid retrieval, embeddings, and agent workflows
- **Web development** — REST APIs and React interfaces. At Menadevs, I used React Router v7, Emotion, and Vite.

## Technologies

![Go](https://img.shields.io/badge/Go-007D9C?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

- **AI and retrieval** — LangChain, Hugging Face, OpenAI API, Pinecone, ChromaDB
- **Data** — PostgreSQL, MongoDB, SQLite
- **Testing and delivery** — Git, GitHub Actions, Linux, pytest, Jest, golangci-lint, AWS

## Get in touch

I'm open to remote roles and international contracts in AI engineering, coding-agent evaluation, and backend development.

[LinkedIn](https://www.linkedin.com/in/tasneem-maqableh-1b9515249/) · [engineer.ai.developer78@gmail.com](mailto:engineer.ai.developer78@gmail.com)
