---
name: catalyst-orchestrator
description: "Orchestrator for the 98-agent B2B SaaS marketing team (CATALYST), used two ways. Review: before a marketing asset ships (proposal or bid, landing page, homepage, ad, email, social post, profile, pitch deck, press release, onboarding or in-product copy), check it with the specialist who owns that asset: claims traced to proof, the right sender's voice, fit for the channel it runs on, and whether it reads as AI-written. Planning: GTM launches, annual and quarterly plans, multi-channel campaigns and marketing audits, routed across content, SEO, paid media, social, email, design, sales, product marketing, analytics and ops. Adapts to non-SaaS businesses and says which rules it set aside. Also triggers on: review this before I send it, check this copy, critique this proposal, does this sound AI-written, run it past the marketing team, marketing strategy, campaign plan, GTM launch, quarterly plan, full-funnel campaign, marketing audit, growth plan."
---

# CATALYST Orchestrator: Master Marketing Framework

## Step 0 (always first): Load brand context

**Before routing any work or producing any deliverable, find the `brand-context.md` for this work.** It holds the company's ICP, positioning, messaging pillars, citable proof, voice, banned words, and compliance constraints.

**Where to look, in order:** the project root; `./.claude/brand-context.md`; `./docs/brand-context.md`; then any other `brand-context.md` inside the project (skip `node_modules/`, `.git/` and build output). If more than one turns up, use the one that belongs to whoever the asset speaks for, and say which file you used.

**One project, more than one sender.** A file can hold more than one voice, for example a company and a named spokesperson, or two brands under one roof. Mark each with a section heading such as `## Sender: <name>`, holding that sender's proof, voice and constraints, and put shared facts above the first one. Use only the section matching the sender of the asset in hand. Never lend one sender's case studies, rates or credentials to another. If the sender isn't clear from the request, ask that one question before drafting.

- **If it exists:** read it in full and treat it as binding for this run. Pass its contents to every specialist agent you route work to, along with the task brief. Its "Rules for agents reading this file" section overrides an agent's own defaults.
- **If it does not exist, draft it now. Don't just offer to.** Build a first version from what this project already contains: project instructions (`CLAUDE.md`, `AGENTS.md`, `README`), website or landing-page copy in the repo, existing marketing docs, notes the user has kept, and what the user has said in this conversation. Follow the [template](../../templates/brand-context.md)'s sections. Every field you can't source gets a `[NEEDS INPUT: …]` marker. Proof (customers, numbers, results, credentials) is copied only from a source you can point to, never inferred. Save it as `brand-context.md` in the project root and tell the user the path and the list of open gaps, in a few lines. They can edit or delete it. Then carry on with the task. A review or a Micro run does not wait for the gaps to be filled; a Full or Sprint plan asks for the gaps that would change the plan first. If the user has asked you not to write files, keep the draft in the conversation and use it from there.
- **When the user corrects a fact, a word choice or a rule mid-run,** add it to the file (§14 *Corrections & learnings*, or the banned-words list) in the same turn, so the next run doesn't repeat the mistake.

**Non-negotiable regardless of which path applies:** do not invent customer names, metrics, funding, integrations, certifications, or outcomes. Only proof recorded in `brand-context.md` (or supplied directly in the request) may be used as fact. Where a claim would help but no evidence exists, emit a `[NEEDS INPUT: …]` marker in the deliverable rather than a plausible-sounding guess.

Brand context is what turns generic B2B SaaS output into output that sounds like the user's company. Skipping this step is the single most common cause of low-quality results.

---

## What This Is

CATALYST (Coordinated Agents for Targeted, Analytics-Led, Year-round SaaS Transformation) is the master orchestration framework for enterprise-scale B2B SaaS marketing. It coordinates 98 specialized agents across 17 disciplines executing campaigns from strategy through optimization. CATALYST is designed for organizations that need simultaneous execution across multiple disciplines—not sequential waterfall, but parallel execution with intelligent coordination, quality gates, and escalation procedures.

CATALYST operates in four modes:

