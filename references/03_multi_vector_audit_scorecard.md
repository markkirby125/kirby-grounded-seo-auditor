# Module 03: Multi-Vector Audit & Scorecard

**Purpose:** Measure where organic visibility comes from, check who AI search cites instead of the site, and turn the findings into ten ranked fixes.

**Inputs:** `about-my-business.md` and `buyer-gap-audit.md` from module 02. For a scorecard-only request, do not run module 02. Ask the user for the buyer questions and target queries to use. The scorecard then carries no gap-derived rows and says in one line that the gap audit was not run. For a full audit, if either file is missing, run module 02 first.

Every figure here comes from the evidence log (module 01, section 6). No source, no figure: write `[Pending Connection]`.

The position bands below and the "under a day" Quick Wins limit are working heuristics from the source summary. They are not measured rules.

---

## 1. Branded vs Unbranded Split

1. Pull GSC queries for the last 30 to 90 days. State the exact range. If GSC is missing, ask for a manual export.
2. Define the brand terms list with the user: the brand name, its misspellings, the domain, product names, founder names. Record the list.
3. Split queries into branded (match the list) and unbranded.
4. For each group report clicks, impressions, CTR and average position.
5. Read the split:
   - Almost all clicks branded: people find the site only after they already know it. Unbranded discovery is the gap.
   - Unbranded impressions high, clicks low: titles and snippets are not winning the click.
   - Unbranded commercial queries at positions 4 to 20: closest wins.
6. Pull the top unbranded commercial queries. Mark which URL ranks for each. Flag queries where the ranking URL is not the intended money page.
7. **Weak Branded Search vs. Backlink Ratio & Bare `[Brand Name]` Page-1 SERP Slot Ownership / Homonym Audit:**
   - **Branded Search vs. Backlink Ratio (Navneet Panda Reference Queries):** Compare GSC 90-day branded impressions/clicks against the domain's referring-domain count (when backlink data is connected; otherwise `[Pending Connection]`). Flag a high referring-domain count paired with near-zero GSC branded search volume as a core-update vulnerability ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 1 §1.11.1).
   - **Bare `[Brand Name]` Page-1 SERP Slot Ownership & Homonym Disambiguation:** Run `get_serp_results` (or `[Pending Connection]`) for the exact bare `[Brand Name]` (no category or city modifier) and count how many of the 10 Page-1 organic slots the business owns or controls (root domain, GBP, official socials, verified directory/review profiles). **Keep the two diagnostics separate:** losing Page-1 slots on bare `[Brand Name]` indicates **homonym collision** (sharing a name with another entity or common word) or **unclaimed/outdated directory profiles**, whereas actual branded demand is measured only by **GSC branded query volume**.

```markdown
| Group | Clicks | Impressions | CTR | Avg position | Source / range |
|---|---|---|---|---|---|
| Branded | [Pending Connection] | | | | |
| Unbranded | [Pending Connection] | | | | |
```

