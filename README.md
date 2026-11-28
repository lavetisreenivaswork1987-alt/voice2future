# Voice2Future V5 — Build for Bharat

Voice-first community needs and volunteer matching, with inclusive education as the proposed competition theme. Fictional demonstration data: 12 contributions and two draft proposals, not verified commitments or impact.

## Start with Docker
Requires Docker Engine and Compose. From this directory run:

```sh
docker compose up --build
```
Open http://localhost:8080 in Chrome. No keys or .env file needed. Stop with Ctrl+C or `docker compose down`. First build needs internet to download nginx.

## Alternative local preview
Open index.html directly in Chrome, or serve the folder with `python -m http.server 8080` (Python 3). For hosted use HTTPS. Allow microphone access.

## Demo flow
1. Overview → Share a community voice. Choose English or Telugu before pressing Start voice input.
2. Speak “Our children need help with reading.” Review transcript and suggested type and goal; correct if needed. Save using a fictional role.
3. Click Review matching offers. Review education needs, skills and resources; Generate proposal.
4. Open Impact Tracker to review draft and export JSON. Use the supplied demo-data.json to restore baseline if desired (import replaces current browser data after confirmation).

## Dependencies and limitations
Vanilla HTML/CSS/JavaScript, nginx container, browser Web Speech API and speech synthesis. Recognition depends on browser, permission, internet and provider availability; transcription can be incorrect, so manual review is required. No external model API or paid key is configured. Browser speech services may process audio remotely; avoid personal or sensitive data. Typed fallback works without speech service. Matching uses category and keywords, not an LLM, and does not verify availability, permissions or consent. Local storage is per browser/origin; backups are portable. No shared backend, authentication or verified impact. English synthesis voice availability varies.

## Verification status
V4 microphone capture in English and Telugu, local persistence and backup were tested by the participant. V5 changes require fresh browser and Docker tests before submission.
