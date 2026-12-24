# LookaHome

**Arrive already home.** A web app that helps international students find a flat in Madrid that meets their must-haves, early enough to sign before they land.

![LookaHome home page](images/home.png)

**Links:** [live site](https://looka-home-design.lovable.app) (currently limited to invited accounts) · [38-second walkthrough video](demo/lookahome-walkthrough.mp4) · [team repo with code, specs and research](https://github.com/MaximilianKremersIE/Rapid-Prototyping-with-AI)

Built from September to December 2026 by a student team in *Rapid Prototyping with AI* at IE University.

## The problem

International students usually have about a month before classes to find a home in a city they don't know, often in a language they don't speak. Most search one portal, get few replies, and sign whatever is left.

We ran 15 interviews with international students, mostly from IE. Six are written up in detail. All six gave up the neighbourhood they wanted, and the five on tighter budgets did it under deadline pressure.

The need we took from that wasn't "find a flat". It was **start university already settled**.

## What it does

1. **Ten questions instead of a wall of filters.** Arrival date, campus, rooms, budget, neighbourhood feel, must-haves and priorities.
2. **A ranked shortlist of real flats** from the official idealista API, with travel times to both IE campuses and plain reasons for each match.
3. **Honest gaps.** If a listing doesn't say whether bills are included, the app tells you to ask.
4. **Help after the shortlist.** Questions about a home, draft messages to landlords in Spanish, and an arrival plan. The student always sends the message.

| Pick a campus | Set must-haves | Rank priorities |
|---|---|---|
| ![Campus question](images/q-campus.png) | ![Must-haves question](images/q-must-haves.png) | ![Priorities question](images/q-priorities.png) |

When nothing fits, the list stays empty and the app suggests one thing to relax. This walkthrough uses 12 made-up flats and a simplified design:

![Walkthrough: a shortlist, then an empty result, then a wider budget](images/walkthrough.gif)

## How it works

```mermaid
flowchart LR
  Q[Ten questions] --> F[Remove homes that<br/>miss a must-have]
  I[idealista API<br/>weekly sync] --> D[(Database)]
  O[OpenStreetMap places<br/>Google travel times] --> D
  D --> F
  F --> R[Rank by price, commute,<br/>nearby places and space]
  R --> S[Shortlist with reasons]
  S --> A[AI assistant:<br/>questions and drafts]
```

**The shortlist uses no AI.** Filtering and ranking are plain rules, so the same answers always give the same list and we can test it. AI only handles open-ended language: answering questions about a listing and drafting messages.

**Stack:** TanStack Start, React 19, TypeScript, Tailwind, Postgres with row-level security, and Vitest. Built in Lovable and Claude Code.

## The journey

| When | What happened |
|---|---|
| September | Interviews, the job to be done, two student personas |
| 29–30 September | First version of the site, then real listings from the idealista API |
| October | Accounts, privacy and security work, assistant, landlord messages, arrival plan |
| November | Specs, automated tests, two independent AI code reviews, first user tests |
| 1 December | Changes from user testing went live; final version submitted |

### Four things that changed our minds

**Our market number was wrong.** We started with about 9,570 students a year and couldn't source it. Official data gave 1,731 new international bachelor's students across both IE campuses, so we replaced it.

**Our riskiest assumption moved.** We first thought it was the law. Then we saw that a legal question can be answered by an expert, but nobody could tell us whether searching in one place really finds students more homes.

**Users didn't know what a flat would cost.** Two of three testers couldn't tell whether bills were included. Every home now says so, or says to ask the landlord. We also removed stock photos from locked homes, because they could be mistaken for the real flat.

**A subscription didn't fit.** A housing search ends when you sign. Premium went from monthly to one €14 payment for 90 days.

<img src="images/pricing.png" alt="Pricing page: free, or 14 euros once for 90 days" width="640">

## Where it stands

| Checked | Result |
|---|---|
| Automated tests | 26 of 26 pass |
| Ranking against one reviewer's top three | 2/3, 2/3 and 3/3 on three made-up student profiles |
| User testing | 3 students, plus a short retest where 2 of 3 noticed an improvement |

What we don't know yet:

- **Budget fit.** Only 30 of the 600 flats we had on 30 November cost under €950. Our main user has €600–900, so many would see few matches.
- **Willingness to pay.** €14 is a placeholder. Nobody has paid.
- **Whether the cost fix worked.** The retest didn't ask students to work out the monthly cost.
- **Legal position.** No lawyer has reviewed it.

It's a course prototype, not a running service.

## Team

- **Francisco Guimarães Mieiro** ([@fmieiroieu2023-lab](https://github.com/fmieiroieu2023-lab)): the LookaHome web app and its product decisions
- **Maximilian Kremers** ([@MaximilianKremersIE](https://github.com/MaximilianKremersIE)): team repository and reviews
- **William** ([@williamlukoff-hash](https://github.com/williamlukoff-hash)): user testing and reviews
- **Itai**: problem framing

AI tools (Lovable, Claude, Codex) wrote much of the code and documentation. The team made the product decisions, and the [AI usage log](https://github.com/MaximilianKremersIE/Rapid-Prototyping-with-AI/blob/main/evidence-log/ai-usage-log.md) records what each tool did.

<sub>Listings on the live site come from idealista. LookaHome is not affiliated with idealista or IE University. Home page photo from Unsplash.</sub>
