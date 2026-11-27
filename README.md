# Secmentum

A starter kit for timed, recorded online assessments. A candidate signs in with an access code, works through locked stages in order, and records camera and microphone with their consent. Everything the assessment contains (brand, stages, durations, questions) comes from one JSON file.

Recording is the interesting piece. Short MediaRecorder chunks are written to IndexedDB while a stage runs, so a dropped connection does not lose it, and the finished recording goes to a private Cloudflare R2 bucket as a WebM file along with an answer report. Without R2 credentials it runs in a demo mode that discards the recording at the end, so you can try the whole flow with no cloud account.

> Secmentum is a technical demo, not a hiring platform. It has no admin panel, database, scoring or tenant isolation, and it makes no hiring decisions.

## What is in it

- Stages unlock one at a time, each with a countdown that submits when time runs out.
- Recording starts only after explicit consent. Leaving fullscreen, switching tabs or losing the connection is detected during a stage.
- Uploads go to a private R2 bucket under random candidate IDs, never names or emails.
- Plain Express 5 and vanilla JavaScript on the client. Tests use the built-in `node:test` runner.

```mermaid
flowchart LR
    A[Sign in] --> B[Dashboard]
    B --> C[Recording consent]
    C --> D[Timed stage]
    D --> E{R2 configured?}
    E -- yes --> F[Upload video and answers]
    E -- no --> G[Discard recording]
    F --> H[Next stage or done]
    G --> H
```

## Run it

You need Node.js 20 or newer.

```bash
git clone https://github.com/ayanoglunorth/secmentum.git
cd secmentum
npm install
cp .env.example .env        # Windows: copy .env.example .env
npm start
```

Open `http://localhost:2500` and sign in with the development code `DEMO-ACCESS`.

## Make it your own assessment

Edit [`assessment.config.json`](assessment.config.json):

```json
{
  "brand": { "name": "Secmentum", "tagline": "A customizable internship assessment tool" },
  "stages": [
    {
      "id": 1,
      "title": "Work Style",
      "durationMinutes": 5,
      "questions": [
        { "id": 1, "text": "Your question", "options": ["Option A", "Option B"] }
      ]
    }
  ]
}
```

An empty `options` array gives a free-text answer. Stage IDs must be sequential from `1`.

## Configuration

| Variable | Needed for | Purpose |
| --- | --- | --- |
| `PORT` | | HTTP port, default `2500` |
| `ACCESS_CODE` | production | Candidate access code |
| `SESSION_SECRET` | production | Session signing secret, at least 32 random characters |
| `R2_ENDPOINT`, `R2_REGION`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME` | uploads | Private Cloudflare R2 bucket. Leave all blank for demo mode |

## API

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/config` | Public brand and storage status |
| `POST` | `/api/login` | Start a candidate session |
| `GET` | `/api/dashboard` | Candidate and stage progress |
| `GET` | `/api/stages/:id/questions` | Questions for the open stage |
| `POST` | `/api/stage/start` | Start the next stage |
| `POST` | `/api/upload` | Upload a WebM recording, up to 256 MB |
| `POST` | `/api/upload-answers` | Upload the answer report |
| `POST` | `/api/stage/complete` | Finish the active stage |

## Before real candidates

Recordings and answers are personal data. Get informed consent, keep the bucket private with least-privilege credentials, and define retention and deletion. The session store is in memory and the access code is a single shared value, so replace both. You will also want audit logging, rate limiting and the privacy notices your jurisdiction requires.

## Tests

```bash
npm test
npm audit --omit=dev
```

[MIT](LICENSE)
