# Legal Petition Drafting Agent

> **AI-Powered Legal Document Automation System**

An intelligent full-stack application that transforms scanned legal complaints and supporting documents into professionally drafted, court-ready petitions using advanced AI pipelines. Built specifically for Indian Drugs & Cosmetics Act cases with support for both Defense (quashing prosecution) and Prosecution (establishing liability) petitions.

![Tech Stack](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)

---

## 🎯 Project Overview

This system automates the complex process of drafting legal petitions by:
- Extracting text from scanned legal documents using GPT-4o Vision OCR
- Analyzing 100+ checklist questions to identify procedural defects
- Generating chronological timelines and fact narrations
- Drafting legal grounds and pleadings tailored to Defense or Prosecution
- Retrieving relevant case law precedents using vector similarity search
- Composing complete petition documents with all required sections

**Built for**: Legal professionals, law firms, and legal tech companies
**Use Case**: Indian Drugs & Cosmetics Act litigation (expandable to other domains)

---

## ✨ Key Features

### 🔍 **Intelligent OCR & Document Processing**
- GPT-4o Vision-based OCR for high-accuracy text extraction from scanned documents
- Parallel processing with memory-optimized pipeline (2GB RAM compatible)
- Crash recovery with page-level checkpointing
- Support for multiple document types (DOC-2, DOC-2A, DOC-3, DOC-4)
- Automatic download from R2 cloud storage when files are not locally available

### 📋 **Comprehensive Checklist Analysis**
- Evaluates 100+ High Court checklist questions automatically
- Identifies procedural defects for Defense petitions
- Confirms compliance for Prosecution complaints
- Confidence scoring for each answer
- Generates structured analysis table for legal review

### 📅 **Timeline & Narration Generation**
- Extracts all dates and events from documents chronologically
- Generates defense-oriented or prosecution-oriented fact narrations
- Context-aware prompts tailored to petition type
- Anti-hallucination safeguards to prevent fabricated information

### ⚖️ **Legal Grounds Drafting**
- Automated identification of legal grounds based on checklist findings
- Separate prompt engineering for Defense vs. Prosecution perspectives
- Cites relevant sections of Drugs & Cosmetics Act and Rules
- Generates legal pleadings with proper structure and format

### 🔎 **Case Law Retrieval**
- Vector similarity search using Pinecone (1536-dim embeddings)
- GPT-powered re-ranking for relevance optimization
- Top-10 judgment recommendations per case
- Seamless integration with judgment database

### 📄 **Draft Composition & Export**
- Generates complete petition with all sections:
  - Index
  - Synopsis
  - Dates & Events Timeline
  - Narration of Facts
  - Legal Pleadings
  - Grounds
  - Prayer
  - Checklist Analysis
- Exports to MS Word (.docx) format
- Clean copy without superscripts or citations (ready for manual citation insertion)

### 🔄 **Background Processing**
- APScheduler-based task orchestration
- Automatic step queuing and dependency resolution
- Stale step recovery on server restart
- Real-time status tracking via REST API
- Graceful error handling with detailed logging

### 👥 **Multi-User Support**
- JWT-based authentication with secure password hashing (bcrypt)
- User-specific case isolation
- Protected API routes
- Session management with token refresh

### 🎨 **Modern Frontend**
- React 19 with TypeScript
- shadcn/ui component library with Radix UI primitives
- TailwindCSS for responsive design
- Real-time case status updates
- Document upload with progress tracking
- File download management

---

## 🏗️ Architecture

### **Backend Stack**
```
FastAPI (REST API)
├── SQLAlchemy ORM + PostgreSQL (data persistence)
├── Alembic (database migrations)
├── OpenAI GPT-4o (OCR, analysis, drafting)
├── Pinecone (vector search for case law)
├── APScheduler (background task processing)
├── PyMuPDF (PDF manipulation)
├── python-docx (Word document generation)
├── Cloudflare R2 (cloud file storage)
└── JWT Authentication (python-jose + passlib)
```

### **Frontend Stack**
```
React 19 + TypeScript
├── Vite (build tool & dev server)
├── React Router v7 (client-side routing)
├── TanStack Query (server state management)
├── Axios (HTTP client)
├── shadcn/ui + Radix UI (component library)
├── TailwindCSS v4 (styling)
├── Lenis (smooth scrolling)
└── React Hook Form + Zod (form validation)
```

