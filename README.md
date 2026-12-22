# PM Toolkit and PRD Generator

**Turn a product idea into a checked, ready-to-build PRD in a few minutes.** A free toolkit for product managers, founders and business teams, live on [sonudiaries.com](https://sonudiaries.com).

| | |
|---|---|
| **Try it** | [PRD Generator](https://sonudiaries.com/library/product-manager-mba/tools/prd-generator) |
| **All 84 tools** | [PM Toolkit](https://sonudiaries.com/library/product-manager-mba/tools) |
| **The guide behind it** | [How to write a PRD](https://sonudiaries.com/journal/how-to-write-a-prd) |
| **Built by** | Sonu ([sonudiaries.com](https://sonudiaries.com)) |
| **Status** | Live since December 2026 |

![The PRD Generator: one box, "What are you building?"](screenshots/prd-generator.png)

---

## The problem

Most PRDs are either missing or padded. Early-stage teams skip them; AI chatbots fill every section with confident, invented numbers. Either way, engineers and AI coding tools build the wrong thing.

## What it does

1. **You describe the idea** in one box. "More options" adds the template, problem, users, success metric, features, scope, depth and timeline.
2. **You get an outline at once**, built only from what you typed. Empty sections say "To be defined" instead of making things up.
3. **Press "Write with AI"** and the server writes the full PRD in up to eight checked steps (below). It asks up to three questions first, but only when the answer would change the product.
4. **You get the PRD plus a build prompt** for Claude Code, Cursor or Lovable. Copy it, download it as Markdown, or come back to it later in "My PRDs".

No AI key? The page still builds the outline and a ready prompt to paste into ChatGPT, Claude or Gemini.

![A generated outline with Copy PRD, Download .md and the prompt panel](screenshots/prd-output.png)

## How the AI writing works

![AI writing pipeline: Brief, questions, research, plan, write, check, revise, build prompt](screenshots/ai-pipeline.png)

| Step | What happens |
|---|---|
| Brief | Separates the user's facts from guesses; lists the gaps |
| Questions | Up to 3, only if an answer would change the product; the user can skip |
| Research | Web search, only for products or rules the idea names |
| Plan | Decides what each section will say |
| Write | Writes the PRD, streamed live to the page |
| Check | Code rules plus an AI reviewer |
| Revise | Fixes only the listed issues, at most twice |
| Build prompt | One prompt for an AI coding tool |

**The code checks** need no AI:

- every section the template requires is present
- at least one requirement is marked P0
- no percentages, money or measured numbers the user didn't give, unless marked as proposed
- no vague words such as "intuitive" or "seamless" without a number
- no placeholders (TODO, TBD, lorem)

Anything still unfixed after two revisions is shown to the user under "Check these before you share it", never hidden.

## Six templates

| Template | Best for |
|---|---|
| Lean | Aligning a team on what to build first, in a few minutes of reading |
| Standard | A new product that needs the whole picture |
| Technical | Engineering needs precise implementation guidance |
| MVP | Hackathons, weekend projects, validating an idea (P0 only) |
| Feature | One new capability in an existing product |
| AI Coding | Pasting the PRD into an AI coding tool and letting it build in order |

## The toolkit

84 tools across 14 stages of building a product: Idea & Discovery, Research & Validation, Strategy & Business, Startup & Funding, Planning & Prioritisation, Requirements & Specs, Design & UX, Build & Engineering, Execution & Delivery, Launch & Go-to-Market, Growth & Marketing, Metrics & Analytics, Stakeholders & Communication, and PM Career & Interviews. Each tool card shows what it produces and who it helps (PMs, founders, business teams). The PRD Generator is the first one live.

![The PM Toolkit page with search and audience filters](screenshots/toolkit.png)

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router), React, TypeScript |
| Styling | Tailwind CSS v4 |
| Content | MDX |
| Accounts and data | Supabase: Google and email-link sign-in, Postgres with row-level security |
| AI | Google Gemini (free tier) through one server route; Claude supported as a paid option |
| Hosting | Vercel (preview per pull request, production from `main`) |
| CI | GitHub Actions: type check, lint, build |

**Design choices**

- **AI keys stay on the server.** The browser talks to one route that checks sign-in, applies a daily limit per user (5 runs) and streams progress back.
- **Provider-agnostic.** The pipeline doesn't care which AI writes: setting a different key switches provider with no code change.
- **Free to run.** Vercel Hobby, Supabase free plan and the Gemini free tier. When the free AI limit is hit, the site waits, retries, then tells the user plainly.
- **Private by default.** Each user sees only their own profile and PRDs (database row-level security). Users are asked not to enter confidential details.

## Adding a new tool

Every tool follows the same pattern as the PRD Generator: a form for the input, a template that turns it into a prompt, and the AI that writes the result.

1. Pick the tool from the toolkit list.
2. Write its template: sections, questions, rules ("use only the user's facts, mark guesses as assumptions").
3. Build its page from the shared parts: sign-in, form, Markdown view, copy and download.
4. Connect it to the AI route: one call for short outputs, the full checked pipeline for long documents.
5. Mark it live in the toolkit list, test on the pull request's preview, merge.

Templates can start from proven frameworks such as the open-source [PM Skills](https://github.com/phuryn/pm-skills) collection (MIT, by Paweł Huryn), which also inspired the Lean template.

## Roadmap

- [x] PM Toolkit page with 84 tools
- [x] PRD Generator: six templates, outline, prompt builder
- [x] Sign-in, profiles and saved PRDs
- [x] AI writing pipeline with checks, questions and build prompt
- [x] Free AI provider (Gemini)
- [ ] Editable brief: change an assumption and re-run from the plan
- [ ] Start AI writing straight from "Generate" when AI is on
- [ ] More tools from the toolkit list, one by one

## About

Built by Sonu as part of the Product Manager MBA library on [sonudiaries.com](https://sonudiaries.com). The site's source code is private; this repository is the project showcase.

For LinkedIn and resume text about this project, see [docs/linkedin-and-resume.md](docs/linkedin-and-resume.md).
