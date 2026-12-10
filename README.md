
# 🐟 FISHTOOL

### FastAPI Interactive Shell Tool

**FISHTOOL** is a developer-friendly CLI tool designed to simplify FastAPI backend development. It automates project scaffolding, model and router generation, database migrations, route registration, and endpoint inspection — all from your terminal.

Now featuring **Agent Nemo**, an AI-powered backend assistant that understands natural language and helps you build your backend faster.

---

## ✨ Features

- 🏗️ **Project Scaffolding** — Generate a clean, organized FastAPI project structure.
- 🧩 **Model Generation** — Automatically create SQLModel-based database models.
- 🚏 **Router Generation** — Generate CRUD endpoints for your models.
- 🔗 **Automatic Registration** — Automatically register new routers in `main.py`.
- 📋 **Endpoint Inspector** — List all registered API endpoints with their HTTP methods and paths.
- 🗄️ **Database Migrations** — Generate, apply, and rollback Alembic migrations.
- 🤖 **Agent Nemo AI** — Build and manage your backend using natural language.
- ⚡ **Interactive CLI** — Manage your entire backend directly from the terminal.

Designed for speed, consistency, and zero boilerplate fatigue.

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/amiel103/fishtool.git
cd fishtool
```

Initialize FISHTOOL:

```bash
py fishtool.py init
```

---

## 🚀 Getting Started

### 1. Create a New FastAPI Project

```bash
python fishtool.py new
```

This generates the following project structure:

```text
app/
├── main.py
├── database.py
├── dependencies.py
├── routers/
├── models/
└── internal/
```

### 2. Generate a Model and Router

```bash
python fishtool.py makemodel users
```

This automatically:

- Creates `app/models/users.py` with a SQLModel class.
- Creates `app/routers/users.py` with CRUD endpoints.
- Registers the router in `main.py`.

### 3. List Registered Endpoints

```bash
python fishtool.py list
```

Example output:

```text
📋 Registered Endpoints:
------------------------------------------------------------
| Router | Method | Path        |
|--------|--------|-------------|
| users  | GET    | /           |
| users  | POST   | /           |
| users  | GET    | /{item_id}  |
| users  | PUT    | /{item_id}  |
| users  | DELETE | /{item_id}  |
------------------------------------------------------------
Total: 5 endpoints
```

---

## ⚡ Development Commands

### Run the Development Server

```bash
py fishtool.py serve
```

### Create Database Migrations

```bash
py fishtool.py makemigrations "add user table"
```

FISHTOOL uses Alembic autogeneration to:

- Detect database schema changes.
- Identify non-nullable columns.
- Prompt for default values when required.
- Automatically store the latest migration reference.

### Apply Migrations

```bash
py fishtool.py migrate
```

### Rollback the Last Migration

```bash
py fishtool.py rollback
```

Downgrades the database by one migration revision.

---

# 🤖 Agent Nemo — Your AI Backend Assistant( Experimental Beta )
*switch to branch agent for more tools*

*Meet your intelligent backend development companion.*

**Agent Nemo** is an AI-powered assistant integrated into FISHTOOL that allows you to interact with your FastAPI project using natural language.

Instead of manually executing multiple CLI commands, simply describe what you want to build, and Nemo will create an execution plan using the available FISHTOOL tools.

### 🧠 What Can Nemo Do?

- Generate database models.
- Create CRUD routers.
- Assist with backend development tasks.
- Execute supported FISHTOOL operations.
- Translate natural language requests into structured actions.

### ⚙️ Configure Agent Nemo

Agent Nemo uses Google's Gemini API.

**Step 1 — Get Your API Key**

Obtain an API key from [Google AI Studio](https://aistudio.google.com/).

**Step 2 — Create an Environment File**

Create a `.env` file in your project directory.

**Step 3 — Add Your Gemini API Key**

```env
GEMINI_API_KEY=your_gemini_api_key
```

**Step 4 — Install Required Dependencies**

```bash
pip install google-genai python-dotenv
```

### 🐠 Start Agent Nemo

Launch the interactive AI assistant:

```bash
python fishtool.py talk
```

### 💬 Interact With Nemo

Once started, you'll see the Agent Nemo interface:

```text
🐠 AGENT NEMO AI v1.0
Your AI backend development assistant.

     _    __
   /  \ /  / _____  __    ____ _____
  /    \ / /  __/ /   \/    /_  __ \
 /  /\   / /  __/ /  /\__/  / / /_/ /
/ _/ /__/ /____/ /__/   /__/  \____/

Type 'exit' to quit.

FISH > Create a User model with CRUD endpoints.
```

Simply describe the backend functionality you want.

### 🔍 How Agent Nemo Works

Nemo doesn't immediately execute your request. It first analyzes your instructions and generates a structured execution plan.

**Example Request:**

```text
FISH > Create a User model with CRUD endpoints.
```

**AI Response:**

```text
AI > I have a plan to execute.

- create_model: {"name": "User"}

Execute this plan? (y/n):
```

**Review and approve the plan:**

```text
y
```

Once approved, FISHTOOL executes the corresponding Python tool.

> 💡 You remain in control: Agent Nemo presents its proposed operations before execution.

---

## 🐟 Why Choose FISHTOOL?

| Benefit | Description |
|---------|-------------|
| ⚡ Faster Development | Automates repetitive backend tasks. |
| 🧹 Clean Structure | Maintains an organized FastAPI project. |
| 🤖 AI Integration | Build backend functionality using natural language. |
| 🗄️ Migration Support | Simplifies database schema management. |
| 🛠️ Extensible | Supports adding custom templates, models, and CLI commands. |

Perfect for:

- Solo developers.
- Small development teams.
- FastAPI beginners.
- Developers who want to reduce repetitive boilerplate.

---

## 🛣️ Philosophy

FISHTOOL exists to remove friction from backend development, not replace understanding.

Automate the repetitive work. Focus on building great software.

**Build faster. Stay organized. Let Nemo handle the boilerplate.** 🐠

---

## 📜 License

MIT License © 2025 Amiel
