# Mendacia

**Mendacia** is a multimodal media forensics dashboard that analyzes video, PDF, and text content to detect and explain manipulative or deceptive media patterns. Rather than delivering a blunt "real or fake" verdict, Mendacia produces structured forensic reports that break down *how* a piece of media may be designed to mislead — flagging specific manipulation categories (fear amplification, urgency framing, visual-speech mismatch, and more), extracting timestamped claims, and surfacing cross-modal inconsistencies where what is said diverges from what is actually shown. Built at HackNCState 2026, it is designed for anyone who wants to think more critically about the content they consume.

---

## Architecture

Mendacia is organized into five layers that together take a raw media file from upload to forensic report.

```
┌─────────────────────────────────────────────────────┐
│  Frontend  (React + TypeScript + Tailwind)           │
│  Pages: HomePage, CitizenViewPage, ForensicLabPage  │
└──────────────────────┬──────────────────────────────┘
                       │ typed UI models
┌──────────────────────▼──────────────────────────────┐
│  Adapter Layer  (src/services/adapter.ts)            │
│  Normalizes raw API JSON → typed ForensicReport      │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP (fetch)
┌──────────────────────▼──────────────────────────────┐
│  API Layer  (src/services/api.ts)                    │
│  uploadEvidence · pollJobStatus · fetchAnalysis      │
└──────────────────────┬──────────────────────────────┘
                       │ REST (Flask + CORS)
┌──────────────────────▼──────────────────────────────┐
│  Backend  (Python + Flask)                           │
│  pipeline.py: Module A → Module B → Module C         │
│  llm_client.py · twelvelabs_client.py                │
└──────────────┬────────────────────┬─────────────────┘
               │                    │
┌──────────────▼──────┐   ┌─────────▼───────────────┐
│  TwelveLabs API      │   │  LLM  (Gemini / OpenAI)  │
│  Video indexing      │   │  Manipulation taxonomy   │
│  Transcript + scenes │   │  Claim extraction        │
│  Semantic search     │   │  Human-readable summary  │
└──────────────────────┘   └─────────────────────────┘
```

### Layer Details

**Frontend — React + TypeScript + Tailwind**
Three pages handle the full user journey. `HomePage` accepts video, PDF, or plain-text uploads and routes to the analysis flow. `CitizenViewPage` polls for job completion and renders a plain-language summary with confidence score and flag badges. `ForensicLabPage` exposes the full structured report, including scene-by-scene breakdowns, manipulation rationales, and cross-modal inconsistency flags. The UI is built with shadcn/ui components on a Radix UI + Tailwind foundation.

**Adapter Layer — `src/services/adapter.ts`**
A pure TypeScript normalization layer that converts the raw backend JSON (which may vary across pipeline modes) into a strict `ForensicReport` interface. It handles all field-name variations, confidence score scaling, timestamp formatting, and severity coercion so that UI components never need to deal with raw API shapes directly.

**API Layer — `src/services/api.ts`**
Thin fetch wrappers for the four backend endpoints. Handles multipart file uploads (routing `.mp4` vs. `.pdf`/`.txt` to the correct form field), job status polling, and report retrieval. All results pass through the Adapter Layer before reaching the UI.

**Backend — Python + Flask**
A Flask application with an in-memory async job queue. When a file is uploaded, a background thread runs the full three-module pipeline and stores the result against a `job_id`. Endpoints: `POST /api/upload`, `GET /api/job/<job_id>`, `GET /api/report/<job_id>`, and `GET /api/video/<job_id>`. Pydantic schemas validate every module's output before it flows to the next stage.

**External Services — TwelveLabs + LLM**
TwelveLabs (Marengo 3.0 / Pegasus 1.2) handles video ingestion: it produces a timestamped transcript, visual scene candidates, and semantic moment search results. The LLM (Gemini by default, OpenAI-compatible) drives Modules A and B — classification and claim extraction. When running in `MOCK_MODE=true` or without API keys, both services fall back to deterministic paths so the pipeline is always runnable.

---

## Cross-Modal Consistency Engine

The core differentiator of Mendacia is **Module C** (`backend/app/engine/consistency.py`), which checks whether what a speaker *says* is actually supported by what the video *shows*.

The engine works in three passes:

**1. Narrative vs. Visual Tone**
For each claim extracted by Module B, Module C looks up the corresponding video scene from TwelveLabs and compares the emotional register of the spoken text against the visual summary.

