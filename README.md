# AROVA

AROVA is a local-first community health documentation prototype for ASHA workers. It provides patient and household records, visit documentation, voice transcription, structured reports, follow-ups, and a read-only patient report portal.

## Requirements

- Node.js 22.13 or newer. The API uses Node's built-in SQLite support.
- A Gemini API key for the API server.
- Gnani credentials are optional; they enable speech features.

## Run locally

Clone the GitHub repository and enter its folder:

```sh
git clone https://github.com/namyum-oss/AROVA.git
cd AROVA
```

Then set up your local copy:

1. Copy `.env.example` to `.env` in the project root.
2. Add your own `GEMINI_API_KEY` to `.env`. The API requires it to start. Keep the key private: `.env` is excluded from Git, and the key is read by the server rather than the browser.
3. Install dependencies with `npm ci`.
4. Start the frontend and API with `npm run dev`.
5. Open the Vite URL printed in the terminal (usually `http://localhost:5173`) and allow microphone access when prompted.

The API listens on `127.0.0.1:3001` during local development. It loads the root `.env` at startup and stops with a clear error if `GEMINI_API_KEY` is missing. Gnani credentials are optional; add them to your local `.env` only if you want to use the speech features.

## Accounts and records

- ASHA workers can create accounts and sign in with a username and password. Each worker's patient, visit, and reminder records are kept in their own workspace.
- A worker can set a patient password from that patient's record. Patients sign in with their patient ID and password to view their profile and saved reports.
- Sessions last up to 12 hours and are held in server memory; users must sign in again after the API process restarts.
- Data is stored in SQLite at `server/arova.sqlite`. On first startup, legacy `server/data.json` records are imported into SQLite; the JSON file remains as a backup.
- The browser keeps a local copy of worker data and queues changes while the API is unavailable, then retries synchronization after reconnection.

## Voice and report workflow

- Live speech-to-text uses Gnani Prisma v3.0 when `GNANI_API_KEY` is configured and an internet connection is available.
- If a worker records while offline, the audio is queued in browser storage and submitted for transcription when the connection returns. The transcript is then added to the corresponding visit for review.
- Reports are generated on the server with Gemini from the visit transcript. Patient/profile identifiers are replaced locally before the transcript is sent, then restored locally in the generated report.
- Reports contain structured visit details and are saved with the visit. Workers can review, correct by voice, read the report aloud, undo a correction, and confirm the report. Speech correction requires an internet connection and `GNANI_API_KEY`. Read-back uses the Vachana TTS endpoint and requires an internet connection plus `GNANI_TTS_API_KEY` or a key with TTS access in `GNANI_API_KEY`.
- Transcription language is selected in Settings. Review the transcript and generated report before saving or sharing; the app does not replace clinical review.

## Configuration

### API server

Use the root `.env.example` as a starting point. Configure these server variables in Render:

| Variable | Requirement | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | Required | Server-side Gemini report generation. |
| `GEMINI_MODEL` | Optional | Selects the Gemini model; defaults to `gemini-3.8-flash`. |
| `GNANI_API_KEY` | Optional | Gnani speech-to-text and voice corrections. |
| `GNANI_TTS_API_KEY` | Optional | TTS credential; when omitted, the server may use `GNANI_API_KEY`. |
| `GNANI_TTS_MODEL` | Optional | TTS model selection. |
| `GNANI_TTS_VOICE` | Optional | Read-back voice selection. |
| `READBACK_INCLUDE_NAME` | Optional | Whether read-back includes the patient's name; defaults to false. |
| `FRONTEND_ORIGINS` | Optional | Comma-separated exact frontend origins, including Vercel preview origins if needed. |

Never add secret values to frontend variables, source files, or Git. Do not paste keys into issues or chats.

### Frontend and deployment

- Vercel serves the frontend and uses `vercel.json` to proxy `/api/*` requests to the Render service. This keeps API authentication cookies first-party.
- The production frontend uses the Render URL configured in `src/api.ts`; `VITE_API_URL` is optional and is mainly used for direct speech WebSocket connections if the Render URL changes.
- For Render, use `npm ci` as the build command and `npm run api` as the start command. The service listens on Render's `PORT`.
- Mount persistent storage at the directory containing `server/arova.sqlite`; otherwise a restart or redeploy may remove database records.
- After changing the Render URL, update `vercel.json` and the Vercel `VITE_API_URL` setting, then redeploy the frontend.

## Development commands

```sh
npm run dev      # Start Vite and the local API
npm test         # Run the existing API and extraction tests
npm run build    # Type-check and build the production frontend
npm run preview  # Preview the built frontend locally
```

## Scope and privacy

AROVA is a prototype for documentation, not a diagnostic or treatment system. Generated reports must be reviewed by a qualified clinician before they are used for care decisions. Do not enter real patient information in demos or development. The community dashboard displays record activity; it does not make medical predictions.
