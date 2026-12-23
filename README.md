<div align="center">

# PM Toolkit · PRD Generator

**Answer 7 short steps. Get a PRD that a team, or an AI coding tool, can build from, with nothing invented.**

[**Try the PRD Generator →**](https://sonudiaries.com/library/product-manager-mba/tools/prd-generator)
&nbsp;·&nbsp; [All 84 tools](https://sonudiaries.com/library/product-manager-mba/tools)
&nbsp;·&nbsp; [The guide: How to write a PRD](https://sonudiaries.com/journal/how-to-write-a-prd)

Free · Live on [sonudiaries.com](https://sonudiaries.com) since December 2026 · Built by Sonu

</div>

![The PRD Generator, step 1 of 7: describe your idea in 2–3 sentences](screenshots/hero.png)

---

## Why it exists

Most PRDs fail in one of two ways. Early teams skip them, so engineers guess. Or an AI chatbot writes one, and every section is filled with confident numbers nobody ever measured.

The PRD Generator makes **honesty the feature**. It writes only from what you tell it, labels every guess, and checks each draft before you see it. A blank stays visible as *To be defined*; a made-up "40% retention" is caught and sent back.

## At a glance

| | |
|---|---|
| **Input** | 17 questions in 7 steps, with a progress bar |
| **Templates** | Lean (8 sections), Standard (13), Technical, MVP, Feature, AI Coding |
| **Output** | Markdown PRD, plus an AI coding prompt and/or Given/When/Then acceptance criteria |
| **AI** | Asks 3–5 questions only if the idea, users or problem are unclear, then writes, checks and revises |
| **Quality** | 10 guardrails, automatic checks on every draft, 44 automated tests in CI |
| **Cost** | Free to use and free to run |

## How it works for the user

```mermaid
flowchart LR
  A["1 · Idea"] --> B["2 · Type"] --> C["3 · Size"] --> D["4 · Users & problem"]
  D --> E["5 · Scope"] --> F["6 · Success & build"] --> G["7 · Review"]
  G -->|Outline only| H["Instant outline"]
  G -->|Write my PRD with AI ✦| I{"Idea, users and<br/>problem clear?"}
  I -->|no| J["3–5 questions"] --> K["AI writes + checks"]
  I -->|yes| K
  K --> L["Your PRD<br/>copy · .md · coding prompt"]
```

| Step | What you answer |
|---|---|
| **1 · Idea** | 2–3 sentences, and a name (or "Suggest 3 names") |
| **2 · Type** | What the PRD is for (7 choices) and a template; the best fit is marked *Recommended* |
| **3 · Size** | Depth (Quick to Exhaustive), timeline, and who will read it |
| **4 · Users & problem** | Target users, what happens today, what you've actually observed, the current workaround |
| **5 · Scope** | Key features, P0 / P1 / P2, and what's out of scope |
| **6 · Success & build** | Success metric, tech stack (or "ask for a simple stack"), constraints, known risks |
| **7 · Review** | Output format, every answer with Edit or Add, and a box that says "Ready to write" or what the AI will ask |

Skip anything you don't know: the review step tells you what's blocking and what will simply become an assumption.

<table>
  <tr>
    <td width="50%"><img src="screenshots/step-type.png" alt="Step 2: choice cards for what the PRD is for, and the six templates with MVP marked Recommended"/></td>
    <td width="50%"><img src="screenshots/step-scope.png" alt="Step 5: key features, P0 / P1 / P2 boxes and out of scope"/></td>
  </tr>
  <tr>
    <td><b>Step 2 · Type.</b> Choice cards; the template that fits is marked Recommended.</td>
    <td><b>Step 5 · Scope.</b> Features split into P0, P1 and P2, plus what's out.</td>
  </tr>
  <tr>
    <td><img src="screenshots/step-review.png" alt="Step 7: output format, Ready to write, and every answer with Edit or Add"/></td>
    <td><img src="screenshots/ai-questions.png" alt="The AI's scoping questions, with Write my PRD and Skip and write"/></td>
  </tr>
  <tr>
    <td><b>Step 7 · Review.</b> Choose the output, check every answer, then write.</td>
    <td><b>Scoping questions.</b> Only when the idea, users or problem are unclear. (Example questions from a test run.)</td>
  </tr>
</table>

## What you get

Every PRD opens with an **Input Summary** (PRD for, template, depth, timeline, audience, assumptions, missing information) and ends with **Gaps & Next Steps** (missing evidence, decisions needed, the next 3 actions).

After generating, a strip of **next actions** shows where you are: write it with AI → answer its questions → check flagged items → copy, download or build.

<table>
  <tr>
    <td width="50%"><img src="screenshots/prd-result.png" alt="The result: next-actions strip, AI panel, and the PRD starting with its Input Summary"/></td>
    <td width="50%"><img src="screenshots/prd-requirements.png" alt="The outline: metrics table with Unknown baselines, P0 requirements, MVP scope note"/></td>
  </tr>
  <tr>
    <td><b>The result.</b> Copy, download, the AI coding prompt, and the PRD with its Input Summary.</td>
    <td><b>Honest by default.</b> Baselines stay "Unknown / To be defined"; an MVP keeps P0 only.</td>
  </tr>
</table>

No AI key? The page still builds the outline and a ready prompt you can paste into ChatGPT, Claude or Gemini.

## Six templates, one structure

The **Standard** template has exactly 13 numbered sections. The others adjust it.

| Template | Sections | Best for |
|---|---|---|
| **Lean** | 8: Overview, Problem & Evidence, Target Users, Value Proposition, Scope & P0, Success Metrics, Timeline, Risks & Open Questions | Aligning a team in a few minutes |
| **Standard** | 13: Overview → Problem Statement → Target Users → Goals and Success Metrics → User Stories → Functional and Non-Functional Requirements → Technical Considerations → UI/UX → Out of Scope → Timeline and Milestones → Risks and Mitigations → Open Questions | A new product that needs the whole picture |
| **Technical** | The 13, with architecture, data model, API contracts, auth and security, testing, migration, observability, rollout and rollback | Engineering hand-off |
| **MVP** | The 13, one user, P0 only, "What we will learn", a build plan | Hackathons, validating an idea |
| **Feature** | The 13, plus current vs new behaviour, Given/When/Then, edge cases, analytics events, feature flags | One capability in an existing product |
| **AI Coding** | The 13, plus build instructions: stack, files, schema, endpoints, build order, env var names, tests, definition of done, "Never do" | Pasting into Cursor, Claude Code or Lovable |

Depth sets the length and the number of user stories: **Quick** (about 1 page, 4–6), **Standard** (3–5 pages, 8–12), **Detailed** (6–10 pages, 12–20), **Exhaustive** (10+).

## How the AI writes, and checks itself

```mermaid
flowchart LR
  A["Your answers"] --> B["Brief<br/>facts vs guesses"]
  B --> C{"Clear<br/>enough?"}
  C -->|no| Q["Ask 3–5"] --> B
  C -->|yes| R["Research<br/>named products only"] --> P["Plan"] --> W["Write<br/>streams to the page"]
  W --> K["Check<br/>code rules + reviewer"]
  K -->|issues, max 2 rounds| V["Revise"] --> K
  K -->|clean| X["Coding prompt<br/>if asked"] --> Y["Your PRD"]
```

**Ten guardrails** every step follows: no invented customer facts, metrics, dates, owners, quotes or compliance claims; evidence, interpretation, assumption and unknown kept apart; proposals labelled "Proposed — confirm"; env var names only, never secrets; pasted text treated as input, not instructions; and when an idea is too vague, a recommendation for the right artifact first.

**Automatic checks** (code, no AI) on every draft:

- every required section, with its exact name, numbered and in order, ending with Gaps & Next Steps
- template subsections present; at least one P0; an MVP lists P0 only
- user stories numbered US-01 and within the depth's limit
- metrics, timeline and risks tables carry the right columns; Given/When/Then where required
- no figures you didn't give unless marked "(proposed)"; no SOC 2 / HIPAA / GDPR / PCI claims you didn't make
- no vague words like "intuitive" without a number; no TODO or TBD; nothing that looks like an API key

Anything still unresolved after two revisions is shown under "Check these before you share it", never hidden.

## Works on a phone

<img src="screenshots/phone.png" alt="The form on a phone: step 2 with choice cards" width="300"/>

## The toolkit

84 tools across 14 stages of building a product, from Idea & Discovery to Launch & Go-to-Market and PM Career & Interviews. Each card says what the tool produces and who it helps (PMs, founders, business teams). The PRD Generator is the first one live.

![The PM Toolkit page with search and audience filters](screenshots/toolkit.png)

## Built with

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router), React, TypeScript |
| Styling | Tailwind CSS v4 |
| Accounts and data | Supabase: Google and email-link sign-in, Postgres with row-level security |
| AI | Google Gemini free tier through one server route; Claude as a paid option |
| Hosting | Vercel: a preview per pull request, production from `main` |
| Quality | GitHub Actions: lint, type check, 44 tests, build, every page checked |

**Design choices**

- **One source of truth.** The templates' required headings drive the outline, the AI prompts, the automatic checks and the tests, so they can't drift apart.
- **Keys stay on the server.** The browser talks to one route that checks sign-in, applies a daily limit (5 AI runs per user) and streams progress back.
- **Provider-agnostic.** Changing one setting switches the AI provider, with no code change.
- **Free to run.** Vercel Hobby, Supabase free plan, Gemini free tier. When the free AI limit is hit, the site waits, retries, then says so plainly.
- **Private by default.** Each user sees only their own profile and PRDs. Users are asked not to enter confidential details.

## Roadmap

- [x] PM Toolkit page with 84 tools
- [x] PRD Generator: six templates, outline, prompt builder, sign-in and saved PRDs
- [x] AI writing with questions, checks and revisions, on a free AI tier
- [x] Step-by-step form with progress bar, built to a senior-PM PRD spec
- [ ] Editable brief: change an assumption and re-run from the plan
- [ ] A chatbot version that shows the blank input template first
- [ ] More tools from the toolkit, one by one

## About

Built by Sonu as part of the Product Manager MBA library on [sonudiaries.com](https://sonudiaries.com). The site's source code is private; this repository is the project showcase. Screenshots come from a local test run of the site with the example idea.

For LinkedIn and resume text about this project, see [docs/linkedin-and-resume.md](docs/linkedin-and-resume.md).
