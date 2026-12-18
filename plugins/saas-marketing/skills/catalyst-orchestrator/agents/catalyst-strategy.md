# CATALYST: Coordinated Agents for Targeted, Analytics-Led, Year-round SaaS Transformation

## Framework Overview

CATALYST is a comprehensive multi-agent orchestration framework designed specifically for B2B SaaS marketing teams. It coordinates 98 specialized marketing agents working across 17 disciplines to execute highly targeted, data-driven marketing campaigns from strategy through optimization and continuous improvement.

The framework is built on the principle that modern B2B SaaS marketing requires simultaneous execution across multiple specialized domains—from market research and strategic positioning to technical SEO, paid advertising, content production, and advanced analytics. Rather than sequential waterfall execution, CATALYST enables parallel agent execution with intelligent handoff protocols, quality gates, and escalation procedures.

### Philosophy

CATALYST operates on five core principles:

1. **Specialization with Coordination**: Each agent specializes in a narrow domain but works in concert with others through defined handoff protocols and shared objectives.

2. **Phase-Based Progress**: Work flows through six distinct phases (Discovery → Strategy → Foundation → Build → Launch → Optimize) with quality gates ensuring readiness before advancement.

3. **Flexibility in Scope**: A Review mode for checking one asset, plus three planning modes, let CATALYST scale from a single proposal or page to micro-campaigns (5-10 agents, 1-5 days) to full annual strategies (all 98 agents, 12+ weeks).

4. **Data-Driven Decision Making**: Every phase produces metrics, insights, and validated assumptions that feed downstream work and inform optimization.

5. **Continuous Improvement**: Built-in feedback loops and attribution analysis ensure campaigns improve through iterative optimization and learning.

## Prerequisite: Brand Context

Before any phase begins, CATALYST loads the engagement's **brand context** — a single `brand-context.md` file in the project root capturing ICP, positioning, messaging pillars, citable proof, voice, terminology, and compliance constraints. Start from [`templates/brand-context.md`](../../../templates/brand-context.md).

Every agent receives this file alongside its task brief, and its rules override agent defaults. Two consequences matter:

- **Output is tailored, not generic.** Specialists write in the company's voice, to its ICP, against its real competitors.
- **Facts are bounded.** Agents may only assert customer names, metrics, certifications, and outcomes recorded in the brand context or supplied in the request. Anything else is emitted as a `[NEEDS INPUT: …]` marker, never invented.

If the file is absent, CATALYST offers to draft one and proceeds on explicitly-labelled assumptions. Phase 0 (Discovery) exists in part to fill the gaps a thin brand context leaves.

## The CATALYST Roster, by Function

CATALYST's roster is **98 specialized agents** across **17 category disciplines**. The twelve functional groups below are a *conceptual org view*: they organize that work by what it produces, so the role names here (e.g. "Audience Builder", "Copy Editor & QA") are functional and do **not** map one-to-one onto the 98 roster files, and not every roster agent is named here. `AGENTS_INDEX.md` in the repo root is the complete list.

### Discovery & Insights
- Customer Insights Researcher
- Competitive Intelligence Analyst
- SEO Technical Auditor
- Analytics Performance Analyst
- Customer Journey Mapper
- Voice-of-Customer Specialist
- Industry Trend Analyst
- Advertising Audit Analyst

### Strategy & Planning
- Positioning Strategist
- Brand & Demand Strategist
- Messaging Architect
- Campaign Coordinator
- Budget Optimizer
- Marketing Goals Strategist
- Audience Segmentation Specialist
- Integrated Campaign Strategist (the channel plan and campaign design: one job per campaign, offer by buyer readiness, a job per channel, pre-launch kill/scale rules, stop list)
- Industry Marketing Strategist (which industries to market to, how deep on a four-rung ladder, the readiness gate, exit criteria)

### Marketing Operations
- Marketing Ops Architect
- CRM Configuration Specialist
- Data Pipeline Engineer
- Integration Specialist
- Stack Optimization Analyst
- MarTech Stack Strategist
- Compliance & Privacy Officer

### Brand & Creative
- Brand Identity Strategist
- Creative Operations Lead (design request queue, turnaround commitment, asset library with retire triggers, rights register)
- Visual Design Lead
- Brand Voice Specialist
- Creative Director
- Design Systems Manager
- Copywriter (Primary)
- Copy Editor & QA
- Creative Librarian