### **Database Schema**
- **Users** - Authentication and user management
- **Cases** - Case metadata with status tracking (NEW → RUNNING → REVIEW → FINAL)
- **Documents** - Uploaded files with SHA-256 checksums and R2 URLs
- **DocumentPages** - OCR-extracted text per page
- **CaseSteps** - Pipeline step tracking (QUEUED → RUNNING → DONE/FAILED)
- **ChecklistAnswers** - Checklist question responses
- **DraftSections** - Generated petition sections
- **Judgments** - Legal precedent database
- **JudgmentMatches** - Case-judgment similarity mappings

---

## 🚀 Getting Started

### **Prerequisites**

| Requirement | Version | Notes |
|------------|---------|-------|
| Python | 3.11+ | Backend runtime |
| Node.js | 18+ | Frontend build |
| PostgreSQL | 14+ | Database server |
| Poetry | 1.8+ | Python dependency management |
| OpenAI API Key | - | GPT-4o access required |
| Pinecone Account | - | Vector database (free tier works) |

### **1. Clone Repository**

```bash
git clone <repository-url>
cd Petition_agent
```

### **2. Backend Setup**

```bash
# Install Python dependencies
poetry install

# Create database
createdb petition_law

# Configure environment variables
cp .env.example .env
# Edit .env with your API keys and database credentials

# Run migrations
poetry run alembic upgrade head

# (Optional) Load judgment data
poetry run python scripts/load_judgments_csv.py judgments.csv
poetry run python scripts/ingest_judgments.py

# Start backend server
poetry run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### **3. Frontend Setup**

```bash
cd frontend

# Install dependencies
npm install

# Configure API endpoint
echo "VITE_API_URL=http://localhost:8000" > .env

# Start development server
npm run dev
```

### **4. Access Application**

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs (Swagger UI)

---

## 📦 Environment Variables

### **Backend (.env)**

```bash
# Environment
ENVIRONMENT=development
DEBUG=true

# Database
DB_URL=postgresql+psycopg2://postgres:password@localhost:5432/petition_law

# Authentication
SECRET_KEY=<generate-with-openssl-rand-hex-32>

# OpenAI
OPENAI_API_KEY=sk-your-openai-api-key

# Pinecone
PINECONE_API_KEY=your-pinecone-api-key
PINECONE_ENV=us-east-1-aws
PINECONE_INDEX=judgments

# Google Cloud Vision (optional - GPT-4o Vision used by default)
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json

# Cloudflare R2 Storage (optional)
R2_ACCOUNT_ID=your-account-id
R2_ACCESS_KEY_ID=your-access-key
R2_SECRET_ACCESS_KEY=your-secret-key
R2_BUCKET_NAME=your-bucket-name
R2_PUBLIC_URL=https://your-public-url.r2.dev

# CORS
CORS_ORIGINS=["http://localhost:5173"]

# Rate Limiting
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_PERIOD=60
```

### **Frontend (.env)**

```bash
VITE_API_URL=http://localhost:8000
```

---

## 🔄 API Workflow

### **End-to-End Case Processing**

```bash
# 1. Sign up / Login
curl -X POST http://localhost:8000/auth/signup \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"secure123","full_name":"John Doe"}'

# 2. Create a case
curl -X POST http://localhost:8000/cases/ \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{"title":"ABC vs State","petition_type":"DEFENSE","court":"High Court"}'

# 3. Upload complaint document
curl -X POST http://localhost:8000/documents/ \
  -H 'Authorization: Bearer <token>' \
  -F "case_id=<case-id>" \
  -F "doc_type=DOC2_COMPLAINT" \
  -F "file=@complaint.pdf"

# 4. Upload annexures
curl -X POST http://localhost:8000/documents/ \
  -H 'Authorization: Bearer <token>' \
  -F "case_id=<case-id>" \
  -F "doc_type=DOC2A_ANNEXURES" \
  -F "file=@annexures.pdf"

# 5. Start processing
curl -X POST http://localhost:8000/documents/start-processing \
  -H 'Authorization: Bearer <token>' \
  -F "case_id=<case-id>"

