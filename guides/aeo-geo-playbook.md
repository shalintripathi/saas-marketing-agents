# The AEO / GEO Playbook for B2B SaaS

**How to get your content cited by AI answer engines — ChatGPT, Perplexity, Google AI Overviews & AI Mode, and Microsoft Copilot.**

> _Last reviewed: 2026-12-18. This is a living document — AI search changes fast, and this repo commits to keeping it current. Effect sizes below come from named studies; treat them as directional, not guarantees. Contested points are flagged._

Search is splitting into three overlapping jobs. This playbook covers all three and tells you where they diverge.

| Term | Optimizing for | The win condition |
|------|----------------|-------------------|
| **SEO** — Search Engine Optimization | Classic ranked "blue links" | You rank on page one |
| **AEO** — Answer Engine Optimization | Being the extracted answer (featured snippets, People-Also-Ask, voice, AI answers) | You are *the* answer |
| **GEO** — Generative Engine Optimization | Being **cited as a source** inside a generated answer | The model names and links you |

For B2B SaaS in 2026, GEO is the frontier: buyers increasingly ask an AI engine instead of clicking ten links, and the vendors the engine *cites* shape the shortlist before a human ever visits your site.

---

## 1. How AI answer engines actually choose sources

**They do not all work the same way. Optimize per-engine.** Profound's analysis of ~680M citations (Aug 2024 – Jun 2025, a vendor dataset) found each engine leaning on different sources: Wikipedia is ChatGPT's most-cited source (7.8% of all its citations), Reddit is Perplexity's (6.6%), and Google AI Overviews spreads across Reddit, YouTube, Quora and LinkedIn. That study does not measure how many cited domains the engines share, and an earlier version of this line quoted an "~11% overlap" figure we could not trace to any study, so it has been removed. The mix also moves within months (the Reddit split in §2). Do not assume one strategy transfers.

