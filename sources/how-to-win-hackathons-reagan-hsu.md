# How to Win Hackathons — Reagan Hsu (browser-use)

- **Link:** https://browser-use.com/posts/how-to-win-hackathons
- **Author:** Reagan Hsu (browser-use)
- **Added:** 2026-06-21
- **One-liner:** A comprehensive, opinionated guide covering idea generation, planning, implementation, demoing, team, and stack.

> Raw takeaways below — the distilled versions are folded into [`../playbook.md`](../playbook.md).

## Core philosophy
- Success comes from two things: **curiosity** and a **genuine desire to build**. "If you have both, you will inevitably be good at hackathons."
- Hackathons mirror startups (AI agents, novel products, teamwork, long hours, uncertain outcomes). "If you're good at hackathons, you will be good at a startup."

## How to get ideas
1. **Engage with sponsors** — insight into what's novel vs. mundane, possible directions, and tools you haven't explored.
2. **Problem-first** — find a real problem worth solving instead of working backward from a solution.
3. **Personal pain points** — strongest ideas; you have the problem, the solution, and yourself as the customer. Pre-answers the judge question "Why was this made?"
4. **Avoid forced originality** — don't study past projects; it stifles thinking. Ask "What do I wish existed?" not "How can I be different?"
5. **Inspiration channels** — document shower thoughts; collect appealing UI; note time-saving opportunities while coding; track emerging technical concepts; monitor YC's latest companies.

## How to plan
1. **Define a specific user flow** — plan exact demo steps, keep them brief so judges grasp it quickly.
2. **Prioritize visual impact** — judges can't assess technical depth in short presentations; great UI/UX is universally appreciated and communicates value.
3. **Pursue grand ambitions** — aim for first place, not just sponsor track wins, especially with a strong team.

## How to implement
- Separate frontend and backend; mock API endpoints initially.
- "If it works, it works" — end-to-end functionality over polish.
- Deploy multiple coding agents simultaneously (5+) for planning, research, ideation, and coding.
- Don't mock core product features; reserve mocking for peripherals like data feeds.
- Add only features that enhance the "wow factor" without complicating UX.
- Reserve 10–20 minutes minimum for demo planning; submit early to allow prep time.
- Keep a functional main branch; build risky features on separate branches.

## How to demo
- Open with "one short, sweet, and clear sentence" pitch.
- Assume judges understand full-stack fundamentals but nothing specialized.
- Avoid deep technical explanations unless deliverable in under two sentences.
- Slides: pitch → problem → solution → demo, with statistics where possible.
- Demonstrate passion, confidence, conciseness, strong body language. Let the project do most of the talking.

## Extra tips
- **Overnight hackathons:** pull all-nighters — creativity peaks late; it's a canonical experience.
- **Team size:** 2–3 best. 4 is unwieldy; solo limits creativity/burden-sharing. Reject non-technical members.
- **Time constraints:** don't let limited time stop you from experimenting; a lot is achievable in a few hours (under ~3 hours is problematic).
- **Teammate selection:** people who'll commit to all-nighters, communicate clearly, and have technical skills.

## Sanity checks for an idea
- Will engineers find it genuinely impressive?
- What specific problem does it address?
- Who is the target audience?

## Recommended dev stack
- **Frontend:** Vite + React + Tailwind (Expo for iOS)
- **Backend:** FastAPI
- **Database:** Convex
- **Deployment:** Vercel
- **Dev environment:** Claude Code via Superset.sh