- If the claim contains escalation language ("riot", "chaos", "violence", "crisis") but the visual summary reflects calm ("organized", "peaceful", "orderly", "march"), the engine raises a **Visual-Narrative Escalation Mismatch** flag with `severity: high`. This is the classic propaganda pattern: alarming narration laid over mundane footage.
- If the visual description is intense ("fire", "explosion", "destruction", "blood") but the spoken claim is neutral and informational, the engine raises an **Emotional Imagery Amplification** flag with `severity: medium`. This captures the reverse tactic: alarming visuals under understated narration that avoids accountability.

**2. Corroboration Confidence**
If a claim uses escalation language but the visual metadata for that scene is absent or auto-generated (a fallback), the engine flags **Insufficient Visual Corroboration** (`severity: low`) — a transparency signal indicating that the cross-modal check could not be fully performed.

**3. Semantic Moment Alignment**
TwelveLabs semantic search identifies moments where the narration or on-screen text implies urgency or fear. Module C checks whether those moments have calm visual context; a mismatch produces a **Visual-Speech Mismatch** flag. This catches fear cues that the LLM-based modules might miss because they are embedded in video semantics rather than raw transcript text.

All flags are deduplicated by `(timestamp, flag_type, severity)` and validated against the `MismatchFlag` Pydantic schema before being included in the final `ForensicReport`. The resulting `confidence_score` (0–100) is a weighted sum of flag severities and Module A rationale confidences, and the `classification` label (`low-manipulation`, `propaganda-likely`, `manufactured-synthetic`, or `malicious-advertising`) is derived from the combination of detected categories and flag counts.

---

## Tech Stack

**Frontend**
- React 18, TypeScript, Vite
- Tailwind CSS v4, shadcn/ui, Radix UI primitives
- Lucide React icons, Recharts, Motion (Framer Motion v12)
- React Router v7

**Backend**
- Python 3.11+, Flask 3, Flask-CORS
- Pydantic v2 (schema validation)
- pypdf (PDF text extraction)
- python-dotenv, requests

**External APIs**
- TwelveLabs (Marengo 3.0 / Pegasus 1.2) — video indexing, transcript, semantic search
- Google Gemini 2.5 Flash Lite (default LLM) — manipulation classification, claim extraction, human-readable reports
- OpenAI-compatible endpoint also supported via `LLM_PROVIDER=openai`

---

## Running Locally

### 1. Clone the repo

```bash
git clone https://github.com/mpraneel/mendacia.git
cd mendacia
```

### 2. Backend setup

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the repo root (or `backend/.env`):

```env
# LLM provider — "gemini" or "openai"
LLM_PROVIDER=gemini
LLM_API_KEY=your_gemini_or_openai_key_here
GEMINI_MODEL=gemini-2.5-flash-lite

# TwelveLabs (leave TWELVELABS_INDEX_ID blank to auto-create)
TWELVELABS_API_KEY=your_twelvelabs_key_here
TWELVELABS_INDEX_ID=

# Set to true to run without any API keys (deterministic demo output)
MOCK_MODE=true

TWELVELABS_TIMEOUT=300
```

Start the backend:

```bash
cd backend
source .venv/bin/activate
python main.py
# Server starts at http://localhost:8000
```

You can verify the pipeline end-to-end with the smoke test script:

```bash
./backend/scripts/smoke_test.sh http://localhost:8000 /path/to/sample.mp4
```

### 3. Frontend setup

```bash
cd frontend
npm install      # or pnpm install
```

Create `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the dev server:

```bash
npm run dev
# App available at http://localhost:5173
```

### 4. Using mock mode

Set `MOCK_MODE=true` in your root `.env` to run the full pipeline without any API keys. The backend will use `backend/mock/sample_metadata.json` as its input and return a deterministic forensic report, which is useful for UI development and demos.

---

## Notes

- Jobs are held in memory only. Restarting the backend server clears all job state.
- Only `.mp4` video files, `.pdf`, and `.txt` documents are accepted by the upload endpoint.
- The `backend/uploads/` and `backend/reports/` directories are runtime artifacts and are gitignored.

---

## Credits

Built at **HackNCState 2026** as a team project.

Original hackathon repository: [rishimohandas/truthlens-dashboard](https://github.com/rishimohandas/truthlens-dashboard)
