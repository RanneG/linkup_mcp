# Stitch (HTTP bridge + handoff)

The **Stitch desktop app** lives in **[RanneG/stitch-app](https://github.com/RanneG/stitch-app)**. This folder holds **linkup_mcp** documentation for the Flask bridge, OAuth, and the product/repo split.

| Doc | Purpose |
|-----|---------|
| [MIGRATION.md](MIGRATION.md) | Checklist: what stays in linkup_mcp vs stitch-app, dependency profiles, phases. |
| [STATUS.md](STATUS.md) | Roadmap, voice intents, Google sign-in env notes. |

## Bridge runbook

**Intent:** keep the Stitch UI repo light while this repo owns the local backend surface: RAG, in-app help, OAuth/Gmail, subscriptions, face verification, health, CORS, and server-side STT fallback.

### Run locally

```bash
uv sync --extra stitch-bridge
python stitch_rag_bridge.py
```

The bridge binds `127.0.0.1:8765` by default. Start the UI from **stitch-app** and proxy `/api` to that origin. The root npm helpers in this repo (`npm run dev:browser`, `npm run dev:desktop`, `npm run build:stitch-web`, `npm run build:stitch-app`) forward to a sibling `../stitch-app` clone or `STITCH_APP_ROOT`.

### Route ownership

| Surface | Source of truth | Notes |
|---------|-----------------|-------|
| RAG + Help | `bridge/rag_routes.py`, `rag_runtime.py`, `rag_stitch_contract.py` | `POST /api/rag/stitch`, `POST /api/rag/stitch-help`, `GET /api/stitch-user-guide`. LLM work is serialized for local Ollama. |
| Health | `bridge/health.py` | `GET /health` and `GET /api/health` return the same payload, including Google OAuth, voice STT, and SPA serving status. |
| Voice STT fallback | `bridge/voice_routes.py`, `local_whisper_stt.py` | `POST /api/voice/transcribe` accepts raw WAV only, rejects tiny/non-WAV/over-2 MiB bodies, and serializes STT work. |
| Google OAuth + subscriptions | `stitch_auth/flask_routes.py` | Registered from `stitch_rag_bridge.py` when optional deps and env are available. |
| Face verification | `bridge/face_routes.py`, `face_verification/` | DeepFace/OpenCV imports stay behind the `stitch-bridge` extra. |
| CORS | `bridge/cors.py` | `STITCH_ALLOWED_ORIGINS` is read at import time after `.env` is loaded. |
| Optional built SPA | `bridge/spa.py` | Serves a built Stitch bundle only when a dist path is configured by the app shell. |

### Key environment knobs

| Variable | Use |
|----------|-----|
| `STITCH_RAG_BRIDGE_PORT` | Port for `stitch_rag_bridge.py` (`8765` default). |
| `STITCH_ALLOWED_ORIGINS` | Comma-separated origins allowed to receive CORS echoes. Defaults include local Vite/Tauri/bridge origins. |
| `STITCH_RAG_BRIDGE_MAX_BODY_BYTES` | Flask request cap; defaults to 64 MiB for face enrollment payloads. |
| `STITCH_VOICE_TRANSCRIBE` | Set `0`, `false`, `off`, or `no` to disable `/api/voice/transcribe`. |
| `STITCH_VOICE_STT_ENGINE` | `auto`, `whisper`, or `google`; `auto` prefers local Whisper when installed, then Google via `SpeechRecognition`. |
| `STITCH_WHISPER_MODEL`, `STITCH_WHISPER_DEVICE`, `STITCH_WHISPER_COMPUTE_TYPE` | Local Whisper settings used by `local_whisper_stt.py`. |
| `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET`, `STITCH_GOOGLE_REDIRECT_URI` | Google sign-in and Gmail discovery. See `ENV_TEMPLATE.md`. |

### Smoke tests

```bash
python -m unittest tests.test_bridge_routes -v
python -m unittest tests.test_stitch_auth_helpers -v
```

These tests skip cleanly without the `stitch-bridge` extra. When changing bridge JSON contracts, also update `packages/stitch-api-types` and run:

```bash
python -m unittest tests.test_rag_stitch_contract -v
npm run build:stitch-api-types
```

`stitch_rag_bridge.py` remains the public Python entrypoint and must keep exporting `app` and `register_stitch_spa_routes` for external Stitch launchers.
