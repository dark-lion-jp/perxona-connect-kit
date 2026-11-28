# Pitchmate — the AI that presents your product

An interactive product introduction AI. Load it with product information, and the avatar
(Hana) gives the product pitch slide by slide, then takes questions by voice and answers in
the asker's language — English, 日本語 or 繁體中文 — from `knowledge.md`. Every question is
logged, including the ones it could not answer: what buyers ask becomes product insight. On
stage, the product it introduces is itself.

Built for the AI Tinkerers Tokyo hackathon "Build Your Own AI Companion" (2026-11-28),
scaffolded from `demos/embed/`.

Open `http://localhost:8083/demos/pitch/` in Chrome after `npm run dev`. Needs
`LLM_API_KEY` in `.env` (answers go through `POST /api/chat`); without it the slides still
work and Q&A is disabled.

## Operator keys

| Key           | Action                                                |
| ------------- | ----------------------------------------------------- |
| Enter         | Start: unlock audio, speak slide 1                    |
| → / PageDown  | Next slide (interrupts speech)                        |
| ← / PageUp    | Previous slide                                        |
| 1 / 2 / 3     | Question language: English / 日本語 / 繁體中文        |
| Space (hold)  | Push-to-talk; release to send                         |
| Q             | Toggle the Q&A view                                   |
| Esc           | Stop speech; while listening, cancel without sending  |

The microphone needs Chrome on `localhost` or https, and Chrome's speech recognition needs
the internet. A typed question box is the fallback.

## Files

| File             | What it is                                                                 |
| ---------------- | -------------------------------------------------------------------------- |
| `DESIGN.md`      | The spec: layout, state machine, LLM contract, run sheet for a 3-minute demo |
| `deck.json`      | Slides (headline, body, spoken script, emotion, motion) — shared with the .pptx |
| `knowledge.md`   | What Hana answers from; goes into the system prompt                       |
| `index.html`, `style.css`, `app.js` | The page. Zero dependencies, no build step              |
| `Pitchmate.pptx` | The same deck as a PowerPoint file, with each script in the speaker notes  |

## Notes

- Avatar, scene and voice IDs are pinned at the top of `app.js`. The voice is one
  multilingual catalog voice (en, ja, zh), so switching language costs nothing.
- The Q&A log lives in `localStorage` (`pitchmate.qalog.v1`) of the presenting browser.
  "Clear log" in the insights panel empties it before a run.
- To change what Hana knows, edit `knowledge.md`. Keep it and the system prompt under
  12,000 characters: `/api/chat` refuses requests over 24,000.
