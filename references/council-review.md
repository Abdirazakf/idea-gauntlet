# Council Review Protocol

How to get startup ideas peer-reviewed by an LLM Council (per Karpathy's methodology: independent advisors → anonymous peer review → chairman synthesis). Used at the two pipeline checkpoints and on demand.

## Step 1: Frame the question (always)

Regardless of how the council runs, build the framed question from the tracker. Include:

1. **The decision** — phrased per checkpoint:
   - Checkpoint #1: "Given this founder's skillset and these scored opportunities, is [chosen idea] the right one to pursue next? What is the evaluation missing?"
   - Checkpoint #2: "Given these market-test results, should this founder commit, adjust the approach, or fold and return to the opportunity list?"
2. **Founder context** — the skill tier list and Stage 0 goals/constraints. This is essential: the council must judge fit-for-*this*-founder, not idea quality in the abstract.
3. **The data** — the scored opportunity table (Checkpoint #1) or test results: customers approached, conversions, pricing, verbatim feedback (Checkpoint #2). Include research findings (competitors, SAM/SOM) as available.
4. **Stakes** — what the founder is about to invest (e.g., "about to spend 2 months of nights/weekends building this").

Keep it neutral. Don't steer. Don't include your own recommendation.

## Step 2: Run the council

### Path A — llm-council skill is installed

Check the available skills list for `llm-council`. If present, read its SKILL.md and follow its session procedure end-to-end (5 parallel advisor sub-agents → anonymized peer review → chairman → HTML report + transcript), passing the framed question from Step 1. Point it at the tracker file as workspace context.

### Path B — inline fallback (no llm-council skill, or no sub-agents available, e.g. claude.ai)

Run the same protocol sequentially, yourself, with strict role separation. The value comes from genuinely inhabiting each lens one at a time — not writing five paragraphs of the same balanced take with different headers.

**Round 1 — Advisors (in this order, 150-300 words each, no hedging, no balance — each leans fully into its angle):**

1. **The Contrarian** — assumes the idea has a fatal flaw and hunts for it. What's wrong, missing, going to fail? Not a pessimist — the friend who saves you from a bad deal.
2. **The First Principles Thinker** — ignores the surface question: what is the founder *actually* trying to solve? May conclude the question itself is wrong.
3. **The Expansionist** — hunts for undervalued upside and adjacent opportunity. Ignores risk (Contrarian's job). What if this works better than expected?
4. **The Outsider** — responds with zero insider context, catching curse-of-knowledge blind spots. For startup ideas: reacts as a stranger seeing the pitch/product cold — would they even understand what it is?
5. **The Executor** — only cares whether it can be done and the fastest path. "What do you do Monday morning?" Flags brilliant ideas with no clear first step.

Write each advisor's response *before* moving to the next; do not let later advisors soften earlier ones.

**Round 2 — Peer review.** Relabel the five responses as Response A-E in a randomized order (note the mapping for the transcript). Then, once per advisor (five reviews, ≤200 words each), answer:

1. Which response is strongest, and why?
2. Which response has the biggest blind spot, and what is it?
3. What did ALL five responses miss?

Reference responses only by letter. This round is mandatory — it is what elevates the council above "ask 5 times."

**Round 3 — Chairman synthesis.** De-anonymize and produce the verdict in this exact structure:

```
## Where the Council Agrees
## Where the Council Clashes
## Blind Spots the Council Caught
## The Recommendation
## The One Thing to Do First
```

The recommendation must be a real answer — never "it depends." The chairman may side with a lone dissenter against a 4-1 majority if the dissenter's reasoning is strongest. "The One Thing to Do First" is a single concrete step, not a list.

## Step 3: Record and act

1. Append to the tracker's **Council Log**: date, checkpoint, one-line question, the chairman's Recommendation and One Thing verbatim, and a link/path to the full transcript.
2. Save the full session (framed question, 5 responses, 5 reviews with mapping, verdict) as `council-transcript-[timestamp].md` next to the tracker. If Path A produced its own report/transcript files, log their paths instead.
3. **Translate the verdict into the pipeline.** Update any scores the council successfully challenged (e.g., Contrarian exposed that Confidence "High" was unjustified → downgrade it and note why). If the user overrides the verdict, record the override and their reasoning in the Council Log — future sessions should see it.

## Anti-patterns

- Skipping peer review to save tokens — it's the mechanism, not decoration.
- Advisors that hedge or converge — if all five sound alike, rewrite Round 1.
- Counciling trivial questions ("should my landing page be blue?") — answer those directly.
- Running Checkpoint #2 with no data — the council can't evaluate a market test that wasn't run; send the user back to Stage 5 instead.
- A verdict that changes nothing in the tracker — either update ratings or record an explicit override.
