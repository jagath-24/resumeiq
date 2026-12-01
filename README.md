# ResumeIQ

An AI-powered resume analyzer that scores your resume against a job description, identifies skill gaps, rewrites weak bullets, and gives section-by-section feedback — all in seconds.

---

## Features

- **Resume scoring** — Overall fit score, ATS readiness score, and keyword match percentage
- **Skill gap analysis** — Lists matched and missing skills extracted from the job description
- **Weak bullet rewriter** — Detects low-impact resume bullets and rewrites them in STAR + impact format
- **Section feedback** — Targeted feedback for Summary, Experience, Projects, Education, and Skills
- **Top 5 improvements** — Prioritized, actionable steps to strengthen the resume
- **Analysis history** — Logged-in users can review past analyses
- **PDF and DOCX support** — Upload either format; text is extracted automatically

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Tailwind CSS v4, shadcn/ui |
| Routing | Wouter |
| Server state | TanStack Query + tRPC |
| Backend | Node.js, Express |
| AI / LLM | Manus Forge API (OpenAI-compatible) |
| Database | MySQL via Drizzle ORM |
| File storage | Manus Forge Storage (S3-backed) |
| Auth | OAuth via Manus platform |
| Build | Vite (client), esbuild (server) |
| Package manager | pnpm |

---

## Project Structure

```
resumeiq/
├── client/          # React frontend
│   └── src/
│       ├── pages/       # Home, History, NotFound
│       ├── components/  # UI components (shadcn/ui + custom)
│       ├── hooks/       # Custom React hooks
│       └── lib/         # tRPC client, utilities
├── server/          # Express backend
│   ├── _core/       # Auth, LLM, storage, OAuth, env config
│   ├── resumeRoutes.ts  # /api/resumes/analyze endpoint
│   ├── routers.ts   # tRPC router
│   ├── db.ts        # Database connection
│   └── storage.ts   # File upload/download helpers
├── shared/          # Types shared between client and server
├── drizzle/         # DB schema and migrations
└── dist/            # Build output (git-ignored)
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm (`npm install -g pnpm`)
- MySQL database

### Installation

```bash
# Clone the repo
git clone https://github.com/jagath-24/resumeiq.git
cd resumeiq

# Install dependencies
pnpm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
# Server
NODE_ENV=production
PORT=3000

# App
VITE_APP_ID=resumeiq-local

# Auth / JWT
JWT_SECRET=your-secret-here
OAUTH_SERVER_URL=http://localhost:3000
OWNER_OPEN_ID=

# Database (MySQL)
DATABASE_URL=mysql://user:password@localhost:3306/resumeiq

# Manus Forge — injected automatically on Manus platform.
# For local dev, set placeholders; storage/AI features will
# error only when triggered, not on startup.
BUILT_IN_FORGE_API_URL=http://localhost:1
BUILT_IN_FORGE_API_KEY=placeholder
```

> **Note:** `BUILT_IN_FORGE_API_URL` and `BUILT_IN_FORGE_API_KEY` are provided automatically by the Manus deployment environment. The LLM-based analysis and file storage features require a real Forge endpoint.

### Build

```bash
pnpm build
```

Outputs to `dist/` — `dist/public/` for the frontend and `dist/index.js` for the server.

### Run

```bash
node dist/index.js
```

Server starts at **http://localhost:3000** (or the next available port).

### Development

```bash
pnpm dev
```

Runs the server with Vite middleware for hot module replacement.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/resumes/analyze` | Upload resume (PDF/DOCX) + job description, returns full analysis |
| `POST` | `/api/resumes/rewrite-bullet` | Rewrite a single resume bullet |
| `GET` | `/api/trpc/*` | tRPC endpoints (auth, history, system) |

### Analyze endpoint

**Request:** `multipart/form-data`
- `resume` — PDF or DOCX file (max 8 MB)
- `jobDescription` — Job description text (min 40 characters)
- `jobTitle` *(optional)* — Title of the target role

**Response:**
```json
{
  "analysisId": "...",
  "fileName": "resume.pdf",
  "jobTitle": "Senior Product Designer",
  "result": {
    "overallScore": 78,
    "atsScore": 86,
    "keywordMatchPercent": 71,
    "matchedSkills": ["Figma", "User research", "..."],
    "missingSkills": ["Accessibility", "Analytics", "..."],
    "weakBullets": [{ "original": "...", "issue": "...", "rewrite": "..." }],
    "sectionFeedback": { "summary": "...", "experience": "...", "..." },
    "top5Improvements": ["...", "..."]
  }
}
```

---

## Database

Drizzle ORM manages the schema. To generate and run migrations:

```bash
pnpm db:push
```

Requires `DATABASE_URL` to be set in `.env`.

---

## License

MIT