### Content Production
- Blog Content Strategist
- Blog Writer & Editor
- Video Script Writer
- Whitepaper Author
- Case Study Producer
- Email Content Specialist
- Landing Page Specialist
- Infographic & Visual Content Creator
- Content Optimizer
- Content Operations Manager (briefs, editorial calendar, review workflow, content inventory)
- Content Program Lead (content portfolio register, measure-by-job scorecard, output commitment, intake queue)
- Customer Education Strategist (academy courses, certification programs, course freshness)

### Paid Advertising
- PPC Strategist (Google Ads)
- LinkedIn Ads Specialist
- Facebook/Instagram Ads Specialist
- Audience Builder
- Ad Creative Producer
- Bid Strategy Analyst
- Ad Copy Writer
- Sponsorship & Syndication Buyer
- Conversion Signal Engineer (CRM pipeline stages sent back to the ad platforms as the bidding signal)

### Social & Community
- Social Program Lead (platform portfolio, self-reported attribution, social business case and scorecard)
- LinkedIn Strategy Lead
- Twitter/X Content Lead
- Community Manager
- Social Content Calendar Manager
- Social Listening Analyst (query book, coverage map, validated sentiment, share of voice, signal routing)
- Podcast & Audio Strategist

### Demand Generation
- Lead Generation Strategist
- Account-Based Marketing Strategist
- Outbound Specialist (Cold Email/LinkedIn)
- Virtual Event Manager
- Webinar Producer
- Form & Landing Page Optimizer
- Lead Nurture Specialist
- Email Program Lead (program register, universal holdout, intake and send calendar, wrong-send incidents, email scorecard)
- Interactive Demo Strategist (self-guided product demos before signup)
- Channel Program Architect (partner program readiness gate, motion selection, partner economics, margin/SPIF design, rules of engagement and channel conflict)

### Performance & Analytics
- CRO Specialist
- Performance Analyst
- Data Storyteller
- Attribution Analyst
- Reporting Specialist
- A/B Test Manager
- GTM Data Strategist
- Demand Planner
- Marketing AI Operations Lead (AI use register, data-class rules, evals, shadow-AI intake)

### Sales Enablement
- Sales Asset Creator
- Sales Enablement Coordinator
- Solutions Engineer (technical presales)
- Conversational Agent Strategist (website AI chat and inbound AI SDR)

### Launch & Activation
- Acquisition Integration Strategist (marketing through an acquisition: sign-to-close guardrails, acquired-customer comms, brand decision, database merge, sunsets)
- Founder-Led GTM Strategist (pre-repeatable-motion startups: design partners, founder-led sales, product-market-fit evidence, first hire)
- Campaign Launch Manager
- Email Deliverability Specialist
- International GTM Strategist (market entry and localization)
- Public Sector Marketing Strategist (government buyers: readiness, authorization claims, gift rules, quiet periods)

### Specialized Consulting
- Sales & Marketing Alignment Coach
- Enterprise Client Onboarding Strategist
- ROI & Revenue Impact Analyst

## Operating Modes

Three planning modes follow. A fourth, **CATALYST-Review**, checks one asset before it ships (2-4 specialists, no phases); its steps are in the orchestrator's `SKILL.md` under *Review mode*.

### CATALYST-Full: Complete Annual Strategy

**Duration**: 12-16 weeks | **Agents Engaged**: All 98 | **Scope**: Comprehensive annual marketing strategy

CATALYST-Full orchestrates a complete marketing transformation, running all six phases sequentially with full team coordination:

- **Phase 0**: Comprehensive discovery, market analysis, competitive positioning, customer research
- **Phase 1**: Strategic positioning, messaging development, annual campaign architecture
- **Phase 2**: Full technology stack setup, brand system creation, marketing infrastructure
- **Phase 3**: Large-scale content production across all channels and formats
- **Phase 4**: Coordinated multi-channel campaign launch with paid, organic, and demand gen activation
- **Phase 5**: Continuous optimization with testing programs, performance analysis, and quarterly adjustments

**When to Use**: Annual planning cycles, entering new markets, significant product launches, competitive differentiation needs, complete marketing function buildout.

