<p align="center">
  <a href="https://backroomai.org"><img src="assets/banner.png" alt="Backroom AI: the AI scouting staff for your club" width="100%"></a>
</p>

<p align="center">
  <a href="https://backroomai.org"><b>Try it at backroomai.org</b></a> ·
  <a href="AI.md">AI at the core</a> ·
  <a href="METHODOLOGY.md">How it works</a> ·
  <a href="#technology">Technology</a> ·
  <a href="#about">About</a>
</p>

<p align="center">
  <img alt="Live" src="https://img.shields.io/badge/status-live-e1062c?style=flat-square">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-0b0f17?style=flat-square&logo=nextdotjs">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Python%203.13-0b0f17?style=flat-square&logo=fastapi">
  <img alt="Gemini" src="https://img.shields.io/badge/AI-Google%20Gemini-0b0f17?style=flat-square&logo=googlegemini">
  <img alt="Tests" src="https://img.shields.io/badge/tests-1%2C500%2B%20server%20%C2%B7%2085%20browser-2a78d6?style=flat-square">
</p>

---

**Backroom AI** is a football recruitment and tactics platform with an AI club staff. Ask in plain football language
("left-footed centre backs under 23 with high potential for Asteras Tripolis", "strikers like Haaland but cheaper",
"what does AEK need this summer?") and get answers built on a database of **157,706 players and 9,522 clubs**: who fits *your*
club, who is realistic, what the squad lacks, and how to spend the window.

Football is decided by people; good decisions are built on good analysis. Backroom AI is my vision of that analysis: AI that
thinks like a club's staff, explains every answer, and keeps the human in charge.

> This repository presents the project. The source code is private.

### At a glance

