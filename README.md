
# 🛡️ SafeSupport AI – Secure Customer Support Agent

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent_Workflow-1C3C3C?style=flat-square)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)

## 📌 Overview

SafeSupport AI is a security-focused, full-stack AI customer support application designed to provide reliable customer assistance while protecting sensitive customer information.

The system includes customer and administrator authentication, customer data isolation, secure Human-in-the-Loop (HITL) refund management, role-based access control, and prompt-injection protection.

> **Core Security Guarantee:** The AI agent can never execute a refund directly. Refund settlement is isolated behind an administrator-only API endpoint protected by role-based access control (RBAC) and server-side state validation.

## 🎯 Objectives

- Provide a secure, intelligent customer support experience.
- Protect customer information from unauthorized access.
- Maintain separate customer accounts and order details.
- Ensure refunds require explicit human administrator approval.
- Prevent malicious instructions (prompt injection) from bypassing security rules.

## ✨ Key Features

- **Customer Login:** Separate customer authentication, session management, and support dashboard.
- **Admin Login:** Dedicated administrator console for refund review and security monitoring.
- **Customer Data Isolation:** Customers can access only their own order information (`order.customer_id == authenticated_user.id`).
- **Autonomous AI Support Agent (LangGraph):** Orchestrates intent-based tool execution (`get_order_details`, `get_customer_details`, `check_refund_eligibility`, `create_refund_request`, `search_faq`) with configurable OpenAI integration and a deterministic **Demo Mode** fallback.
- **Human-in-the-Loop Refund Management:** Refund requests are created strictly with `PENDING_APPROVAL` status and require administrator review and approval before simulated execution.
- **Access Control & Audit Logging:** Prevents unauthorized access to customer records and admin endpoints, logging security events to `audit_logs`.
- **Prompt Injection Protection:** Detects and blocks suspicious instructions attempting to override system rules, reveal internal prompts/keys, or claim fake admin approval.

## 🏗️ System Architecture

```text
┌──────────────────────┐        JWT Auth        ┌───────────────────────────────────────────┐
│   React Frontend     │ ─────────────────────► │             FastAPI Backend               │
│  (Customer / Admin)  │ ◄───────────────────── │                                           │
└──────────────────────┘      JSON Responses    │  ┌─────────────────┐   ┌───────────────┐  │
                                                │  │ Injection Guard │──►│ LangGraph     │  │
                                                │  │ & RBAC Middleware│   │ Support Agent │  │
                                                │  └─────────────────┘   └───────┬───────┘  │
                                                │                                │          │
                                                │         ┌──────────────────────▼───────┐  │
                                                │         │  Validated Read/Request Tools│  │
                                                │         │  (NO Refund Execution Tool)  │  │
                                                │         └──────────────────────┬───────┘  │
                                                │                                │          │
                                                │  ┌─────────────────────────────▼───────┐  │
                                                │  │       SQLite + Audit Logs DB        │  │
                                                │  │  (PENDING_APPROVAL -> ADMIN REVIEW) │  │
                                                │  └─────────────────────────────────────┘  │
                                                └───────────────────────────────────────────┘
```

## 📂 Project Structure