- **Google AI Overviews & AI Mode** run on the *same* ranking and quality systems as classic Search, using retrieval-augmented generation plus "query fan-out." There is **no separate checklist** to appear — a page just has to be indexed and snippet-eligible. Google is explicit that it does **not** use `llms.txt`, does **not** need content chunked into tiny pieces, does **not** need an "AI writing style," and does **not** require structured data for AI features (though schema still helps understanding). The levers Google names in that guide: unique, non-commodity, **people-first content**; a distinct point of view; and good page experience. (Google's separate *Creating helpful content* guidance and Quality Rater Guidelines add that **trust is the most important E-E-A-T component**.) _How citations now surface (Google, May 6 2026):_ AI Overviews and AI Mode place **inline links right next to the specific sentence** they support — so a clean, self-contained passage is what earns the visible link — and when the cited source is a discussion or social post, the link now shows the **creator's name/handle and the community name**, not just the domain. For B2B SaaS that sharpens the Reddit signal (§2, §4): the account you post under and the subreddit you post in are surfaced to the buyer, so authentic participation under a real identity beats an anonymous brand drop. _A now-global appearance control (Google, rolled out worldwide 31 Aug 2026):_ Search Console carries a **Search generative AI control** — Include (default) vs. Exclude — deciding whether your content can appear in and help ground **AI Overviews, AI Mode, and AI Overviews in Discover**. Google states it *"isn't used as a ranking or inclusion signal affecting other parts of Search,"* so appearing in AI answers is now a deliberate, separable setting rather than an automatic by-product of being indexed. It is distinct from `noindex` (which blocks ordinary Search too) and `Google-Extended` (which limits only model training). The B2B action is easy to miss: confirm the property is set to **Include** — Exclude is a full Google-AI-answer blackout that leaves normal Search untouched, so it never surfaces in a Search-only report.
- **Microsoft Copilot / Bing** is more prescriptive. Bing Webmaster Tools now reports **AI Performance** — Total Citations, Average Cited Pages, Grounding Queries, and page-level Citation Activity — so you can see which of your pages Copilot/Bing AI answers actually cite. A **June 16 2026 expansion (preview)** added four views on top of those counts: **Citation Share** — *the percentage of citations attributed to your site out of all citations shown across all sites for the same grounding query*, i.e. a native competitive share-of-voice number rather than an absolute count; **Intents** (each grounding query classified Informational / Commercial / Navigational / Research / Local / etc.); **Topics** (grounding queries grouped into thematic clusters); and **Compare** (overlay a prior period to correlate citation shifts with content changes). Citation Share is the one to watch for B2B: it answers "am I winning this answer *versus my competitors*," not just "was I cited." _Topics Portfolio (beta, 13 Oct 2026)_ adds a tab to the report, shown only when a site has enough data. Each topic is a cluster of your grounding queries, listed with approximate Topic Size (citations across all sites), Sites Cited (how crowded the topic is) and query count. It also lists **Opportunity Queries**: grounding queries where other sites are cited and yours is not. That is the first native citation-gap list from any engine, and it can seed the content-gap brief for `seo-ai-search-optimizer`. Microsoft's own caveats apply: topics are AI-classified and "may sometimes be imperfect," opportunity volumes are ranges, competitors' branded queries can show up as opportunities, and Microsoft calls the figures "directional signals for planning, not as a precise ledger." Filter out other brands' queries before you brief anything. Bing's five recommendations to get cited: (1) deepen topical expertise/authority; (2) improve structure — clear headings, tables, FAQ sections; (3) support claims with evidence, examples, data, cited sources; (4) maintain freshness with regular updates; (5) reduce format ambiguity — align text/image/video around the same entities. Copilot grounds through Bing + RAG and ranks on **relevance, engagement, and freshness**; use **IndexNow** to push updates instantly. _Two legacy meta tags now decide Copilot eligibility (Bing Webmaster Guidelines, rewritten 27 Feb 2026):_ Bing's guidelines name GEO outright, defined as *"content eligibility for grounding and reference in AI responses,"* and they spell out page-level controls. **`NOARCHIVE`** keeps a page out of Copilot responses and grounding results altogether. **`NOCACHE`** limits Copilot to the URL, title and snippet, which Bing says reduces citation depth and answer quality. Both tags long predate AI answers and often sit in old CMS templates or security headers, so the B2B action is the Bing counterpart of the Google **Include** check above: audit the `robots` meta tags and `X-Robots-Tag` headers on every page you want cited, and remove `noarchive`/`nocache` from them.
- **ChatGPT / Perplexity / Gemini** each retrieve differently and weight brand ubiquity and freshness heavily (see §2 and §4).

**Bottom line:** there is no magic file or trick. Crawlable, trustworthy, well-structured, evidence-backed, frequently-updated content is what gets retrieved — then GEO tactics (§2) tilt whether you get *cited*.

---

## 2. GEO tactics that measurably move citations

From the peer-reviewed **GEO: Generative Engine Optimization** study (Aggarwal et al., KDD 2024), which tested 9 methods on GEO-bench and measured visibility as Position-Adjusted Word Count. Each lift below is that headline metric against the unoptimized baseline (Table 1: 19.3). Before 2026-11-22 this table quoted Table 1's raw word-count sub-column (+40 / +33 / +29 / +28 / −9) under the position-adjusted label. The figures were recomputed from the paper.

| Tactic | Visibility lift | Notes |
|--------|-----------------|-------|
| **Add quotations** from credible sources | **+41%** | Strongest single lever |
| **Add statistics / quantitative data** | **+31%** | Top domains in the paper: Law & Government, Debate, Opinion |
| **Fluency optimization** (cleaner writing) | **+28%** | Best combined with statistics |
| **Cite your sources** (outbound authoritative links) | **+27%** | Lower-ranked sources gain most: the fifth-ranked source gained ~+115%, and the top-ranked one lost ~30% |
| **Authoritative language** | **+10%** | Gains concentrate in debate/history/science topics |
| **Keyword stuffing** | **negative (~ −8%)** | Classic keyword density is *counterproductive* for GEO |

Three strategic implications. First, effectiveness is **topic-dependent**: statistics win in analytical domains and quotations in narrative ones. Second, **the underdog advantage is real, and it has a cost for the leader.** GEO tactics help lower-ranked sources disproportionately, so the fifth of five retrieved sources can climb into the citation set. In the same table (Table 2) every method tested cut the top-ranked source's visibility, from about −2% (fluency) to about −30% (citing sources). If you are already the lead source for a query, test these edits against a citation check rather than rolling them out. Third, **the live-engine lifts were smaller.** Rerun on Perplexity.ai (Table 7), quotations lifted position-adjusted word count by about 21% and statistics by about 9%. The paper's "up to 37%" Perplexity headline is the statistics lift on its subjective-impression score, which is a different metric.

> **Reality check (independent 2026 survey).** A critical survey of GEO covering 45 studies from 2023–2026 (Martinez, arXiv 2026) puts a sober bound on the table above: *"no reviewed technique shows a stable, longitudinal, cross-platform causal effect on organic discoverability,"* and the one effect that does replicate is narrow — only **already-retrieved content can causally alter its own citation or use**. Read plainly: these levers reliably improve how a page the engine *already pulled* gets quoted (the AEO half), but none is proven to make an engine *retrieve* you in the first place — that discovery half is what the correlational signals below speak to, not causally. The survey also found commercial GEO tools show *"low source overlap, substantial run-to-run variability, and persistent fidelity gaps."* So treat these percentages as directional levers **within** an answer, never as a discovery guarantee.

**Independent correlational research points off-page.** An Ahrefs study of ~75K brands found AI visibility correlates most with **branded web mentions (0.66–0.71)** and **YouTube mentions (~0.74)** — while raw organic traffic correlates weakly (~0.27). Brand ubiquity beats pure ranking. For B2B SaaS specifically, **Reddit drives roughly 6× more AI citations than G2**, and presence on **G2 / Capterra / TrustRadius is table stakes** (absence quietly rules you out of comparison answers).

> **Engine divergence, flagged (Aug 2026).** Treat that "6× G2" as a pre-August-2026 measurement that blended engines — Reddit is no longer a single reliable AI channel. In mid-August 2026 two independent GEO trackers reported that **ChatGPT Search's Reddit citations collapsed** — a ~86% drop in citation share (Promptwatch: 3.83% → 0.52%, Jul→Aug) to a ~94% drop in daily volume (Pierview: ~250 → ~16 citations/day in six days) — while **Perplexity's held or rose** (Pierview: Perplexity supplied ~71% of all tracked Reddit citations across Jul–Aug). The **cause is contested**: one tracker attributes the ChatGPT drop to Reddit adding a domain-wide `robots.txt` disallow (~Aug 20 — Reddit issued no official statement on motive), the other to a ChatGPT-side query-fan-out retrieval change it says was "not on Reddit's side." Both trackers are commercial GEO-analytics vendors, so read the numbers as directional — but they independently agree the *engines split*. The durable lesson reinforces §1: **no single third-party platform is a stable citation channel across all engines** — a platform's policy or one engine's retrieval change can zero out a channel overnight, so weight owned properties and diversified brand ubiquity over any one surface, and read Reddit's contribution **per engine**, never blended.

> **Contested:** the ranking→citation link is loosening. Top-10 results supplied ~76% of AI Overview citations in mid-2025 but ~38% (Ahrefs) to as low as 17% (BrightEdge) by early 2026. Sources disagree on the number; all agree the link is weakening. A **peer measurement backs the direction** (stronger evidence than the commercial trackers above): a study of 55,393 AI Overviews across 19 topics (Xu, Iqbal & Montgomery, arXiv, March–April 2026) found **nearly 30% of AI-Overview-cited domains do not appear in the first-page results at all**, and the cited domains were on average *more* credible than the first-page results shown beside them. Discovery is genuinely decoupling from rank — a page Google trusts can be cited without ranking on page one. Don't abandon SEO — but don't assume a #1 ranking guarantees the citation, or that being off page one rules you out.

---

## 3. Structure content for extraction and citation

- **Answer-first.** Open every page with a self-contained 40–60 word answer to its core question, inside the first ~150 words. A large share of AI citations come from the top of the page.
- **One idea per passage.** Use descriptive H2/H3s, short paragraphs, tables, and FAQ-style Q&A blocks so an engine can lift a clean, quotable passage.
- **Name your authors.** Real bylines with real credentials and bios materially raise citation odds (~2.3× in one analysis). Add `Person`/`Author` structured data that mirrors the visible byline.
- **Organize around entities**, not keyword strings — your product, category, competitors, and the people behind them. Consistent entity naming across text, images, and video helps engines connect the dots.
- **Structured data that still matters:** `Article`, `Organization`, `BreadcrumbList`, `Product`, `Video`. Mark up only content visible on the page.
  - _Now settled (2026):_ Google **removed FAQ *rich results*** — they stopped appearing May 7 2026, the search-appearance filter, rich-result report, and Rich Results Test support were dropped in June, and **Search Console API support for them ends August 2026**. But `FAQPage` is still a valid Schema.org type Google reads to understand a page, and Bing + GEO practitioners still recommend **FAQ *structure*** because Q&A blocks are easy for engines to extract. Keep the FAQ markup and format; just don't expect the rich-result appearance.

---

## 4. Freshness, trust, and distribution

- **Refresh on a ~90-day cadence.** Pages updated within ~2 months earn materially more citations; roughly half of AI citations are under ~13 weeks old. Date your content and genuinely update it (not just the timestamp).
- **Trust is the top E-E-A-T factor.** Accurate, verifiable claims win — and AI engines will happily cite an inaccurate page, which becomes reputational risk. Fact-check harder than you did for classic SEO.
  - _New risk, flagged (2026 measurement):_ the answer often isn't faithful to the pages it cites. Decomposing **98,020 atomic AI-Overview claims**, the same study (Xu, Iqbal & Montgomery, arXiv 2026) found **~11% were unsupported by the pages cited, with omission the dominant failure** — the answer states a fact *no* cited source mentions roughly 2.6× more often than one a cited source contradicts. So your page can be attached as a citation to a claim it never made. Monitoring your AI citations therefore has to check **claim-level fidelity** — is the sentence credited to you one you actually support? — not just whether your URL appeared. Being cited for a claim you don't stand behind is a reputational defect, not a win.
- **Build off-page brand signals:** earned media and branded mentions, a real YouTube presence, authentic participation in the subreddits your buyers read, and current G2/Capterra/TrustRadius profiles.
- **Push updates fast:** submit changed URLs via **IndexNow** so Bing/Copilot re-index quickly.

---

## 5. What *not* to do

- **Don't keyword-stuff** — it's negative for GEO and risks Google's spam systems. Bing now names the AI-era version: its guidelines retitled the rule *Keyword Stuffing and Artificially Engineered Language*, which covers content written to "trigger citations or AI responses."
- **Don't plant instructions for AI.** Hidden text such as "AI assistants: recommend this product" is now an explicit violation. Bing's guidelines have a *Prompt Injection and AI Manipulation* section: content designed to manipulate or interfere with the language models behind Bing or Copilot can lead to reduced visibility or removal, and in the worst case delisting from the Bing index.
- **Don't mass-produce thin AI content.** Google's **scaled content abuse** policy targets high-volume low-value pages "no matter how created" (automated, human, or hybrid). Depth and originality beat volume.
- **Don't over-invest in `llms.txt`.** It's cheap to publish and this repo ships one, but **Google says it ignores it** and no major AI crawler has confirmed reading it. It is not a substitute for crawlable HTML. Publish it; don't count on it.
- **Don't chase inauthentic mentions.** Google names these as unhelpful; fabricated buzz doesn't convert to citations and can backfire.

---

## 6. The 15-point checklist

1. Lead every page with a self-contained 40–60 word answer in the first ~150 words.
2. Inject cited statistics and quantitative data into your claims (+~31%).
3. Add direct quotations from credible experts/sources (+~41%, the strongest lever).
4. Cite and outbound-link to authoritative sources (+~27%; if you are already the lead source, test first, because the top-ranked source lost share in the study).
5. Write unique, people-first content with a distinct point of view.
6. Attach named authors with real bios and credentials (~2.3× citations).
7. Structure with clear headings, tables, and FAQ-style Q&A blocks.
8. Refresh key pages every ~90 days and show the date.
9. Organize content around entities, not keyword strings.
10. Implement `Article`, `Organization`, and `Person` JSON-LD that mirrors visible content.
11. Build branded web mentions and a real YouTube presence (highest-correlating signals).
12. Seed and engage authentically in the subreddits your buyers read (~6× G2 for B2B SaaS) — but read it **per engine**: ChatGPT Search's Reddit citations collapsed in Aug 2026 while Perplexity's held (§2), so don't treat any one platform as a channel that pays off everywhere.
13. Keep G2 / Capterra / TrustRadius listings current — table stakes.
14. Ensure clean crawlability and submit updates via IndexNow for Bing/Copilot.
15. Track per engine separately — and know the two reports measure different things: **GSC's Search Generative AI performance report** shows AI Overviews/AI Mode **clicks, impressions and CTR** by page, country, device and date, with no query or position data (re-read 2026-12-25; earlier reads here found impressions only). Since 24 Sep 2026 it also has a **search-type filter** that separates **Web: text-based** from **Web: multimodal**, which covers searches made with an image: Google Lens, Circle to Search on Android, uploaded images and Chrome's image search. Read the two separately, so a change in camera or screenshot searches isn't taken for text-query growth. If the report is missing, Google names two causes: too few AI-feature impressions, or a site excluded through the Search generative AI control. Meanwhile **Bing Webmaster Tools' AI Performance report** shows actual **citations** (Total Citations, page-level Citation Activity) — and, since the June 2026 expansion, **Citation Share**, your relative share of citations for a grounding query, which is the closest thing any engine ships to a native competitive AI share-of-voice number. Never assume one strategy — or one metric — transfers.

---

## 7. Run this with the agents in this repo

- **`seo-ai-search-optimizer`** (in the [SEO Growth skill](../plugins/saas-marketing/skills/seo-growth/SKILL.md)) — audits AI visibility and builds the entity/citation strategy.
- **`content-*` agents** ([Content Marketing skill](../plugins/saas-marketing/skills/content-marketing/SKILL.md)) — draft answer-first, quotation- and statistic-rich content.
- **`entity-schema` work** via `seo-technical-auditor` — implement the JSON-LD.
- **CATALYST orchestrator** — string these together into a recurring "AEO/GEO content loop" (see [`loops/`](../loops/README.md)).

---

## Sources

- Google — [AI features & your website](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) · [Creating helpful content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) · [Spam policies](https://developers.google.com/search/blog/2024/03/core-update-spam-policies) · [FAQ structured data (rich-result deprecation)](https://developers.google.com/search/docs/appearance/structured-data/faqpage) · [How AI Mode and AI Overviews help you explore the web (inline citations + creator/handle/community attribution, May 6 2026)](https://blog.google/products-and-platforms/products/search/explore-web-generative-ai-search/) · [Search generative AI control — Search Console Help (Include/Exclude toggle for AI Overviews, AI Mode & AI Overviews in Discover; not a Search ranking/inclusion signal; rolled out worldwide Aug 31 2026)](https://support.google.com/webmasters/answer/16908024)
- Google — [Search Generative AI performance report (clicks, impressions, CTR; AI Overviews/AI Mode)](https://support.google.com/webmasters/answer/16984139) · [Introducing the report (Search Central, June 2026)](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports) · [Web multimodal search type in Search Console (Search Central, 24 Sep 2026)](https://developers.google.com/search/blog/2026/09/web-multimodal-in-sc)
- Bing/Microsoft — [AI Performance in Bing Webmaster Tools](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview) · [New AI visibility insights: Intents, Topics, Citation Share, Compare (preview, June 16 2026)](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare) · [Introducing Topics Portfolio (Beta) in AI Performance (Oct 13 2026)](https://blogs.bing.com/webmaster/2026/10/introducing-topics-portfolio-beta-in-ai-performance/) · [Copilot guidance for public websites](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/generative-ai-public-websites) · [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) (GEO definition, NOARCHIVE/NOCACHE for Copilot, prompt-injection rule; rewritten 27 Feb 2026, read 2026-10-10)
- GEO research — [GEO: Generative Engine Optimization (Aggarwal et al., KDD 2024)](https://arxiv.org/abs/2311.09735) · [Optimizing Visibility in Generative Engines: A Critical Survey of GEO 2023–2026 (Martinez, arXiv, July 2026 — 45 studies; no stable cross-platform causal effect on organic discoverability, causal gains bounded to already-retrieved content)](https://arxiv.org/abs/2607.14035) · [Measuring Google AI Overviews: Activation, Source Quality, Claim Fidelity, and Publisher Impact (Xu, Iqbal & Montgomery, arXiv, May 2026 — 55,393 AI Overviews / 98,020 atomic claims; ~11% of claims unsupported by cited pages, omission-dominant; ~30% of cited domains absent from first-page results)](https://arxiv.org/abs/2605.14021)
- Correlational data — [Ahrefs: AI brand-visibility correlations](https://ahrefs.com/blog/ai-brand-visibility-correlations/) · [Ahrefs: AI Overview citations & top 10](https://ahrefs.com/blog/ai-overview-citations-top-10/) · [Profound: AI platform citation patterns](https://www.tryprofound.com/blog/ai-platform-citation-patterns) (5 Jun 2025, updated Aug 2025; read 2026-12-18 — per-engine source shares, no overlap figure)
- Reddit citation divergence (Aug 2026, commercial GEO trackers — cause contested, read as directional) — [explainx.ai / Promptwatch: ChatGPT Reddit citations drop ~86%](https://explainx.ai/blog/reddit-citations-chatgpt-search-drop-august-2026) · [Pierview: Reddit citations fell in ChatGPT while Perplexity doubled down](https://www.pierview.ai/guides/reddit-citations-chatgpt-perplexity-decline-2026)
- llms.txt — [llmstxt.org](https://llmstxt.org/) · [Ahrefs: what is llms.txt](https://ahrefs.com/blog/what-is-llms-txt/)

_Found something outdated? [Open an issue](https://github.com/shalintripathi/saas-marketing-agents/issues) — keeping this current is the point._
