# ⚡ AuraX: Unbiased Legal AI Decision Support

> Understand contracts without the jargon. Stay neutral. Decide confidently.

AuraX analyses legal documents such as rental agreements, employment contracts and terms of service with Google Gemini. It explains each clause neutrally from **both** parties' points of view, scores the overall risk, highlights risky sentences, pulls out deadlines and drafts emails, so you can understand a contract before you sign it.

A lighter Streamlit version of the same idea is in [sgr-6/SXAG002](https://github.com/sgr-6/SXAG002).

> AuraX provides AI-generated analysis for understanding purposes only. **It is not legal advice.** Consult a qualified lawyer before making legal decisions.

## Features

The landing page takes a **PDF, DOCX or TXT** file (drag and drop, up to 10 MB) or pasted text, plus the output language. The dashboard then has five sections:

| Section | What it does |
| --- | --- |
| **Analyze** | Overall **risk score** (0–100) on a circular gauge, a plain-language summary, a clause-by-clause breakdown (risk level LOW to CRITICAL, benefits and risks for Party A and Party B, a neutral insight and a fairness indicator), a balanced view, suggestions and missing-context notes. The document viewer highlights risky sentences in red and can be searched. **Voice playback** reads the summary aloud with the browser's speech synthesis, at adjustable speed. |
| **Critical Deadlines** | Extracts dates and time limits (termination, expiry, renewal, payment, notice and effective dates, "within N days") from the document text |
| **Translate** | Translates and summarises the analysis into Hindi, Kannada, Tamil, Telugu, Malayalam, Marathi, Bengali, Punjabi or Gujarati |
| **Chat** | Ask questions about the document, answered strictly from its content |
| **Email Draft** | Generates three emails: *Clarify Terms*, *Negotiate* and *Request Info* |

The analysis itself can be produced in English, Hindi, Kannada, Tamil, Telugu or Malayalam.

### Backend details

- Gemini via `@google/generative-ai`. The default model is `gemini-2.5-flash-lite` with a fallback model, exponential-backoff retries and a low temperature for consistent, neutral output. Override the models with `GEMINI_MODEL` and `GEMINI_FALLBACK_MODEL`.
- Document parsing with `pdf-parse` (PDF) and `mammoth` (DOCX). Up to 7,000 characters are sent per analysis.
- An in-memory LRU cache (40 entries, 1-hour TTL) skips repeat analyses of the same document and language.
- Helmet, compression, CORS and rate limiting (100 requests per 15 minutes on `/api`).

## Tech stack

**Frontend:** React 18, Vite 5, Tailwind CSS, Framer Motion, Zustand, Axios, react-dropzone, react-markdown, Lucide icons
**Backend:** Node.js, Express, Multer, pdf-parse, Mammoth
**AI:** Google Gemini

## Quick start

### 1. Install

```bash
git clone https://github.com/sgr-6/AuraX.git
cd AuraX
npm install            # installs concurrently for the root dev script
npm run install:all    # installs backend and frontend dependencies
```

### 2. Configure

```bash
cp backend/.env.example backend/.env
```

Set `GEMINI_API_KEY` in `backend/.env` to your own key from [Google AI Studio](https://aistudio.google.com/app/apikey). Optional settings: `GEMINI_MODEL`, `PORT` (default `3001`), `FRONTEND_URL` and `NODE_ENV`.

The frontend needs no configuration in development: Vite proxies `/api` to `http://localhost:3001`. For production, set `VITE_API_URL` in `frontend/.env` (see `frontend/.env.example`).

### 3. Run

```bash
npm run dev            # backend on :3001 and frontend on :5173 together
```

Or run them separately with `npm run dev` in `backend/` (nodemon) and in `frontend/` (Vite). Then open http://localhost:5173.

## API

| Method | Path | Body |
| --- | --- | --- |
| `GET` | `/health` | |
| `POST` | `/api/analyze` | multipart form: `document` (file), `language` |
| `POST` | `/api/analyze/text` | `{ text, language }` |
| `POST` | `/api/chat` | `{ message, history, documentContext, language }`, streamed reply |
| `POST` | `/api/chat/sync` | same body, JSON reply |
| `POST` | `/api/email/draft` | `{ analysisContext, risks, language }` |

## Project structure

```
AuraX/
├── package.json                 # root scripts: dev (both apps), install:all, build
├── backend/
│   └── src/
│       ├── index.js             # Express app, security middleware, routes
│       ├── routes/              # analyze.js, chat.js, email.js
│       └── services/            # llm.js (Gemini), parser.js (PDF/DOCX/TXT), cache.js (LRU)
└── frontend/
    └── src/
        ├── pages/
        │   ├── LandingPage.jsx  # upload or paste, language picker
        │   ├── Dashboard.jsx    # sidebar and section switcher
        │   └── sections/        # Analyze, Deadlines, Translate, Chat, Email
        ├── components/          # DocumentPanel, AnalysisCards, RiskScoreCard, ChatPanel, EmailDrafter, VoicePlayer
        ├── store/useStore.js    # Zustand state
        └── utils/api.js         # Axios API client
```

## Deployment

- **Frontend:** `npm run build` (outputs `frontend/dist`), then deploy it to any static host (for example Vercel) with `VITE_API_URL` pointing at the backend.
- **Backend:** run `npm start` in `backend/` on Render, Railway or similar, with `GEMINI_API_KEY`, `FRONTEND_URL` and `NODE_ENV=production` set.

## License

The code is released under the [MIT License](LICENSE).