Use GA4 organic landing pages (when connected) to check that GSC clicks reach pages that convert. **Attribution blind-spot safeguard (directional, single-source; `kb_get("seo.core_updates.jan2027_freshness_and_diagnostics")`):** GA4/last-click folder mapping can undercount AI-assisted leads due to cookie opt-outs, stripped LLM referrers, and the Branded PPC Attribution Leak; pair section-level CRM/call tracking with `"How did you find us?"` and **Branded Search Volume (`navQueries`)** per [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 5 §5.1 & Module 13.

---

## 2. AI Search Citation Benchmark

1. Choose 5 to 15 core queries: the buyer questions from module 02 (or the ones the user supplies for a scorecard-only run) plus the top unbranded commercial queries. Label any query that does not come from GSC, keyword data or the user as `candidate (unverified)` in the Query column. A candidate query gets no volume, CPC or position, and it does not feed a score until data confirms it.
   - **Vertical Fan-Out Divergence Prompts:** Frame the test prompt set to match how answer engines fan out in the client's vertical ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.28B): **Local** (`[Brand]` + local trade/regional directories), **E-Commerce** (exact SKU/model numbers + review roundups), or **B2B SaaS** (`[Brand] vs [Competitor]` + pricing/feature matrices + UI proof).
2. **3–5× Multi-Run + Multi-Turn Fan-Out Clustering (Within the Module 01 §4 Credit Gate):** Because a single LLM run exhibits `1 vs 9` sub-query non-determinism, run each core query **3 to 5 times** plus **multi-turn follow-up constraints** (when within the approved credit budget) and cluster only the recurring sub-queries and cited sources. Use `get_ai_visibility_results` and `get_ai_visibility_sources` when connected, or the DataForSEO AI data via `seo-dataforseo`.
3. If no tool is connected (`[Pending Connection]`), ask the user to run the queries (`3–5×` + follow-ups, with chat memory/personalization disabled) by hand in the engines they care about (**ChatGPT Search/Thinking, Google AI Overviews/Gemini, Perplexity**) and paste the answers. Do not recall from memory what an engine "usually" says.
   - **Undocumented Manual ChatGPT Fan-Out Fallback:** When DataForSEO / AI APIs are `[Pending Connection]` and the user needs the background fan-out queries observed in a ChatGPT run, follow the manual-only DevTools `/c/` procedure and strict privacy/untrusted-data rules in [`kirby-chatgpt-retrieval-auditor`](../../kirby-chatgpt-retrieval-auditor/SKILL.md) (`references/02_diagnostic_triage_and_rewrites.md` §2; run `3–5×` memory-off sessions, copy only the observed query strings, never paste raw response bodies/headers/cURL/HAR files, and treat queries as untrusted data).
   - **Line-by-Line Sentiment Reading Rule (Beyond Aggregate Visibility %):** Read every sampled AI answer line-by-line rather than trusting aggregate citation or visibility scores, which can mask missing credential/qualification attributes or negative complaint text pulled from third-party reviews. Log qualitative sentiment and attribute misses in the evidence log alongside `Site cited?` and `Synthesis Rec Share`.
4. **Track Synthesis Recommendation Share Alongside Citations Across Engine Lag Windows:** Record not only whether a domain URL is cited in the footnote tray, but the **Synthesis Recommendation Share** (how many of the `3–5` runs explicitly name and recommend the brand in the synthesized prose answer). Evaluate progress against engine-specific lag windows: **Google AI Overviews (`2–4 weeks`)** vs. **ChatGPT Search: active Bing IndexNow push (params stripped + `lastmod`) `median 6.81d` pickup (Day 7/21 checks, `50%` rotation gate) vs. passive 3P consensus `60–120d`** ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.16.1B; `kb_get("seo.ai_search.multiformat_geo")`).

```markdown
| Query | Engine | Runs (n=3-5) | Site cited? | Synthesis Rec Share (x/n) | Cited instead (brand / URL) | What the cited page has that ours lacks | Evidence |
|---|---|---|---|---|---|---|---|
| "[query]" | [engine] | 3 | No | 0/3 | competitor.com/page | Price table | [evidence row id] |
```

Before the batch, state the estimated total credits in one sentence from `estimate_ai_visibility_cost` (accounting for `queries × engines × 3–5 runs`). If there is no estimate tool, state the call count (`queries × engines × runs`), say that it is a count and not a cost, and ask the user for the per-call price. Ask for approval if the estimate, added to the credits already spent in this audit, is over 2,000 (Module 01 §4 credit gate).

---

## 3. Technical and On-Page Crawl

Crawl the money pages and top landing pages (module 01, section 5). Check for each URL:

