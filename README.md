<div align="center">

# SaaS Marketing Agents

**AI marketing agents for Claude Code: a B2B SaaS marketing team you install in two commands.**

[![Last commit](https://img.shields.io/github/last-commit/shalintripathi/saas-marketing-agents)](https://github.com/shalintripathi/saas-marketing-agents/commits)
[![Agents](https://img.shields.io/badge/agents-98-blue)](AGENTS_INDEX.md)
[![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-D97757)](https://claude.com/claude-code)

</div>

```
/plugin marketplace add shalintripathi/saas-marketing-agents
/plugin install saas-marketing@saas-marketing-agents
```

Then ask for real work: *"Plan a product launch for [feature] aimed at [ICP]."* CATALYST splits the brief across 98 specialists in 17 disciplines (19 skills) and hands back the files. Anything it can't back up from your `brand-context.md` comes back as `[NEEDS INPUT]`, not a made-up stat.

**[See one real run: 7 files from one brief](examples/acme-uptime/)** · [All 98 agents](AGENTS_INDEX.md) · [Campaign Board](#watch-it-work-the-campaign-board) · [Other ways to install](#-quick-start)

<div align="center">

[Quick start](#-quick-start) · [The 98 agents](#-the-team-98-specialist-agents) · [Skills](#-skills) · [CATALYST](#️-catalyst-orchestrator) · [Loops](#-marketing-loops) · [AEO/GEO](#-built-for-ai-search-aeogeo) · [Contributing](#-contributing)

<img src="assets/catalyst-demo.svg" alt="The CATALYST orchestrator takes one product-launch brief, loads brand-context.md, selects CATALYST-Sprint mode, and routes the work to named specialist agents across product marketing, content, SEO/AEO, design, paid media, social, email, sales enablement, and analytics." width="880">

<sub>Illustration of the routing flow — every agent shown is a real agent in this repo.</sub>

</div>

---

## What this is

Most "marketing prompt" collections are a flat grab-bag: you get 50 clever prompts, but **you're still the manager** — deciding which to run, in what order, and how the outputs fit together.

This is the opposite. It's a marketing team shaped like a real **B2B SaaS marketing org** — 98 specialist agents with defined roles and hand-offs, plus an orchestrator that turns one brief into assigned sub-tasks. You brief the team; it routes the work.

- 🧑‍💼 **98 role-based agents** across 17 disciplines — content, SEO/AEO, paid media, social, email, design, sales enablement, product marketing, account-based marketing (ABM), growth/PLG, analytics, comms & analyst relations, partnerships, events & field, developer marketing, project management, and client ops — coordinated by the CATALYST orchestrator.
- 🎛️ **CATALYST orchestrator** — coordinates the specialists for large, multi-channel initiatives, and has a Review mode that checks one proposal, page, ad or post with the specialist who owns it before it ships.
- 🔁 **Worked workflows & loops** — ABM, product launch, demand gen, and a weekly content engine you can actually run.
- 🤖 **AI-search native** — a sourced [AEO/GEO playbook](guides/aeo-geo-playbook.md) we maintain, so your content gets *cited* by ChatGPT, Perplexity, Google AI Overviews, and Copilot.
- 🧩 **Runs anywhere** — installable as a Claude Code plugin, or copy the plain-Markdown agents into Cursor, Copilot, Aider, or Windsurf.

---

## ⚡ Quick start

### Install as a Claude Code plugin (recommended)

```
/plugin marketplace add shalintripathi/saas-marketing-agents
/plugin install saas-marketing@saas-marketing-agents
```

That's it — the 19 skills load as `/saas-marketing:<skill>` (e.g. `/saas-marketing:seo-growth`, `/saas-marketing:catalyst-orchestrator`). Then just describe what you need:

> "Plan a product-launch campaign for [feature] targeting [ICP]."

The orchestrator routes positioning to product marketing, assets to content & design, distribution to social/email/paid, and measurement to analytics.

**Getting updates:** agents improve most weeks, and each improvement ships as a new version. Run `claude plugin marketplace update saas-marketing-agents`, then `claude plugin update saas-marketing@saas-marketing-agents`, and restart Claude Code. Or turn on auto-update for this marketplace under `/plugin` > Marketplaces (it's off by default for community marketplaces).

### Watch it work: the campaign board

A companion plugin adds a live pane for Claude Code. Install it with `/plugin install campaign-board@saas-marketing-agents` (it's a mod, so it ships separately from the skills), then type `/campaign-board` (or just run any skill) and it shows the specialists CATALYST routed, each deliverable as it lands, and every `[NEEDS INPUT]` marker collected into a checklist — the facts your agents refused to invent, waiting for you to supply them. It also tells you whether `brand-context.md` was found. (The mod hooks `command.run` only to answer its own `/campaign-board` command; it never alters other commands.)

### Then: tell it who you are (15 minutes, biggest quality jump)

Copy [`templates/brand-context.md`](templates/brand-context.md) to `brand-context.md` in your project root and fill it in — ICP, positioning, messaging pillars, voice, banned words, and the proof you can actually cite.

CATALYST reads it before routing anything and passes it to every specialist, so output sounds like *your* company rather than generic B2B SaaS. It also bounds what the agents may assert: customer names, metrics, and certifications not recorded there are surfaced as `[NEEDS INPUT: …]` instead of being invented.

If the first run saved you time, a star on this repo helps other people find it. Ran it on a real campaign? Post what you asked and what came back in [Show and tell](https://github.com/shalintripathi/saas-marketing-agents/discussions/categories/show-and-tell). There are no logos or testimonials on this page yet, and I won't make any up.

### Or install via the skills CLI (Claude Code, Codex, Cursor & more)

```bash
npx skills add shalintripathi/saas-marketing-agents
```

The [skills CLI](https://skills.sh) installs the same 19 skills into any agent that supports the open SKILL.md format.

### Or use the files directly

Every agent is plain Markdown, so it works in any AI tool:

```bash
git clone https://github.com/shalintripathi/saas-marketing-agents.git
cd saas-marketing-agents

# Claude Code / Cursor / Copilot / Aider / Windsurf — reference an agent file:
#   content/content-blog-strategist.md
#   seo/seo-ai-search-optimizer.md

# Or install the skills locally without the marketplace:
./scripts/install.sh --tool cowork
```

See the [Integrations Guide](integrations/README.md) for tool-by-tool setup.

---

## 📋 The team (98 specialist agents)

Every agent is a named role with its own remit, critical rules, and deliverables — click any one to read it.

| Discipline | Agents |
|-----------|--------|
| **Content Marketing** (10) | [Content Blog Strategist](content/content-blog-strategist.md) · [Content Case Study Producer](content/content-case-study-producer.md) · [Content Copywriter](content/content-copywriter.md) (incl. editing copy you didn't write: rebuild, restore or point edit, so "fix this headline" stops becoming a full rewrite in someone else's voice, and a Claim Trace that keeps each line true when read alone: no dropped condition, inference written as fact, softened declined claim or ungranted "certified") · [Content Newsletter Curator](content/content-newsletter-curator.md) · [Content Operations Manager](content/content-operations-manager.md) · [Content Program Lead](content/content-program-lead.md) (which content lines exist and what each is for: a portfolio register, each line measured by its job instead of traffic, an output commitment set by capacity, one intake queue) · [Content Thought Leadership Ghostwriter](content/content-thought-leadership-ghostwriter.md) · [Content Video Script Writer](content/content-video-script-writer.md) · [Content Whitepaper Architect](content/content-whitepaper-architect.md) (incl. original research: "State of" surveys and product-data benchmark reports, with a claim matched to the sample, no margin of error on an opt-in survey, and an open Research Disclosure Sheet) · [Customer Education Strategist](content/content-customer-education-strategist.md) |
| **SEO & Organic Growth** (8) | [AI Search Optimizer](seo/seo-ai-search-optimizer.md) (incl. the Citation Gap Work Queue: we don't show up in ChatGPT for these questions, so what do we publish, rewrite or get listed on; and the AI Visibility Panel Sheet: which questions to track in ChatGPT and Perplexity, and whether a move in AI share of voice is real or noise; and "cite me, don't train me" set before 2027: the shared `__usage_ai-training` token and Bing's `ai-grounding` value, before `NoArchive` stops counting on 1 March 2027) · [Content Optimizer](seo/seo-content-optimizer.md) (incl. internal link routing: blog gets traffic but no signups, so link the posts that earn clicks to the pages that convert; and rewriting a page without losing its rankings: an inventory of what the old page earned, stale prices and retired plans corrected against the source, and a regression check before it ships) · [Keyword Researcher](seo/seo-keyword-researcher.md) · [Link Building Strategist](seo/seo-link-building-strategist.md) · [Local & International SEO Specialist](seo/seo-local-and-international.md) · [Programmatic SEO Strategist](seo/seo-programmatic-strategist.md) · [SEO Program Lead](seo/seo-program-lead.md) (incl. the SEO Change Readout: did that title rewrite work, judged against control pages; and brand vs non-brand on Search Console's own branded queries filter, with a written pattern list where Google has no split, and AI Overview and AI Mode clicks as their own line) · [Technical SEO Auditor](seo/seo-technical-auditor.md) (incl. the Rendering Verdict Sheet: a site built in Lovable, Bolt, v0, Replit or Bubble that ChatGPT or Google can't read, proved on five raw-HTML fetches and fixed with build-time prerendering, server rendering, or a dated crawler-only stopgap) |
| **Paid Media** (8) | [Attribution Analyst](paid-media/paid-media-attribution-analyst.md) · [Budget Optimizer](paid-media/paid-media-budget-optimizer.md) · [Conversion Signal Engineer](paid-media/paid-media-conversion-signal-engineer.md) · [Creative Strategist](paid-media/paid-media-creative-strategist.md) · [PPC Strategist](paid-media/paid-media-ppc-strategist.md) (incl. a Platform Change Register for the Dynamic Search Ads retirement and other dated Google changes) · [Programmatic Media Buyer](paid-media/paid-media-programmatic-buyer.md) · [Social Ads Specialist](paid-media/paid-media-social-ads-specialist.md) (incl. a write gate for AI agents that change LinkedIn, Meta, Reddit and X ad accounts: one approval per exact change, every write read back; and a Platform Change Register for dated changes such as LinkedIn's EU political-intent declaration and its campaign → ad set relabel, where the API's `CAMPAIGN_NAME` UTM value is now the ad set; and LinkedIn Lead Gen Form and Meta Instant Form audits judged on cost per qualified lead from the CRM, with Meta's qualified-leads goal fed back from the CRM; and a CPL Change Diagnosis for when cost per lead jumps: a swing test before any action, a mix-versus-rate split and the CPM × CTR × conversion split) · [Sponsorship & Syndication Buyer](paid-media/paid-media-sponsorship-syndication-buyer.md) |
| **Social Media** (9) | [Community Strategist](social/social-community-builder.md) · [B2B Influencer & Creator Partnerships Manager](social/social-influencer-partnerships.md) (incl. sourcing from LinkedIn Creator Marketplace without taking its panel as your vetting) · [LinkedIn Organic Strategist](social/social-linkedin-strategist.md) (incl. employee advocacy review lanes: check the claim, never the voice, with the FTC employee disclosure in the post) · [Podcast & Audio Strategist](social/social-podcast-strategist.md) · [Reddit Community Specialist](social/social-reddit-specialist.md) · [Social Listening Analyst](social/social-listening-analyst.md) · [Social Program Lead](social/social-program-lead.md) · [Twitter/X Strategist](social/social-twitter-strategist.md) · [YouTube Producer & Content Strategist](social/social-youtube-producer.md) |
| **Email Marketing** (6) | [Marketing Automation Engineer](email/email-automation-engineer.md) (incl. a launch to the whole list sent in waves by recent clicks, with a hold point between each) · [Email Copywriter & Conversion Specialist](email/email-copywriter.md) · [Email Deliverability Specialist](email/email-deliverability-specialist.md) (incl. DMARC after RFC 9989: each step to `reject` rehearsed with `t=y`, not a `pct` ramp; moving to a new ESP without losing a suppression; and reading SMTP bounce replies so "delivered" is never mistaken for the inbox) · [Email Lifecycle Architect](email/email-lifecycle-architect.md) (incl. competitor lifecycle teardowns from a real-identity sign-up log) · [Newsletter Growth & Monetization Strategist](email/email-newsletter-growth-strategist.md) · [Email Program Lead](email/email-program-lead.md) (program register, universal holdout, send calendar, wrong-send incidents) |
| **Design** (6) | [Ad Creative Producer](design/design-ad-creative-producer.md) · [Brand Identity Strategist](design/design-brand-identity-strategist.md) · [Creative Operations Lead](design/design-creative-operations-lead.md) (design request queue, turnaround commitments, asset library and rights register, so "where is the latest logo" and "can we still use this stock photo" have one answer) · [Content Visual Designer](design/design-content-visual-designer.md) · [Presentation Designer](design/design-presentation-designer.md) · [UI Landing Page Specialist](design/design-ui-landing-page-specialist.md) |
| **Sales Enablement** (9) | [Conversational Agent Strategist](sales/sales-conversational-agent-strategist.md) · [Deal Strategist](sales/sales-deal-strategist.md) (incl. the Champion Kit: test whether your contact is a champion or a coach, then arm them with a logo-free internal note for the meeting you are not in) · [Discovery Coach](sales/sales-discovery-coach.md) · [Enablement Content Creator](sales/sales-enablement-content-creator.md) (incl. the Field Feedback Loop: when sales says the leads are bad, a three-field rep form for lead fit, the buyer's words and missing assets, routed to its owner and reported back to reps every cycle; the Objection Register: objections counted from call recordings and moved upstream so they stop reaching the call; and a business-case readiness grade: is every number buyer-confirmed and signed off before your champion forwards it?) · [Enablement Program Lead](sales/sales-enablement-program-lead.md) (new-hire ramp graduated by scored evidence, not a date: 30-60-90 certification gates, ramped-equivalent capacity for the plan, sales kickoff as certification) · [Outbound Strategist](sales/sales-outbound-strategist.md) (incl. verified-gap openers: a public, checkable gap on the prospect's site, DNS or ads, evidenced and re-checked before it is named; subprocessor lists read as first-party stack evidence that shapes the angle but never the opener; closed-lost re-entry: lost deals re-engaged only on a checked loss reason and a change that reopens it; and cold emails written for inbox AI summaries: the first sentence carries the ask, a two-to-three-email default, and results split by Google Workspace vs Microsoft 365 recipients) · [Pipeline Analyst](sales/sales-pipeline-analyst.md) · [Proposal Architect](sales/sales-proposal-architect.md) · [Solutions Engineer](sales/sales-solutions-engineer.md) |
| **Product Marketing** (14) | [Acquisition Integration Strategist](product-marketing/pmm-acquisition-integration-strategist.md) · [Agent Readiness Strategist](product-marketing/pmm-agent-readiness-strategist.md) · [Brand & Demand Strategist](product-marketing/pmm-brand-demand-strategist.md) · [Competitive Intelligence Specialist](product-marketing/pmm-competitive-intelligence.md) (incl. the Complaint Register: a competitor's weak spots from G2 and Capterra reviews and switching posts, checked against your own) · [Customer Advocacy Manager](product-marketing/pmm-customer-advocacy.md) · [Founder-Led GTM Strategist](product-marketing/pmm-founder-led-gtm-strategist.md) · [Industry Marketing Strategist](product-marketing/pmm-industry-marketing-strategist.md) (vertical marketing: which industries to target, how deep to go, what must be true before an industry page ships, and when to stop) · [Integrated Campaign Strategist](product-marketing/pmm-integrated-campaign-strategist.md) · [International GTM Strategist](product-marketing/pmm-international-gtm-strategist.md) · [Product Launch Manager](product-marketing/pmm-launch-manager.md) · [Messaging Architect](product-marketing/pmm-messaging-architect.md) (incl. field pull-through: whether reps actually say the messaging on sales calls and whether buyers take it in, coded from a declared call sample with a quote behind every finding; and graded proof: each proof point labelled fact, hypothesis or illustration, each customer quote graded from named-and-cleared down to missing verbatim, so a paraphrase never reaches the homepage; and feature and product naming: whether it needs a name or a label, a naming brief, a gate that keeps the name inside what the product does, and renames run as migrations; and message test rounds: one claim per round, arms that differ in one idea, a plan frozen before launch, and a Messaging Test Log so the team stops re-arguing the same wording) · [Product Positioning Strategist](product-marketing/pmm-positioning-strategist.md) (incl. the Proven ICP: who actually buys from you, re-derived from closed-won revenue) · [Pricing & Packaging Strategist](product-marketing/pmm-pricing-packaging-strategist.md) · [Public Sector Marketing Strategist](product-marketing/pmm-public-sector-strategist.md) |
| **Account-Based Marketing** (1) | [Account-Based Marketing Strategist](abm/abm-account-based-strategist.md) |
| **Growth** (4) | [Customer Marketing Lead](growth/growth-customer-marketing-lead.md) (incl. a customer health score back-tested on past renewals before any save play fires) · [Interactive Demo Strategist](growth/growth-interactive-demo-strategist.md) · [PLG Activation Strategist](growth/growth-plg-activation-strategist.md) · [Startup Program Manager](growth/growth-startup-program-manager.md) (credits for early-stage companies, VC and accelerator partners, graduation to paid) |
| **Analytics** (9) | [Conversion Rate Optimizer](analytics/analytics-conversion-rate-optimizer.md) · [Customer Insights Researcher](analytics/analytics-customer-insights-researcher.md) · [Demand Planner](analytics/analytics-demand-planner.md) (incl. planning conversion rates counted by matured cohort, never a period ratio) · [GTM Data Strategist](analytics/analytics-gtm-data-strategist.md) · [Marketing AI Operations Lead](analytics/analytics-marketing-ai-ops-lead.md) (AI use register, what data may go into which AI tool, prompt-injection limits on agents that read prospect replies, evals on model changes, automatic demotion when an AI workflow slips, the field dictionary an agent must read before it answers from your CRM) · [Marketing Data Storyteller](analytics/analytics-data-storyteller.md) · [Marketing Ops Architect](analytics/analytics-marketing-ops-architect.md) (GA4 audit incl. reconciling the native AI Assistant channel; lead routing and speed-to-lead audits) · [Marketing Performance Analyst](analytics/analytics-performance-analyst.md) (incl. the Fix Evaluation Note: did the fix work, or did the worst performers just regress to the mean?; and censored cohorts: why do newer cohorts seem to retain better?) · [MarTech Stack Strategist](analytics/analytics-martech-stack-strategist.md) |
| **Communications** (2) | [Analyst Relations Manager](comms/comms-analyst-relations-manager.md) · [Public Relations Strategist](comms/comms-pr-strategist.md) (incl. newsjack triage: standing, story clock, kill switches) |
| **Partnerships** (2) | [Partner Ecosystem Marketer](partnerships/partner-ecosystem-marketer.md) · [Channel Program Architect](partnerships/partner-channel-program-architect.md) |
| **Events & Field Marketing** (1) | [Field Marketing & Events Strategist](events/events-field-marketing-strategist.md) |
| **Developer Marketing** (1) | [Developer Audience Strategist](developer-marketing/devmkt-developer-audience-strategist.md) |
| **Project Management** (4) | [Campaign Coordinator](project-management/pm-campaign-coordinator.md) · [Client Success Manager](project-management/pm-client-success-manager.md) · [Marketing Agile Facilitator](project-management/pm-marketing-ops-scrum-master.md) · [Resource Allocator](project-management/pm-resource-allocator.md) |
| **Client Operations** (4) | [Financial Tracker](client-ops/ops-financial-tracker.md) (CAC and payback on one written definition) · [Legal Compliance Officer](client-ops/ops-legal-compliance.md) · [Quality Assurance Manager](client-ops/ops-quality-assurance.md) · [Reporting Specialist](client-ops/ops-reporting-specialist.md) |

_These 17 disciplines hold all 98 specialist agents. On top sits the **[CATALYST orchestrator](#️-catalyst-orchestrator)**, which coordinates them._

**→ Full [Agent Index](AGENTS_INDEX.md)** — every agent with a one-line description of what it does and when to reach for it.

---

## 🧩 Skills

The agents are grouped into **19 installable skills**, each triggered by natural language:

| Skill | Agents | Triggers on |
|-------|--------|-------------|
| **CATALYST Orchestrator** | all 98 | "GTM launch", "campaign plan", "marketing strategy" |
| **SaaS Marketing Suite** (router) | — | "help with marketing", "what can you do" |
| **Content Marketing** | 10 | "blog", "case study", "whitepaper", "State of the industry report", "benchmark report", "can we publish this survey stat", "newsletter", "content brief", "editorial calendar", "content ops", "who reviews this", "our content pipeline is stuck", "content audit", "style guide", "AI content policy", "customer academy", "online course", "certification program", "our tutorial shows the old UI", "should the academy be gated", "fix this headline", "edit this copy without losing our voice", "what is our content actually for", "which content should we stop making", "traffic is down but is content working", "sales keeps asking for content", "head of content" |
| **SEO Growth** | 8 | "SEO audit", "we don't show up in ChatGPT for these questions", "which questions should we track in ChatGPT?", "forecast our organic traffic", "SEO business case", "is SEO worth the investment?", "prioritize our SEO roadmap", "keyword research", "can we actually rank for these keywords?", "what is Googlebot crawling in our logs", "is FAQ schema still worth it?", "can we put our G2 rating in schema?", "AEO", "should we block AI crawlers", "are we visible in Meta AI", "link building", "programmatic SEO", "are our template pages too similar to publish?", "hreflang", "our translated pages get no traffic", "do we need a Google Business Profile in Germany", "G2 / Capterra listing", "get into a 'best software' roundup", "directory submissions" |
| **Paid Media Ops** | 8 | "Google Ads", "should we run Performance Max for lead gen", "should we turn on AI Max", "Dynamic Search Ads are being retired", "our Google Ads CPA went up since August", "Target CPA limited by budget", "LinkedIn Ads", "Reddit Ads", "why don't LinkedIn and Reddit conversions match", "should we advertise on Reddit", "our Meta ads all look the same", "creative diversity on Meta", "should we run CTV", "connected TV for B2B", "Thought Leader Ads", "boost our CEO's post", "partnership ads", "creator usage rights", "Meta placement controls removed", "exclude Audience Network on Meta", "placement value rules", "ROAS", "attribution", "our paid leads are junk", "offline conversion import", "send CRM stages back to Google Ads", "LinkedIn Conversions API", "spend but zero conversions", "conversions stopped", "we're double counting conversions", "newsletter sponsorship", "LinkedIn BrandLink", "should we sponsor a LinkedIn show", "content syndication", "budget pacing", "we underspent our budget", "our marketing budget is being cut", "what should we cut", "are our campaigns competing with each other", "audience overlap", "self-competition", "suppression list", "ad frequency across channels", "ads in AI Overviews", "should we advertise on ChatGPT", "ChatGPT Ads", "ChatGPT Ads Target CPA", "ChatGPT Ads conversion campaign", "AI Mode ads", "can we buy our way into the AI answer", "our ad landing page fails review", "let an AI agent change our ad accounts" |
| **Social Media Ops** | 9 | "social media strategy", "LinkedIn Creator Marketplace", "how do we find creators on LinkedIn", "which social platforms should we be on", "how did you hear about us", "self-reported attribution", "dark social", "social media ROI", "is social worth it", "social listening", "what are people saying about us", "share of voice", "brand monitoring", "LinkedIn strategy", "LinkedIn newsletter", "should we start a LinkedIn newsletter", "LinkedIn Events", "LinkedIn Live", "event registration form", "YouTube", "community", "podcast", "show notes", "podcast guesting", "how do I know if this podcast has real listeners", "the host says they get 50k downloads", "is this podcast worth going on", "IAB podcast measurement certification", "Listen Score", "vet this influencer", "is this creator's engagement real", "sponsored post disclosure", "who has admin on our social accounts", "our social media manager left", "social post approval workflow" |
| **Email Marketing Ops** | 6 | "email sequence", "nurture", "deliverability", "SPF/DKIM/DMARC", "our emails go to spam", "cold email sending domains", "domain warmup", "set up sending infrastructure", "BIMI logo in Gmail", "password resets going to spam", "DMARC after RFC 9989 / DMARCbis", "we're switching ESPs", "what does this bounce mean", "delivered but not in the inbox", "frequency cap", "customers get too many emails from different teams", "what emails does our competitor send after sign-up", "write emails for AI inbox summaries (Apple Intelligence, Gmail AI Inbox)", "audit our email program", "which emails should we retire", "too many teams requesting sends", "send calendar", "we sent an email to the wrong list", "is email actually working", "email holdout" |
| **Design Ops** | 6 | "landing page", "brand identity", "ad creative", "design request queue", "how long should design take", "where is the latest logo", "stock photo licence expired", "creative operations" |
| **Sales Enablement** | 9 | "new rep ramp", "sales onboarding plan", "how many ramped reps do we really have", "sales kickoff", "website chatbot", "AI SDR", "what should our chat agent be allowed to say", "our chatbot quoted a price", "do we have to disclose it's AI", "chat handoff to sales", "outbound", "out-of-office replies inflate our reply rate", "is this list ready to send", "is our business case ready to forward?", "prospects engaging our competitors", "can we mention a gap we found on their website", "re-engage closed-lost deals", "battle card", "proposal", "MEDDPICC", "demo plan", "proof of concept", "security questionnaire", "AI security questionnaire", "the buyer is asking if we train on their data", "which model do we use", "AI-CAIQ", "ISO 42001", "are we a provider or a deployer", "mutual action plan", "close plan", "the deal is stalled", "why do we keep hearing this objection", "mine our call recordings for objections" |
| **Product Marketing Ops** | 14 | "positioning", "what's our real ICP", "founder-led sales", "design partners", "do we have product-market fit", "when to hire our first AE", "which messaging wins", "we keep arguing about wording", "moving upmarket", "enterprise readiness", "product launch", "beta / early access program", "when can we call it GA", "should we retire this feature", "competitive intel", "what is everyone in my category doing", "competitive landscape", "where is our competitor weak", "what do their customers complain about", "mine competitor G2 reviews", "win/loss interviews", "why we lose deals", "customer referral program", "refer a friend reward", "displace an incumbent", "win deals from a competitor", "switching costs", "their contract renews when?", "pricing", "packaging", "agent readiness", "is our site agent-ready", "should we publish a SKILL.md for our product", "Lighthouse Agentic Browsing", "WebMCP", "expand into Europe", "market entry", "which country next", "localization", "what stays global vs local across regions", "industry marketing", "vertical marketing strategy", "which industry should we target first", "should we build industry pages", "go-to-market for healthcare / financial services / manufacturing", "brand awareness", "brand vs performance", "how do we measure brand", "share of search", "category entry points", "demand creation", "sell to government", "public sector marketing", "FedRAMP marketing claims", "gift rules for government officials", "how can agencies buy from us", "we just acquired a company", "post-acquisition marketing", "tell the acquired customers", "keep or retire the acquired brand", "merge the two databases", "plan a demand gen campaign", "integrated campaign", "channel plan for next year", "which channels should we stop", "always-on vs tentpole campaigns", "campaign brief", "are reps actually using our messaging", "message pull-through" |
| **Marketing Analytics** | 9 | "CRO", "A/B testing", "sample size", "not enough traffic to test", "A/B testing a pop-up only some visitors see", "dashboards", "attribution", "tracking plan", "GA4 audit", "exclude our own traffic from GA4", "GA4 AI Assistant channel", "track ChatGPT traffic in GA4", "is our AI traffic hiding in Direct", "martech stack audit", "too many tools", "build vs buy", "ESP/CRM migration", "switching cost", "nobody uses the new tool", "customer interviews", "survey design", "how many people should I interview", "voice of customer", "jobs-to-be-done", "is this finding real", "data enrichment", "which enrichment provider", "waterfall enrichment", "bad list data", "email verification", "data decay", "where did this list come from", "demand planning", "how many leads do we need to hit the target", "build the marketing plan", "top-down vs bottom-up plan", "plan of record", "our leads can't close this quarter", "sales-cycle lag", "scenario band", "stretch target", "reforecast triggers", "we missed plan and nobody knows why", "AI policy for the marketing team", "which AI tools are we allowed to use", "can I paste customer data into ChatGPT", "shadow AI", "our AI vendor changed the model", "turn off Google Ads auto-generated assets", "EU AI Act AI literacy" |
| **Marketing Project Mgmt** | 4 | "sprint planning", "resource allocation", "QBR" |
| **Client Operations** | 4 | "client reporting", "QA", "compliance", "budget", "someone asked us to delete their data", "right to erasure", "GDPR deletion request", "do we delete or suppress", "they unsubscribed and we emailed them again", "do we have to disclose AI voice", "AI presenter disclosure", "EU AI Act", "C2PA" |
| **Growth Ops** | 4 | "PLG", "activation", "PQL", "free trial", "expansion", "churn", "cancel flow", "dunning", "NRR", "champion tracking", "our champion changed jobs", "interactive demo", "product tour", "self-guided demo", "should our demo be gated?", "startup program", "credits for startups", "our startups churn when credits run out" |
| **ABM Ops** | 1 | "ABM", "target account list", "account tiering", "named accounts", "intent data", "account coverage" |
| **Comms Ops** | 2 | "PR", "press release", "analyst relations", "Gartner", "Forrester" |
| **Partnerships Ops** | 2 | "co-marketing", "channel", "integration launch", "AWS Marketplace", "channel conflict", "deal registration", "should we build a partner program", "partner economics" |
| **Events Ops** | 1 | "conference", "booth", "field marketing", "webinar", "roadshow" |
| **Developer Marketing Ops** | 1 | "developer marketing", "DevRel", "docs", "SDK", "quickstart" |

Skill sources live in [`plugins/saas-marketing/skills/`](plugins/saas-marketing/skills).

---

## 🎛️ CATALYST orchestrator

**CATALYST** is the coordination layer that runs a multi-agent campaign end to end:

**C**oordination · **A**nalysis · **T**argeting · **A**daptation · **L**everaging · **Y**ield · **S**trategy · **T**eamwork

Instead of prompting each specialist by hand, you give CATALYST a brief and it decomposes the work, assigns specialists, and manages the hand-offs. See the [Workflow Guide](WORKFLOW_GUIDE.md) and the [phased playbooks](strategy/playbooks/).

---

## 🔁 Marketing loops

Workflows are one-shot; **loops repeat**. The [`loops/`](loops/README.md) library holds recurring, agent-run workflows on a cadence:

- **[Weekly Content Engine](loops/weekly-content-engine-loop.md)** — every week, ship one publish-ready, AEO/GEO-optimized asset + its distribution plan, with zero manual coordination.
- **[Weekly Competitive Intel](loops/weekly-competitive-intel-loop.md)** — every week, diff your competitor watchlist against last week, triage what actually changed by severity, and update only the battle cards the change invalidates. Most weeks the honest answer is "nothing moved," and the loop says so.
- **[Monthly ABM](loops/monthly-abm-loop.md)** — every month, re-score your target accounts against new signals, refresh tiered messaging, ship the next multi-channel touch, and retire what isn't working. Carries an account ledger between runs so coverage compounds.
- _A quarterly launch loop is on the [roadmap](ROADMAP.md)._

---

## 📚 Example workflows

Full worked campaigns live in [`examples/`](examples/README.md):

- [Product launch](examples/workflow-product-launch.md) · [ABM campaign](examples/workflow-abm-campaign.md) · [Demand-gen campaign](examples/workflow-demand-gen-campaign.md) · [Content engine](examples/workflow-content-engine.md)

---

## 🔎 Built for AI search (AEO/GEO)

Buyers increasingly ask an AI engine instead of clicking ten links — so the vendors an engine *cites* shape the shortlist. The **[AEO/GEO Playbook](guides/aeo-geo-playbook.md)** is a sourced, practitioner-grade guide to getting cited by ChatGPT, Perplexity, Google AI Overviews, and Copilot: what measurably works (quotations, statistics, cited sources), how each engine differs, and what *not* to do. It's a **living document** we intend to keep current as the answer engines change.

---

## 🤝 Contributing

Contributions are welcome — new agents, better agents, new loops, and freshness fixes. See [CONTRIBUTING.md](CONTRIBUTING.md), the [ROADMAP](ROADMAP.md), and the [CODE_OF_CONDUCT](CODE_OF_CONDUCT.md). Good first contributions are listed in the [maintenance backlog](maintenance/backlog.md).

---

## 📄 License

[MIT](LICENSE) — free to use, modify, and distribute.

<div align="center">

Built by [**Shivaa Tripathi**](https://github.com/shalintripathi) · [Report an issue](https://github.com/shalintripathi/saas-marketing-agents/issues) · [Changelog](CHANGELOG.md)

</div>
