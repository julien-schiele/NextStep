# **NextStep — JSON-driven Progression Engine**

**NextStep — Progress one day at a time.**  

> **A generic, JSON-driven progression engine with user tracking, designed to power multiple products from the same core backend.**  

This repository is a **portfolio project demonstrating production-grade backend design**, not a toy app. The sports example is only a **use case** — the real product is a **reusable progression platform**.

#### ⚠️ Disclaimer ####
All program content is for demonstration purposes only. **NextStep** is a progression engine demo and should not be used as professional fitness advice. Users are responsible for their own health and safety.

---

## 🎯 Vision & Problem Statement

Most progression applications suffer from:

* **Over-modeled databases** that are rigid and hard to evolve  
* **Hard-coded business logic** that breaks with real user behavior  

In reality:

* Users don’t follow strict calendars  
* Progress happens in **cycles**, not fixed schedules  
* Programs need **structure + flexibility**  

👉 **NextStep solves this by separating:**

* **Program definition (JSON blueprint)** — immutable, reusable, versioned  
* **User progression tracking (relational state)** — minimal, consistent, auditable  

---

## 🧠 Core Concepts

### 1️⃣ Program — *The Blueprint*

* Defined once, stored as structured JSON (`program.content`)  
* Describes sessions, cycles, rules, and progression  
* Independent of any specific user  

### 2️⃣ UserProgram — *User instance of a Program*

* Links a user to a program  
* Tracks lifecycle: `active | completed | abandoned`  

### 3️⃣ UserProgramSession — *Execution state*

* Stores what the user actually did  
* Minimal data: session index, cycle count, completion state  
* Supports analytics and product learning  

---

## 🔁 Cycles, Not Calendars

Programs are organized around **cycles**:

* A cycle defines required session types (e.g., 3 climbing + 2 flex)  
* Users choose **when** to perform sessions  
* A cycle completes only when requirements are met  
* Rest days are implicit, not enforced  

This mirrors real-world behavior and avoids brittle scheduling logic.

---

## 🏗️ Architecture Overview

* **Auth app:** UUID-based users, timestamped  
* **Program app:** Programs + Exercises + translations  
* **Tracking app:** UserProgram, UserProgramSession, UserProgramFeedback  

**Design principles:**

* Minimal relational schema  
* Business rules live in JSON + service layer  
* API-first design  
* Clear separation between blueprint and execution  

---

## 🛠️ Tech Stack

* **Backend:** Django 5.2 + Django REST Framework  
* **Auth:** JWT (SimpleJWT)  
* **API:** REST with auto-generated OpenAPI / Swagger docs (drf-yasg)  
* **Database:** PostgreSQL with JSONB-first design  
* **Driver:** Psycopg 3  
* **Infra:** Docker + Docker Compose  
* **Config:** `.env`-based configuration  
* **Testing:** Factory Boy + Faker for test data generation  
* **Identifiers:** UUID everywhere  
* **Timestamps:** UTC everywhere  

---

## 📦 Example Program (excerpt)

Programs are structured JSON interpreted server-side:

```json
{
  "version": 1,
  "sessions": [
    {
      "session": 1,
      "focus": "fitness",
      "sequences": [
        [{ "exercise": "mobility", "value": 10 }],
        [{ "exercise": "push_up", "value": 10 }, { "exercise": "squat", "value": 15 }]
      ]
    },
    {
      "session": 2,
      "focus": "climbing",
      "sequences": [
        [{ "exercise": "easy_traverse", "value": 10 }],
        [{ "exercise": "basic_boulder", "value": 8 }]
      ]
    }
  ],
  "repeat": { "cycles": 2, "progression": { "push_up": { "increment": 2, "per_cycle": 1 } } }
}
````

---

## ✅ Key Takeaways

NextStep demonstrates how to:

* Build a **flexible progression engine**
* Avoid over-modeling
* Centralize business logic in JSON/service layer
* Scale across multiple product verticals
* Design for long-term evolution

---

## 🚧 Current Status

* Backend API: **complete and functional**
* Swagger documentation: **available**
* Frontend (Next.js): **complete and functional**
* AI Coach (v2): generates a private workout from the bodyweight catalog with OpenAI, behind 4 layers of cost guardrails (see below)
* Production-ready design, intentionally minimal in scope

---

## 🤖 AI Coach (v2)

Logged-in users describe a goal, level, sessions per week, duration and constraints; the coach
builds a program from **existing catalog exercises only** (the model sees short catalog keys,
validated against the database) and the user saves it to *My programs* as a private program.

Cost guardrails, in request order:
1. DRF throttling: 5 requests/min and 10/hour per user.
2. Global rolling-24h token cap (`AI_GLOBAL_DAILY_TOKEN_LIMIT`).
3. Per-user rolling-24h quota (`AI_USER_DAILY_TOKEN_LIMIT`, `AI_USER_DAILY_MAX_GENERATIONS`); demo accounts have their own limits and pool.
4. Prompt ≤ `AI_MAX_PROMPT_TOKENS` (counted with tiktoken) and output capped at `AI_MAX_OUTPUT_TOKENS`.

The OpenAI account runs on prepaid credit; when it is exhausted the coach switches itself off
for everyone and emails `ADMIN_EMAIL`. Every attempt is recorded in `AIUsageLog` (tokens, cost,
status), never the prompt or the answer.

How it was designed and built, with diagrams: [`docs/AI_FEATURE_SYNTHESIS.md`](docs/AI_FEATURE_SYNTHESIS.md).
Specification: [`docs/v2-ai-coach-spec.md`](docs/v2-ai-coach-spec.md); technical reference:
[`apps/ai_coach/README.md`](https://github.com/julien-schiele/NextStep_BE/blob/main/apps/ai_coach/README.md) in the backend repo.

---

## 🚀 Getting Started

Clone the repository with submodules

```bash
git clone --recurse-submodules https://github.com/julien-schiele/NextStep.git
cd NextStep
```
Create a `.env` file at the root of the project:

```env
# ── PgAdmin ──────────────────────────────────────────────────────────────────
PGADMIN_DEFAULT_EMAIL=an_email
PGADMIN_DEFAULT_PASSWORD=a_password

