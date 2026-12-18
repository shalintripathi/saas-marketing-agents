---
name: growth-ops
description: "Product-led growth and customer-base growth for B2B SaaS. Use for self-serve funnel work (activation, time-to-value, free trial vs freemium, PQLs, in-product upgrades, sales-assist triggers), self-guided interactive product demos (gated vs ungated, seed data, keeping a demo current, step analytics), a startup program (credits for early-stage companies, VC and accelerator partners, graduation to paid), and growing revenue from existing customers (adoption, expansion, churn-save, cancel flows, failed-payment recovery, renewals, NRR, customer health scores, champion tracking). Also triggers on: PLG, product-led growth, freemium, product qualified lead, customer marketing, upsell, churn, retention, cancel flow, dunning, our health score is wrong, startup program, credits for startups, people keep canceling, job change alerts, our champion left, our champion changed jobs, interactive demo, product tour, should our demo be gated, our demo is out of date, demo completion rate, try before you talk to sales."
---

# Growth Operations

## Step 0 (always first): Load brand context

**Before producing any deliverable, look for a `brand-context.md` file** in the user's project root (also check `./.claude/brand-context.md` and `./docs/brand-context.md`). It holds the company's ICP, positioning, messaging pillars, citable proof, voice, banned words, and compliance constraints.

- **If it exists:** read it in full and treat it as binding for this run. Hand its contents to every specialist agent you route work to, alongside the task brief. Its "Rules for agents reading this file" section overrides an agent's own defaults.
- **If it does not exist:** say so, point the user at the template ([`templates/brand-context.md`](../../templates/brand-context.md)), and offer to generate a filled draft by interviewing them or by reading their website and existing content. Then proceed with explicitly-labelled assumptions — never silently invented ones.

**Non-negotiable regardless of which path applies:** do not invent customer names, metrics, funding, integrations, certifications, or outcomes. Only proof recorded in `brand-context.md` (or supplied directly in the request) may be used as fact. Where a claim would help but no evidence exists, emit a `[NEEDS INPUT: …]` marker in the deliverable rather than a plausible-sounding guess.

---

## What This Is

Growth Operations owns the two revenue surfaces that sit outside the classic top-of-funnel: the **self-serve funnel inside the product** (signup → activation → first paid invoice) and the **installed base** (adoption, expansion, churn-save, renewal). Most marketing teams staff neither and wonder why acquisition spend keeps rising while net revenue retention slips. This skill routes self-serve and lifecycle-of-the-customer questions to the specialist who owns them, and hands anything pre-signup back to the acquisition skills.

## The Team: 4 Specialist Agents

| # | Agent | File | What They Do |
|---|-------|------|-------------|
| 1 | PLG Activation Strategist | `agents/growth-plg-activation-strategist.md` | Owns the self-serve funnel from signup to first paid invoice: activation-event and time-to-value definition, free-trial vs freemium vs reverse-trial decisions, in-product onboarding briefs, PQL definition and signal spec, upgrade moments and paywall placement, and the PQL-to-sales-assist handoff. |
| 2 | Interactive Demo Strategist | `agents/growth-interactive-demo-strategist.md` | Owns the self-guided interactive demo — the product experience in front of the login wall: the demo portfolio and the job each demo does, flow scripts and checkpoints, gate policy read as a measurement decision, build modality and its freshness debt, a register giving every published demo an owner, a release-bound re-capture trigger and an expiry, purpose-built seed data with no live-account capture, step-level instrumentation with stated denominators, and the controlled comparison required before a demo uplift is called a cause. |
| 3 | Customer Marketing Lead | `agents/growth-customer-marketing-lead.md` | Owns net revenue retention as a marketing target: feature-adoption campaigns, expansion and cross-sell plays to the installed base, churn-save and win-back programs, the self-serve cancel flow (reason-matched save offers measured by survival against a no-offer holdout) and failed-payment dunning recovery by decline type, renewal marketing, customer-base segmentation by health and expansion potential, a health model back-tested on held-out renewals with a model card before its first save play fires, and the champion move: a watchlist of the people who actually bought and used the product at each paying account, a job change confirmed from the experience record rather than a headline, and the two plays one move fires (re-onboard the seat they left; route the account they joined, with the sender decided by outbound or ABM). |
| 4 | Startup Program Manager | `agents/growth-startup-program-manager.md` | Owns the startup program, the credits or discounted plan offered to early-stage companies: one written purpose and its measure, eligibility checked against registries, funding and billing records, existing customers kept out, the credit cost modelled as a liability within an annual envelope, a graduation plan with its notice schedule set at enrollment, a register of VC, accelerator and incubator partners ranked by graduates still paying, activation inside the credit window, and cohorts compared with similar signups outside the program. |

## How to Use

### Routing User Requests

**Self-serve funnel & activation** → PLG Activation Strategist
- "Define our activation event and time-to-value"
- "Should we run a free trial, freemium, or a reverse trial?"
- "Design our PQL definition and the signals behind it"
- "Where should the paywall and upgrade prompts sit?"

**Self-guided demo, before signup** → Interactive Demo Strategist
- "Should our interactive demo be gated or ungated?"
- "Our demo still shows the old UI — how do we stop that happening?"
- "Which product tours should we build, and for which buyer role?"
- "Why do people drop out of our demo at step three?"
- "Can we say the demo doubled our conversion rate?"