# 6. Monitor progress
curl http://localhost:8000/cases/<case-id> \
  -H 'Authorization: Bearer <token>'

# 7. Download outputs
curl http://localhost:8000/cases/<case-id>/download/draft_petition.docx \
  -H 'Authorization: Bearer <token>' -O
```

---

## 🧩 Project Structure

```
petition_agent/
├── app/
│   ├── main.py                    # FastAPI application entry point
│   ├── config.py                  # Configuration and settings
│   ├── middleware.py              # Rate limiting, logging, error handling
│   ├── schedules.py               # APScheduler task orchestration
│   ├── auth/                      # JWT authentication
│   │   ├── dependencies.py        # Auth guards
│   │   ├── schemas.py            # Pydantic models
│   │   └── security.py           # Password hashing, token generation
│   ├── db/
│   │   ├── models.py             # SQLAlchemy ORM models
│   │   ├── session.py            # Database session management
│   │   └── base.py               # Base model class
│   ├── routers/
│   │   ├── auth.py               # Authentication endpoints
│   │   ├── cases.py              # Case CRUD operations
│   │   └── documents.py          # Document upload/processing
│   ├── tasks/                     # AI pipeline modules
│   │   ├── ocr_pipeline.py       # GPT-4o Vision OCR
│   │   ├── dates_pipeline.py     # Date extraction & narration
│   │   ├── checklist_pipeline.py # 100+ question evaluation
│   │   ├── grounds_pipeline.py   # Legal grounds drafting
│   │   ├── judgment_search.py    # Pinecone retrieval
│   │   ├── caselaw_pipeline.py   # Case law integration
│   │   ├── draft_composer.py     # Final DOCX generation
│   │   ├── annexure_pipeline.py  # Annexure processing
│   │   ├── qa_recheck.py         # Quality assurance
│   │   └── final_export.py       # ZIP packaging & R2 upload
│   └── utils/
│       ├── file_io.py            # File operations
│       └── r2_storage.py         # Cloudflare R2 integration
├── frontend/
│   ├── src/
│   │   ├── App.tsx               # Root component
│   │   ├── main.tsx              # Entry point
│   │   ├── api/                  # API client layer
│   │   │   ├── client.ts         # Axios instance
│   │   │   ├── auth.ts           # Auth API calls
│   │   │   ├── cases.ts          # Case API calls
│   │   │   └── documents.ts      # Document API calls
│   │   ├── auth/                 # Auth context & guards
│   │   ├── components/           # Reusable UI components
│   │   └── pages/                # Route pages
│   │       ├── Dashboard.tsx     # Case list view
│   │       ├── NewCase.tsx       # Case creation form
│   │       ├── CaseDetail.tsx    # Case detail & status
│   │       ├── SignIn.tsx        # Login page
│   │       └── SignUp.tsx        # Registration page
│   ├── package.json
│   └── vite.config.ts
├── migrations/                    # Alembic database migrations
├── scripts/                       # Utility scripts
│   ├── load_judgments_csv.py     # Import judgments from CSV
│   └── ingest_judgments.py       # Upload to Pinecone
├── data/                          # Generated outputs (per case)
├── pyproject.toml                 # Python dependencies
├── alembic.ini                    # Alembic configuration
├── .env.example                   # Environment template
└── README.md                      # This file
```

---

## 🔐 Security Features

- **Authentication**: JWT tokens with secure password hashing (bcrypt + PBKDF2)
- **Authorization**: User-based access control for all case operations
- **Rate Limiting**: Per-IP request throttling (configurable)
- **Input Validation**: Pydantic schemas for all API requests
- **SQL Injection Protection**: SQLAlchemy ORM with parameterized queries
- **CORS Configuration**: Whitelist-based origin control
- **File Upload Security**: SHA-256 checksum verification, max 4 documents per case
- **Error Handling**: Production mode hides internal error details

---

## 🧪 Testing & Development

### **Database Queries**

```sql
-- View all cases
SELECT id, title, status, petition_type, created_at FROM cases;

-- Check step progress for a case
SELECT step_name, status, started_at, finished_at 
FROM case_steps 
WHERE case_id = '<case-id>' 
ORDER BY created_at;

