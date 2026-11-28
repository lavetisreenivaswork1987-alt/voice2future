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
## Verification status

Voice2Future V5 was tested on 28 November 2026.

- English voice recognition: Passed.
- Telugu voice recognition: Passed.
- Voice-to-action workflow: Passed.
- Community contribution saving: Passed.
- Rule-based community matching: Passed.
- Project proposal generation: Passed.
- Impact Tracker: Passed.
- Original demo dataset: 12 contributions and 2 draft proposals.
- Docker Compose startup: Passed via GitHub Actions.
- GitHub Pages deployment: Successful.
- Online English voice input: Participant confirmed.

## Live demonstration

https://lavetisreenivaswork1987-alt.github.io/voice2future/

## Known limitations

Browser speech recognition requires a compatible browser,
microphone permission and speech service availability.
Transcription errors may require manual correction.
Data is stored locally in each browser.
All demonstration contributions are fictional.
Project proposals do not represent verified social impact.