### CATALYST-Sprint: Campaign Execution

**Duration**: 2-6 weeks | **Agents Engaged**: 15-25 agents | **Scope**: Specific campaign execution

CATALYST-Sprint focuses on rapid execution of targeted campaigns. Assumes strategy and foundational systems are in place; concentrates on Build → Launch → Optimize phases:

- **Quick Strategy Phase** (optional): Message refinement and campaign planning with 5-7 agents
- **Accelerated Build**: Targeted content and creative production
- **Rapid Launch**: Campaign activation across selected channels
- **Optimization**: 2-4 week performance cycle with daily monitoring and adjustments

**When to Use**: Product launch campaigns, seasonal campaigns, response to competitive moves, specific channel optimization, quarterly demand generation initiatives, customer acquisition campaigns.

### CATALYST-Micro: Specific Deliverables

**Duration**: 1-5 days | **Agents Engaged**: 5-10 agents | **Scope**: Focused output

CATALYST-Micro provides rapid delivery of specific, high-impact outputs. No phase progression; focused team pulls together for singular objectives:

- Landing page creation and optimization
- Ad creative production (3-5 variations)
- Email sequence development
- Content piece creation (blog post, whitepaper, case study)
- Competitive analysis and positioning brief
- Analytics audit and reporting framework setup
- Outbound campaign sequence

**When to Use**: Responding to immediate opportunities, fixing performance bottlenecks, one-off asset creation, quick competitive analysis, urgent reporting needs, small team sprints.

## Agent Coordination Model

### Work Handoff Protocol

Agents operate in three coordination patterns:

**Sequential Handoff** (Most common across phases)
- Upstream agent completes defined deliverables
- Quality gate review by designated approver
- Downstream agent receives documented handoff with specifications
- Feedback loops allow upstream revision if specifications unclear

**Parallel Execution** (Within phases)
- Multiple agents work simultaneously on interdependent tasks
- Daily sync meetings address blockers
- Shared asset repositories and version control
- Coordinated checkpoints at predefined milestones

**Continuous Integration** (Ongoing across all phases)
- Analytics agents continuously monitor campaign performance
- Optimization agents adjust based on real-time data
- Insights from optimization feed into future planning
- Monthly learning reviews capture insights for next cycles

### Communication Protocols

- **Daily Standups** (15 min): Active-phase teams report blockers and dependencies
- **Phase Gates** (1 hour): Review meetings at each phase boundary; approval to advance or remediations required
- **Weekly Syncs** (30 min): Cross-functional alignment on upcoming work and emerging issues
- **Async Documentation**: All handoffs documented in specification templates; detailed enough for independent work
- **Escalation Path**: Blockers → Team Lead → Director of Marketing → Executive Sponsor

### Agent Specialization & Responsibilities

Each agent owns:
- Defined input specifications (what they need to receive)
- Domain expertise (knowledge framework for their specialty)
- Deliverable templates (standardized outputs)
- Quality standards (criteria for "done")
- Handoff documentation (how they pass work to next agent)

Agents maintain continuous improvement through:
- Personal learning logs (tools, techniques, frameworks discovered)
- Competitive intelligence updates (staying current in their specialty)
- Peer knowledge sharing (monthly specialty team huddles)
- Performance metrics (how their work impacts downstream results)

## Phase Architecture

### Phase 0: Discovery & Audit (Discovery Mode)
**Focus**: Understanding market, customer, competitive landscape
**Output**: Strategic foundation for positioning and strategy
**Agents**: 8 discovery specialists + analyst team
**Quality Gate**: Stakeholder approval of key findings; actionable insights identified

### Phase 1: Strategy & Planning (Strategy Mode)
**Focus**: Strategic positioning, messaging, campaign architecture, budget allocation
**Output**: Campaign strategy documents, messaging framework, annual plan
**Agents**: 7 strategy specialists + coordinator team
**Quality Gate**: Executive approval of strategy, messaging validated with customers, budgets approved

### Phase 2: Foundation & Infrastructure (Setup Mode)
**Focus**: Technology stack, brand systems, email infrastructure, tracking
**Output**: Operational systems ready for campaign execution
**Agents**: 6 ops specialists + implementation team
**Quality Gate**: All systems tested and operational; tracking verified; brand guidelines published