-- View checklist answers
SELECT question_id, answer, confidence 
FROM checklist_answers 
WHERE case_id = '<case-id>' 
ORDER BY question_id;
```

### **Reset a Failed Step**

```sql
DELETE FROM case_steps WHERE case_id = '<case-id>' AND step_name = 'OCR';
```

### **Manual Step Queuing**

```sql
INSERT INTO case_steps (case_id, step_name, status) 
VALUES ('<case-id>', 'OCR', 'QUEUED');
```

---

## 📊 Pipeline Architecture

```
Document Upload
    ↓
OCR (GPT-4o Vision)
    ↓
├─→ Annexure Index Extraction
│
└─→ Dates & Narration
        ↓
    Checklist (100+ questions)
        ↓
    Grounds & Legal Pleadings
        ↓
    Case Law Search (Pinecone)
        ↓
    Draft Composition
        ↓
    QA Recheck
        ↓
    Grammar Correction
        ↓
    Annexure Processing
        ↓
    Final Export → R2 Upload
        ↓
    Case Status: FINAL
```

**Each step runs every 2 minutes via APScheduler** until all cases are processed.

---

## 🌐 Deployment

### **Backend (Production)**

```bash
# Using Gunicorn with Uvicorn workers
gunicorn app.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --timeout 300

# Or with Docker
docker build -t petition-agent-backend .
docker run -p 8000:8000 --env-file .env petition-agent-backend
```

### **Frontend (Production)**

```bash
# Build static assets
npm run build

# Serve with nginx or deploy to Vercel/Netlify
```

### **Database Migrations**

```bash
# Create a new migration
poetry run alembic revision --autogenerate -m "description"

# Apply migrations
poetry run alembic upgrade head
```

---

## 🛠️ Tech Highlights

### **AI/ML Integration**
- **GPT-4o Vision**: High-quality OCR with legal document specialization
- **GPT-4o Text**: Context-aware legal drafting with anti-hallucination prompts
- **OpenAI Embeddings**: text-embedding-3-small for semantic search
- **Pinecone Vector DB**: Cosine similarity search with 1536 dimensions
- **Prompt Engineering**: Separate prompts for Defense vs. Prosecution perspectives

### **Performance Optimizations**
- **Parallel OCR**: ThreadPoolExecutor with 2 workers (2GB RAM optimized)
- **Crash Recovery**: Page-level checkpointing in database
- **Rate Limit Handling**: Exponential backoff retry for OpenAI API
- **Lazy File Loading**: Downloads from R2 only when needed
- **Memory Management**: Explicit garbage collection after image processing

### **Code Quality**
- **Type Safety**: Python type hints + TypeScript strict mode
- **Error Handling**: Try-catch blocks with detailed logging
- **Database Transactions**: Atomic commits with rollback on failure
- **API Documentation**: Auto-generated OpenAPI/Swagger specs
- **Code Organization**: Modular design with clear separation of concerns

---

## 📝 License

This project is proprietary software developed for legal automation purposes.

---

## 👨‍💻 Developer

**Raghav Khandelwal**

*Full-Stack Developer | AI/ML Engineer | Legal Tech Enthusiast*

This project demonstrates expertise in:
- Full-stack web development (FastAPI + React)
- AI/ML integration (OpenAI GPT-4, Vector Search)
- Database design and ORM usage
- RESTful API design
- Authentication & Authorization
- Background task processing
- Cloud storage integration
- Production deployment practices

---

## 🙏 Acknowledgments

Built with modern tools and frameworks:
- [FastAPI](https://fastapi.tiangolo.com/) - High-performance Python web framework
- [OpenAI](https://openai.com/) - GPT-4o for OCR and text generation
- [Pinecone](https://www.pinecone.io/) - Vector database for semantic search
- [React](https://react.dev/) - Component-based UI library
- [shadcn/ui](https://ui.shadcn.com/) - Beautiful component library
- [TailwindCSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Poetry](https://python-poetry.org/) - Python dependency management
- [Vite](https://vitejs.dev/) - Lightning-fast frontend tooling

---

**Note**: This application is designed for Indian legal professionals working on Drugs & Cosmetics Act cases. The AI prompts and checklist are specifically tailored for this domain but the architecture is extensible to other legal areas.
