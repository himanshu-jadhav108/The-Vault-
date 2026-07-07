# AI Personal Knowledge Vault

> An AI-powered intelligence layer over your own Google Drive — organizes,
> understands, and helps you search your digital life.

## Overview
AI Personal Knowledge Vault is a "second brain" that acts as an intelligence layer on top of a user's own Google Drive. It is not a file host — Google Drive is treated purely as durable, user-owned object storage. Every capability that makes the product valuable (organization, search, understanding, visualization, recall) is built by our application and never delegated to Drive's native UI.

The mental model for the user: *"My Drive is where my files physically live. The Vault is where I actually think about, find, and relive my digital life."*

## Tech Stack
- **Frontend**: Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui, Zustand, TanStack Query, Framer Motion
- **Backend**: FastAPI, Python 3.11+, SQLAlchemy
- **Database**: Supabase (PostgreSQL + pgvector)
- **Auth**: Google OAuth 2.0 (with PKCE)
- **Queue/Workers**: Redis-backed queue client
- **Storage**: User's Google Drive
- **Deployment**: Vercel (frontend), Render (backend + workers)

## Repository Structure
The repository is split into two primary components:
- `frontend/` - Next.js project following a component-based layout design.
- `backend/` - FastAPI project layered in a Router -> Service -> Repository design.

## Getting Started (Local Development)

### Prerequisites
- Node.js (LTS version)
- Python 3.11+
- Git

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate the virtual environment:
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   # Windows CMD
   .venv\Scripts\activate.bat
   # Linux/macOS
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Copy environment example file:
   ```bash
   cp .env.example .env
   ```
5. Run migrations (to be configured in subsequent steps):
   ```bash
   alembic upgrade head
   ```
6. Start the API server:
   ```bash
   python -m app.main
   ```
7. Start the background worker process:
   ```bash
   python -m app.workers.worker_main
   ```

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy environment example file:
   ```bash
   cp .env.example .env
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) with your browser.

## Documentation
This project is documentation-first. Before touching code, read:
- [01-vision-and-requirements.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/01-vision-and-requirements.md)
- [02-system-backend-frontend-architecture.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/02-system-backend-frontend-architecture.md)
- [03-ai-architecture-memory-tree-knowledge-graph.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/03-ai-architecture-memory-tree-knowledge-graph.md)
- [04-database-design.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/04-database-design.md)
- [05-api-documentation.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/05-api-documentation.md)
- [06-security.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/06-security.md)
- [07-deployment-and-performance.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/07-deployment-and-performance.md)
- [08-uiux-design-system-and-user-flows.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/08-uiux-design-system-and-user-flows.md)
- [09-roadmap-sprint-plan-and-milestones.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/09-roadmap-sprint-plan-and-milestones.md)
- [10-engineering-standards.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/10-engineering-standards.md)
- [11-reference-decisions-risks-glossary-readme.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/11-reference-decisions-risks-glossary-readme.md)

## Contributing
See Coding Standards in [10-engineering-standards.md](file:///d:/Projects/The%20Vault/ai-knowledge-vault-docs/10-engineering-standards.md) for coding style requirements and pull request guidelines.

## License
TBD
