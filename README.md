# TwinMind AI

A private, single-owner starter application for scheduled discussions between OpenAI and Google Gemini.

## What it does
- Alternates OpenAI and Gemini turns in a bounded background cycle.
- Stores transcripts, queued topics, and candidate memory notes in SQLite.
- Feeds recent discussion and candidate notes into later turns.
- Provides a password-protected dashboard to start/pause the worker and inspect transcripts.
- Uses session cookies, CSRF tokens, HTTPS-only cookies by default, and basic in-process login throttling.

**Important:** This is retrieval-based operational memory, not model-weight training. The models do not permanently change their underlying weights. Notes are unverified candidates, not facts. Independent web research and automatic source verification are not implemented in this version.

## Deployment target
This package includes a Dockerfile and a Render Blueprint (`render.yaml`). Render is an alternative to Railway. The blueprint requests an always-on paid web service and a persistent disk mounted at `/data`; the free web tier is not suitable for a continuously running worker or persistent SQLite storage.

## Required environment variables
Set these in the host's private environment settings, never in chat or source control:
- `ADMIN_PASSWORD`: unique password, at least 16 characters.
- `SESSION_SECRET`: random secret, at least 32 characters.
- `OPENAI_API_KEY` and `GEMINI_API_KEY`: provider API keys.
- `OPENAI_MODEL`: default `gpt-6.3-astra`; your OpenAI API project must have access to it.
- `GEMINI_MODEL`: default `gemini-2.5-flash`; confirm availability in your Google AI Studio project.
- `DATABASE_PATH`: set to `/data/twinmind.db` when using the included Render disk.
- `COOKIE_HTTPS_ONLY`: keep `true` on hosted HTTPS deployments.

The Render Blueprint generates `SESSION_SECRET` automatically. You must provide the other secret values through Render's dashboard after creating the service.

## Local testing
Python 3.11+ is required. Copy `.env.example` to `.env`, set the required values, install requirements, then run:

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

For local HTTP testing only, set `COOKIE_HTTPS_ONLY=false`. Do not use that setting on a public deployment.

## Operational and security limitations
- This is a starter, not a security-audited production system.
- Login throttling is in-memory and resets when the process restarts; use an identity-aware access layer or stronger rate limiting before broader exposure.
- Run one app instance only: the worker and SQLite design are not configured for multiple replicas.
- Use a paid always-on service and persistent disk. Do not deploy to a sleeping/serverless host.
- Set provider spending limits and alerts. The worker can incur ongoing API charges.
- The app does not yet include web search, source-based fact checking, exports, or automatic data deletion.
- Review provider data retention and privacy settings before storing sensitive material.