# ── Database ──────────────────────────────────────────────────────────────────
POSTGRES_DB=nextstep
POSTGRES_USER=nextstep
POSTGRES_PASSWORD=replace-with-strong-password
DB_ENGINE=django.db.backends.postgresql
DB_HOST=database
DB_PORT=5432

# ── Django ────────────────────────────────────────────────────────────────────
DJANGO_SECRET_KEY=replace-with-generated-secret-key
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,django,0.0.0.0

# ── CORS / CSRF ───────────────────────────────────────────────────────────────
CORS_ALLOWED_ORIGINS=http://localhost:3000
CSRF_TRUSTED_ORIGINS=http://localhost:3000

# ── Email ────────────────────────────────────────────────────────────
EMAIL_HOST="smtp-server"
EMAIL_PORT="1025"

# ── Frontend ──────────────────────────────────────────────────────────────────
NEXT_PUBLIC_API_URL=http://localhost:8000/api
NEXT_SERVER_API_URL=http://django:8000/api

# ── URLs ──────────────────────────────────────────────────────────────────────
FE_HOST_URL=http://localhost:3000
BE_HOST_URL=http://localhost:8000

# ── AI Coach ──────────────────────────────────────────────────────────────────
# Empty key = AI Coach disabled (503). All AI_* settings and their defaults:
# see .env.example and docs/v2-ai-coach-spec.md
OPENAI_API_KEY=
AI_MODEL_NAME=gpt-5.4-mini
AI_GLOBAL_DAILY_TOKEN_LIMIT=50000
AI_USER_DAILY_TOKEN_LIMIT=5000
AI_USER_DAILY_MAX_GENERATIONS=3
```

`.env.example` (dev) and `.env.prod.example` (prod) list every variable. Never commit the real
`.env`, `.env.prod` or `.env.prod.local`: they hold secrets such as `OPENAI_API_KEY`.

Then run:

```bash
docker-compose up --build
```

API will be available via Swagger at [http://localhost:8000/api/docs/](http://localhost:8000/api/docs/)

### Deploying the AI Coach

1. Add `OPENAI_API_KEY` (and any `AI_*` override) to `.env.prod` on the VPS; `ADMIN_EMAIL` and the email settings must work, they carry the "credit exhausted" alert.
2. Push a `v*` tag: CI runs the tests, builds the images, and the VPS pulls them.
3. On start, the backend entrypoint applies the migrations (`ai_coach`, `programs`) and creates the cache table used by throttling; the image already contains the tiktoken encoding, so no network access is needed for token counting.

---

## 👤 About Me

Senior Fullstack Engineer / Tech Lead with experience in:

* Clean architecture  
* Scalable backend design  
* Product-driven engineering  
* Working in remote and international environments (startups, SMEs, ESN, and companies of 300+ employees)  

This portfolio project reflects my professional approach to reusable platform design.

---

## 📬 Contact

🔗 LinkedIn: [Julien Schiélé](https://www.linkedin.com/in/julien-schiele-lead-developer-full-stack/)

Open to remote freelance missions and contract work.
