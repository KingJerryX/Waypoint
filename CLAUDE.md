# Waypoint

FastAPI + Playwright + Gemini + React/Vite.

- When the browser hits a login wall, CAPTCHA or payment gate, pause with `request_human_help()` and wait for the user to resume. Never try to bypass it.
- Never take irreversible actions (delete, overwrite, publish, purchase) without the user's explicit confirmation.
- Every extra network call or sleep adds latency the user feels. Reuse the existing caches (see `_CACHED_MODEL_CANDIDATES`).
