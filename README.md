# SettleWise AI

### Smart Expense Sharing & Financial Intelligence Platform

AI-powered expense management platform using ML, NLP, and GenAI for smart bill splitting, predictive analytics, and financial insights.

## 1. Project Overview

SettleWise AI is an AI-powered group expense management platform inspired by applications like Splitwise. It helps friends, roommates, colleagues, and travel groups manage shared expenses, split bills, track balances, and settle debts efficiently.

The platform combines traditional expense management with NLP, Machine Learning, and Generative AI to make expense tracking smarter and easier.

## 2. Problem Statement

When people share expenses, tracking who paid, who owes money, and how much each member should contribute becomes difficult.

Common problems include:

- Manual expense calculations.
- Confusion about who owes whom.
- Difficulty tracking multiple group expenses.
- Lack of spending insights.
- Time-consuming settlement calculations.

**Our Solution:** SettleWise AI provides a centralized platform to record expenses, automatically calculate individual shares, simplify debts, and provide intelligent financial insights.

## 3. Key Features

### Core Features

- User Registration and Login
- Create and Manage Groups
- Invite Group Members
- Add, Edit and Delete Expenses
- Equal, Exact, Percentage and Unequal Splitting
- Automatic Balance Calculation
- Who Owes Whom Tracking
- Debt Simplification
- Settlement and Payment History
- Expense Dashboard and Analytics

### AI/ML Features

- NLP-based Natural Language Expense Entry
- Automatic Expense Category Prediction
- Spending Anomaly Detection
- Monthly Expense Forecasting
- Smart Expense Search
- AI Financial Assistant (Final Development Stage)
- Receipt Scanning using OCR (Advanced Stage)

## 4. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Authentication | JWT, bcrypt |
| Machine Learning | Scikit-learn |
| NLP | spaCy, NLTK |
| Data Processing | Pandas, NumPy |
| Data Visualization | Recharts |
| OCR | PaddleOCR / Tesseract |
| GenAI | Ollama + Qwen / Llama |
| Deployment | Docker, Railway / Render |

**Note:** Ollama and the local LLM assistant will be integrated in the final development stage. The core application and ML/NLP features will work independently.

## 5. Project Folder Structure

```text
SettleWise-AI/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── hooks/
│       ├── services/
│       ├── context/
│       └── utils/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── repositories/
│   │   └── main.py
│   ├── migrations/
│   ├── tests/
│   └── requirements.txt
│
├── ai_engine/
│   ├── nlp/
│   ├── ml/
│   │   ├── categorization/
│   │   ├── anomaly_detection/
│   │   └── forecasting/
│   ├── genai/
│   ├── receipt_ocr/
│   ├── datasets/
│   ├── notebooks/
│   ├── trained_models/
│   └── evaluation/
│
├── docs/
│   ├── architecture.md
│   ├── database_schema.md
│   └── api_documentation.md
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## 6. Application Workflow

1. User registers and logs in.
2. User creates a group and invites members.
3. Members add their shared expenses.
4. System calculates each member's share.
5. Dashboard displays balances and pending dues.
6. Members settle their outstanding amounts.
7. NLP and ML features provide intelligent expense insights.
8. The final-stage AI assistant answers financial questions using verified backend data.

## 7. Local Development Setup

### Prerequisites

- Python 3.11+
- Node.js and npm
- PostgreSQL
- Git
- Visual Studio Code

### Backend Setup

```bash
cd backend
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
pip install -r requirements.txt
```

Configure your PostgreSQL database and backend `.env` file before starting the server.

Start backend:

```bash
uvicorn app.main:app --reload
```

- Backend URL: http://127.0.0.1:8000
- API Documentation: http://127.0.0.1:8000/docs

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

- Frontend URL: http://localhost:5173

### Database

Create a PostgreSQL database and configure its connection string in the backend `.env` file. Use `.env.example` as the configuration template.

## 8. Team Collaboration

- **Frontend Development:** React.js and Tailwind CSS
- **Backend Development:** FastAPI and API integration
- **AI/ML Development:** NLP, ML models, GenAI and OCR
- **Database, Testing and Deployment:** PostgreSQL, testing and Docker

All team members will work on separate feature branches and integrate changes through pull requests.

### Git Branch Strategy

- `main` – Stable and production-ready code.
- `dev` – Main development and integration branch.
- `feature/frontend` – Frontend development.
- `feature/backend` – Backend development.
- `feature/ai-ml` – AI/ML development.
- `feature/database` – Database and related development.

All feature branches should be merged into `dev` through Pull Requests after review and testing.

## 9. Development Roadmap

| Phase | Work |
|---|---|
| Week 1 | Planning, setup and architecture |
| Week 2 | Authentication and groups |
| Week 3 | Expenses, splitting and settlements |
| Week 4 | Dashboard and analytics |
| Week 5 | NLP expense parser |
| Week 6 | ML models and evaluation |
| Week 7 | Ollama AI assistant and OCR |
| Week 8 | Testing, deployment and documentation |

## 10. Project Objective

To build a reliable, scalable and intelligent expense-sharing platform that reduces manual calculations, simplifies group settlements, and uses AI/ML to provide meaningful financial insights.

---
**Project Name:** SettleWise AI

**Category:** Full Stack Development + Artificial Intelligence + Machine Learning + Generative AI

**Architecture:** Frontend + Backend + AI/ML Engine


