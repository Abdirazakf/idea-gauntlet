# The Founder's Blueprint — Stage-by-Stage Reference

Distilled from a serial founder's methodology (9 startups, >$1bn combined valuation). Follow these rubrics rather than inventing your own. Worked examples from the original are included where they clarify the standard.

---

## Stage 0: Be clear about what they want

Before anything else, establish the user's constraints and ambitions. Paths range from a micro-SaaS producing passive income after a few months, to decade-long venture-scale companies. Both are valid. Ask about: time available, capital, risk tolerance, income needs, and whether they want a lifestyle business or a big swing. Keep answers in the tracker — they matter at Stage 4.

**Pain vs. Enjoyment.** Every business either solves a pain point (HubSpot, DoorDash, a pool service) or provides enjoyment (games, restaurants, media). Pain businesses are significantly easier and usually better, because:

1. Pain drives payment — each recurrence of the pain pushes the customer toward your solution; more/steadier pain supports higher pricing and loyalty.
2. Enjoyment businesses compete with *every other* form of enjoyment (a game competes with movies, social media, going outside).
3. Enjoyment businesses demand deep passion, more work, and standing out in a crowded field.

Enjoyment businesses can absolutely succeed — but make sure choosing one is a *conscious* choice of the harder path. Default the pipeline toward pain.

---

## Stage 1: Skillset evaluation

Any founder worth their salt answers "what business should I start?" with "I don't know" — because the answer is coupled to the individual's skillset.

Have the user build a **skill tier list**:

- **Good** — someone would pay them to do this, even at a junior level
- **Acceptable** — can do it; with practice could reach professional level
- **Bad** — sucks at it and/or has barely done it

Skills to evaluate (they can add their own): Sales, Graphic Design, Product Design, Content Creation/Creative, Marketing (hard skills — ad platforms, SEO), Public Speaking, Technical Literacy (low-code tools, site builders), Programming, Finance, Operational Efficiency (processes, organizing information), Leadership.

**The Business-Idea Venn Diagram principle:** likelihood of success is directly tied to the percentage of a business's *key skills* that the founder is already competent at. For any candidate business, list its 3-5 key skills and overlay them on the tier list. Example: an SEO SaaS needs Sales, Marketing knowledge, Product Design, Programming — a founder whose Bad bucket contains Sales and Marketing should not build it solo (or needs a co-founder who covers the gap). A game-server hosting service needing Programming, Technical Literacy, and Product Design fits that same founder well.

Re-evaluate periodically; the list changes over a career.

---

## Stage 2: Identifying opportunities

**Chase the pain.** Have the user mine their own life, day job, and the lives of people close to them for consistent frustrations. First-person pain points are gold: less research needed, more conviction, and the founder is data point #1 for product-market fit.

Rules for the pain-point list:

- Document pain points **only** — do NOT brainstorm solutions yet. Premature solutions muddy the later evaluation.
- Aim for a decent-sized, diverse set before rating anything.
- The list is a permanent living document; new pain points get added forever.

Then rate each pain point 1-5 on three axes. The numbers don't feed a formula — they force the right questions and reveal context. Always attach a one-line justification to each rating.

- **Pain** — how much does it suck? (5 = huge)
- **Frequency** — how often does it recur? (5 = constant)
- **Niche** — how narrow is the affected group? (5 = very niche)

**Niche is rated high-is-good.** Counterintuitively, more niche is better, especially early:

1. Less likely to hit competitors with true product-market fit
2. Easier to charge more for something tailor-built for an underserved group
3. Direct feedback is far easier to get
4. Growth loops work better inside niches
5. Expanding out of a niche later is easier than serving multiple niches upfront

The founder's view: there's essentially no such thing as "too niche" — if the pain is significant, a tiny group can still be worth pursuing. Don't discard for size at this stage.