### Phase 3: Content & Creative Build (Production Mode)
**Focus**: Large-scale creation of assets across all channels
**Output**: Content calendar, landing pages, ads, emails, videos, sales assets
**Agents**: 10 content specialists + production team
**Quality Gate**: All assets created, reviewed, and approved; scheduling prepared; translations/localization complete

### Phase 4: Campaign Launch (Activation Mode)
**Focus**: Simultaneous activation across all channels
**Output**: Live campaigns across paid, organic, social, email, outbound
**Agents**: 7 launch specialists + activation team
**Quality Gate**: All channels live; tracking confirmed; baseline metrics established; first 48 hours monitored

### Phase 5: Optimize & Scale (Iteration Mode)
**Focus**: Performance analysis, optimization, scaling winners
**Output**: Improved metrics, optimization recommendations, learning report
**Agents**: 6 analytics specialists + optimization team
**Quality Gate**: Monthly learning cycle established; optimization roadmap updated; reporting framework operational

## Quality Gates Between Phases

Quality gates serve two purposes: (1) Ensure work meets standards before advancing, (2) Identify gaps requiring remediation.

### Discovery → Strategy Gate
**Approval Required From**: VP Marketing or CMO
**Review Criteria**:
- Market sizing complete and validated
- Competitive landscape mapped with 3-5 key competitors analyzed
- Customer research includes interviews with 8-12 target buyers
- Key persona definitions draft-ready
- Technical SEO audit completed; recommendations documented
- Assumptions documented for validation during optimization

**Remediation**: Missing elements must be completed; assumptions too risky require additional research

### Strategy → Foundation Gate
**Approval Required From**: VP Marketing + Product Lead
**Review Criteria**:
- Positioning statement approved by executive team
- Messaging framework (value prop, key messages, support points) documented
- Annual campaign architecture defined (3-4 major campaigns)
- Budget allocation approved and resource plan confirmed
- Channel strategy clarifies paid, organic, email, social tactics
- Success metrics and KPIs defined for each campaign

**Remediation**: Messaging refinement with customer validation; budget reallocation if resources insufficient

### Foundation → Build Gate
**Approval Required From**: Marketing Operations + Communications Lead
**Review Criteria**:
- CRM configured and tested with sample data
- Email infrastructure configured; deliverability verified
- Analytics tracking (GTM, event tracking, conversion tracking) tested and operational
- Brand guidelines published; design system baseline established
- Domain authority and SEO foundation reviewed
- Content calendar scheduling system operational

**Remediation**: System testing and fixes; blocking issues escalated for technical resolution

### Build → Launch Gate
**Approval Required From**: Campaign Lead + Content Director
**Review Criteria**:
- All primary landing pages created, tested, and optimized
- Ad creative (copy and design) produced for all primary campaigns (minimum 3 variations per channel)
- Email sequences written, approved, and scheduled
- Blog content calendar established with first 4 weeks published/scheduled
- Outbound sequences drafted and tested
- Legal/compliance review completed for all customer-facing copy
- QA checklist: links functional, tracking firing, forms submitting, mobile responsive

**Remediation**: Asset revision or rework; QA failure items fixed before launch

### Launch → Optimize Gate
**Approval Required From**: Performance Lead + Analytics
**Review Criteria**:
- All channels live and confirmed receiving traffic
- Tracking data flowing correctly to analytics platform
- Initial performance data (impressions, clicks, conversions) baseline established
- Dashboard created with KPI views for daily monitoring
- Optimization recommendations drafted based on first 48-72 hours
- Daily performance summaries generated for first two weeks

**Remediation**: Tracking issues resolved; underperforming channels analyzed for root cause

## Communication Protocols

### Documentation Standards

All handoffs use standardized specification templates:

```
HANDOFF SPECIFICATION
From: [Agent Name & Specialty]
To: [Receiving Agent(s) Name & Specialty]
Date: [ISO format]
Priority: [Critical/High/Medium/Low]
Dependency Level: [Blocks work / Informs work / Reference only]

INPUT RECEIVED:
- [Specific deliverable or data received]
- [Format and location]

DELIVERABLES EXPECTED:
- [Specific output needed]
- [Acceptance criteria]
- [Format and delivery location]

CONTEXT & ASSUMPTIONS:
- [What was decided that affects this work]
- [Key constraints]
- [Success definition]

ESCALATION TRIGGERS:
- [If X happens, escalate to Y]

FEEDBACK LOOP:
- [How receiving agent will inform upstream of results]
```

