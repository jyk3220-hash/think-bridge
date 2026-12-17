# ThinkBridge

**한국어로 먼저 생각하고, English로 다시 말해 보는 사고력 세미나.**
An English/Korean thinking seminar for adult learners who want to build critical thinking — and say their own ideas out loud.

Single static page. No build step, no account, no tracking.

**Live:** https://jyk3220-hash.github.io/think-bridge/

## What it is

Fifteen inquiries in three rooms, each a short seminar rather than a quiz. Fully bilingual — the header switches `한국어 | English`, and every title, situation, position, follow-up question and model answer exists in both languages.

| Room | Level | Focus |
| --- | --- | --- |
| **Foundation · 기초** | A2–B1 | Everyday and workplace dilemmas — speaking up in a meeting, convenience vs. privacy, stability vs. a new challenge, long hours, credit for your work |
| **Intermediate · 심화** | B1–B2 | Society, technology and modern life — the algorithm and free choice, limiting cars downtown, AI art, connection vs. comparison, the cost of fast delivery |
| **Seminar · 세미나** | B2–C1 | Harkness-style ethics and policy — autonomous cars, basic income vs. job guarantees, gene editing, objectivity in news, the right to be forgotten |

## The four steps

1. **Read / 읽기** — a real situation, with read-aloud in the language you are using (ko-KR or en-US voice).
2. **Stand / 입장** — three defensible positions (never a trivial right answer) and an optional one-line "why".
3. **Write / 쓰기** — thinking frames, a reasoning chain strip (*claim → reason → hidden assumption → counter-condition*), a writing box with a gentle word count, a self-check rubric, and a collapsible **Thinking trap check** (all-or-nothing, hasty generalisation, hidden assumption, correlation vs. cause, "everyone does it").
4. **Reflect / 돌아보기** — a Socratic follow-up written for the position the reader chose, a collapsible **5-Layer Socratic Ladder** (facts → evidence → hidden assumption → alternative → verification), a model answer to compare with, and two questions to keep thinking.

Korean and English drafts are stored **separately**: practise the same dilemma in Korean first, then try it in English without overwriting your Korean thinking.

## Optional live AI teacher (BYOK)

Off by default. If a reader pastes their own Google Gemini API key in Settings, the reflection step offers a real-time Socratic follow-up on their own answer, written in the language they are using. The key is stored in that browser's `localStorage` and is sent only to Google's `generativelanguage.googleapis.com`.

## Files

- `index.html` — the whole app: HTML, CSS, JS, both language tracks, all UI strings.

## Deploying

GitHub Pages, `main` branch, root folder. No build step.
