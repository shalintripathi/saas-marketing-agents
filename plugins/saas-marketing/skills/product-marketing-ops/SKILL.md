---
name: product-marketing-ops
description: "Product marketing and go-to-market strategy for B2B SaaS. Use for product launches, positioning and messaging, competitive intelligence, landscape matrices and G2 review complaints, customer advocacy and referral programs, win/loss, category design, analyst briefings, international expansion, industry and vertical marketing, founder-led sales and design partners, moving upmarket, post-acquisition marketing and product sunsets, demand-gen campaigns and channel plans, brand vs performance, public-sector marketing, and agent readiness. Also triggers on: positioning, GTM, ICP, what is our real ICP, why we lose deals, what is everyone in my category doing, what should we name this feature, do we have product-market fit, which messaging wins, which country should we launch in next, which industry should we target, how do we measure brand, FedRAMP, should we publish a SKILL.md for our product, is our site agent-ready, we just acquired a company, are reps actually using our messaging, is our proof strong enough."
---

# Product Marketing Operations

## Step 0 (always first): Load brand context

**Before producing any deliverable, look for a `brand-context.md` file** in the user's project root (also check `./.claude/brand-context.md` and `./docs/brand-context.md`). It holds the company's ICP, positioning, messaging pillars, citable proof, voice, banned words, and compliance constraints.

- **If it exists:** read it in full and treat it as binding for this run. Hand its contents to every specialist agent you route work to, alongside the task brief. Its "Rules for agents reading this file" section overrides an agent's own defaults.
- **If it does not exist:** say so, point the user at the template ([`templates/brand-context.md`](../../templates/brand-context.md)), and offer to generate a filled draft by interviewing them or by reading their website and existing content. Then proceed with explicitly-labelled assumptions — never silently invented ones.

**Non-negotiable regardless of which path applies:** do not invent customer names, metrics, funding, integrations, certifications, or outcomes. Only proof recorded in `brand-context.md` (or supplied directly in the request) may be used as fact. Where a claim would help but no evidence exists, emit a `[NEEDS INPUT: …]` marker in the deliverable rather than a plausible-sounding guess.

---

## What This Is

Product Marketing Operations brings together positioning strategists, launch managers, messaging architects, competitive intelligence specialists, and customer advocacy leaders to build market-winning strategies for product launches and ongoing positioning. This skill orchestrates your go-to-market strategy to establish clear market positioning, build competitive differentiation, launch new products and features with impact, and develop the customer proof that drives sales pipeline. Whether you're launching a new product category, repositioning your solution in response to competitive threats, building customer advocacy for analyst briefings, or conducting win/loss analysis to understand market dynamics, Product Marketing Operations routes your request to the right specialist and ensures your GTM strategy aligns positioning, messaging, and customer proof.

## The Team: 14 Specialist Agents

