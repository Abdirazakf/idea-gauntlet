# idea-gauntlet

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) that runs startup ideas through a gauntlet: a serial founder's 6-stage blueprint for going from "what business should I start?" to a validated, committed idea — with built-in peer review from the [llm-council skill](https://github.com/tenfoldmarc/llm-council-skill) at the two checkpoints where founder self-delusion is most expensive. Most ideas are supposed to die in the gauntlet, cheaply, before you spend real time on them.

## The gauntlet

```
Stage 0: Clarify what you want (micro-SaaS vs. venture · pain vs. enjoyment)
Stage 1: Skillset evaluation        → skill tier list
Stage 2: Identify opportunities     → pain points rated on Pain / Frequency / Niche
Stage 3: Research                   → competition, customers, marketing-vs-sales, TAM/SAM/SOM
Stage 4: Categorize & pick          → Timeline-to-Ship / Opportunity Size / Confidence
   ⚖️  COUNCIL CHECKPOINT #1: peer-review the shortlist before building
Stage 5: Test the market            → leanest possible solution, goal = 10 paying customers
   ⚖️  COUNCIL CHECKPOINT #2: peer-review the commit-vs-fold decision with real data
Stage 6: Commit (or fold and loop back)
```

All progress lives in a persistent `opportunity-tracker.md` that survives across conversations.

## Council integration

At each checkpoint, the skill frames a neutral question from your tracker (including your skill tier list, so ideas are judged as fit-for-*you*) and convenes a 5-advisor council — Contrarian, First Principles Thinker, Expansionist, Outsider, Executor — with anonymized peer review and a chairman verdict, per Karpathy's LLM Council methodology.

- **Claude Code / environments with sub-agents:** hands off to the installed `llm-council` skill.
- **claude.ai / no sub-agents:** runs a faithful inline fallback (sequential advisors → anonymized A–E peer review → chairman).

Verdicts must have teeth: each one either updates a rating in the tracker or gets logged as an explicit override.

## Structure

```
SKILL.md                        # router + workflow
references/blueprint.md         # the founder's full stage-by-stage rubrics
references/council-review.md    # council protocol (handoff + inline fallback)
assets/opportunity-tracker.md   # tracker template
```

## Install

- **Claude.ai:** upload the packaged `.skill` file (or this folder zipped) via Settings → Capabilities → Skills.
- **Claude Code:** clone into `~/.claude/skills/` (personal) or `.claude/skills/` (project).

For the full council experience, also install [llm-council](https://github.com/tenfoldmarc/llm-council-skill).

## Credits

- Methodology: a serial founder's r/startups blueprint ("I'm a Serial Founder. Here's how I come up with Business Ideas.")
- Council methodology: [Andrej Karpathy's LLM Council](https://x.com/karpathy), skill by [@tenfoldmarc](https://github.com/tenfoldmarc/llm-council-skill)