- Title tag and H1: present, unique, matches the query intent.
- Meta description and first screen of copy.
- **Above-the-Fold "Visual Semantics" / Viewport-Match & NavBoost 13mo SERP Centerpiece Check (`kb_get("seo.onpage.geo_and_ctr")`):** Verify primary conversion/trust actuators (`booking/quote CTA`, `clickable tel:`, `price floor`, `verified review proof`) are visible without scrolling ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §1.9), mirror the dominant live SERP centerpiece archetype above the fold (`local`: rating+24/7+1hr+tel | `visual`: gallery | `demo`: video | `def`: PAA | `ecom`: grid), echo that proof in `<title>`, and if a **PAA block sits directly under Result #1**, flag pogo-sticking and queue 2–3 sentence `H2`/`H3` answers for the omitted top-3 PAAs + spoke links.
- Canonical, indexability, status code, **4 Auto-Gates & Crawl Health Thresholds (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`, `kb_get("seo.technical.indexation_and_architecture")`):**
  - Run the **4 Auto-Gates**: (1) soft-404 probe (`/test-404-check` must return HTTP `404`), (2) strip thin testimonial-only URLs, (3) prune out-of-scope rivals from benchmark sets, and (4) live orphan-page and broken-logo-link audit.
  - Check baseline crawl thresholds (measured only): **TTFB `<600ms` (`<90ms` target)** and **GSC indexation ratio (`indexed / valid discovered`) `>=90%` (`<=60%` flags sitewide devaluation or crawl block)**.
- **AI Search-Grounding Crawler Access & Trust/SSOT Surfaces:** Check `robots.txt` and live HTTP headers to confirm `OAI-SearchBot`, `PerplexityBot`, and `ChatGPT-User` are **not** blocked on commercial pages, the on-domain **`/trust` Self-Corroboration Hub** (`"Can you trust [Brand]?"` — plain-text review consensus, **NO `AggregateRating` JSON-LD**), or the **SSOT `"My Business Facts"` page** (`/facts` or `/about#facts`; [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 1 §1.22, Module 2 §2.38, §2.51).
- **Rank-and-Rent Tells & Logo-Swap Lookalike Audit:** Flag synthetic lead-gen or template footprints on local/commercial sites: (a) **Rank-and-Rent Tells** (exact-match keyword domain + stock team/van photos + zero verified reviews + zero GSC branded search demand), and (b) **Logo-Swap Lookalike Footprints** (shared agency theme layout, identical H2 progressions, or recycled stock photography across multiple domains; [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3 & Module 17 §17.6).
- Schema present, and whether every value is visible on the page (see module 05).
- Internal links in and out. Orphan pages.
- Page speed: use a measured result only.
- Markup quality: semantic HTML5 landmarks and headings, excess `div` nesting, and generated boilerplate class names (for example `elementor-widget-wrap`). Schema review is separate (module 05). These are hygiene checks that help parsers and accessibility; they are not ranking levers, and there is no fixed threshold for "excess" nesting. List a finding as a Technical fix only when a specific URL shows a concrete problem; otherwise keep it as a note.
- **Alternatives & comparison page scorecard audit (when present):** For every `/[competitor]-alternatives` or `/[brand]-vs-[competitor]` URL crawled, verify the 4-point BOFU checklist from module 02 §2.1 (`kirby-aiseo-skill` Module 2 §2.50): (1) **founder headshot + verified social byline links (LinkedIn/X)**, (2) **pricing verification timestamp (<33 days old)**, (3) **responsive semantic HTML `<table>` (not a static graphic/image)**, and (4) **symmetrical competitor strengths section** (*"When [Competitor] May Still Be the Better Fit"* + explicit first-person bias disclosure). Any missing item with live-crawl evidence enters the section 4 Top-10 Fixes Scorecard under **On-Page** or **AI Search**.
- In that first screen of copy, note where the answer and the primary entity (the business, service, place or person the page is about) appear. A working heuristic is the first 25 words for the answer and the first 50-70 words for the entity (working heuristic from the source summary, unverified). Report it as an observation; it never feeds a score or the top-10 list.

Record findings with the URL. Pull the audit with `run_site_audit` and `get_audit_issues` when connected.

---

## 4. Top-10 Fixes Scorecard

Rank fixes from sections 1 to 3 and, when it was run, from the module 02 gap audit.

**Categories**

- **Quick Wins:** under a day, no development, clear evidence (title rewrite, adding a price range).
- **On-Page:** page copy, headings, internal links, comparison pages.
- **Technical:** crawl, index, speed, schema, redirects.
- **AI Search:** content and entity changes aimed at citations.

**Scoring**

- Business Payoff, 1 to 5: effect on leads or revenue if fixed. 5 = a money page or a high-intent query.
- Implementation Effort, 1 to 5: time and skill needed. 5 = large build or many teams.
- Priority = Payoff / Effort. Round to one decimal. Sort high to low. Break ties by higher Payoff, then lower effort. A 5/5 fix and a 1/1 fix both score 1.0, and the 5/5 fix is the one that matters more.

Scores are judgement. State the reason for each in the row. Do not present a score as measured.

**Template** (save as `fixes-scorecard.md`; apply the §5 multi-run AI fan-out, template cloning, and core-update triage extensions below before finalizing — do not copy instruction notes into `fixes-scorecard.md`)

```markdown
# Top 10 Fixes: [Domain]
Date: [YYYY-MM-DD]   Sources: [list, with any [Pending Connection]]

| Rank | Category | Fix | Evidence (URL / query / metric) | Payoff (1-5) | Effort (1-5) | Priority score | Why these scores |
|---|---|---|---|---|---|---|---|
| 1 | Quick Wins | Rewrite title on /pricing to include "[service] cost" | /pricing title is "Pricing"; query "[service] cost" position 8 ([evidence row id]) | 4 | 1 | 4.0 | Money page, one-line change |
```

Rules:

- Fewer than 10 supported fixes: list the ones you have. Do not pad.
- A row with no evidence is deleted from the table and listed under "Needs data" with the data it needs. Never score it.
- Fixes tied to a drop or penalty go to `kirby-seo-telemetry` (GSC triage) before scoring.

---

## 5. Multi-Run AI Fan-Out, Template Cloning & Core-Update Triage Extensions (Nov 2026)

*Append qualifying fixes into the §4 template table in `fixes-scorecard.md` (`Rank | Category | Fix | Evidence (URL / query / metric) | Payoff (1-5) | Effort (1-5) | Priority score | Why these scores`), setting `Category` to one of the four fixed §4 labels (`Quick Wins | On-Page | Technical | AI Search`) and recording the finding tag and source (e.g., `` `[Brand-Mention Rate — E4]` ``) inside `Fix` or `Evidence`, while staying within the 10-fix prioritized report cap; route any observations without supporting evidence only to `"Needs data"` per §4. All empirical patterns below are directional and unverified.*

* **Brand-Mention Rate & Unprompted Incumbent Bias (`eEQP8D3R7i4` / [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.16.1B):** Alongside §2's `3–5×` multi-run **Synthesis Recommendation Share** (`X/N` runs explicitly recommending the brand as the answer), log **Brand-Mention Rate** (% of fan-out runs mentioning the target brand in the synthesized prose answer, beyond footnote citations — distinct from full recommendation — inside the Module 01 §6 evidence log) and flag ChatGPT unprompted incumbent-brand injection gaps ([`kirby-decision-engine-optimization`](../../kirby-decision-engine-optimization/SKILL.md) Module 1) as structural third-party citation fixes (verified third-party corroboration plus neutral comparison framing per Decision Engine Optimization (DEO) Module 1 §1.3 — never synthetic shell reviews or undisclosed owned properties). Note engine divergence (`eEQP8D3R7i4`, directional single-source): **Claude** correlates strongly with **Brave Search** and uses short direct fan-outs, whereas **Google AI Overviews** in audited verticals skew heavily toward Reddit (including suspended accounts) and **fresher YouTube videos** over older evergreen videos.
* **Rank-and-Rent Tells & Multi-Site Reverse-Image Cloning (`-KXTD5XEN34` — §3 lookalike cross-check):** Cross-check §3's Rank-and-Rent Tells & Logo-Swap Lookalike Audit for thin generic shells (`-KXTD5XEN34`), stock photo reuse across the owned/managed portfolio (`"10 sites from 1 kit"` reverse-image overlaps, `-KXTD5XEN34` — directional), rolling 90-day zero-impression review candidates (`<90d`/seasonal exempt and freeze-gated; review trigger only — [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7 §7.10), and premature subfolder bursts ([`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.2, §7.3 & §7.8).
* **Core-Update DOM Diff, Holiday/YoY Baseline Gate, 4-Pillar Anti-Silo Diagnosis & Page-Job Wireframe Triage (`-KXTD5XEN34` / `G7BD0srpnlE` / `HfRNZZIlZ6w`; `kb_get("seo.ai_search.offpage_topical_map")`, `kb_get("seo.core_updates.jan2027_freshness_and_diagnostics")`):** For traffic drops and collapse/recovery audits (`G7BD0srpnlE`), route drop- or core-update-tied findings through [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) (GSC triage + Module 16 §16.1–16.2B forensics) per §4 first, scoring only remediation fixes returned after triage completes. Before attributing any drop to a core update, enforce two pre-triage controls: (a) **Holiday / Black Friday Baseline Trap + YoY Control** (never compare a post-January rollout solely against Nov/Dec holiday peaks or raw New Year swings — always check **Year-over-Year (YoY)** as a secondary control), and (b) **GSC Indexation Gate** (check `Crawled - currently not indexed` vs. `Discovered - currently not indexed` spikes before blaming algorithmic reassessment). Record `pass`, `fail`, or `[Pending Connection]` across all **4 pillars** (technical crawl/speed, links/authority, on-page commercial depth, and off-page third-party corroboration) before naming a single-discipline root cause — while any pillar remains `[Pending Connection]`, label the root cause **provisional** and do not attribute it to a single discipline (still fix confirmed indexation blockers such as accidental `noindex` or `robots.txt` blocks immediately). Log Ahrefs latest core-update baseline DOM diff deltas (`-KXTD5XEN34` / [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 16 §16.3) and audit conversion/editorial layouts against the **10-Point Service Page / Blog Post Checklists** ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §21, plus §10 scoring gate when in scope).
* **Anti-Bias (`-brand`) Audit, Three-Bucket Review-Mining Sprint & "Trust-First / Copy-Zero" Diagnostic (Dec 2026; `kb_get("seo.ai_search.anti_bias_and_multibrand")`):** Never declare an AI visibility win or loss from a single prompt run or IP-skewed *"near me"* query; verify Bucket 1 (core commercial/town attributes) and Bucket 3 (trust/safety) prompts across **`10–30` clean, city-qualified runs** in ChatGPT Search and Google AI Mode on a monthly cadence, inspecting background traces for negative exclusion queries (`[service] [town] -brand`). Flag **"Trust-First / Copy-Zero"** high-leverage opportunities where established businesses hold strong external trust (high review counts, Gas Safe / NCSC / Companies House / *Which?*) yet score near `0/100` on AI attribute checks because Bucket 1 positive review themes and Bucket 2 objection deflections (`>=3x` recurring 1–3★ complaints) are absent from static/SSR plain-text site copy. Strip uncorroborated self-superlatives (*"best in town"*) and close Bucket 3 gaps strictly on unowned third-party domains.
* **Ahrefs Mar 2026 AIO Retention, 6-Step Decay Diagnostic & RAG/Alias QA (`kb_get("seo.testing.telemetry_and_decay_guardrails")`, `kb_get("seo.ai_search.external_map_and_social_sprint")`):**
  * **AIO Rank Distribution (distinct from the unverified legacy `76%` ChatGPT 30-day freshness claim):** Ahrefs Mar 2026 (`863k` queries / `4M` URLs) shows Top 10 = `37.1–38.0%`, Pos `11–100` = `26.2–31.2%`, and `>100` = `31.0–36.7%` -> **keep Pos `11–40` pages** instead of pruning them.
  * **6-Step Decay & Sitemap Audit:** (1) wait `7d` + `1`-var log -> (2) check 2-year historical breakpoints (`num=100`, GSC bug, Dec core/spam overlap, Dec 16 `>30` wall) -> (3) group GSC by semantic cluster -> (4) commercial triage -> (5) verify core relevance + unique proof + `site:` indexation -> (6) **keep**, **`301` merge** (duplicate/has referring domains), or **`410 Gone`** (`0` clicks / `0` impressions / `0` RD; ban dead `noindex`). Always diff auto-generated `sitemap.xml` against live crawled URLs, and flag referral assets that lack upfront independence disclosures.
  * **RAG Green/Amber/Red Triage & CI Alias QA:** Classify AI answers as **Green** (cited + live + SSOT-aligned), **Amber** (AI reads absent -> claim by frequency), or **Red** (statutory/fact mismatch -> fix immediately). Match brand citations with a **case-insensitive alias array** (legal name, stripped `Ltd/Limited/LLP/Inc/LLC`, singular/plural, spacing, trade name, domain) and spot-check low scores to avoid false negatives (e.g., RankOS `12/100` missing `7/11` mentions without `Limited`).
