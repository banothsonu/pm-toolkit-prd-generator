# LinkedIn and resume text

Ready-to-paste text about the PM Toolkit and PRD Generator. Edit anything that doesn't sound like you. Add real numbers (users, PRDs written) once you have them; none are claimed here.

---

## LinkedIn post

> Most PRDs fail in one of two ways: nobody writes them, or an AI writes them full of numbers nobody ever measured.
>
> So I built a PRD Generator that refuses to make things up.
>
> You answer 7 short steps: idea, type, size, users and problem, scope, success, review. A progress bar shows how much is filled, and anything you skip becomes a visible assumption instead of a guess. If the idea, users or problem are unclear, it asks 3–5 questions first. Then it writes the PRD and checks it before you see it:
>
> → every required section, in order, ending with Gaps & Next Steps
> → P0 / P1 / P2 priorities, user stories sized to the depth
> → no invented percentages, dates, owners or compliance claims
> → no "intuitive" or "seamless" without a number
>
> If something can't be fixed in two passes, it tells you instead of hiding it. You also get a ready prompt for Claude Code, Cursor or Lovable to start building.
>
> It's the first live tool in a free PM Toolkit of 84 tools, from idea and discovery to go-to-market and PM interviews.
>
> Built with Next.js, Supabase and a free AI tier, and it runs at zero cost.
>
> Try it: https://sonudiaries.com/library/product-manager-mba/tools/prd-generator
> How it works: https://github.com/banothsonu/pm-toolkit-prd-generator
>
> I'd love feedback from PMs and founders: what's the one section your PRDs always get wrong?
>
> #ProductManagement #PRD #AI #BuildInPublic #Startups

**Tip:** attach `screenshots/hero.png`, `screenshots/step-type.png` and `screenshots/prd-requirements.png`. Posts with an image and the links in the first comment often travel further; if you do that, replace the two link lines with "Links in the first comment".

---

## LinkedIn: Projects section

**Title:** PM Toolkit and PRD Generator

**Link:** https://sonudiaries.com/library/product-manager-mba/tools/prd-generator

**Description:**

A free toolkit for product managers and founders: 84 tools across 14 stages of building a product. Its first live tool turns a product idea into a checked PRD and a build prompt for AI coding tools. A 7-step form with a progress bar collects 17 inputs; six templates follow a senior-PM PRD spec (13 sections for Standard). An AI pipeline separates facts from assumptions, asks 3–5 clarifying questions only when the idea, users or problem are unclear, and checks every draft for missing sections, priorities, invented numbers, compliance claims and vague language before the user sees it. Built with Next.js, TypeScript, Supabase and Google Gemini; hosted on Vercel at zero running cost.

**Skills:** Product Management · Product Requirements · Generative AI · Prompt Engineering · Next.js · TypeScript · Supabase

---

## LinkedIn headline add-on

`Building a free PM Toolkit · PRD Generator live at sonudiaries.com`

---

## Resume

**Project entry (pick 3–4 bullets):**

**PM Toolkit and PRD Generator** — sonudiaries.com · Dec 2026
*Next.js, TypeScript, Supabase, Google Gemini, Vercel*

- Designed and shipped a free PRD Generator: a 7-step form with a progress bar (17 inputs) that produces a structured PRD and a build prompt for AI coding tools (Claude Code, Cursor, Lovable).
- Built a multi-step AI writing pipeline (brief, clarifying questions, research, plan, write, check, revise, build prompt) with 10 guardrails, which separates user facts from AI assumptions and asks 3–5 questions only when the idea, users or problem are unclear.
- Added automated quality gates that block missing or out-of-order sections, missing P0 requirements, unsourced figures, unclaimed compliance claims and vague wording, with up to two auto-revisions; backed by 44 automated tests in CI.
- Scoped a toolkit of 84 PM tools across 14 product stages (discovery to go-to-market) and shipped the first tool end to end: sign-in, saved PRDs, per-user daily limits and six PRD templates.
- Kept running costs at zero with a provider-agnostic AI layer (free Gemini tier, Claude as a paid option), server-side keys and database row-level security.

**One-line version** (for a skills or projects summary):

Built and launched a free AI PRD Generator with automated quality checks, the first of 84 tools in a PM Toolkit (Next.js, Supabase, Gemini).

---

## Interview talking points

- **Why it exists:** AI-written PRDs look complete but invent metrics; teams then build against numbers nobody measured. The product decision was to make honesty the core feature: "To be defined" beats a made-up 40%.
- **Key trade-off:** questions slow users down, so the AI asks 3–5 only when the idea, users or problem are unclear; secondary gaps (baseline, deadline, stack) never block and become assumptions. The form shows a progress bar and lets users skip to review at any step.
- **Quality:** cheap deterministic checks in code catch most problems before an AI reviewer is needed; anything left unresolved is shown, never hidden.
- **Cost:** chose a free AI tier plus a per-user daily limit so the tool can stay free; the AI provider can be swapped by changing one setting.
- **Scope:** shipped one tool end to end instead of 84 half-built ones; the shared pattern (form → template → AI) makes the next tools faster.