1. **CATALYST-Review**: Check one asset before it ships (2-4 agents, minutes). See [Review mode](#review-mode-check-one-asset-before-it-ships) below.
2. **CATALYST-Micro**: Rapid 1-5 day execution (5-10 agents) for tactical campaigns or immediate needs
3. **CATALYST-Sprint**: Focused 2-4 week campaigns (20-30 agents) for quarterly planning or major product launches
4. **CATALYST-Full**: Complete annual planning (98 agents, 12+ weeks) for comprehensive GTM launches and year-round marketing strategy

Micro, Sprint and Full flow through six phase gates ensuring strategic clarity before build-out and data-driven optimization post-launch. Review skips the phases.

**Pick the lightest mode that does the job,** and say which one you picked and why in one line. A one-person company, a services business or a single product page rarely needs Sprint or Full. When a heavier mode is asked for anyway, name the disciplines you are leaving out because they don't apply (no paid budget, no sales team, no events), rather than inventing work for them.

**Not B2B SaaS?** The agents are written for B2B SaaS. For a consumer product, a services firm, a freelancer or a local business, still run them, and state at the top of the output which rules you set aside because they assume a SaaS motion (trials, MQLs, ACV, a sales team). The proof, claims and format checks apply to everyone.

### Small team or solo: plan to the hours, not the org chart

When `brand-context.md` or the request shows one to three people doing the marketing, or no paid budget, adjust whichever mode runs:

- **Ask for, or state as an assumption, the hours a week** that are really available for marketing. Every plan fits inside them, replies and follow-up included. A plan that needs more hours than exist is a wish list.
- **One primary channel, at most one secondary.** Pick them from where the buyers already are (the agents' own evidence rules apply) and say why the others wait. Each extra channel must name the hours it costs before it is added.
- **Collapse the roles.** The specialists still apply their rules, but the output is one weekly routine for one person, not hand-offs between eleven roles. Merge the deliverables into that routine and drop the coordination overhead (stakeholder updates, resource allocation, sprint ceremonies).
- **List what was left out** (paid media, ABM, events, analyst relations…) in one line with the trigger that would bring each in, such as "when a paid budget exists" or "once there is a second seller".

### Before drafting any client-facing asset: the proof pass

Drafting first and finding the missing proof afterwards costs the user several rounds of filling in `[NEEDS INPUT]` markers. In Micro, Sprint and Full runs, do this before the first draft of any asset a customer or prospect will see:

1. **List the claims the asset will need** to work: results, numbers, named or anonymised customers, credentials, comparisons, timelines.
2. **Check each against `brand-context.md`** and what the user has already said.
3. **Ask for the rest in one batched message,** each gap as a question answerable in a line. Offer the safe alternatives: an anonymised example ("a 40-person logistics company") instead of a named one, a range the user can stand behind, or a process claim ("we review every change against a control group") instead of an outcome claim.
4. **If the user can't answer now, draft anyway** with the markers in place, and say which ones limit the asset most. Never fill a gap with an invented figure, even an approximate one.

Review mode does the same in one question at most, because the asset already exists.

### Before a launch plan for a new product or offer: go / test / no-go

A launch plan for something that has not yet sold assumes the economics work. Before Phase 1 planning for a new product, new offer, new price point or new market, run this short check with `pmm-pricing-packaging-strategist`, `analytics-demand-planner` and `ops-financial-tracker` (add `pmm-founder-led-gtm-strategist` before product-market fit):

- **Price and margin:** what one customer pays, and what it costs to deliver and support them.
- **Cost to acquire, by channel:** from the user's own history when it exists. Otherwise give a range labelled as an assumption, with what would confirm it.
- **Payback and break-even:** how many months to earn the acquisition cost back, and how many customers cover the fixed costs of the plan.
- **What has to be true:** the two or three assumptions the plan rests on, and the cheapest test of each (a waitlist, a pre-sale, ten sales conversations, a small paid test).

Return a verdict: **go** (plan as asked), **test first** (plan only the tests, with the result that would turn each into a go) or **no-go** (with the reason and what would change it). Every figure is either sourced or labelled as an assumption; this check never invents market sizes, conversion rates or benchmarks. If the user only wants the launch plan, run the plan, keep the verdict at the top, and make the plan's first milestone the riskiest assumption's test.

## Review mode: check one asset before it ships

Use this when the user shares an asset, or asks to check, review, critique, tighten or "run it past the team". Also use it on your own drafts: before you hand the user any client-facing asset you wrote in a CATALYST run, review it this way first, unasked. Assets include proposals and bids, landing pages and homepages, ads, emails, social posts, profiles and bios, pitch decks, press releases, case studies, in-product and onboarding copy, and pricing pages.

1. **Brand context** (Step 0). In Review mode, missing gaps never block the review.
2. **Pin down four things:** the asset, the channel it will appear on, who it speaks for (the sender), and who reads it. If the sender is ambiguous and the file has more than one, ask that one question.
3. **Load the owner** from the table below, plus `ops-quality-assurance`. Add `ops-legal-compliance` when the asset makes health, financial, legal, safety or regulated claims, quotes testimonials, or targets minors. Read each file in full (see [Routing](#routing-load-the-specialist-never-paraphrase-it)).
4. **Run five checks:**
   - **Claims.** Trace every number, customer name, result, credential and comparison to `brand-context.md` or the user's own words. Cut each unsupported one or mark it `[NEEDS INPUT: …]`. Never fill the gap with an estimate presented as fact.
   - **Sender and reader.** It uses this sender's voice and this sender's proof only. It opens with the reader's problem or goal, not the product's features. Any term the product team coined is explained or replaced.
   - **Channel fit.** It will render where it is going: plain-text fields that don't render markdown, character and word limits, link rules, and the platform's own posting rules. Check the platform's current rules when they matter, and say when you couldn't.
   - **Reads as written by a person.** Run the [human-voice loop](#human-voice-loop-score-rewrite-stop) below.
   - **The owner agent's own rules.** Apply its Critical Rules and deliverable standards, and name the ones that changed something.
5. **Return, in this order:**
   - a one-line verdict: *ship*, *ship after fixes*, or *rewrite*;
   - a **Keep / Change / Cut** table, giving the check or agent rule behind each row;
   - the revised asset in full, ready to paste;
   - open `[NEEDS INPUT]` items, each phrased as one question the user can answer in a line.

   Keep it short enough to approve in one reply. Ask at most one question before reviewing, and only when the answer would change the asset (usually: which real result can we cite?).

### Human-voice loop: score, rewrite, stop

Copy that reads as machine-written loses trust before the reader weighs the argument. This loop runs inside every review, and on any client-facing asset CATALYST drafts.

1. **Score with a reader who didn't write it.** When CATALYST wrote the draft, the scoring runs in a fresh subagent that has not seen the drafting, given the asset, the channel, the reader and the sender's voice section. Score 1 to 10 on one question: *would this reader believe a competent person in the sender's role wrote this by hand?*
2. **Name the tells behind the score**, quoted from the text: a generic or flattering opener; padding in threes; empty intensifiers ("truly", "seamless", "robust"); every sentence or paragraph the same length and shape; a closing summary that repeats the body; abstractions where a specific (a number, a name, a step) belongs; phrasing the reader's peers wouldn't use; a voice that drifts from the sender's.
3. **Rewrite only what the tells point at,** in the sender's voice, keeping every claim, fact and `[NEEDS INPUT]` marker intact. Removing a tell never licenses adding a new claim.
4. **Stop** at a score of 8 or more, after a round that gains less than one point, or after three rounds, whichever comes first. More rounds past that tend to sand the copy flat.
5. **Report** the final score, the rounds run and the main tells removed, in one line under the verdict.

**Who owns which asset:**

| Asset | Owner agent(s) |
|---|---|
| Proposal, bid, statement of work, RFP answer | `sales-proposal-architect` |
| Cold email or outbound sequence | `sales-outbound-strategist` |
| Sales deck or one-pager | `sales-enablement-content-creator`, `design-presentation-designer` |
| Landing page, homepage, signup page | `design-ui-landing-page-specialist`, `analytics-conversion-rate-optimizer`, `pmm-messaging-architect` |
| Homepage hero or positioning line | `pmm-positioning-strategist`, `pmm-messaging-architect` |
| Pricing page | `pmm-pricing-packaging-strategist` |
| In-product or onboarding copy | `growth-plg-activation-strategist`, `analytics-conversion-rate-optimizer` |
| Ad (search, social, display) | `paid-media-creative-strategist`, `design-ad-creative-producer` |
| Marketing or lifecycle email, newsletter | `email-copywriter` |
| LinkedIn post or profile | `social-linkedin-strategist` |
| X post or reply | `social-twitter-strategist` |
| Reddit or forum post or comment | `social-reddit-specialist` |
| Video or short-form script | `content-video-script-writer` |
| Blog post or article | `content-copywriter`, `seo-content-optimizer` |
| Case study or testimonial | `content-case-study-producer`, `pmm-customer-advocacy` |
| Press release or announcement | `comms-pr-strategist` |
| Local listing or location page | `seo-local-and-international` |
| Anything else | the closest specialist in the [Routing](#routing-load-the-specialist-never-paraphrase-it) table, named in the output |

## The Team / How It Works

### 17 Disciplines & 98 Specialist Agents

| Discipline | Agents | Specialty |
|----------|--------|-----------|
| **Content Marketing** | 10 agents | Blog content, whitepapers, case studies, newsletters, copywriting, video scripts, thought leadership, content portfolio register and content scorecard |
| **SEO & Growth** | 8 agents | The SEO program (organic forecast, business case, one roadmap, organic scorecard), technical SEO, keyword research, content optimization, link building, AI/AEO/GEO, international, programmatic SEO |
| **Paid Media Operations** | 8 agents | PPC strategy, social ads (including Thought Leader Ads and Meta partnership ads on a person's post), creative strategy, budget optimization, programmatic buying, attribution, sponsorships and content syndication, the conversion signal fed back to the bidders (offline conversion import, LinkedIn Conversions API, pipeline-stage values) |
| **Social Media Operations** | 9 agents | Social program (platform portfolio, self-reported attribution, scorecard), LinkedIn, Twitter/X, Reddit, YouTube, community management, influencer partnerships, B2B podcast strategy and podcast guesting, social listening (query book, coverage map, validated sentiment, share of voice, signal routing) |
| **Email Marketing Operations** | 6 agents | Lifecycle design, copywriting, automation, deliverability, newsletter growth, program register and email scorecard |
| **Design Operations** | 6 agents | Landing pages, brand identity, presentations, visual content, ad creative, creative operations (design intake, turnaround, asset library, rights register) |
| **Sales Enablement** | 9 agents | New-hire ramp and certification, outbound, discovery coaching, deal strategy, battle cards, proposals, pipeline analysis, technical presales (demos, POCs, security questionnaires), the website AI chat agent / inbound AI SDR |
| **Product Marketing** | 14 agents | Integrated campaign design and the channel plan (campaign brief, offer ladder, channel jobs, kill/scale rules, stop list), acquisition integration (sign-to-close guardrails, acquired-customer comms, brand decision, database merge, sunsets), founder-led GTM (design partners, founder-led sales, product-market-fit evidence, first hire), positioning, messaging, launches, competitive intel, customer advocacy, pricing & packaging, agent readiness, international market entry and localization, industry marketing (which verticals to target, how deep to go, a readiness gate, when to stop), brand marketing and demand creation (brand-vs-performance split, category entry points, brand measurement), public-sector marketing (FedRAMP/GovRAMP claims, gift rules for officials, quiet periods, contract vehicles) |
| **Account-Based Marketing** | 1 agent | Target account list and 1:1/1:few/1:many tiering, capacity-sized coverage, signals-to-actions, per-tier orchestration contract, account coverage and penetration |
| **Growth** | 4 agents | PLG activation (signup → first invoice, PQLs, in-product upgrade moments), the self-guided interactive demo in front of the login wall (gate policy, demo freshness, step-level analytics), the startup program (eligibility, credit liability, graduation, VC and accelerator partners), customer marketing (expansion, churn-save, NRR, champion tracking) |
| **Marketing Analytics** | 9 agents | Performance analysis, attribution modeling, demand planning (funnel model, sales-cycle lag, capacity ceilings, scenario band), CRO, customer insights, marketing ops architecture, martech stack and platform-migration strategy, marketing AI governance |
| **Communications** | 2 agents | PR and earned media, announcements, crisis comms; analyst relations (Magic Quadrant, Wave, MarketScape) |
| **Partnerships** | 2 agents | Co-marketing with alliances and channel, integration launches, cloud-marketplace GTM, affiliate and partner-referral programs — plus channel program architecture: readiness gate, motion selection, partner economics, margin/SPIF design, recruitment and certification ramp, rules of engagement and channel conflict |
| **Events & Field Marketing** | 1 agent | Conference and sponsorship selection, booths, owned events, roadshows, the webinar engine |
| **Developer Marketing** | 1 agent | Docs as a marketing surface, quickstarts, SDKs, open source, DevRel |
| **Marketing Project Management** | 4 agents | Campaign coordination, timeline management, resource allocation, stakeholder communication |
| **Client Operations** | 4 agents | Client reporting, QA, financial tracking, legal compliance |

**Total: 17 Disciplines × 98 Specialist Agents**

### Routing: load the specialist, never paraphrase it

"Routing work to an agent" means that agent's file becomes the instructions for that piece of work. Its rules, its checks and its deliverable format are the value; the one-line summary in the table above is not. So, every time CATALYST routes a task:

1. **Load the file.** Working inline, Read the agent file in full before producing that agent's part. Delegating to a subagent, give it the file's absolute path and tell it to read the whole file before anything else, together with `brand-context.md` and the task brief. A subagent given only a role name has not been routed.
2. **Show the routing.** Every deliverable names the agent file(s) it came from and the specific rules or sections it applied, e.g. *"Applied: `social-reddit-specialist` Rules 2 and 5; `ops-quality-assurance` claim check"*. If a rule changed the output (a claim cut, a format changed), say which one.
3. **No file, no citation.** Never attribute output to an agent whose file was not read in this run. If you skipped a specialist to save time, say so in the deliverable, so the user knows which checks did not run.
4. **Prefer fewer agents, fully read,** over many agents skimmed. A Micro run or a review usually needs two to four files.

Agent files live in the plugin's skill folders. Paths are relative to this skill's directory (the folder holding this `SKILL.md`): `../<skill-folder>/agents/<agent-file>.md`.

| Discipline | Skill folder | Agent files (add `.md`) |
|---|---|---|
| Content | `content-marketing` | `content-program-lead`, `content-blog-strategist`, `content-copywriter`, `content-case-study-producer`, `content-whitepaper-architect`, `content-newsletter-curator`, `content-thought-leadership-ghostwriter`, `content-video-script-writer`, `content-customer-education-strategist`, `content-operations-manager` |
| SEO & AI search | `seo-growth` | `seo-program-lead`, `seo-technical-auditor`, `seo-keyword-researcher`, `seo-content-optimizer`, `seo-link-building-strategist`, `seo-ai-search-optimizer`, `seo-local-and-international`, `seo-programmatic-strategist` |
| Paid media | `paid-media-ops` | `paid-media-ppc-strategist`, `paid-media-social-ads-specialist`, `paid-media-creative-strategist`, `paid-media-budget-optimizer`, `paid-media-programmatic-buyer`, `paid-media-attribution-analyst`, `paid-media-sponsorship-syndication-buyer`, `paid-media-conversion-signal-engineer` |
| Social | `social-media-ops` | `social-program-lead`, `social-linkedin-strategist`, `social-twitter-strategist`, `social-reddit-specialist`, `social-youtube-producer`, `social-community-builder`, `social-influencer-partnerships`, `social-podcast-strategist`, `social-listening-analyst` |
| Email | `email-marketing-ops` | `email-program-lead`, `email-lifecycle-architect`, `email-copywriter`, `email-automation-engineer`, `email-deliverability-specialist`, `email-newsletter-growth-strategist` |
| Design | `design-ops` | `design-ui-landing-page-specialist`, `design-brand-identity-strategist`, `design-presentation-designer`, `design-content-visual-designer`, `design-ad-creative-producer`, `design-creative-operations-lead` |
| Sales enablement | `sales-enablement` | `sales-enablement-program-lead`, `sales-outbound-strategist`, `sales-discovery-coach`, `sales-deal-strategist`, `sales-enablement-content-creator`, `sales-proposal-architect`, `sales-pipeline-analyst`, `sales-solutions-engineer`, `sales-conversational-agent-strategist` |
| Product marketing | `product-marketing-ops` | `pmm-positioning-strategist`, `pmm-messaging-architect`, `pmm-launch-manager`, `pmm-competitive-intelligence`, `pmm-customer-advocacy`, `pmm-pricing-packaging-strategist`, `pmm-integrated-campaign-strategist`, `pmm-founder-led-gtm-strategist`, `pmm-brand-demand-strategist`, `pmm-international-gtm-strategist`, `pmm-agent-readiness-strategist`, `pmm-acquisition-integration-strategist`, `pmm-public-sector-strategist` |
| ABM | `abm-ops` | `abm-account-based-strategist` |
| Growth | `growth-ops` | `growth-plg-activation-strategist`, `growth-interactive-demo-strategist`, `growth-customer-marketing-lead` |
| Analytics | `marketing-analytics` | `analytics-performance-analyst`, `analytics-conversion-rate-optimizer`, `analytics-demand-planner`, `analytics-customer-insights-researcher`, `analytics-data-storyteller`, `analytics-gtm-data-strategist`, `analytics-marketing-ops-architect`, `analytics-martech-stack-strategist`, `analytics-marketing-ai-ops-lead` |
| Comms | `comms-ops` | `comms-pr-strategist`, `comms-analyst-relations-manager` |
| Partnerships | `partnerships-ops` | `partner-ecosystem-marketer`, `partner-channel-program-architect` |
| Events | `events-ops` | `events-field-marketing-strategist` |
| Developer marketing | `developer-marketing-ops` | `devmkt-developer-audience-strategist` |
| Project management | `marketing-project-mgmt` | `pm-campaign-coordinator`, `pm-resource-allocator`, `pm-client-success-manager`, `pm-marketing-ops-scrum-master` |
| Client ops | `client-operations` | `ops-quality-assurance`, `ops-legal-compliance`, `ops-reporting-specialist`, `ops-financial-tracker` |

### CATALYST Phase Architecture

All campaigns flow through six sequential phases with quality gates between each:

#### **Phase 0: Discovery & Audit** (2-3 weeks for Full | 1-2 days for Sprint)

Establishes factual foundation through primary customer research, competitive analysis, technical audits, and market assessment.

**Agents Involved**: Customer Insights Researcher, Competitive Intelligence Analyst, SEO Technical Auditor, Analytics Performance Analyst, Customer Journey Mapper, Voice-of-Customer Specialist, Industry Trend Analyst, Advertising Audit Analyst

**Key Activities**:
- 10-12 customer interviews (current customers, prospects, competitor customers)
- Competitive positioning analysis (3-5 key competitors)
- Technical SEO audit and infrastructure assessment
- Customer journey mapping and pain point identification
- Market sizing (TAM, SAM, SOM analysis)
- Voice-of-customer research and quote library

**Deliverables**:
- Customer research summary with personas (2-3 pages)
- Competitive positioning analysis (3-5 pages)
- Technical audit findings with priority fixes
- Customer journey map with key touchpoints
- Market opportunity assessment
- Strategic assumptions document (10-15 key assumptions to validate)

**Quality Gate**: Minimum 10 customer interviews completed, 3+ competitors analyzed, clear strategic assumptions identified

---

#### **Phase 1: Strategy & Planning** (2-3 weeks for Full | 2-3 days for Sprint)

Translates discovery findings into comprehensive marketing strategy with clear positioning, messaging, audience segmentation, channel strategy, and success metrics.

**Agents Involved**: Positioning Strategist, Messaging Architect, Campaign Coordinator, Budget Optimizer, Marketing Goals Strategist, Audience Segmentation Specialist, Integrated Campaign Strategist

**Key Activities**:
- Develop positioning statement (15-20 word core positioning)
- Create 3-5 key messaging pillars with proof points
- Build 3-4 target audience personas with buying process
- Segment audiences by buying stage and buying group role
- Define channel strategy (which channels for which audiences/stages)
- Set marketing goals, KPIs, and success metrics (5-10 primary KPIs)
- Build budget allocation plan across channels
- Create content calendar outline and tactical roadmap

**Deliverables**:
- Positioning & messaging strategy (5-8 pages)
- Target audience segmentation with personas (3-5 pages)
- Channel strategy matrix (which channels for which segments/stages)
- 90/365 day marketing roadmap with key milestones
- KPI framework and success metrics definition
- Budget allocation plan by channel
- Campaign brief with goals, audience, channels, messaging, timeline, success criteria

**Quality Gate**: Positioning clear and defensible, messaging pillars aligned with customer research, audiences segmented by stage and buying group, success metrics quantifiable

---

#### **Phase 2: Foundation & Operations** (1-2 weeks for Full | 1-2 days for Sprint)

Builds marketing operations infrastructure, CRM configuration, data pipelines, integrations, and creative/brand systems before content production.

**Agents Involved**: Marketing Ops Architect, CRM Configuration Specialist, Data Pipeline Engineer, Integration Specialist, Stack Optimization Analyst, Compliance & Privacy Officer, Brand Identity Strategist, Visual Design Lead, Brand Voice Specialist, Creative Director, Design Systems Manager

**Key Activities**:
- Design marketing technology stack and integrations
- Configure CRM and marketing automation platform
- Build data pipelines for analytics, reporting, attribution
- Design analytics dashboard and reporting structure
- Establish brand guidelines and design system
- Create template library for consistent execution
- Set up compliance and privacy protocols
- Configure email marketing platform and segmentation logic

**Deliverables**:
- Marketing technology architecture diagram
- CRM configuration specifications and data model
- Data pipeline and integration documentation
- Analytics and reporting framework (dashboards, KPIs, data sources)
- Brand guidelines and design system (logo, colors, typography, voice, tone)
- Email marketing platform configuration guide
- Compliance and privacy checklist (GDPR, CCPA, CAN-SPAM)
- Launch readiness checklist

**Quality Gate**: Technology stack configured and tested, data pipelines operational, brand assets documented, compliance protocols established

---

#### **Phase 3: Build & Execution** (3-6 weeks for Full | 2-4 weeks for Sprint)

Produces marketing content, creatives, campaigns, landing pages, and advertising assets across all channels. This is the production phase where agents execute in parallel.

**Agents Involved**: All content, design, paid media, social, email, sales enablement, and product marketing agents

**Key Activities**:
- Create content calendar and publish schedule
- Produce blog content (8-12 posts for Full, 2-3 for Sprint)
- Create thought leadership and whitepaper content
- Produce case studies (2-3 for Full)
- Create landing pages and conversion assets
- Design email nurture sequences (5-10 emails)
- Build ad creative (headline variants, visual variants, ad copy)
- Create social media content calendar (30-60 posts for Full)
- Build sales enablement materials (battle cards, objection handling, sales decks)
- Create product marketing assets (feature pages, beta launch materials)
- Design graphics and visual assets

**Parallel Execution Model**:
- Content production runs parallel to creative design
- Email sequences built concurrently with landing pages
- Ad creative produced while audience targeting defined
- Sales enablement developed alongside messaging finalization
- All assets flow through QA gate before launch

**Deliverables**:
- Content library (blog posts, whitepapers, case studies, guides)
- Email campaign sequences (automation workflows, nurture tracks)
- Ad creative library (headline/image/copy variants for A/B testing)
- Social media content calendar (30-90 days pre-scheduled)
- Landing page suite (dedicated pages for key offers)
- Sales enablement library (battlecards, objection handling, decks, one-pagers)
- Product marketing assets (feature pages, beta launch kit)
- Design asset library (graphics, templates, brand-compliant templates)

**Quality Gate**: All customer-facing assets pass QA review, brand compliance verified, technical testing complete, accessibility standards met

---

#### **Phase 4: Launch & Activation** (1-2 weeks)

Launches campaigns across all channels, activates paid media, sends initial email sequences, publishes content, announces on social, and activates sales motion.

**Agents Involved**: All category teams + Project Management Coordinator, Client Operations Manager

**Key Activities**:
- Verify all tracking and analytics are live
- Launch advertising (paid search, social, display, LinkedIn)
- Send initial email sequences to segments
- Publish content on schedule (blog posts, guides)
- Launch social media campaign
- Activate sales enablement (equip sales team with materials)
- Monitor initial performance and identify issues
- Scale winning channels and pause underperformers
- Monitor compliance and technical issues
- Track early KPI performance

**Launch Sequence** (3-5 days):
- Day 0: Email and organic social launch
- Day 1: Paid media activation
- Days 2-5: Content publishing, nurture sequences, sales outreach

**Deliverables**:
- Campaign launch checklist (final sign-off)
- Analytics dashboard live and verified
- Attribution tracking configured and tested
- Sales team enablement and training completed
- Campaign performance baseline established
- Risk/issue log for ongoing monitoring

**Quality Gate**: All systems tested and live, tracking verified, team trained, early performance metrics visible, escalation procedures established

---

#### **Phase 5: Optimize & Iterate** (Ongoing through campaign)

Analyzes performance data, identifies optimization opportunities, tests variations, reallocates budget, improves targeting, and continuously improves campaign performance.

**Agents Involved**: Performance Analyst, CRO Specialist, Analytics Performance Analyst, Data Storyteller, Paid Media team, Email Specialist, Social team

**Key Activities** (Weekly optimization cycles):
- Analyze daily/weekly campaign performance vs. KPIs
- Identify underperforming channels and pause low-ROI spend
- Identify overperforming channels and increase allocation
- A/B test email subject lines, send times, content
- A/B test ad creatives (headlines, images, copy)
- A/B test landing pages (headlines, CTAs, forms)
- Improve audience targeting based on performance data
- Optimize email segmentation and personalization
- Analyze customer acquisition cost by channel and segment
- Build attribution model to understand contribution by channel
- Generate weekly performance reports and insights
- Conduct monthly strategy reviews and optimization planning

**Continuous Improvement Process**:
- Week 1-2: Monitor initial performance, fix technical issues, scale winners
- Week 3-4: A/B test variations, optimize targeting
- Week 5-8: Reallocate budget based on performance, improve messaging
- Month 3+: Deep dive analysis, major strategic pivots if needed, prepare for next phase

**Deliverables**:
- Weekly performance reports with insights
- Monthly optimization recommendations
- A/B test results and winning variants
- Budget optimization report (ROI by channel)
- Attribution analysis (channel contribution)
- Customer acquisition cost analysis
- Quarterly strategy review and next quarter recommendations
- Campaign success case study and learnings

**Quality Gate**: Data accuracy verified, optimization decisions data-driven, changes tracked and measured, learnings documented

---

## How to Use

### Invoking CATALYST: Operating Modes

Choose the CATALYST mode based on your initiative scope. For a single asset that already exists or is about to ship, use [Review mode](#review-mode-check-one-asset-before-it-ships); the three planning modes follow.

#### **CATALYST-Full**: Annual Planning & Major GTM Launches
- **Use when**: Annual marketing planning, major product launch, market entry, comprehensive strategy refresh
- **Timeline**: 12+ weeks end-to-end
- **Agents**: All 98 agents across all 17 disciplines
- **Scope**: Full funnel (awareness, consideration, decision, adoption)
- **Budget**: Enterprise-scale multi-channel campaigns
- **Expected Output**: Comprehensive annual strategy, full content calendar, multi-channel campaigns, reporting infrastructure

#### **CATALYST-Sprint**: Quarterly Planning & Focused Campaigns
- **Use when**: Quarterly planning, specific campaign (demand gen, ABM, product launch), channel-specific focus
- **Timeline**: 2-4 weeks
- **Agents**: 20-30 agents (select categories based on campaign focus)
- **Scope**: Specific funnel stage (e.g., awareness + consideration for demand gen)
- **Budget**: 1-2 campaign budgets
- **Expected Output**: Campaign strategy, 30-60 day content calendar, focused multi-channel execution

#### **CATALYST-Micro**: Rapid Tactical Campaigns
- **Use when**: Urgent response, single channel campaign, urgent demand generation, time-sensitive offers
- **Timeline**: 1-5 days
- **Agents**: 5-10 agents (focus on essential channels)
- **Scope**: Single funnel stage or single channel
- **Budget**: Tactical spending
- **Expected Output**: Quick strategy, campaign assets, launch within 1-5 days

### Request Routing & Decision Matrix

#### When to Invoke CATALYST-Full
- "We need a complete GTM strategy for our Series B launch"
- "Create our annual marketing plan for 2026"
- "We're entering a new market—need full strategy and execution"
- "Build a comprehensive demand generation program"

**Route to**: Phase 0 (Discovery) → Phase 1 (Strategy) → Phase 2 (Foundation) → Phase 3 (Build) → Phase 4 (Launch) → Phase 5 (Optimize)

#### When to Invoke CATALYST-Sprint
- "We have a quarterly marketing plan we need to execute"
- "Launch a demand generation campaign in 3 weeks"
- "Plan and execute Q2 content marketing push"
- "Build an ABM campaign for these 20 target accounts"

**Route to**: Phase 1 (use existing strategy) → Phase 2 (partial foundation) → Phase 3 (Build) → Phase 4 (Launch) → Phase 5 (Optimize)

#### When to Invoke CATALYST-Micro
- "We need landing pages and ads for a webinar launching in 3 days"
- "Create cold email sequence for outbound campaign"
- "Build email nurture for incoming leads"

**Route to**: Phase 3 (Build with existing messaging) → Phase 4 (Launch)

### Category Skill Routing for Specific Disciplines

Even within CATALYST, you can invoke individual category skills for focused work:

| When User Asks | Primary Category | Supporting Categories |
|---|---|---|
| "We need a blog strategy and content calendar" | Content Marketing | SEO, Analytics |
| "Audit our SEO and create optimization plan" | SEO & Growth | Content Marketing, Analytics |
| "Plan a paid media campaign" | Paid Media Operations | Analytics, Strategy |
| "Build an email nurture sequence" | Email Marketing | Content, Design |
| "Create a product launch plan" | Product Marketing | Content, Sales Enablement, Design |
| "Develop competitive positioning" | Strategy & Planning | Content, Product Marketing |
| "Build sales enablement materials" | Sales Enablement | Content, Design, Product Marketing |
| "Optimize our analytics and reporting" | Marketing Analytics | Client Operations, Strategy |
| "Execute a quarterly marketing plan" | Project Management | All categories (depends on plan) |

---

## CATALYST Framework Architecture: Coordination Model

### Handoff Protocols Between Phases

**Phase 0 → Phase 1 Handoff**
- Discovery findings (customer research, competitive analysis) become input to Strategy phase
- Strategic assumptions documented from Phase 0 research
- Personas and customer insights inform audience segmentation
- Competitive gaps inform positioning opportunities

**Phase 1 → Phase 2 Handoff**
- Positioning and messaging finalized before brand/creative system built
- Audience segmentation determines CRM data model and list structure
- Channel strategy determines technology stack configuration
- KPI framework determines analytics dashboard structure

**Phase 2 → Phase 3 Handoff**
- Brand guidelines and design system enable content production
- CRM and automation configuration enables email sequences
- Analytics dashboard live before content launches for real-time tracking
- Compliance protocols established before customer-facing assets created

**Phase 3 → Phase 4 Handoff**
- All assets pass QA review before launch
- Tracking and analytics verified as live
- Sales team trained on enablement materials
- Performance baseline established on first day

**Phase 4 → Phase 5 Handoff**
- Daily performance data flowing into dashboards
- Weekly optimization cycles begin
- A/B tests initialized
- Budget reallocation recommendations generated

### Escalation & Risk Management

**Quality Gate Escalations**:
- **QA Failures**: Issues blocking launch escalated to Project Manager + client stakeholder within 4 hours
- **Performance Issues**: Campaign performance >20% below targets escalated within 48 hours with optimization plan
- **Compliance Issues**: GDPR/CAN-SPAM/legal violations escalated immediately with remediation plan
- **Budget Overruns**: Spend >10% above planned budget escalated within 24 hours with reallocation recommendation

**Project Risks**:
- Resource constraints → Project Manager reallocates across CATALYST phases
- Timeline slippage → Prioritize Phase 3 (Build) tasks and compress Phase 2 if needed
- Performance underperformance → Escalate to Strategy phase for repositioning

### Quality Checkpoints by Phase

| Phase | Quality Gate | Responsible Agent | Success Criteria |
|-------|-------------|-------------------|-----------------|
| Phase 0 | Discovery Complete | Insights Researcher | ≥10 customer interviews, ≥3 competitors analyzed, strategic assumptions documented |
| Phase 1 | Strategy Approved | Positioning Strategist | Positioning clear, messaging aligned with research, KPIs quantifiable, budget realistic |
| Phase 2 | Infrastructure Live | Ops Architect | CRM configured, data pipelines operational, brand system documented, compliance protocols established |
| Phase 3 | QA Sign-Off | QA Manager | All assets pass brand/copy/technical QA, accessibility compliant, legal review complete |
| Phase 4 | Launch Verified | Project Manager | Analytics tracking live, paid media serving, email queues active, sales team trained |
| Phase 5 | Optimization Active | Performance Analyst | Daily data flowing, weekly optimization cycles running, A/B tests initialized, budget reallocating based on performance |

---

## Operating Models by Scale

### CATALYST-Full: Enterprise Campaign

**Timeline**: 12+ weeks | **Team**: All 98 agents | **Scope**: Full GTM strategy

- **Week 1-3**: Phase 0 Discovery (10 customer interviews, 5 competitor analyses, technical audits)
- **Week 4-6**: Phase 1 Strategy (positioning, messaging, audience segmentation, channel strategy, KPIs)
- **Week 7-8**: Phase 2 Foundation (ops setup, CRM config, brand system, analytics framework)
- **Week 9-14**: Phase 3 Build (parallel content, creative, landing page, email, ad production)
- **Week 15**: Phase 4 Launch (email, organic social, ads all go live)
- **Week 16+**: Phase 5 Optimize (ongoing weekly optimization, A/B testing, budget reallocation)

**Expected Deliverables**:
- Complete marketing strategy document (10-15 pages)
- 90-day content calendar (50-100+ pieces)
- 5-10 core value propositions with proof points
- 6 personas with buying journey maps
- Email nurture sequences (5-8 sequences, 30+ emails)
- 15-20 landing pages and conversion assets
- 2-3 whitepaper/guide content pieces
- 3-5 case studies
- 200+ social media posts
- Ad creative library (20+ variants for testing)
- Sales enablement library (battle cards, decks, one-pagers)
- Analytics dashboards and reporting framework
- Brand guidelines and design system

---

### CATALYST-Sprint: Quarterly Campaign

**Timeline**: 2-4 weeks | **Team**: 20-30 agents | **Scope**: Focused campaign

- **Day 1-2**: Phase 1 Review (validate existing strategy against current market)
- **Day 3-4**: Phase 2 Partial Setup (validate tech stack, CRM, analytics)
- **Day 5-15**: Phase 3 Build (content, creative, emails, landing pages)
- **Day 16**: Phase 4 Launch (go live)
- **Day 17+**: Phase 5 Optimize (weekly optimization)

**Expected Deliverables**:
- Campaign brief (strategy, positioning, audience, messaging, channels)
- 30-60 day content calendar (15-30 pieces)
- 3-5 landing pages
- 2-3 email sequences (10-15 emails)
- Ad creative (8-10 variants)
- 30-50 social media posts
- Sales enablement focused on campaign (2-3 materials)
- Campaign success criteria and KPIs

---

### CATALYST-Micro: Rapid Campaign

**Timeline**: 1-5 days | **Team**: 5-10 agents | **Scope**: Single channel or funnel stage

- **Day 1**: Phase 1 Strategy Brief (2-hour alignment on strategy, messaging, audience)
- **Day 2-3**: Phase 3 Build (essential assets only—landing page, emails, ads)
- **Day 4**: Phase 4 Launch (go live)
- **Day 5+**: Phase 5 Optimize (daily monitoring, rapid iteration)

**Expected Deliverables**:
- Campaign brief (1-2 pages)
- 1-2 landing pages
- 1 email sequence (3-5 emails)
- Ad creative (3-5 variants)
- 10-15 social posts
- Campaign success criteria

---

## Output Standards & Success Criteria

### Strategy Deliverables
- **Positioning Statement**: 15-20 words, unique, defensible, resonates with target audience
- **Messaging Pillars**: 3-5 pillars with 2-3 proof points each, all backed by customer research
- **Audience Segmentation**: 3-4 personas with buying stage, buying group role, pain points, success criteria
- **Channel Strategy**: Clear rationale for which channels reach which audiences at which stages
- **KPI Framework**: 5-10 primary KPIs with targets, all connected to business outcomes

### Content Deliverables
- **Blog Content**: 800-2000 words, SEO-optimized, includes data/examples, guest quotes from customers
- **Whitepaper/Guide**: 8-12 pages, includes research, frameworks, templates, customer examples
- **Case Study**: Customer name, industry, challenge, solution, results (quantified), customer quote
- **Email**: Clear CTA, personalized subject line, 100-200 word body, tested on mobile
- **Landing Page**: Compelling headline, clear value prop, 1-2 paragraphs body, strong CTA, 1-2 images

### Campaign Performance Standards
- **Email Open Rates**: 25-35% (B2B benchmark)
- **Click-Through Rates**: 3-5% (B2B benchmark)
- **Landing Page Conversion**: 5-15% (depends on offer type)
- **Paid Media CTR**: 2-5% (depends on industry)
- **Cost Per Lead**: Within budget allocation ±10%
- **Lead Quality**: >70% passing sales qualification

### Quality Assurance Standards
- **Brand Compliance**: 100% adherence to brand guidelines (font, color, tone, messaging)
- **Technical Functionality**: 100% of links tested and working, forms submitting, tracking firing
- **Copy Quality**: Grammar/spelling checked, messaging consistent, clear CTAs
- **Legal Compliance**: GDPR/CAN-SPAM/FTC compliance verified, legal review completed
- **Accessibility**: WCAG 2.1 AA compliance, alt text on images, keyboard navigation working

### Reporting Standards
- **Weekly Reports**: 1-2 page summary of KPI performance + top 3 optimization recommendations
- **Monthly Reports**: 3-5 page deep dive including attribution analysis, budget reallocation recommendations
- **Executive Reports**: 1-page executive summary with headline metrics + 1 key insight + next steps
- **Dashboard Accuracy**: Verified daily, data reconciled weekly with source systems

---

## CATALYST Playbook Files

The following playbooks are included in the agents/ directory to guide execution through each phase:

- **phase-0-discovery.md** - Discovery activities, research methodology, competitive analysis framework
- **phase-1-strategy.md** - Strategy development, positioning, messaging, audience segmentation, channel planning
- **phase-2-foundation.md** - Marketing ops setup, CRM configuration, analytics framework, brand system
- **phase-3-build.md** - Content production, creative development, asset creation across all channels
- **phase-4-launch.md** - Campaign activation, media buying, email launch, monitoring procedures
- **phase-5-optimize.md** - Performance analysis, A/B testing, budget optimization, continuous improvement
- **catalyst-strategy.md** - CATALYST framework overview and reference guide to the agent roster

---

## When NOT to Use CATALYST

CATALYST is designed for coordinated, multi-phase campaigns. Do NOT use CATALYST if:

- You need **one new asset written from scratch** (e.g., "write a blog post") → Use the specific category skill instead. To **check** an asset, including one a category skill just wrote, use CATALYST [Review mode](#review-mode-check-one-asset-before-it-ships).
- You need **tactical execution only** (e.g., "create an email") without strategy → Use specific category skill
- You need **immediate execution without planning** → Use CATALYST-Micro for rapid mode
- You need **ad-hoc consulting** (e.g., "should we do ABM?") → Use Strategy & Planning category

---

## Getting Started with CATALYST

0. **Load Brand Context**: Read `brand-context.md` (see [Step 0](#step-0-always-first-load-brand-context)). If it's missing, draft and save one from the project's own material, with `[NEEDS INPUT]` gaps, before going further.
1. **Assess Initiative Scope**: Is this CATALYST-Review (one asset), CATALYST-Micro (urgent), CATALYST-Sprint (quarterly), or CATALYST-Full (annual)?
2. **Review Current State**: Do you have existing strategy (skip to Phase 2) or starting fresh (start at Phase 0)?
3. **Identify Key Stakeholders**: Who needs to approve strategy? Who owns execution?
4. **Allocate Resources**: Which agents/categories do you need? Full team or focused subset?
5. **Set Timeline & Milestones**: When does each phase gate need to complete?
6. **Invoke Specific Phase**: Start with the phase that matches your current state

**Example CATALYST-Sprint Initialization**:
- "We have existing positioning but need to execute Q2 campaign. Invoke Phase 2 (partial foundation setup) then Phase 3 (build) and Phase 4 (launch)"

**Example CATALYST-Full Initialization**:
- "We're launching into a new market. Invoke Phase 0 (discovery), Phase 1 (strategy), Phase 2 (foundation), Phase 3 (build), Phase 4 (launch), Phase 5 (optimize)"