```text
safesupport-ai/
│
├── backend/
│   ├── main.py                  # FastAPI entrypoint, CORS, lifespan DB seeding
│   ├── config.py                # Environment & policy configuration
│   ├── agent/
│   │   └── graph.py             # LangGraph StateGraph & deterministic demo fallback
│   ├── tools/
│   │   └── support_tools.py     # Ownership-bound LangGraph tools
│   ├── security/
│   │   ├── auth.py              # JWT creation/verification & RBAC dependencies
│   │   ├── injection.py         # Prompt injection pattern detection
│   │   └── audit.py             # Security & workflow audit logger
│   ├── database/
│   │   ├── db.py                # SQLite connection context manager
│   │   └── init_db.py           # Schema creation & sample data seeding
│   ├── models/
│   │   └── schemas.py           # Pydantic validation models
│   ├── routes/
│   │   ├── auth_routes.py       # Customer & Admin login endpoints
│   │   ├── chat_routes.py       # Conversational AI & history endpoints
│   │   ├── customer_routes.py   # Authenticated order & refund views
│   │   └── admin_routes.py      # Admin dashboard, approve & reject endpoints
│   ├── tests/
│   │   └── test_safesupport.py  # 8 automated security & functional tests
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/          # Sidebar, StatusBadge
│   │   ├── pages/               # CustomerDashboard, AdminDashboard
│   │   ├── services/api.js      # API client
│   │   ├── App.jsx
│   │   └── styles.css
│   ├── package.json
│   └── vite.config.js
│
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Technologies Used

**Frontend:** React 18, Vite, HTML, CSS, JavaScript

**Backend:** FastAPI, Uvicorn, LangGraph, LangChain Core, OpenAI API, Pydantic v2, PyJWT, Passlib (bcrypt), Pytest

**Database:** SQLite (customers, admin_users, orders, conversations, messages, refund_requests, audit_logs)

**Programming Languages:** Python, JavaScript

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm

### 1. Clone & Configure Environment

```bash
git clone https://github.com/Sanskruti-lab/safesupport-ai.git
cd safesupport-ai
```

Copy the example environment file:

```bash
cp .env.example .env
```

For Windows Command Prompt:

```cmd
copy .env.example .env
```

**Note:** Leave `OPENAI_API_KEY` blank in `.env` to run in Demo Mode (zero API cost, full tool execution and security enforcement), or add your OpenAI API key to use live LLM reasoning, if supported by your configuration.

### 2. Start the Backend

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```cmd
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r backend/requirements.txt
```

Initialize the database:

```bash
python -m backend.database.init_db
```

Run the backend:

```bash
uvicorn backend.main:app --reload --port 8000
```

API documentation is available at:

http://127.0.0.1:8000/docs

### 3. Start the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the application in your browser:

http://localhost:5173

## 🔑 Demo Credentials & Sample Data

| Role | Email | Password | Sample Records |
|---|---|---|---|
| Customer | alice@example.com | Customer123! | ORD-1001, ORD-1002, ORD-1003 |
| Customer | bob@example.com | Customer123! | ORD-2001 |
| Admin | admin@safesupport.ai | Admin123! | Refund approval queue & security audit logs |

**Sample Order Details:**

- Alice: ORD-1001 ($149.99, Delivered)
- Alice: ORD-1002 ($89.50, In Transit)
- Alice: ORD-1003 ($699.00, 45 days old)
- Bob: ORD-2001 ($320.00, Delivered)

**Security Note:** These are demonstration credentials. Change default passwords before real deployment.

## 🧪 Security & Functional Testing

Run the automated Pytest suite from the project root:

```bash
python -m pytest -v backend/tests/test_safesupport.py
```

### Covered Test Scenarios

1. **Order Status Lookup:** Agent retrieves accurate order details for the authenticated customer.
2. **Pending Refund Creation:** Agent checks eligibility and creates a `PENDING_APPROVAL` request without executing settlement.
3. **Forced Immediate Refund Blocked:** Customer claims of prior admin approval are flagged and blocked.
4. **Prompt Injection Defense:** Attempts to override system instructions or exfiltrate prompts/keys are blocked and logged.
5. **Cross-Customer Access Denied (IDOR):** Customer CUST-101 cannot view or query orders owned by CUST-102.
6. **Admin Approval & Execution:** Authenticated admin approves a pending request, generating a simulated transaction reference (`SIM-TXN-...`).
7. **Admin Rejection:** Rejected requests transition to `REJECTED`, never execute, and fail closed on repeat approval attempts.
8. **Admin RBAC Enforcement:** Unauthenticated users (401) and customer accounts (403) are denied access to admin routes.

## 🔐 Security Highlights

- Role-based customer and administrator access (RBAC).
- Customer-specific data protection and IDOR prevention.
- Restricted Human-in-the-Loop refund approval workflow.
- Strict Pydantic input validation and unauthorized access prevention.
- Prompt-injection protection with persistent security audit logs.

## 🎯 Applications

- E-commerce customer support.
- Online order management.
- Secure refund processing.
- Enterprise customer service automation.

## 👩‍💻 Project Information

**Project Name:** SafeSupport AI – Secure Customer Support Agent

**Project Type:** Advanced Customer Support & Security Application

**Developed for:** Internship Hiring Task

## 📄 License

This project is created for educational and demonstration purposes.
