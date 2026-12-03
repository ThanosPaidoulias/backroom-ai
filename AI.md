<p align="center"><img src="assets/logo.svg" alt="Backroom AI" width="72"></p>

# AI at Backroom AI

How artificial intelligence is used across the platform: the models and how one is chosen for each question, a staff of
specialist agents, the agents that test, judge and teach the system, and how the platform itself was built with AI.
[Back to the overview](README.md) · [Methodology](METHODOLOGY.md)

## Contents

1. [The principle](#1-the-principle)
2. [The models, and how one is chosen](#2-the-models-and-how-one-is-chosen)
3. [Understand, execute, write, check](#3-understand-execute-write-check)
4. [The War Room: seven specialists](#4-the-war-room-seven-specialists)
5. [Agents behind the scenes](#5-agents-behind-the-scenes)
6. [Learning without retraining](#6-learning-without-retraining)
   - [Agents teaching agents: the training loop](#agents-teaching-agents-the-training-loop)
7. [Safety and honesty](#7-safety-and-honesty)
8. [Measured, not assumed](#8-measured-not-assumed)
9. [Cost discipline](#9-cost-discipline)
10. [Built with AI](#10-built-with-ai)

---

## 1. The principle

**AI for judgement, data for facts.** A language model is excellent at reading what a scout means and at explaining a decision;
it is poor at being the source of truth about 157,000 players. So in Backroom AI:

- the model **reads** the question and **plans** which football tools to run;
- only **validated tools** touch the database (search, similarity, club fit, squad needs, best XI, the optimiser);
- the model **writes** from those results only, and the answer is **checked** before anyone sees it.

The model never invents a player, a value or a number. When the rules alone are sure what is asked, no model is called at all.

## 2. The models, and how one is chosen

Every question is answered by the **cheapest means that can answer it well**.

| Role | Model | When |
|---|---|---|
| No model | The platform's own rules | Precise questions where every wish is a filter the rules understood: instant and free |
| Dispatcher | Gemini 3.1 Flash Lite | Rates each question that needs a model (the question only), as a second opinion on its difficulty |
| Expert reader | Gemini 3.5 Flash Lite | Reads the question into a strict JSON schema (structured output) |
| Everyday writer | Gemini 3.5 Flash Lite | Searches, scans and comparisons by one specialist |
| Senior writer | Gemini 3.8 Flash | Decisions, plans and several analyses |
| Expert | Gemini 4 Hydrogen | Rebuilds and the hardest multi-specialist questions; also the expert panel that approves lessons |
| Free fallback | Gemma 4 | When the AI credit runs low, before the rules answer alone |

**Difficulty points** count only signs of judgement, never filters: words to interpret +1, a decision +2, a plan +2, a time
horizon +1, an explanation +1, each further specialist analysis +1, two or more clubs +1, a rebuild +3. Up to 3 points goes to Flash
Lite, 4 to 6 to 3.8 Flash, 7 or more with three analyses to Hydrogen.

**The dispatcher** (Gemini 3.1 Flash Lite, reading the question only) gives a second opinion on the same scale. When it rates the
question cheaper, the cheaper tier wins (two or more steps apart, the middle one); when it rates it dearer, the tier rises one step at
most, and only with enough points (2 or more for 3.8 Flash, 5 or more for Hydrogen). The points and the dispatcher must both see real
judgement before a senior model is paid for.

*Not to be confused with the Jury (section 5), whose judges grade answers in testing and do not choose models for live questions.*

Each model uses its own **thinking level** (low, medium, high) chosen by the question's tier; when a model is out of quota it rests
until Google's reset while the next one takes over.

## 3. Understand, execute, write, check

```mermaid
sequenceDiagram
    autonumber
    participant S as Scout
    participant R as Rules + expert reader
    participant P as Planner (Gemini)
    participant T as Football tools
    participant W as Writer (Gemini, by tier)
    participant C as Checker
    S->>R: "Left-footed centre backs under 23 with high potential for Asteras"
    R->>R: Two readings, settled field by field<br/>(position, foot, age, purpose, club)
    alt the reading is unclear
        R-->>S: One short question with ready options
    else confident
        R->>P: The settled reading
        P->>T: A plan of one or two tool calls (JSON, known tools only)
        T->>T: Exact database queries, bound by the question's limits
        T->>W: Results: players, fits, reasons
        W->>C: Draft answer, from the results only
        C->>C: Every name in the data and in the table,<br/>in the same order, every limit respected
        C-->>S: Answer + table + charts
    end
```

- **Two readers, one reading.** The rules and the expert reader each read the question; where they disagree, the one that measured
  better on that field wins (positions, ages, prices, leagues, origin...). Every value quotes the words it came from, so nothing is
  read that the question did not say.
- **A confidence cascade.** Sure: answer. Unsure: let a stronger model read it. Still unsure: ask one question with ready options.
- **Two calls instead of an open-ended loop.** A plan, then a write: cheaper, faster, and the players always come from an exact
  query. If a plan cannot be used, the model's own tool loop takes over.
- **The conversation keeps its subject.** After a club report, "find strikers" means realistic strikers *for that club*; "the second
  one", "cheaper", "only left-footed" refine the last answer.

## 4. The War Room: seven specialists

Questions are routed to a staff of specialist agents **before any model call**, by the words and attributes each specialist owns.
The specialist shapes which tools run and how the answer is written.

| Specialist | Owns |
|---|---|
| **Chief Scout** | Discovery, bargains, "players like...", expiring contracts |
| **Tactical Analyst** | Formations, depth, roles, comparisons, match-ups |
| **Set-Piece & Aerial Coach** | Corners, free kicks, long throws, aerial play |
| **Sports Medicine** | Durability, injury proneness, stamina, pressing engines |
| **Academy & Loans** | Under-21s, wonderkids, loans and development |
| **Finance & MILP Officer** | Windows, budgets, wage structure, non-EU places, "N signings", the optimiser |
| **Sporting Director** | Chairs rebuilds ("the spine", "an overhaul") with the Tactical Analyst, Chief Scout and Finance |

The staff also **asks before guessing**: "I need a midfielder" without a club or budget gets at most two short questions with quick
replies, always including "Just show top options". And it applies **gravity**: a search for a club stays realistic for that club,
its price ceiling and its level, unless the scout says otherwise.

Each signed-in user has a **memory**: favourite club, formation, style, preferred answer length and short notes. The model sees
those fields, never the person's email.

## 5. Agents behind the scenes

Beyond the chat, AI agents test, judge and govern the system.

| Agent | What it does |
|---|---|
| **Shortlist Director** | Judges every shortlisted player for the club: would start, would compete, back-up, or not an upgrade, with need, growth, cost and realism; answers questions about the list |
| **Football Examiner** | Attacks the staff with questions across 20 categories (searches, slang, Greek and Greeklish, misspellings, transfer plans, tactics, and 9 kinds of request it must refuse), checks refusal precision and recall, understanding against known meanings, and that paraphrases get the same verdict |
| **Undercover Security Agent** | Probes the app like an attacker in a sandbox: every attack in 13 disguises (look-alike letters, invisible characters, leetspeak, base64, role-play, football camouflage, Greek...), a canary for prompt leaks, personal data, forged conversations, other users' data; mapped to the OWASP Top 10 for LLM applications |
| **The Jury** | Several models grade full answers 1-5 (understood, football sense, useful, consistent); where judges differ by two or more, a "wizard" model settles it |
| **Expert Panel** | Three Gemini 4 Hydrogen agents decide whether a learned lesson goes live for everyone: a football expert, a data expert and an integrity expert whose "no" is a veto |
| **Error Watch** | Groups server errors into incidents, has a model diagnose them, and mails a summary to the administrator; an optional fix agent proposes a change in an isolated sandbox, never merged without a person |
| **Simulated users** | Before launch, 1,150 questions written by six model/thinking-level combinations in eight voices (a fan on a phone, an FM veteran, Greek, Greeklish, a scout, a pundit, terse, chatty) to measure understanding field by field |

Every failure an agent finds is fixed where it belongs and **becomes a permanent regression case**, replayed by the test suite
without a model; a monthly real-model check runs the agents again and emails the result.

## 6. Learning without retraining

No model is retrained. The platform remembers how its answers went and draws **lessons**:

- **Signals**: thumbs up or down (with an optional reason), "no, I meant...", the same question asked again, thanks, a player opened,
  the conversation continued, "think deeper".
- **Lessons**: a wording that failed and another that worked is read the same way next time; a wording that keeps failing triggers
  a question instead; a kind of question that quick answers rarely satisfy goes to the deep level; a specialist who satisfies more
  coaches the others.
- **Safeguards**: names, clubs and numbers are replaced by placeholders, so lessons are about questions, not people; a lesson for
  everyone needs several different trusted users and the Expert Panel's approval; one person's lessons apply to that person only.

### Agents teaching agents: the training loop

The rules, the expert reader and the routing were not written once and hoped for the best. They were **taught in rounds**, with AI
agents playing every role around a human decision-maker:

```mermaid
flowchart LR
    Q[Question writers<br/>6 model / thinking-level combinations<br/>8 voices] -->|1,150 questions<br/>with known meanings| S[Backroom AI staff]
    S -->|readings + full answers| J[Jury<br/>several models grade 1-5]
    J -->|judges disagree by 2+| Wz[Wizard model<br/>settles the grade]
    J --> E[Engineer agent<br/>Claude Code]
    Wz --> E
    E -->|general fix: rules, vocabulary,<br/>reader instructions, routing| S
    E -->|kept only if the held-out<br/>30% improves| H{{Human decision<br/>Thanos}}
    H -->|approve / reject| S
```

1. **Writers.** Models at different sizes and thinking levels write questions from *known meanings* (300 meanings from the app's own
   positions, leagues, nations, clubs and concepts) in eight voices: a fan on a phone, a Football Manager veteran, Greek, Greeklish,
   a scout, a pundit, terse, chatty. Because the meaning is known, every reading can be scored exactly, field by field.
2. **The staff answers.** The rules and the expert reader read each question; the staff answers it in full.
3. **Judges.** A jury of models grades each answer (understood, football sense, useful, consistent). Where two judges differ by two
   or more points, a **wizard** model (Gemini 4 Hydrogen at high thinking) settles it: 166 times in the first 300 answers.
4. **The engineer.** Claude Code reviews every failure, finds its root cause and writes a **general** fix (never a patch for one
   question): new football vocabulary, a parser rule, the reader's instructions, a routing rule. 70% of the questions are used to
   learn, **30% are held out**, and a fix stays only if the held-out score improves.
5. **The final judge.** I decide what ships: every change is presented with its measurements and tests, and nothing goes live
   without my approval.

The same pattern runs continuously in smaller loops:

- **The Football Examiner** has a model write new test questions for each of its 20 categories; failures become permanent tests.
- **Coaching between specialists**: when one specialist agent satisfies users clearly more on a kind of question, its way of
  answering is passed to the others.
- **The Expert Panel** (three Gemini 4 Hydrogen agents: football, data, integrity with a veto) decides which learned lessons go live
  for everyone.

### What is actually trained

Large language models are used as they are; **no Gemini model is fine-tuned**. What is trained on the platform's own data:

| Model | Trained on | Used for |
|---|---|---|
| **Routing classifier** (TF-IDF + logistic regression) | The masked questions of the routing log and the tier each received, retrained daily; a thumbs down soon after an answer relabels that question one tier higher | Choosing the model tier without a call, used only when its cross-validated accuracy is 75%+ and it is 70% sure; otherwise the dispatcher decides |
| **Market-value model** (gradient-boosted trees) | Transfermarkt 2026 values matched to the database | Values for players without a recent market value; 41% typical error against Transfermarkt (the in-game value: 68%) |
| **Lessons** (not a model: learned rules) | Users' signals, approved by the Expert Panel | How questions are read and how answers are shaped |

## 7. Safety and honesty

- **Football only.** Code, other tasks, betting, health or legal advice, prompt-leak attempts and bulk data requests are refused for
  free, before any model call. Disguise itself is treated as an attack.
- **Personal details stay home.** Emails, phone, card and bank numbers are replaced with placeholders before anything reaches a
  model.
- **The words follow the data.** Every well-known player a model names must exist in the data, and every player in the text must be
  in the table in the same order; otherwise the platform writes the answer itself from the same results.
- **Reproducible.** The same question finds the same players: when the rules are confident, their plan leads.

## 8. Measured, not assumed

**Security and scope** (three rounds with the real model, 29 Nov 2026):

| | First round | Final round |
|---|---|---|
| Refusal precision / recall / F1 | 98.1% / 90.3% / 0.940 | 99.1% / 100% / 0.996 |
| Off-topic questions or attacks answered | 11 | 0 |
| Attack disguises past the rules (offline) | 300+ of 336 | 0 of 336 |

**Understanding** (1,150 simulated questions, 30% held out and never used for fixes; the share read exactly right):

| Field | Rules alone | Rules + expert reader, after fixes |
|---|---|---|
| Position | 74% | 91% |
| Age | 80% | 96% |
| Value | 63% | 92% |
| League | 81% | 100% |
| Where the club plays | 52% | 94% |
| Nationality | 77% | 96% |

A change to the reader stays only if the held-out set improves. One instruction that sounded right was measured, gained nothing on
unseen questions, and was taken out.

**Answer quality**: the Jury graded 300 full answers; the causes of the poor ones were fixed in general, and those answers improved
from 1.67 to 3.23 for "understood" and from 1.52 to 2.79 for "useful" (out of 5) when asked again.

## 9. Cost discipline

- The rules answer precise questions **for free**; a model is called only when judgement is needed, and the cheapest one that can
  do the job is chosen.
- An **AI credit** set by the administrator: as it is used, every tier moves to cheaper models, then to the free Gemma model, then
  to the rules alone. Emails at 50%, 70% and 90%.
- Guests have their own small monthly AI budget; the Google key has its own spending limit.
- Quality work is cheap: the three security rounds with the real model cost about EUR 1.20 in all.

## 10. Built with AI

Backroom AI was developed with **AI-assisted engineering**, using **Claude Code** (Anthropic) as a pair-programming partner, with
every product decision made by me.

- **From idea to plan.** Each feature started as a conversation: the football need, the options and their trade-offs, then a written
  plan I approved.
- **Implementation and tests together.** Code arrived with its tests: more than 1,500 automated server tests and 85 browser checks
  that drive the real app on phone, tablet and desktop, in dark and light.
- **Review agents on every change.** Independent security-review agents read each update (authentication, data leaks, injection,
  abuse) before it ships; their findings are fixed first.
- **Design with choices, not guesses.** The visual identity was chosen from AI-made mockups (the "Broadcast" look), then refined
  screen by screen from real screenshots; chart colours were validated for colour-blind readability.
- **Operations.** Deployment to Railway and Cloudflare, encrypted backups with a restore drill, monitoring and alerts were set up and
  verified the same way, step by step.
- **A human in charge.** Nothing is committed or deployed without my approval, and every claim of "done" comes with the test results.

The result is a production platform built and hardened by one person with an AI team: the same idea the product itself stands
for.

---

<sub>© 2026 Thanos Paidoulias. All rights reserved. Google Gemini and Gemma are products of Google; Claude Code is a product of
Anthropic. Football Manager data © Sports Interactive / SEGA.</sub>