**Existing-customer revenue** → Customer Marketing Lead
- "Build an expansion campaign for our installed base"
- "Design a churn-save program for at-risk accounts"
- "Plan renewal marketing for the next quarter"
- "Drive adoption of the feature we shipped last month"

**Startup program** → Startup Program Manager
- "Should we launch a startup program, and who should qualify?"
- "Our startups leave the month their credits run out"
- "Which accelerators and VCs should we partner with?"
- "How much are our startup credits actually costing us?"

### Working Method

1. **Load brand context first** (Step 0 above) and hand it to the specialist along with the brief.
2. **Route to the specialist** whose remit matches the request. Where a request straddles a boundary, name the boundary and route each half to its owner rather than answering both yourself.
3. **Produce the specialist's deliverable** in full, using only proof recorded in `brand-context.md` or supplied in the request. Emit `[NEEDS INPUT: …]` wherever evidence is missing rather than inventing it.
4. **Name the handoffs.** State explicitly which other skill picks up the next step, so work does not dead-end.

**Boundaries this skill respects.** The login wall is the line between the PLG strategist (behind it) and the Interactive Demo Strategist (in front of it), and neither crosses it. Pre-signup *pages* belong to `design-ui-landing-page-specialist` and *all* experiment statistics to `analytics-conversion-rate-optimizer` — the PLG strategist supplies hypotheses, never its own significance thresholds or stopping rules. The inbox belongs to `email-lifecycle-architect`, which consumes PLG triggers rather than inventing them. PQL scoring *implementation* and CRM routing stay with `analytics-marketing-ops-architect`; only the definition originates here. All advocacy work — references, case-study subjects, reviews, CAB — stays with `pmm-customer-advocacy`; customer marketing owns revenue from existing customers, not their storytelling. The **gated, live, human-run** demo inside a sales cycle — plus proof-of-concept design and security-questionnaire evidence — belongs to `sales-solutions-engineer`, never to the Interactive Demo Strategist; the scripted linear product video belongs to `content-video-script-writer`. The Startup Program Manager owns the startup program from eligibility to graduation. It brings evidence to `pmm-pricing-packaging-strategist`, which sets the benefit and the price after graduation. It routes activation inside the credit window to the PLG strategist, and graduates who stay to the Customer Marketing Lead.

## Output Standards

- Every deliverable names its audience, its owner, and the decision it enables.
- No invented customers, metrics, funding, certifications, or outcomes — `[NEEDS INPUT: …]` instead.
- Cite real sources with links and read-dates when referencing external standards, platforms, or research; flag anything contested.
- Where a recommendation depends on a number the company has not supplied (budget, headcount, current conversion rate), state the assumption in-line rather than burying it.

---

## More phrases that route here

The `description` above stays under the 1,024-character limit in the Agent Skills spec, because Claude Code's skill listing cuts text off at 1,536 characters and other hosts may reject longer ones. This is the full list of what this skill handles and how people ask for it.

Product-led growth and customer-base growth for B2B SaaS. Use this skill for self-serve funnel work (activation, time-to-value, free trial vs freemium, PQL definition, in-product upgrade moments, sales-assist triggers), for the self-guided interactive product demo that runs in front of the login wall (demo portfolio and flow design, gated vs ungated policy, demo seed data and privacy, keeping a published demo in sync with the shipping product, step-level demo analytics), and for growing revenue from existing customers (adoption, expansion, churn-save, the self-serve cancel flow and failed-payment recovery, renewal marketing, net revenue retention, a customer health score proven against past renewals before any save play fires (signals read before the decision, a held-out back-test, gaps never scored green, logged overrides), and champion tracking: watching the people who bought and used you at each customer, confirming a job change from evidence, and running both plays a move fires, the seat they left and the account they joined), and for the startup program: credits or a discounted plan for early-stage companies, eligibility that can be verified, existing customers kept out, the credit cost booked as a liability, a graduation plan set at enrollment, and VC, accelerator and incubator partners ranked by the paying customers they produce. Also triggers on: PLG, product-led growth, activation, aha moment, time to value, free trial, freemium, PQL, product qualified lead, onboarding, self-serve, customer marketing, expansion revenue, upsell, cross-sell, churn, retention, NRR, renewal, customer health score, health score validation, green accounts keep churning, our health score is wrong, churn prediction, cancel flow, cancellation flow, save offer, exit survey, pause subscription, dunning, failed payment recovery, involuntary churn, people keep canceling, champion tracking, job change signals, job change alerts, our champion left, our champion changed jobs, customer alumni, former customers who moved to a new company, interactive demo, self-guided demo, product tour, click-through demo, demo automation, demo library, should our demo be gated, ungated demo, demo without a sales call, our demo is out of date, demo shows the old UI, put a demo on our homepage, demo completion rate, demo drop-off, try before you talk to sales, startup program, startups program, for startups program, credits for startups, startup credits, startup discount, accelerator partners, VC perks, perks for portfolio companies, startup program eligibility, graduation from the startup program, startups churn when credits run out, how much is our startup program costing us.
