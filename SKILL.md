---
name: idea-gauntlet
description: "Guide a user from 'what business should I start?' to a validated, committed startup idea using a serial founder's 6-stage blueprint: skillset evaluation, pain-point identification, opportunity research (competition, customers, TAM/SAM/SOM), categorization, market testing, and committing. Use this skill whenever the user wants to brainstorm, evaluate, research, score, or validate startup/business/side-project/SaaS ideas — including phrases like 'what should I build', 'is this a good business idea', 'help me validate this idea', 'rate my startup idea', 'find me a niche', or when they describe a pain point and wonder if it could be a business. Also use it when the user wants their idea peer-reviewed or pressure-tested: at key checkpoints this skill hands ideas to the llm-council skill (5 AI advisors + anonymous peer review + chairman verdict) for review. Do NOT use for writing pitch decks, legal/incorporation questions, or executing on an already-committed business."
---

# Idea Gauntlet

Run business ideas through a gauntlet: the user goes from zero (or a vague hunch) to a researched, scored, peer-reviewed, and market-tested idea — and most ideas are *supposed* to die along the way, cheaply, before real time is spent on them. The methodology comes from a serial founder (9 startups, >$1bn combined valuation) and is deliberately anti-guru: no magic ideas, no formulas that spit out "the answer" — just a sequence of honest evaluations that surface the right idea *for this specific user*.

The single most important framing to hold throughout: **the right business is a function of the user's skillset and the pain points they have access to, not a universal "best idea."** If the user asks "what business should I start?", the correct first move is never to list ideas — it's to start the pipeline below.

## The pipeline

```
Stage 0: Clarify what they want (lifestyle micro-SaaS vs. venture scale? pain vs. enjoyment?)
Stage 1: Skillset evaluation        → skill tier list
Stage 2: Identify opportunities     → pain-point list rated on Pain / Frequency / Niche
Stage 3: Research top opportunities → competition, customers, marketing-vs-sales, SAM/SOM
Stage 4: Categorize & pick          → Timeline-to-Ship / Opportunity Size / Confidence table
   ⚖️  COUNCIL CHECKPOINT #1: peer-review the shortlist before committing time to build
Stage 5: Test the market            → leanest possible solution, goal = 10 paying customers
   ⚖️  COUNCIL CHECKPOINT #2: peer-review the commit-vs-fold decision with real data
Stage 6: Commit (or fold and loop back to Stage 2)
```

The detailed instructions, rating scales, worked examples, and math for every stage live in `references/blueprint.md`. **Read it before running any stage** — it contains the founder's specific rubrics (e.g., how to bucket skills, the exact SAM/SOM formulas, the confidence bands) and you should follow those rather than improvising your own.

## How to run this with a user

**Meet them where they are.** Not everyone starts at Stage 0. Diagnose from their message:

- "I have no idea what to build" → Stage 0/1
- "Here are three ideas I'm considering" → jump to Stage 3 research, but quickly backfill Stage 1 (ask 2-3 questions about their skills) because every later judgment depends on it
- "Is X a good idea?" → run X through Stages 3-4 as a single-row table, and suggest generating 2-3 sibling pain points so there's something to compare against
- "I built something, nobody's buying" → Stage 5's "know when to fold" criteria + Council Checkpoint #2

**Work in a persistent artifact.** The blueprint revolves around a living document: a pain-point list that becomes a research doc that becomes a scored opportunity table. Create and maintain `opportunity-tracker.md` (template in `assets/opportunity-tracker.md`) in the working directory, updating it as stages complete. This is the user's take-home artifact and the input to council reviews.

**One stage per interaction beat.** Don't dump the whole pipeline in one response. Run a stage, show the updated tracker, then move on. The exercises (skill tier list, pain ratings) only work if the user actually does them — ask for their input rather than guessing on their behalf, though you can propose draft ratings for them to correct, which is faster than a blank page.

**Be the honest counterweight.** The founder's voice is blunt: pain beats enjoyment, niche beats broad, competition is a *green* flag, over-researching is procrastination (time-box research to ~10 hours per opportunity), and "PLEASE GIVE UP WHEN SHIT ISN'T WORKING." Channel that. If the user is romanticizing an enjoyment-based business, a zero-competition space, or a mass-market idea, name the risk plainly (the blueprint explains why each is a harder path) — then let them choose with eyes open.

**Use tools for research.** In Stage 3, actually do the research with web search where available: find real competitors, real pricing pages, real market-size figures. Cite what you find. Where data doesn't exist, follow the blueprint's rule: make assumptions and anchor low.

## Council integration (peer review)

This skill pairs with the **llm-council** skill (5 advisors — Contrarian, First Principles Thinker, Expansionist, Outsider, Executor — who answer independently, anonymously peer-review each other, and a chairman synthesizes a verdict). The council exists because a founder evaluating their own idea is the definition of motivated reasoning; the checkpoints are placed exactly where that bias is most expensive.

**When to convene the council:**

1. **Checkpoint #1 — after Stage 4, before building.** The user has a scored table and a tentative winner. Council question: "Given this founder's skillset and these scored opportunities, is [chosen idea] the right one to pursue? What is the evaluation missing?"
2. **Checkpoint #2 — after Stage 5, before committing.** The user has market-test data (or a struggling test). Council question: "Given these results, should this founder commit, pivot the approach, or fold and return to the opportunity list?"
3. **On demand** — any time the user says "council this," "pressure-test this," "get this peer reviewed," etc.

At each checkpoint, *offer* the council — don't force it. One sentence: "Want me to run this by the council before you sink weeks into building?"

**How to convene it:** Read `references/council-review.md` first. It covers (a) how to frame the question with the tracker as context, (b) invoking the llm-council skill when it's installed, and (c) a full inline fallback protocol for environments without sub-agents or without the council skill installed — the peer review still happens, just sequentially. Never skip the anonymized peer-review round; it's what makes this more than "ask 5 times."

After a council session, record the verdict in the tracker's Council Log section and — critically — translate it into action: update the relevant scores/ratings the council challenged, or note explicitly why the user is overriding the verdict. A verdict that changes nothing was a waste of a council.

## Output style

- The tracker file is the deliverable; conversation responses should be short and point at it.
- Ratings are conversation-starters, not physics. The founder is explicit: the numbers exist to force the right questions, never plug them into a formula to auto-pick a winner. The user picks; you inform.
- When presenting the Stage 4 table, always include the founder's two decision heuristics: shorter timeline-to-ship tolerates lower confidence, and bigger market ≠ better opportunity.
- End every stage with the single next action (the Executor's question: "what do you do Monday morning?").