| | |
|---|---|
| **Who it is for** | Scouts, analysts, sporting directors, Football Manager players and anyone who loves football data |
| **What it covers** | 157,706 players and 9,522 clubs worldwide, every attribute, role, contract, wage and value, with market values from Transfermarkt 2026 where available |
| **What it answers** | Scouting searches, "players like...", club fit for *your* club, squad weaknesses, best XI in every formation, contracts and wages, opponent reports, and full transfer-window plans within a budget |
| **How you ask** | In plain football language: English, Greek or Greeklish, slang and typos included ("a ball-winner who can help immediately", "deadwood", "one for the future") |
| **The AI** | A staff of 7 specialist agents on Google Gemini, chosen per question; the rules answer precise questions instantly and for free |
| **Trust** | Every player and number comes from the data; the text and the tables always agree; the same question finds the same players |
| **Where** | On the web at [backroomai.org](https://backroomai.org), on laptop, tablet and phone, in dark and light |

### Accurate and affordable by design

Large language models are powerful but expensive, and they can be confidently wrong. Backroom AI is built so that most of the
work never needs one, and the work that does is checked.

**How the cost stays low**

- **Rules first.** A question the platform's own football rules fully understand ("young left backs in Greece under €1M") goes
  straight to the database: instant, exact and free. A model is called only when judgement is needed.
- **A point system picks the model.** Each question earns difficulty points only for signs of judgement, never for plain filters:

  | Sign of judgement | Points |
  |---|---|
  | Words to interpret | +1 |
  | A decision ("should we...") | +2 |
  | A plan ("how to spend €5M") | +2 |
  | A time horizon, an explanation, each extra specialist analysis, two or more clubs | +1 each |
  | A rebuild ("the spine", "an overhaul") | +3 |

  **0-3 points** → Gemini 3.5 Flash Lite · **4-6** → Gemini 3.8 Flash · **7+** with three analyses → Gemini 4 Hydrogen.
- **An AI dispatcher as a second opinion.** A small, cheap model (Gemini 3.1 Flash Lite) reads only the question and rates its
  difficulty too. When it says cheaper, the cheaper model wins; when it says dearer, it can raise the choice by one step at most, and
  only when the points agree. So the expensive models are used only when both the rules and the dispatcher see real judgement.
- **Two calls, not an open-ended loop.** The model plans one or two look-ups, the database runs them, the model writes once. No
  agent wandering through dozens of paid steps.
- **Lighter as the budget is used.** An AI credit with warnings at 50%, 70% and 90%; as it runs down every tier moves to cheaper
  models, then to a free model, then to the rules alone. The app never stops answering.
- **Warm and cached.** Indexes and common readings are prepared at start, so the first visitor gets a fast answer and repeated work
  is not paid twice.

**How understanding and answers stay accurate**

- **Two readers, settled field by field.** The rules and an expert AI reader both read the question into a strict schema; where
  they disagree, the one that measured better on that field wins (position, age, price, league, nationality...).
- **Every value is traced to the words.** A reading must quote the part of the question it came from, so nothing is invented.
- **Ask, don't guess.** When a question is genuinely unclear, the staff asks one short question with ready answers instead of
  guessing.
- **The data answers, the AI explains.** Players come only from exact database queries bound by the question's limits; the model
  writes from those results, and a checker rejects any text whose names, order or limits do not match the table.
- **Taught by agents, decided by a person.** AI writers, AI judges and a wizard model to settle disagreements found the misreadings;
  each became a general fix, kept only when unseen questions improved, and approved by me.
- **Measured on unseen questions.** 1,150 simulated questions in eight voices, 30% held out: position read right 91% of the time,
  age 96%, price 92%, league 100%. A change stays only if the held-out score improves.
- **Tested like an adversary would.** AI agents attack the staff with disguised and off-topic requests (0 of 336 disguises got
  through), and a jury of models grades full answers; every failure becomes a permanent test.

More in **[AI at the core](AI.md)** and **[How it works](METHODOLOGY.md)**.

## What it does

### An AI club staff that answers like a backroom team

Questions are understood the way a sporting director would mean them: positions, roles, ages, budgets, the club you are working
for and the conversation so far. Every player named in the text is in the table below it, in the same order, and every number
comes from the data, never from the model's imagination.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/ai-staff-dark.png">
  <img alt="The AI club staff answering a scouting question with a ranked table" src="assets/screens/ai-staff-light.png">
</picture>

### Players Pool: the whole database, searchable in words or filters

Describe the player you need, or filter by any of 50+ attributes, positions, roles, contract, value and wage. Tables become cards on
a phone.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/players-pool-dark.png">
  <img alt="Players Pool with natural-language search and a sortable table" src="assets/screens/players-pool-light.png">
</picture>

### Compare players, find their twins

Side-by-side profiles with a radar, every attribute, strengths and weaknesses, roles and careers. "Find similar" looks for
players with the same style and level, cheaper, younger or anywhere.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/compare-players-dark.png">
  <img alt="Haaland and Mbappé compared on a radar and attribute table" src="assets/screens/compare-players-light.png">
</picture>

### Tactics & Squad: the club through an analyst's eyes

Best XI in every formation, depth chart, where the squad needs signings and why, contracts and wages with advice, the division
table by strength, a what-if lab for your own starting XI, and an opponent report.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/tactics-dark.png">
  <img alt="AEK Athens best XI on a tactics board with line-up and cover" src="assets/screens/tactics-light.png">
</picture>

### Compare teams, and the match between them

Two clubs side by side: strength by unit, age profile, squad value by line, both best XIs, and a game plan for the match.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/compare-teams-dark.png">
  <img alt="Real Madrid and Barcelona compared by unit, age and value" src="assets/screens/compare-teams-light.png">
</picture>

### Transfer Optimizer: the best window inside the budget

Set a budget, a policy and the positions (or let the director propose them). A mathematical optimiser picks the bundle of realistic
signings that improves the club most, and shows the team before and after.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/transfer-optimizer-dark.png">
  <img alt="Transfer plan with budget used, rating change and recommended signings" src="assets/screens/transfer-optimizer-light.png">
</picture>

### Made for every screen

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screens/phone-dark.png">
    <img alt="Backroom AI on a phone, with the bottom navigation bar" src="assets/screens/phone-light.png" width="260">
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screens/signin-dark.png">
    <img alt="The sign-in card" src="assets/screens/signin-light.png" width="520">
  </picture>
</p>

Dark and light themes (following your device), a bottom bar on phones, 166 currencies, metric or imperial heights, wages per week,
month or year, and four display sizes.

## How it works

```mermaid
flowchart LR
    U([Scout / analyst]) -->|question| W[Website<br/>Next.js]
    W -->|private network| A[API<br/>FastAPI]
    A --> R{Understand}
    R -->|rules are sure| T[Football tools]
    R -->|needs judgement| G[Google Gemini<br/>plans the look-ups]
    G --> T
    T --> D[(157k players<br/>DuckDB)]
    T --> M[Models<br/>similarity · club fit · valuation · optimiser]
    T --> C[Check<br/>names, numbers, order]
    C -->|answer + tables + charts| W
```

1. **Understand.** Rules read the question first (positions, roles, ages, money, clubs, players, follow-ups like "the second one").
   When they are sure, the answer is instant and free. When the question needs judgement, Gemini plans which look-ups to run.
2. **Execute.** Only validated football tools touch the data: search, similarity, club fit, squad needs, best XI, the optimiser.
3. **Write and check.** The answer is written from the results; every player named must be in the data and in the table, in the
   same order, or the app writes it itself.
4. **Learn.** Ratings on answers and refused questions are reviewed, and approved lessons improve the next answers.

The same question always finds the same players. Full details: **[METHODOLOGY.md](METHODOLOGY.md)**.

## AI at the core

| | |
|---|---|
| **A staff of 7 specialist agents** | Chief Scout, Tactical Analyst, Set-Piece & Aerial Coach, Sports Medicine, Academy & Loans, Finance & MILP Officer, and the Sporting Director who chairs rebuilds |
| **The right model for each question** | Rules first (free and instant), then Gemini 3.5 Flash Lite, 3.8 Flash or Gemini 4 Hydrogen by difficulty, with a dispatcher as a second opinion and a cost budget |
| **AI that reads, data that answers** | An expert reader turns football language (English, Greek, Greeklish, slang, typos) into a strict schema; only validated tools touch the database; every answer is checked against the data |
| **Agents that test and govern it** | A Football Examiner, an Undercover Security Agent (OWASP Top 10 for LLMs), a Jury of models grading answers, and an Expert Panel that approves what the system learns |
| **Measured** | Refusal F1 0.996, 0 of 336 disguised attacks past the guard, and field-by-field understanding on 1,150 simulated questions |
| **Agents teaching agents** | Models wrote 1,150 test questions in eight voices, a jury of models graded the answers with a "wizard" model settling disagreements, Claude Code turned each failure into a general fix kept only if unseen questions improved, and I made the final call |
| **Trained on its own data** | A routing classifier retrained daily from real questions (corrected by users' thumbs down) and a market-value model trained on Transfermarkt 2026; the Gemini models themselves are used as they are |
| **Built with AI** | Developed with Claude Code as a pair-programming partner, with security-review agents on every change and a person approving every release |

**Read the full story: [AI.md](AI.md)**

## Technology

| Area | Built with |
|---|---|
| Website | Next.js 16, React 19, TypeScript, Tailwind CSS, Saira type, custom football icon set and SVG charts |
| API | Python 3.13, FastAPI, Uvicorn |
| Data | DuckDB (players, clubs), SQLite (accounts, history), pandas, NumPy, PyArrow |
| Models | scikit-learn (gradient-boosted market values), SciPy (mixed-integer transfer optimiser), RapidFuzz (names) |
| AI | Google Gemini through the google-genai SDK, with a rules-first router and a cost budget |
| Hosting | Railway (Europe), Docker, a persistent data volume |
| Edge and security | Cloudflare (DNS, proxy, TLS, bot protection, Turnstile), Google sign-in, encrypted nightly backups to Cloudflare R2 |
| Email | Resend |
| Quality | 1,500+ server tests (pytest), 85 browser checks (Playwright), an AI answer battery, a monthly regression check |

## Data and credits

- Players and clubs: the **Football Manager 26** database by Sports Interactive, with the
  [FM26 transfer data update by pr0](https://www.fmscout.com/a-fm26-transfer-data-update-by-pr0-fmtu.html). Backroom AI is a non-commercial fan project and is not affiliated
  with Sports Interactive or SEGA, who own the data.
- Market values: **Transfermarkt** values dated 2026 where available (openly licensed data sets), otherwise the in-game value,
  otherwise the platform's own estimate.

## Privacy and fair use

Accounts have a daily and weekly allowance; guests can try it without an account. Personal details are never sent to the AI model,
conversations can be deleted at any time, and the full [privacy notice](https://backroomai.org/privacy) is public.

## About

Built by **Thanos Paidoulias**, out of a love for football and data.
[LinkedIn](https://www.linkedin.com/in/thanos-paidoulias/) · [GitHub](https://github.com/ThanosPaidoulias)

Feedback is very welcome: try it at **[backroomai.org](https://backroomai.org)** and tell me what you think.

---

<sub>© 2026 Thanos Paidoulias. All rights reserved. This repository contains documentation and images only; the source code is
private. Football Manager data © Sports Interactive / SEGA.</sub>
