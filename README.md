# GitReviewAI

AI-powered pull request reviewer that detects security vulnerabilities, performance bottlenecks, and code quality issues before they reach production. Automatically analyzes every PR using Gemini AI and provides actionable fixes.

## Features

- **Security Auditing** — Detects SQL injection, XSS, hardcoded secrets, and OWASP Top 10 vulnerabilities
- **Performance Analysis** — Identifies slow queries, N+1 problems, memory leaks, and inefficient algorithms
- **Code Quality Scoring** — Enforces coding standards and provides maintainability, security, and performance scores
- **AI-Powered Fixes** — Each issue includes a clear explanation, suggested fix, and improved code snippet
- **PR History** — Track and revisit past reviews with risk summaries

## Architecture

```
User → Frontend (React + Vite) → Backend API (FastAPI) → GitHub API (fetch diff)
                                                      ↘ Gemini AI (analyze code)
                                                      ↘ SQLite DB (store results)
```

## Tech Stack

### Backend
- FastAPI (Python)
- SQLAlchemy (ORM)
- SQLite
- google-genai SDK

### Frontend
- React 18
- TypeScript
- Vite
- Tailwind CSS v4
- Axios

### AI/ML
- Google Gemini 2.5 Flash

## Project Structure

```
GitReviewAI/
├── backend/
│   ├── analyzers/
│   │   ├── bandit_runner.py
│   │   └── semgrep_runner.py
│   ├── database/
│   │   ├── database.py
│   │   └── models.py
│   ├── ai_review.py
│   ├── github_service.py
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Landing.jsx
│   │   │   ├── Analyzer.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/sathvikagudise/GitReviewAI-.git
cd GitReviewAI
```

### Set Up Environment Variables

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env` and add your keys:

```
GEMINI_API_KEY=your_gemini_api_key
GITHUB_TOKEN=your_github_token
```

### Create Virtual Environment

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Backend

```bash
uvicorn main:app --reload --port 8000
```

### Run Frontend

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

## Results

Paste a GitHub PR URL (e.g. `https://github.com/vercel/next.js/pull/93936`) into the analyzer and click **Run Analysis**. GitReviewAI will:

1. Fetch the PR diff via GitHub API
2. Analyze it with Gemini AI
3. Return security, performance, and maintainability scores
4. List all detected issues with severity levels, explanations, and suggested fixes

## Screenshots

![Landing Page](./screenshots/landing.png)
![Analyzer Page](./screenshots/analyzer.png)
![Review Results](./screenshots/results.png)

## Future Improvements

- GitHub App integration for automatic PR comment reviews
- Support for GitLab and Bitbucket
- Custom rule engine for organization-specific policies
- CI/CD pipeline integration (GitHub Actions)
- User authentication and team workspaces

---

**Author:** Gudise Sathvika  
**LinkedIn:** [linkedin.com/in/sathvikayadav](https://linkedin.com/in/sathvikayadav)  
**GitHub:** [github.com/sathvikagudise](https://github.com/sathvikagudise)  
**Email:** sathvikayadav3@gmail.com