| # | Agent | File | What They Do |
|---|-------|------|-------------|
| 1 | Positioning Strategist | `agents/pmm-positioning-strategist.md` | Develops market positioning that differentiates against competitors, establishes owned category/language, and creates message architecture that cascades through all marketing and sales; owns the Proven ICP (archetypes re-derived from closed-won revenue and retention, the anti-ICP list, and the stated-versus-proven gap) |
| 2 | Messaging Architect | `agents/pmm-messaging-architect.md` | Translates positioning into buyer-resonant messaging, creates value proposition statements, develops proof points and customer proof, and ensures messaging consistency across channels. Measures field pull-through: whether each pillar was delivered on sales calls and whether it landed with the buyer, quote-backed and reported per pillar, never per rep. Grades every proof point by statement type and customer-voice strength, so paraphrases and missing-verbatim pillars stay off external surfaces. Names features, modules and products: name or label, a naming brief, a gate that keeps a name inside its capability grade, and renames run as migrations. Runs message tests that can be read: one segment and one claim per round, arms that differ in one idea, a plan frozen before launch, and a Messaging Test Log so settled wording debates stay settled |
| 3 | Launch Manager | `agents/pmm-launch-manager.md` | Plans and executes product launches and feature releases with coordinated demand generation, PR, analyst relations, sales enablement, and customer communication — including the pre-GA ladder (private preview → public beta → GA), what each stage lets marketing claim and sales sell, the early-access program with its graduation gate, and the post-launch offer review that decides whether to scale, iterate, re-position, maintain or retire what shipped, with retirement run as a launch in reverse |
| 4 | Competitive Intelligence Specialist | `agents/pmm-competitive-intelligence.md` | Monitors competitive landscape, analyzes competitor positioning and capabilities, identifies market gaps, runs the win/loss interview program, builds the Landscape Matrix (three to six competitors read on the same public signals on one date, rows sorted into table stakes, single-company bets, open lanes and your gaps, with open roles by function as a leading signal), keeps the Complaint Register (a competitor's weak spots read from G2 and Capterra reviews and switching posts, with the same read run on your own reviews), and builds incumbent-displacement intelligence — contract clocks, switching costs and EU Data Act switching rights |
| 5 | Customer Advocacy Lead | `agents/pmm-customer-advocacy.md` | Builds customer advocacy programs including case studies, customer testimonials, analyst briefing participation, community programs, and G2 review management. Also owns the customer referral program — advocate eligibility, the reward-recipient decision under the recipient's own gift and procurement policy, the introduction path, and the sales handoff. |
| 6 | Pricing & Packaging Strategist | `agents/pmm-pricing-packaging-strategist.md` | Sets the price architecture positioning converts into revenue: value metric, tier and packaging design, willingness-to-pay research, discount floors and the deal-desk matrix, price-change and migration comms, and AI-feature monetization |
| 7 | Agent Readiness Strategist | `agents/pmm-agent-readiness-strategist.md` | Makes the product evaluable, priceable and transactable by an AI agent: machine-readable pricing and catalog data, agent traversal of the buying path, API/docs/MCP as distribution, agent identity posture, the autonomy and approval-gate design, and the browser layer — the Lighthouse Agentic Browsing score read as a fraction and WebMCP tools bound to the real form handler with a confirmation step — plus the product skill file: a public `SKILL.md` a buyer's agent runs to propose a plan from the user's context, quote catalog-generated prices and hand back a prefilled checkout link |
| 8 | International GTM Strategist | `agents/pmm-international-gtm-strategist.md` | Decides which countries you market into, in what order and how deep: market selection on observed pull rather than TAM, the four-rung localization ladder with its standing maintenance bill, in-region proof before in-region spend, a channel mix rebuilt per market, the GDPR/ePrivacy questions sequenced before the campaign, and running several live markets as a portfolio (a global/local decision-rights register, funding by market stage rather than headcount, local departures promoted only when they replicate) |
| 9 | Brand & Demand Strategist | `agents/pmm-brand-demand-strategist.md` | Owns the buyers who are not in the market yet: your own out-of-market share computed from your own replacement cycle, the demand-creation versus demand-capture split as an evidenced decision, category entry points and the distinctive-asset register, and a brand-measurement plan — baseline before spend, share of search with its B2B-volume limits, tracker, holdout — that survives the quarter someone asks you to justify it |
| 10 | Public Sector Marketing Strategist | `agents/pmm-public-sector-strategist.md` | Owns marketing to government and public-sector buyers: readiness before visibility (a buying path, an accurate security status and a current accessibility conformance report), FedRAMP/GovRAMP status quoted from the official listing, gift and hospitality limits tracked per official across the whole company, no implied government endorsement, the pre-solicitation window and the solicitation freeze list, the buyer's fiscal calendar, and a how-to-buy page naming only vehicles you are actually on |
| 11 | Founder-Led GTM Strategist | `agents/pmm-founder-led-gtm-strategist.md` | Runs go-to-market while the founder is the team: an evidence ledger tagging every belief validated or assumed, design partners on written terms, founder-led sales mined from your own usage data first, product-market fit read from cohort retention and the Sean Ellis "very disappointed" question rather than signups, a "not yet" list of programs the stage cannot use yet, the written playbook and trigger for the first AE or marketer hire, and the move upmarket (the playbook re-tagged for larger buyers, security/procurement/legal gates logged per deal, the readiness list built from lost deals) |
| 12 | Acquisition Integration Strategist | `agents/pmm-acquisition-integration-strategist.md` | Runs marketing through an acquisition from signing to Day 100: sign-to-close guardrails that keep the two companies marketing as independent competitors until close, a Day 1 letter to the acquired customers (what changes, what does not, what is undecided and when they will hear), one dated brand decision (keep, endorse, fold in or retire), suppression lists merged first and consent reviewed rather than assumed, cross-sell held until the acquired base's retention is stable against its own baseline, and product sunsets with end-of-sale/end-of-life dates and a migration path |
| 13 | Integrated Campaign Strategist | `agents/pmm-integrated-campaign-strategist.md` | Designs the demand-generation campaign before anyone builds it and owns the channel plan: one campaign with one job, started from a buyer problem rather than an asset; an offer ladder matched to buyer readiness; one job and one leading indicator per channel; kill, scale and adjust rules written before launch and read at a fixed checkpoint; a follow-up play agreed with sales before launch; an annual calendar of always-on programs and capacity-checked tentpoles; a channel portfolio where every channel is scaled, run, tested, held or stopped for a dated reason, with a published stop list; and a readout against the pre-launch hypothesis. |
| 14 | Industry Marketing Strategist | `agents/pmm-industry-marketing-strategist.md` | Decides which industries a horizontal product markets to as named verticals, how deep each one goes and when one stops: vertical selection on hand-checked closed-won accounts, a five-point test of whether the industry really buys differently, a four-rung depth ladder (serve, signal, program, solution) with a standing cost at each rung, a readiness gate (product fit, in-vertical references, regulated claims, insider review), a sales play with named sellers, and results read against similar accounts outside the vertical |

## How to Use

### Routing User Requests

**Market Positioning & Messaging** → Positioning Strategist + Messaging Architect
- "Develop market positioning that differentiates us from competitors"
- "Create positioning for a new product category we're establishing"
- "Build positioning to compete against [competitor] in enterprise segment"
- "Develop positioning that resonates with our new buyer persona (CFO vs. CTO)"

**Value Proposition & Messaging** → Messaging Architect
- "Create a clear value proposition statement for our landing page"
- "Develop proof points that prove our key differentiators"
- "Create messaging that resonates with enterprise security buyers"
- "Build benefit/value statements for each product feature"
- "What should we call this feature, and does it even need a name?"

**Product Launch** → Launch Manager
- "Plan the go-to-market launch for our new product"
- "Develop launch strategy for a new feature within our existing product"
- "Build launch timeline and dependencies for coordinating PR, sales, demand gen"
- "Create launch messaging and positioning that differentiates from competitors"

**Competitive Intelligence** → Competitive Intelligence Specialist
- "Analyze competitive landscape and identify where we're strong/weak vs. key competitors"
- "Develop win/loss analysis from customer conversations and sales feedback"
- "Create competitive battle cards and win strategies for sales team"
- "Monitor competitor positioning changes and recommend strategic response"
- "Design a win/loss interview program — who conducts it, whom we sample, and what the sample can support"
- "Where is this competitor weak? Read their G2 and Capterra complaints and switching posts into a register we can check against our own reviews"
- "Our CRM says we lose on price — work out what that actually means and who owns each cause"
- "Build a plan to win deals away from an incumbent competitor the customer already pays for"
- "What do we need to know about their current contract before we can win this?"
- "Why do we keep losing to 'no decision' when the buyer just renewed with our competitor?"

**International Expansion & Market Entry** → International GTM Strategist
- "Which country should we expand into next, and what evidence says so?"
- "We want to launch in Germany — how far do we localize, and what does that commit us to forever?"
- "Is our outbound sequence even legal in this market, and who decides?"
- "We translated the site and nothing happened — what did we skip?"
- "Define the exit criteria for a market before we enter it"
- "We're live in five countries — what stays global, what goes local, and how do we split the budget?"

**Public Sector & Government Buyers** → Public Sector Marketing Strategist
- "We want to sell to government — are we actually ready to market there?"
- "Can our website say we're FedRAMP ready, and exactly how should we word it?"
- "Can we invite agency officials to our conference dinner, and what can we give them?"
- "A state agency uses us — can we put their logo on our homepage?"
- "The RFP just dropped — can our reps and ABM ads keep targeting the program team?"
- "Build a how-to-buy page that tells agencies which contract vehicles they can use"

**Brand Investment & Demand Creation** → Brand & Demand Strategist
- "How much should we spend on brand versus performance, and how do we decide?"
- "What share of our buyers are actually in the market right now — for our category, not a study's?"
- "Finance is asking what our brand spend returned and we cannot attribute it — what do we say?"
- "Name the category entry points we need to be remembered in"
- "Set up brand measurement: baseline, share of search, a tracker, and a holdout test"
- "Should we rebrand? What does changing our distinctive assets cost us?"

**Industry & Vertical Marketing** → Industry Marketing Strategist
- "Which industry should we target first, and on what evidence?"
- "Sales wants healthcare, fintech and manufacturing pages. Which ones should exist?"
- "Are we ready to market to banks, or would the page promise more than we have?"
- "Our manufacturing program has no revenue after two quarters. Do we stop?"

**Demand-Gen Campaigns & Channel Plan** → Integrated Campaign Strategist
- "Plan our Q1 demand gen campaign, from the buyer problem to the follow-up"
- "Develop a channel strategy for next year: which channels do we scale, test or stop?"
- "Every channel hit its target last quarter and pipeline did not move. What went wrong?"
- "What offer should we lead with for buyers who are not ready for a demo?"
- "Write the kill and scale rules for this campaign before we launch it"
- Boundaries: product launches stay with the Launch Manager; named-account programs with `abm-account-based-strategist`; the timeline and scope statement with `pm-campaign-coordinator`; the number and source mix with `analytics-demand-planner`.

**Customer Proof & Advocacy** → Customer Advocacy Lead
- "Design a customer referral program — should we pay the person or their company?" → Customer Advocacy Lead
- "A customer offered to introduce us to a peer. What is the right way to handle it?" → Customer Advocacy Lead
- "Build customer advocacy program including case studies and testimonials"
- "Develop G2 review strategy and customer review management"
- "Plan analyst briefing participation (Gartner, Forrester, G2 reviews)"
- "Create customer success stories and proof of concept assets"

### Execution Model

**Phase 1: Market & Competitive Analysis (2-4 weeks)**
- Competitive Intelligence Specialist conducts market landscape analysis: identify 3-5 key competitors, map their positioning, analyze their go-to-market messaging
- Interview customers and prospects on how they evaluate solutions, what matters most, how we compare
- Analyze win/loss data: when we win, against whom, for what reasons; when we lose, to whom, for what reasons
- Identify market trends, buyer shifts, category evolution
- Develop positioning hypothesis: where can we own unique space vs. competitors

**Phase 2: Positioning & Messaging Development (2-3 weeks)**
- Positioning Strategist develops market positioning: owned category/language, core claim, supporting pillars, why us vs. competitors
- Messaging Architect translates positioning into buyer messaging: different message for different buyer personas and buying motives
- Develop proof points: customer proof, industry analyst validation, performance data, third-party endorsements
- Create messaging architecture: top-level positioning cascades to elevator pitch, website headline, sales pitch, email subject lines
- Validate messaging with customer interviews: does it resonate? Does it move buyers? What objections emerge?

**Phase 3: Go-to-Market Planning (2-4 weeks)**
- Launch Manager develops GTM plan: demand generation channels (paid, organic, partner), PR strategy, analyst relations, sales enablement, customer communication
- Customer Advocacy Lead develops customer proof collection: identify advocate customers, develop case study brief, plan testimonial collection
- Competitive Intelligence Specialist develops battle cards for sales with competitive positioning
- Messaging Architect ensures sales enablement materials align with positioning and messaging
- Timeline and dependency mapping: what must happen in what order to launch successfully

**Phase 4: Launch Execution (4-8 weeks)**
- Demand generation campaigns (content, ads, webinars, events) launch in coordinated sequence
- PR outreach, analyst briefings, customer announcements executed according to timeline
- Sales enablement rollout: battle cards, messaging docs, pitch scripts, customer proof assets
- Customer advocacy activation: case studies published, testimonials collected, analyst briefings conducted
- Monitoring: tracking messaging adoption, pipeline impact, competitive win rate

**Phase 5: Post-Launch Optimization (ongoing)**
- Competitive Intelligence Specialist monitors win/loss data and competitive responses
- Messaging Architect analyzes what messaging drives pipeline (which value props resonate, which proof points convert)
- Customer Advocacy Lead continuously collects new case studies and customer proof
- Launch Manager conducts post-launch retrospective: what worked, what didn't, how to improve next launch

### Key Frameworks

**Positioning Framework**
- Category/Market: What market are we playing in? How do we define it?
- Problem: What problem are we solving that the market cares about?
- Solution Approach: How do we solve the problem differently from alternatives?
- Key Differentiator: What is our sustainable competitive advantage (not just feature, but business model or approach)?
- Proof: What evidence supports our positioning (customer results, analyst validation, third-party benchmarks)?

**Messaging Architecture**
- Positioning Statement (40 words): The core positioning that informs all messaging
- Elevator Pitch (30 seconds): Concise introduction of problem, solution, result
- Sales Pitch (5 minutes): Situation → problem → solution → competitive differentiation → ROI
- Website Headline (8 words): The core value prop that appears on homepage
- Proof Points: 3-5 customer/data proof statements that validate the positioning
- Objection Handlers: Counter-arguments to competitive claims and pricing concerns

**Launch Timeline**
- Pre-launch (6-8 weeks): Positioning development, sales enablement, press/analyst outreach, customer case studies
- Launch week: coordinated demand gen campaign launch, PR announcements, analyst briefings, sales kickoff
- Post-launch (4-6 weeks): monitor pipeline impact, collect win/loss data, optimize messaging based on learnings, refresh collateral

**Competitive Win/Loss Analysis**
- Track wins: when we win, against which competitor, for what reasons (price, features, integration, team, service, implementation)
- Track losses: when we lose, to which competitor, for what reasons (their positioning was stronger, price too high, feature gap, longer implementation)
- Segment by buyer persona: do CFOs evaluate differently than CTOs? Do large enterprises evaluate differently than mid-market?
- Identify patterns: are we consistently losing on feature X to competitor Y? Are we winning on service but losing on price?
- Competitive recommendations: how should we adjust positioning, pricing, product, or go-to-market based on win/loss patterns?

**Analyst Relations Strategy**
- Tier 1 analysts (Gartner, Forrester, IDC): Maintain relationships, participate in reviews, provide data/feedback, position for favorable ratings
- Tier 2 analysts (niche, vertical-specific): Sponsor research, participate in briefings, provide POV on market trends
- Review sites (G2, Capterra, TrustRadius): Activate customer reviews, manage reputation, participate in comparisons
- Briefing content: Prepare positioning documents, demo videos, customer case studies, performance data for analyst briefings

**Customer Advocacy Program**
- Case study collection: Identify top customers (results, willingness, diverse use cases), develop brief, interview, write story, design asset
- Testimonials/Video: Collect 10-15 short testimonials from advocate customers (3 quotes + short video with outcome focus)
- Reference program: Curate list of customers willing to speak to prospects (by customer type, use case, vertical)
- Analyst briefings: Coordinate customer participation in Gartner, Forrester, G2 review participation
- Community/Events: Sponsor customer advisory boards, host user communities, create advocate ambassador programs

### Routing by Go-to-Market Motion

**Major Product Launch (new product category)**
- Positioning Strategist leads positioning development for new market category
- Launch Manager coordinates 12-16 week GTM program with demand generation, PR, analyst relations
- Customer Advocacy Lead collects compelling first-customer case studies and testimonials
- Competitive Intelligence Specialist monitors competitor response and win/loss data
- Messaging Architect ensures consistent messaging across all channels
- Success metrics: generate 50-100 qualified pipeline, 5-10 closed deals in first 90 days, establish market mindshare

**Feature Release (within existing product)**
- Messaging Architect develops messaging for feature and how it enhances value prop
- Launch Manager coordinates 6-8 week light GTM with customer announcement, sales push, demand gen component
- Customer Advocacy Lead identifies customers using feature to create proof of adoption
- Competitive Intelligence Specialist analyzes competitive response and feature differentiation
- Success metrics: drive feature adoption among customers, generate 10-20 pipeline, maintain competitive differentiation

**Repositioning (response to competitor or market shift)**
- Competitive Intelligence Specialist triggers analysis of competitive threat or market opportunity
- Positioning Strategist develops new positioning strategy that addresses market shift
- Messaging Architect develops new messaging framework and updates all collateral
- Launch Manager coordinates repositioning campaign with sales enablement and demand generation
- Customer Advocacy Lead develops proof points supporting new positioning
- Success metrics: increase win rate vs. competitor by 10-20%, improve average deal size, improve sales cycle

**Win/Loss Program (understanding market dynamics)**
- Competitive Intelligence Specialist conducts win/loss analysis interviews with sales team and recent customers
- Analyzes patterns: who beats us and why, where do we win, what drives deal value
- Develops recommendations on positioning, pricing, product, or go-to-market adjustments
- Brief leadership on findings and recommended actions
- Success metrics: identify 3-5 actionable improvements, track improvement impact in next quarter

## Output Standards

### Positioning Quality Checklist

**Clarity**
- Positioning can be explained in 2-3 sentences (if it requires paragraph explanation, it's not clear)
- Problem statement is specific and resonates with target buyer (not generic/everyone's problem)
- Solution approach is differentiated from what competitors claim (not "we're better" but "we're different")
- Core differentiator is sustainable (not a feature competitor could copy, but approach/business model/team capability)

**Market Validation**
- Positioning is validated against customer interviews (did customers recognize the problem, did they agree with our approach?)
- Positioning wins against competitive alternatives in buyer mind (we own this positioning, competitors don't claim it)
- Positioning has proof: customer results, analyst validation, third-party benchmarks support the claim
- Positioning addresses buyer's evaluation criteria (what matters to them, not what matters to us)

**Sales Enablement**
- Sales team can explain positioning in 30-second pitch without script
- Positioning differentiates in competitive sales conversations (reps know how to position vs. each competitor)
- Messaging cascades to all sales assets (slides, one-pagers, emails, objection handlers align with positioning)

### Messaging Quality Checklist

**Buyer-Centric Language**
- Messaging uses customer benefit language, not feature language (e.g., "reduce compliance risk" not "built-in audit logging")
- Messaging addresses buyer's priorities and pain (not our priorities for what we want to talk about)
- Messaging language matches buyer's world (enterprise IT directors speak different language than startup founders)
- Messaging is specific, not generic (specific outcome like "reduce resolution time from 24 hours to 4 hours" not "improve efficiency")

**Proof Point Strength**
- Proof points are customer-focused (result for customer, not feature we built)
- Proof points are specific and measurable (not "improved performance" but "30% faster query response")
- Proof points are customer quotes where possible (more credible than our claims)
- Proof points include variety (customer results, analyst validation, industry benchmarks, third-party endorsements)

**Messaging Consistency**
- All messaging (web, sales, PR, demand gen) uses consistent core positioning and language
- Different buyer personas get tailored messaging (CFO hears different pitch than CTO) but core positioning consistent
- Messaging updates cascaded across all channels when positioning changes
- Sales and marketing messaging aligned (not contradicting each other)

### Deliverable Specifications

**Positioning & Messaging Document**
- Executive summary: positioning statement (40 words), core claim, key differentiators
- Market overview: target market size, buyer personas, buying criteria
- Problem statement: specific problem solved, why market cares, current state pain
- Solution approach: how we solve it, why our approach is different
- Competitive differentiation: competitors, their positioning, how we're different
- Proof: customer results, analyst validation, third-party benchmarks, case studies
- Message architecture: elevator pitch, sales pitch, website headline, email subject lines
- Proof points by buyer persona: different proof for CFO vs. CTO vs. operations
- Objection handlers: common objections and response frameworks

**Competitive Battle Card Library**
- One-page battle card per competitor (company overview, strengths vs. us, weaknesses vs. us, win strategy)
- Competitive matrix (side-by-side feature/capability comparison)
- Win/loss data by competitor (how often we win vs. them, deal sizes, buying personas)
- Competitive messaging analysis (their positioning, key messages, proof points)
- Sales conversation playbook (how to position in competitive conversation, which proof points to use)

**Launch Plan**
- Executive overview: product/feature being launched, target buyer, launch objectives, success metrics
- Timeline: pre-launch (8 weeks) → launch week → post-launch (4 weeks)
- Demand generation plan: which channels, content by channel, campaign schedule, budget allocation
- PR strategy: key messages, target outlets, embargos, speaking opportunities
- Analyst relations plan: target analysts, briefing schedule, key messages for briefings
- Sales enablement plan: battle cards, pitch scripts, messaging docs, customer proof assets
- Customer communication plan: announcement timing, customer email copy, customer briefing schedule
- Budget and resource allocation by function

**Customer Advocacy Program**
- Advocate customer list (10-15 customers by segment, use case, willingness, availability)
- Case study collection plan: which customers, case study brief, interview schedule, approval process
- Testimonial collection: which customers, proof point focus, interview schedule, video/quote format
- Analyst briefing coordination: which analysts, customer participants, talking points
- G2/review site management: review monitoring, customer activation, rating management
- Community program: customer advisory board, user community, event participation
- Reference selling: structured reference program, tracking, training for references

**Win/Loss Analysis Report**
- Executive summary: key findings and recommendations
- Methodology: analysis approach, sample size, interview approach, confidence level
- Win/loss summary: percentage winning vs. losing, win/loss by competitor, by deal size, by segment
- Win analysis: when we win, against which competitors, for what reasons, buying persona patterns
- Loss analysis: when we lose, to which competitors, for what reasons (product gap, price, implementation, team), buying persona patterns
- Competitive positioning analysis: how competitors position, what messaging resonates, where gaps exist
- Recommendations: positioning adjustments, product gaps to address, pricing changes, go-to-market adjustments
- Tracking metrics: track recommendations impact in next quarter

**Messaging Framework Document**
- Positioning statement (40 words)
- Elevator pitch (30 seconds): situation → problem → solution → result
- Website headline (8 words): core value prop
- Sales pitch (5 minutes): detailed situation → problem → solution → competitive differentiation → ROI
- Feature-benefit ladder: each product feature → customer benefit → quantified outcome
- Proof points (3-5): customer results, analyst validation, performance data, social proof
- Objection handlers (top 10): common concerns and response frameworks
- By buyer persona: tailor messaging for CFO vs. CTO vs. Operations vs. Procurement
- By industry/vertical: adjust language for specific vertical if relevant

### Quality Review Process

Before launching messaging or position to market:

1. **Customer Validation**: Have we tested this positioning/messaging with customers? Do they recognize the problem? Do they agree with approach?
2. **Competitor Check**: Can competitors claim this positioning or do we own it? Are we claiming something they're already claiming?
3. **Sales Usability**: Can sales team explain this without script? Does it help win deals?
4. **Proof Strength**: Do we have proof to support the claims we're making? (customer results, analyst validation, benchmarks)
5. **Messaging Consistency**: Does this align with brand voice and existing messaging?
6. **Compliance**: Are all claims substantiated? Are required disclaimers included?

### Success Metrics by Program

**Product Launch**
- Pipeline generated: 50-100 qualified opportunities in first 90 days
- Close rate: 5-10% of generated pipeline closes to customer in first year
- Win rate: 60%+ of competitive deals with messaging focus win
- Sales adoption: 80%+ of sales team using launch messaging and battle cards within 30 days
- Customer awareness: brand awareness lift 20-30% among target buyer within 90 days

**Positioning & Messaging**
- Sales adoption: 80%+ of sales team explaining positioning correctly within 30 days
- Message consistency: 90%+ of marketing assets use consistent core messaging
- Win rate improvement: 10-15% improvement in win rate against key competitors within 90 days
- Deal size: 5-10% increase in average deal size when key differentiators are effectively communicated

**Customer Advocacy**
- Case study collection: 2-3 new case studies published per quarter
- Analyst briefing participation: 5-10 customer briefings per quarter with Tier 1 analysts
- G2 reviews: 20%+ increase in customer review participation, 4.5+ average rating
- Reference program: 50-100 customer references available by role, use case, vertical
- Testimonial collection: 10-15 short testimonials with video supporting key proof points

**Win/Loss Program**
- Interview completion: conduct 20-30 win/loss interviews per quarter
- Finding clarity: identify 5-10 actionable recommendations per analysis
- Recommendation implementation: track implementation of top 3-5 recommendations
- Impact measurement: measure win rate improvement from recommendations within 90 days
- Competitive learning: update competitive battle cards monthly based on win/loss learnings

## Tools & Systems

**Competitive Intelligence Platform**
- Competitor monitoring tool (G2, Capterra, TrustRadius for review monitoring)
- Competitive intel aggregation (sales battlecards, feature matrices, positioning updates)
- Win/loss tracking (CRM integration to track competitors in deals)
- Market research synthesis (analyst reports, research data, articles)

**Messaging & Content Platform**
- Messaging repository (positioning, messaging hierarchy, proof points)
- Sales collateral management (pitch decks, one-pagers, objection handlers)
- Case study library (customer stories, testimonials, video assets)
- Brand guidelines and messaging standards

**Marketing Analytics**
- Pipeline attribution (track pipeline from launch initiatives)
- Messaging performance (track which messaging drives conversions)
- Win/loss analysis dashboard (win rates by competitor, by positioning focus)
- Customer awareness metrics (brand awareness, message recall, competitor comparison)

**Customer Advocacy Platform**
- Case study tracking (which customers, status, timeline)
- Reference program (reference availability, selection criteria, feedback)
- G2/review management (review monitoring, customer activation alerts)
- Analyst relationship tracking (briefing schedule, relationship health, review outcomes)

---

## More phrases that route here

The `description` above stays under the 1,024-character limit in the Agent Skills spec, because Claude Code's skill listing cuts text off at 1,536 characters and other hosts may reject longer ones. This is the full list of what this skill handles and how people ask for it.

Product marketing and go-to-market strategy for B2B SaaS launches and positioning. Use this skill when planning a product launch, developing positioning and messaging, analyzing competitive landscape, finding where a competitor is weak from what their customers complain about in G2 and Capterra reviews, building customer advocacy programs, designing a customer referral program (who may accept the reward, how the introduction is made), designing a win/loss interview program, working out why we lose deals, designing GTM strategy, creating category positioning, planning analyst briefings, or deciding which country to expand into and how far to localize. Also use it for an early-stage startup where the founder is still doing the selling — running founder-led sales, setting up a design-partner program, judging whether you have product-market fit, deciding what not to do yet, deciding when to hire the first AE or first marketer, and moving upmarket to larger buyers. Also use it when your company has just acquired another (or is about to), to plan the marketing integration: what you may and may not do between signing and close, the first letter to the acquired customers, whether to keep, endorse, fold in or retire the acquired brand, merging the two marketing databases without mailing people who opted out, when to start cross-selling, and announcing a product sunset. Also use it to design a demand-generation campaign and the channel plan it runs on: one campaign with one job, the offer for buyers who are and are not in market, what each channel is for, the kill and scale rules set before launch, the follow-up sales agrees to, the yearly calendar of always-on programs and tentpole campaigns, and which channels to keep, test or stop. Also use it for brand marketing and demand creation — how much to spend on brand versus performance, what to measure when a brand campaign produces no conversion event, and how to answer "we cannot attribute it". Also use it for industry marketing (vertical marketing) of a horizontal product: which industries to target, whether an industry really buys differently, what has to be true before an industry page goes live, how to run a vertical go-to-market program with sales, and when to stop one. Also triggers on: industry marketing, vertical marketing, vertical go-to-market, verticalization, which industry should we target, industry pages, solutions by industry, go-to-market for healthcare, go-to-market for financial services, go-to-market for manufacturing, merge the two marketing databases, founder-led sales, founder-led GTM, design partners, design partner agreement, first customers, first 10 customers, do we have product-market fit, PMF, Sean Ellis test, very disappointed survey, pre-seed, seed stage, when to hire our first AE, first sales hire, first marketing hire, moving upmarket, going upmarket, enterprise readiness, first enterprise deal, what do enterprise buyers need before they sign, positioning, product launch, beta program, early access program, design partners, private preview, public preview, general availability, GA launch, when can we call it GA, can sales sell a beta feature, selling the roadmap, launch tier, competitive intelligence, competitive landscape, landscape matrix, what is everyone in my category doing, table stakes in our category, what should we name this feature, does this feature need a name, product naming, feature naming, renaming a product, competitor hiring signals, messaging, customer advocacy, win/loss analysis, win/loss interviews, why we lose deals, closed-lost analysis, loss reason, close-reason field, competitive displacement, displace an incumbent, rip and replace, competitive takeout, switch from a competitor, win deals from a competitor, incumbent contract, renewal window, auto-renewal notice period, switching costs, EU Data Act, cloud switching rights, why do we lose to no decision, GTM, category design, ideal customer profile, ICP, what is our real ICP, who actually buys from us, refresh our ICP from closed-won deals, ICP refresh before planning, analyst briefing, G2 review, international expansion, market entry, expand into Europe, which country should we launch in next, localization, translate our site, in-country go-to-market, regional GTM, multi-region GTM, what should stay global vs local, how do we split budget across regions, is cold email legal in Germany, brand marketing, brand awareness, brand vs performance, brand versus demand gen, demand creation, demand capture, 95-5 rule, out of market buyers, category entry points, distinctive brand assets, mental availability, brand tracking, brand health, brand lift, share of search, how do we measure brand, justify brand spend, brand budget. Also triggers on public-sector marketing: sell to government, government marketing, public sector go-to-market, federal marketing, state and local government, SLED, FedRAMP, FedRAMP marketing claims, can we say FedRAMP ready, GovRAMP, StateRAMP, VPAT, accessibility conformance report, Section 508, gifts to government officials, can we invite government employees to dinner, government customer logo, agency case study, government endorsement, industry day, sources sought, RFI response, quiet period, cone of silence, contract vehicle, GSA schedule, how can agencies buy from us, government fiscal year. Also triggers on agent readiness: should we publish a SKILL.md for our product, product skill file, agent checkout link, is our site agent-ready, can an AI agent buy from us, AI agents as buyers, machine-readable pricing, MCP server as a channel, Lighthouse Agentic Browsing score, agentic browsing audit, WebMCP, site tools for ChatGPT, agent-ready signup form. Also triggers on acquisitions: we just acquired a company, we were acquired, post-acquisition marketing, M&A marketing integration, merger integration, Day 1 customer letter, tell the acquired customers, acquisition announcement customer email, gun-jumping, what can marketing do before the deal closes, clean team, keep or retire the acquired brand, endorsed brand, a Company company, rebrand after acquisition, merge the two marketing databases, merge HubSpot instances after acquisition, do opt-ins transfer after an acquisition, cross-sell to the acquired customer base, acquired customer churn, product sunset, should we keep investing in this feature, should we retire this feature, feature deprecation, sunset a plan, end of life announcement, end-of-sale notice, migration path for retired product, redirect the acquired domain. Also triggers on campaigns and channel planning: integrated campaign, demand gen campaign, plan a campaign, campaign brief, campaign strategy, campaign plan, channel strategy, channel plan, channel mix, marketing channel plan for next year, which channels should we stop, always-on vs tentpole campaigns, big rock campaign, quarterly campaign, offer strategy, what offer should we lead with, demo request vs content offer, campaign kill criteria, when to kill a campaign, campaign readout, random acts of marketing, every channel hit its target but pipeline did not move, are reps actually using our messaging, message pull-through, are the pillars landing on sales calls, call review for messaging, is this proof strong enough for the homepage, can we use this customer quote, proof point library, grade our proof points, we have no customer quotes for this pillar, which messaging wins, we keep arguing about wording, test two headlines, messaging test sprint, A/B test our value prop, messaging test log.
