# The Playbook

> The distilled, always-current set of moves for winning hackathons. Organized by phase.
> Each tip should be actionable. When in doubt, optimize for **a clear, working demo with
> great UI that solves a real problem** — that wins more often than technical depth.

---

## 0. Mindset

- **Curiosity + a genuine desire to build are the whole game.** If you have both, you'll be good at hackathons. Everything below is mechanics.
- **A hackathon is a startup in miniature.** You're pushing AI agents, building something new, working with a team under time pressure with an uncertain outcome. Get good at this and you get good at startups.
- **"If it works, it works."** Optimize for an end-to-end working demo over polish or correctness everywhere.

---

## 1. Getting the idea

- **Talk to sponsors first.** They tell you what's novel vs. mundane, suggest directions, and surface tools/capabilities you haven't explored. Free signal on what judges will reward.
- **Problem-first, not solution-first.** Find a real problem worth solving, then build toward it — don't start from a cool tech and hunt for a use.
- **Mine your own pain points.** The best ideas are personal: you already have the problem, a solution instinct, and a built-in user (you). This pre-answers the judge's favorite question — *"Why was this made?"*
- **Don't force originality.** Don't study past projects to look different — it stifles real thinking. Ask **"What do I wish existed?"** not **"How can I be different?"**
- **Keep idea-input channels running** (so you arrive with ammo, not a blank page):
  - Log shower thoughts
  - Save UI designs you like
  - Note time-sinks you hit while coding ("I wish this were automated")
  - Track emerging technical concepts
  - Follow the latest YC batch

### Sanity-check the idea before committing
- Will engineers find it genuinely impressive?
- What specific problem does it solve?
- Who exactly is the target user?

---

## 2. Planning

- **Define the exact demo user-flow up front.** Plan the precise steps you'll show, and keep them short so judges instantly get it.
- **Prioritize visual impact.** Judges can't evaluate technical depth in a few minutes — but everyone appreciates great UI/UX, and it communicates value fast.
- **Aim for first place, not a sponsor track.** Especially with a strong team — set the ambition high.

---

## 3. Implementation

- **Split frontend and backend; mock the API endpoints first** so both can move in parallel.
- **Run multiple coding agents in parallel (5+).** Use them for planning, research, ideation, and coding simultaneously.
- **Don't mock the core product.** Mocking is fine for *peripheral* things (data feeds, etc.) — never for the thing you're being judged on.
- **Only add features that increase the "wow factor"** without complicating the UX. Everything else is a distraction.
- **Keep `main` always working.** Build risky/experimental features on separate branches so a failed experiment never breaks your demo.
- **"If it works, it works."** End-to-end functionality beats partial polish.

---

## 4. The demo (this is where you win or lose)

- **Reserve 10–20 minutes minimum just for demo prep, and submit early** so you have runway to rehearse.
- **Open with one short, sweet, clear sentence** — your pitch.
- **Calibrate the audience:** assume judges know full-stack fundamentals but nothing specialized to your domain. Skip deep technical detail unless you can land it in **under two sentences**.
- **Slide format:** `pitch → problem → solution → demo`. Add statistics where you can.
- **Let the product do the talking.** Show, don't lecture.
- **Delivery:** passion, confidence, conciseness, strong body language.

---

## 5. Team

- **Ideal size is 2–3.** Four gets unwieldy; solo limits creativity and shares no burden.
- **Everyone should be technical.** Non-technical members rarely contribute to ideation or technical explanation — skip them.
- **Pick teammates who will** commit to all-nighters, communicate clearly, and have real technical skills.

---

## 6. Logistics & endurance

- **Pull the all-nighter** on overnight hackathons — creativity peaks late, and it's part of the experience.
- **Short on time? Build anyway.** A lot is achievable in a few hours. (Under ~3 hours total is genuinely hard — below that, scope ruthlessly.)

---

## 7. Default dev stack

A fast, demo-friendly stack to avoid bikeshedding setup:

| Layer | Pick |
| --- | --- |
| Frontend | Vite + React + Tailwind (Expo for iOS) |
| Backend | FastAPI |
| Database | Convex |
| Deployment | Vercel |
| Dev environment | Claude Code (via Superset.sh) |

---

*Sources for every claim above live in [`sources/`](sources/). Add to the playbook by folding new, non-duplicate tips into the right section.*