**Worked example (founder's own list):**

| Pain point | Pain | Freq | Niche |
|---|---|---|---|
| Scheduling specialist doctor appointments | 3 (time-consuming, frustrating) | 2 (recurring but infrequent) | 1 (everyone) |
| Setting up browser residential proxies for scraping | 5 (huge time sink first time) | 1 (once done, easier next time) | 5 (specific devs) |
| Booking high-demand restaurants/experiences abroad pre-trip | 3 (off-hours, language issues) | 3 (tied to trip frequency) | 3 (distinct but sizable group) |
| Getting better at climbing | 2 (plateaus frustrate) | 4 (grows with skill) | 2 (large group) |

---

## Stage 3: Researching prospective opportunities

**Time-box: ~10 hours per opportunity.** Over-researching is where most would-be founders get permanently stuck. Enter this stage with the explicit intention to start building once key assumptions are validated.

### 3a. Competition — you WANT to find it

Finding competitors is a green flag: it validates the space and gives you learning material. Finding *none* usually means others tried and failed (nobody pays, not possible, etc.). If genuinely no competition exists, only proceed if at least one is true:

- The problem is unlocked by brand-new technology (then find tangential products solving similar problems), or
- The space is extremely niche (then research similar products in related niches).

Competitors don't need to be identical — they need to address the same underlying pain. For each competitor, answer:

1. **Pricing strategy** — what does the market pay? How do they charge (subscription vs. one-time, when payment is asked)?
2. **Size & growth** — employee count as a size gauge; investor-backed or bootstrapped; how did they grow?
3. **How they solve the pain point**
4. **How they frame the solution** — landing-page phrasing, claimed differentiators, price transparency (openness about price signals the space's price sensitivity)

*Example (restaurant-booking opportunity):* agencies charge flat fees scaled to reservation difficulty ($10-$100); a marketplace takes ~25% of seller price; all players bootstrapped, grew organically; the marketplace publicizes ~$12m/yr transaction volume; messaging targets acquisition difficulty ("Can't get a reservation at XYZ?").

### 3b. Customers — who and where

- **Who are they?** (largely answered by the niche evaluation)
- **Where do they spend time, online and offline?** Concretely: if asked to find *one* potential customer online right now, how long would it take?

### 3c. Marketing company or Sales company?

Early on, nearly every startup is one or the other — rarely both.

**Marketing company indicators:** easily targetable audience; low price / small deal size; simple self-setup; no contracts; selling to individuals.

**Sales company indicators:** high price / large deal size; complex setup; contracts or volume commitments; selling to businesses.

**Big red-flag filter:** if the opportunity requires a sales motion but the product price is very low, it's likely a bad business — you can't fund a sales team with no commission room. (Exceptions exist; the point is to force the question.)

### 3d. Market size — quick TAM/SAM/SOM

Do the cheap version now (a rigorous one only matters when raising investment). Gather:

- Rough # of people in the space
- Rough # who actually experience this pain (a subset — assume low when data is missing)
- Chargeable amount (for physical goods: your take after cost of goods)
- Purchase frequency per year (subscription = 12)

Then:

```
TAM = people in space   × charge × frequency
SAM = people in need    × charge × frequency
SOM = SAM × 0.10
```

Always anchor assumptions on the low end. Precision doesn't matter; order of magnitude does.

*Example:* ~40m international travelers (space) × 6% needing high-demand bookings (need, adjusted down from a biased 10% anecdote) × $50/order × 1/yr → TAM $2bn, SAM $120m, SOM $12m — which matched a real competitor's published ~$12m/yr volume.

---

## Stage 4: Categorizing opportunities & choosing

Build a table (the tracker) with one row per researched opportunity and three columns:

**Timeline to Ship** — time until a *lean* first version could capture the opportunity: `< 1 Month` / `1-3 Months` / `3+ Months` / `Ongoing`. Skillset-dependent (a SaaS is fast for an engineer, slow for a non-coder). ⚠️ If most opportunities land at 3+ months, the user is not thinking lean enough — it's rare to genuinely need that long before proving something out.

**Opportunity Size** — from the SOM: `Low (< $500k)` / `Mid (< $1m)` / `Large (< $10m)` / `Venture (> $10m SOM — VC-interesting territory)`.

**Confidence** — probability of making *any* money at all, combining space research with the founder's ability to execute (skillset fit): `Low (<10%)` / `Fair (10-50%)` / `Likely (50-80%)` / `High (>80%)`. Solving one's own pain justifiably raises this — if the founder would buy it, that's real signal.

**Choosing a winner — no formula.** The user decides based on what *they* want (Stage 0). Two heuristics to always present:

1. **As timeline-to-ship decreases, required confidence decreases.** A few weeks of work justifies gambling on a lower-confidence idea.
2. **Bigger scale ≠ better space.** Massive markets mean better-resourced competition and difficulty standing out. Venture-scale swings deserve very high confidence before diving in.

→ This is Council Checkpoint #1. Offer it before the user starts building.

---

## Stage 5: Testing the market

**Goal: 10 paying customers** (adjust for ad-supported or unusual models — the point is intentional validation, and ~10 is right for most). Success here = conviction + a real user group to learn from.

### What the test must answer

1. **Were my assumptions/research correct?** Confirming or correcting also calibrates the user's research technique for all future ideas.
2. **Can I get customers?** If it takes 100 conversations with in-market people before anyone shows interest, the opportunity or the approach is wrong.
3. **What do customers want?** Initial solution assumptions will be partly wrong; feedback may reveal the problem is already well-solved, forcing a big adjustment or a fold.

### The leanest possible solution

NOT a traditional MVP — the *simplest possible iteration* that addresses the pain. Some people pass this phase with a Google Form and manual labor. Anything not directly addressing the pain gets cut. Over-building here is the classic failure mode.

### Finding the first customers

Most reliable: in person, in conversation. **Lean into being early** — skip the polished landing page, business cards, and swag. Founders selling directly with humble eagerness is a superpower big companies can't match; people root for aspiring entrepreneurs. The founders' first few sales are often the easiest sales the company will ever make.

Tools for the belt:

- **Advisor shares** (0.1-0.5% total, framed as a big share *count*) for early customers — especially prestigious ones (lawyers, doctors, execs). Exploits the IKEA effect: part-makers become loyal feedback machines who roll with the punches.
- **Discounts — but always charge something.** Free users give worse feedback. Options: **sell at cost** (break-even; what the founder did early on), **godfather offer** (aggressive long-term locked price for early commitment), **free trial** only if the space expects it — and only with payment info + an agreed start-charging date, so evaluation stays serious.

### Know when to fold

Sunk-cost pressure peaks here, worsened by the community's "never give up" mythology. The founder's words: **"PLEASE GIVE UP WHEN SHIT ISN'T WORKING."** Never give up on being an entrepreneur; be extremely ready to give up on a specific opportunity. If the market isn't accepting the product, rapidly drop assumptions, the approach, or the whole space, and loop back to the (permanent, still-growing) pain-point list.

→ This is Council Checkpoint #2. Run it with the actual test data.

---

## Stage 6: Committing

This phase is where the vast majority of potential businesses die — and ironically, once validation arrives, committing is what many entrepreneurs find hardest. Shiny new ideas will keep appearing; time is the only truly limited resource. Once signs are good: **commit to the one thing.** Help the user close open loops (park other ideas in the pain-point list where they'll be waiting) and define what full commitment looks like for their situation.
