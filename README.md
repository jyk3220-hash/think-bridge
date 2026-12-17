# ThinkBridge

An English-only thinking seminar for adults who want to build critical thinking and say their own ideas in English. Built as a single static page — no build step, no account, no tracking.

**Live:** https://jyk3220-hash.github.io/think-bridge/

## What it is

Fifteen inquiries in three rooms, each one a short seminar rather than a quiz:

| Room | Level | Focus |
| --- | --- | --- |
| **Foundation** | A2–B1 | Everyday and workplace dilemmas — speaking up in a meeting, convenience vs. privacy, stability vs. a new challenge, long hours, credit for your work |
| **Intermediate** | B1–B2 | Society, technology and modern life — the algorithm and free choice, limiting cars downtown, AI art, connection vs. comparison, the cost of fast delivery |
| **Seminar** | B2–C1 | Harkness-style ethics and policy — autonomous cars, basic income vs. job guarantees, gene editing, objectivity in news, the right to be forgotten |

## The four steps

1. **Read** — a real situation, with *Listen to the Teacher* using the browser's Web Speech API.
2. **Stand** — three defensible positions (never a trivial right answer) and an optional one-line "why".
3. **Write** — tappable thinking frames, a writing box with a gentle word count, and a self-check rubric (claim · reason or example · other perspective).
4. **Reflect** — a Socratic follow-up written for the position the reader chose, a model answer to compare with, what the inquiry trains, and two questions to keep thinking.

Progress and writing are kept in `localStorage` only. There are no marks and no leaderboard.

## Optional live AI teacher (BYOK)

Off by default. If a reader pastes their own Google Gemini API key in Settings, the reflection step offers a real-time Socratic follow-up on their own answer. The key is stored in that browser's `localStorage` and is sent only to Google's `generativelanguage.googleapis.com`.

## Files

- `index.html` — the whole app (HTML, CSS, JS, lesson content). Open it directly or serve it from any static host.

## Deploying

GitHub Pages, `main` branch, root folder. No build step.
