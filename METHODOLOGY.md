<p align="center"><img src="assets/logo.svg" alt="Backroom AI" width="72"></p>

# How Backroom AI works

How the platform reads a question, judges players and clubs, and plans a transfer window, in plain words. The numbers are the
ones the live app uses. [Back to the overview](README.md)

## Contents

1. [The data](#1-the-data)
2. [Rating a player in a position](#2-rating-a-player-in-a-position)
3. [Best XI, formations and league strength](#3-best-xi-formations-and-league-strength)
4. [Where a club needs signings](#4-where-a-club-needs-signings)
5. [Would he come? Realism](#5-would-he-come-realism)
6. [Club fit: one player, a different score at every club](#6-club-fit-one-player-a-different-score-at-every-club)
7. [Similar players](#7-similar-players)
8. [Market values](#8-market-values)
9. [The transfer optimiser](#9-the-transfer-optimiser)
10. [The AI club staff](#10-the-ai-club-staff)
11. [Trust: the words follow the data](#11-trust-the-words-follow-the-data)
12. [Quality](#12-quality)

---

## 1. The data

- **157,706 players and 9,522 clubs** from the Football Manager 26 database, with a community transfer update, held in DuckDB for
  fast analytical queries.
- A club's **senior core** is its best 25 players by current ability; ranks 26 to 35 are its depth.
- Wages are shown **per year** by default (per week or month in Settings), in any of 166 currencies with daily rates.
- The database has no league tables, so **divisions are estimated** from club reputation and wages and marked "(est.)". For Greece
  this gives exactly the 14 clubs of the top division.

## 2. Rating a player in a position

```
rating = (0.6 × current ability ÷ 2 + 0.4 × best role fit at the position) × familiarity with the position
```

Role fit compares the player's attributes with what each tactical role asks for (a ball-playing defender, a target forward, an
inverted wing-back and so on). A goalkeeper in an outfield position, or the reverse, counts for almost nothing.

## 3. Best XI, formations and league strength

- For every formation, the best XI is the **globally optimal assignment** of players to positions (the Hungarian algorithm): no
  player is used twice, and no greedy shortcut leaves a better line-up on the table.
- A club's strength is the mean rating of that XI. The division table ranks clubs by it, and so are goalkeeper, defence,
  midfield, wide areas and attack.
- Thirteen **playing themes** (pressing, pace and transitions, aerial power, creativity...) compare the XI with its division: the top
  quarter is a strength, the bottom third a weakness.
- The best XI looks at the **season ahead**: young players' expected growth counts, and so does a veteran's decline.

## 4. Where a club needs signings

```
need = gap to the target level + missing cover + succession risk
```

The target level is the higher of the division's 70th percentile and the 60th percentile of clubs of similar reputation, so a
small club is judged against its own world, not against the elite. Succession risk includes age, an ending contract, a loan and
players out of position. Each position gets a status, from Strong to Critical Gap, with the reason in words.

## 5. Would he come? Realism

Every possible signing gets the worst of four tiers, from **High** to **Unrealistic**:

- **Reputation**: his reputation against what clubs like this one attract, raised if the club already holds big names.
- **Wages**: his wage against the club's wage structure.
- **The step**: how far the move goes down between clubs and divisions, made easier when he is not a regular, is older, is very
  young without a place, or is near the end of his contract.
- **The division**: a regular starter in a much stronger league needs a reason to come.

## 6. Club fit: one player, a different score at every club

A score from 0 to 100 with its reasons, measured against **that club's own squad**: the same player fits differently at
different clubs, and the same club always gets the same answer.

| Part | Weight | What it measures |
|---|---|---|
| Upgrade | 0.30 | His rating against the club's starter and back-up at the position (the young at the level they should reach) |
| Complement | 0.18 | Strong where the club's players at that position are weak, and in the team's weak themes |
| Style | 0.11 | Strong in what the team's own strengths ask of the position |
| Future | 0.11 | Room to grow and resale value, up to 28 |
| Value | 0.11 | Quality for the fee and wage, against what this club can spend |
| Likely | 0.09 | How realistic the move is (section 5) |
| Appeal | 0.07 | Reputation above the squad's |
| Settling | 0.03 | Compatriots in the squad |

What the signing is **for** changes the weights: *help now* (upgrade 0.46), *for the future* (future 0.38) or *a name* (appeal
0.32). Character, free-agent uncertainty and non-EU places adjust the result.

## 7. Similar players

```
similarity = 92% × (style share × style + level share × level) + 8% × profile
```

- **Style**: how alike the two attribute profiles are in shape (weighted correlation).
- **Level**: how close they are in quality (weighted distance). The default split is 60% style, 40% level.
- **Profile**: traits, preferred foot and height.
- The attributes in which the target stands out count more. Age, value and reputation never change the score; they are filters,
  so "like Haaland but cheaper" finds his style first, then applies the price.

## 8. Market values

The first source that has a value wins:

| Order | Source | Players |
|---|---|---|
| 1 | Transfermarkt, values dated 2026 (openly licensed data sets) | 16,122 |
| 2 | The in-game value | 83,216 |
| 3 | The platform's own estimate | 58,368 |

The estimate is a **gradient-boosted tree model** on age, ability, potential, position, nationality, club and division level,
standing in the squad, reputation, wage, contract and key attributes. On players hidden from it (5-fold cross-validation), it is
typically **41%** off Transfermarkt's 2026 values (the in-game value is 68% off) and within a factor of two for **70%** of players.

## 9. The transfer optimiser

1. **Positions** come from the squad's needs (section 4) or from you.
2. **Candidates** must be realistic (section 5), inside the budget and good enough to at least challenge the back-up.
3. **Utility** of each candidate = improvement on the starter + 0.35 × cover + 0.15 × upside (fading to nothing at 28) − expected
   decline, weighted by how needy the position is and how likely the move is, plus character and club fit.
4. A **0-1 integer program** (mixed-integer linear programming) picks the bundle with the highest total utility within the budget,
   wages and squad rules; a second pass uses the budget as fully as possible without losing more than 8% of that value.
5. **Fees**: none for free agents and contracts ending within 6 months, 35% less within 12 months.

Three policies change the goal: the best team for the full budget, young players and resale, or best value for money. The
director can also suggest how to split the money between positions before the plan is made.

## 10. The AI club staff

Three levels, chosen per question:

1. **Fast.** When the rules are sure what is asked, the answer comes at once, in the app's own words, without a language model.
2. **Deep.** When the question needs judgement ("why", "how", "should we", ambiguous wording), Google Gemini plans which validated
   look-ups to run and writes a considered answer from their results. A stronger model is used only when the question needs it.
3. **Question.** When the question itself is unclear (no position, an unknown name, two meanings), the staff asks one short
   question with ready options instead of guessing.

The conversation keeps its subject: after a report on a club, "find strikers" means realistic strikers *for that club*, and "the
second one", "cheaper" or "only left-footed" refine the last answer. Football language is understood as a scout would mean it:
"deadwood", "one for the future", "a ball-winner", "can help immediately".

When nobody meets every limit, the gentlest single change that leaves real options is applied, and the answer says which one.

## 11. Trust: the words follow the data

- Every player the text names is **in the table, in the same order**: the top three in order, plus at most one labelled value pick;
  for several positions, every position is covered.
- Wording from the model is accepted only if every player it names is in the data; otherwise the app writes the answer itself
  from the same results.
- **The same question finds the same players**: the rules' plan leads whenever it is confident, so answers are reproducible.
- Personal details (emails, phone numbers, card numbers) are removed before anything reaches the model, and the staff answers
  football scouting questions only.

## 12. Quality

- **1,500+ automated server tests** and **85 browser checks** across every screen, on phone, tablet and desktop, in both themes
  (including a contrast check of every visible text in light mode).
- An **AI answer battery** of scouting questions graded on every change, and a monthly regression check that emails the result.
- Ratings on answers feed a learning loop; lessons are reviewed before they change anything.
- Chart colours are validated for colour-blind readability in dark and light.

---

<sub>© 2026 Thanos Paidoulias. All rights reserved. Football Manager data © Sports Interactive / SEGA; Backroom AI is a
non-commercial fan project, not affiliated with them.</sub>