### Meeting Rhythms by Operating Mode

**CATALYST-Full** (Weekly)
- Monday 9am: Full team standup (30 min, current phase focus)
- Tuesday 2pm: Cross-phase dependency sync (30 min)
- Thursday 10am: Quality gate reviews as needed (60 min)
- Friday 4pm: Weekly learning huddle (30 min, insights and blockers)

**CATALYST-Sprint** (Daily)
- Daily 10am: Team standup (15 min)
- MWF 3pm: Sync meeting with dependencies (30 min)
- Async Slack updates for decisions made between syncs

**CATALYST-Micro** (As-needed)
- Kickoff call: Define specs and timeline (15 min)
- Daily check-ins: Via Slack or 10-minute calls if blocked
- Final review: 30 min sign-off before delivery

### Escalation Procedures

**Level 1: Team Blocker** (Resolution target: 4 hours)
- Agent notifies team lead via Slack with blocker description
- Team lead coordinates solution (peer help, manager decision, resource reallocation)
- No formal meeting unless it affects phase timeline

**Level 2: Phase Blocker** (Resolution target: 24 hours)
- Team lead escalates to VP Marketing in writing with context
- Standup meeting scheduled if resolution unclear
- May involve budget reallocation, scope change, or resource addition

**Level 3: Strategic Issue** (Resolution target: 48 hours)
- VP Marketing escalates to CMO/Executive Sponsor
- Review of phase objectives and approach
- May result in strategy pivot, timeline adjustment, or scope reduction

**Level 4: Framework Issue** (Resolution target: 1 week)
- Feedback on CATALYST framework effectiveness itself
- Monthly framework review process incorporates lessons learned
- Updates to protocols, templates, or agent responsibilities

## Success Metrics & Reporting

### Phase-Level KPIs

**Phase 0 - Discovery**
- Quality of market research (4+ validated sources per finding)
- Persona completion score (all 6 data elements defined)
- Competitive gap analysis (distinct positioning identified)

**Phase 1 - Strategy**
- Strategy stakeholder alignment (80%+ approval on messaging)
- Campaign readiness (architecture, budget, timeline all defined)
- Message testing results (validation with 3+ customer interviews)

**Phase 2 - Foundation**
- System readiness (all infrastructure passing smoke tests)
- Tracking verification (100% of conversion points firing events)
- Brand asset completeness (all guidelines published and adopted)

**Phase 3 - Build**
- Content production on schedule (80%+ assets delivered on time)
- QA pass rate (90%+ of assets pass first QA review)
- Asset utilization rate (100% of planned assets created)

**Phase 4 - Launch**
- On-time activation (all channels live within 48 hours of launch date)
- Tracking data quality (100% of expected data points flowing)
- Initial engagement metrics (baseline CTR, conversion rate, email open rate)

**Phase 5 - Optimize**
- Optimization cycle velocity (decisions made every 3-5 days)
- Performance improvement (5%+ week-over-week improvement in primary KPI)
- Learning documentation (all tests and results documented)

### Campaign-Level Metrics

- Cost per qualified lead
- Marketing-sourced pipeline
- Pipeline to revenue attribution
- ROI by channel and campaign
- Customer acquisition cost vs. lifetime value
- Time from awareness to conversion
- Message resonance (engagement rate by messaging variant)

## Framework Evolution

CATALYST is designed to improve through use:

- **Monthly Framework Reviews**: What worked? What slowed us down? How do we adjust?
- **Agent Feedback**: Each agent provides monthly learning log of techniques, tools, frameworks adopted
- **Phase Retrospectives**: Full-phase review documenting what could have been faster, better, clearer
- **Template Evolution**: Specifications updated based on clarification requests and handoff issues
- **Tool Stack Optimization**: Regular review of CATALYST-supporting tools and integrations

This living framework grows smarter with each campaign cycle, embedding best practices and lessons learned directly into the coordination model.

---

**Document Version**: 1.0
**Last Updated**: 2026-04-03
**Maintained By**: CATALYST Framework Team
**For Questions**: See QUICKSTART.md for implementation guidance
