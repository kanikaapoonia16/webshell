# WebShell — Cipher Mind

A responsive front-end prototype based on the supplied Smart India Hackathon 2026 pitch deck.

## Run
1. Extract the ZIP.
2. Open `index.html` in Chrome or another modern browser.
3. For microphone input, allow microphone permission. Browser speech recognition is best supported in Chrome and may require serving the files from localhost/HTTPS.

## Working demo features
- Responsive SOC-style dashboard and navigation
- Email scanning with heuristic phishing indicators and risk score
- SHA-256 evidence hash generation in the browser
- Evidence vault and activity log
- CSV export
- Voice input/output where supported by the browser

## Important prototype limitations
This is a front-end demonstration, not a deployed security product. It does not connect to Gemma/Ollama, Whisper, Bhashini, Hyperledger Fabric, PostgreSQL, GeoHash or zero-knowledge proofs. It does not send emails to a server or provide a reliable security verdict. The scan logic is a simple client-side heuristic. Blockchain anchoring, real AI analysis, production-grade geolocation privacy, authentication and persistent database storage require backend services and security review.
