# Module 04: Roadmap & Information Gain

**Purpose:** Turn the scorecard into a content plan: fix the money pages, build topical clusters, and write from material only the owner has.

Inputs: `about-my-business.md`, `buyer-gap-audit.md`, `fixes-scorecard.md`. If one is missing, run its module first.

---

## 1. Money-Page Optimisation

A money page is a URL that sells: a service, product, course or booking page. Pick them from GA4 conversion data or the owner's list. Do not guess.

For each money page:

1. Fetch the live page. Quote the current title, H1 and first 100 words.
2. Name the target query and its intent. Take volume and CPC from `get_keyword_metrics` or `[Pending Connection]`. A target query that does not come from GSC, keyword data or the user is labelled `candidate (unverified)`, gets no volume or CPC, and does not feed a Payoff score until data confirms it.
3. Check the SERP for the query (`get_serp_results`). Note what the top results show that this page does not (price, proof, comparison, FAQ).
4. List the changes:
   - Title and H1 that match the query and say what the buyer gets.
   - A hero that confirms intent and gives proof in the first screen. Do not open with a definition of the service.
   - Missing buyer facts from the gap audit (price, risks, comparison).
   - Conversion elements: one clear action, proof near it.
5. Hand the copy rules (BLUF structure, banned wording, anti-slop) to [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md). Do not restate them here.

```markdown
| Money page (URL) | Target query | Intent | Volume / CPC | Current title / H1 | Change | Evidence | Payoff | Effort | Priority |
|---|---|---|---|---|---|---|---|---|---|
```

---

## 2. Pillars and Clusters

1. Choose 3 to 4 topical pillars. Each must tie to a service the business sells and to the buyer questions in module 02.
2. For each pillar, list 5 to 10 cluster articles. Each cluster article:
   - Answers one specific buyer question.
   - Links to its pillar and to the money page.
   - Has a target query with data, or the label `candidate (unverified)` with `[Pending Connection]` for volume. A candidate query is a placeholder, not a plan: do not write the article until data confirms the query.
3. Check each target query against the site's existing pages. Do not plan an article for a query an existing page already ranks for. Improve that page.
   - **Pre-Publication Semantic Drift & Focus Screen (Module 20 in batches of 3+; `§4B` below across every candidate — including single-article clusters):** Before finalizing the step 2 cluster list (and before writing `roadmap.md`), run `§4B` below (Existence Litmus, 4-Question Page-Focus Audit, and Query Deserves a Page / Heading / Section (`QDP/QDH/QDS`) check) and screen candidate queries/page types against existing pages via [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 20 before drafting (`ACCEPT` / `REWORK` / `REJECT`, proxy heuristic for `siteFocusScore`/`siteRadius`). Record `FAIL` / `REJECT` rows under a separate `## Rejected candidates` section in `roadmap.md` so pillar tables keep only `PASS`/pending rows and rejected URLs are not re-proposed.
4. Drop any cluster idea you cannot tie to a buyer question or a query.

```markdown
## Pillar 1: [Topic]  -> money page: [URL]
| # | Article working title | Buyer question | Target query | Volume | Intent | Existing URL for this query? | Existence / Focus | Source material needed |
|---|---|---|---|---|---|---|---|---|
| 1 | ... | Cost | "..." | [Pending Connection] | Commercial | None | PASS — unique first-party calc | Call recordings on pricing |
```

The cap is 4 pillars and 40 articles. A small site needs fewer. More pages is not better; prefer consolidating URLs that meet the pruning gate below to adding more (directional, house guardrail).
- **90-Day Zero-Impression Pruning & Consolidation Gate:** Before planning new articles, audit existing leaf URLs over a **rolling 90-day GSC window** (never a 14-day click window). Consider pruning or consolidating a leaf URL only when it records **zero GSC impressions and zero conversions over 90 days** and the improve-that-page check above is not viable:
  1. **Active Core-Update Freeze Gate (Check First):** Never execute URL pruning, 301 redirects, or HTTP 410 deletions during an active Google Core or Spam Update rollout or its 7-day post-rollout settle window ([`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 16 §16.1–§16.2). Log candidates only until the freeze clears.
  2. **`<90d` & Seasonal Exemptions:** Exempt any URL published `<90 days` ago and any seasonal service, event, or promotional page currently out of season.
  3. **Core Commercial Page Coverage First:** Never prune conversion-enabling MOFU/BOFU commercial support guides — specifically **financing/payment-plan pages, pricing/cost breakdowns, warranty/guarantee terms, and buyer risk/comparison guides** — even if direct organic clicks or conversions are low; informational top-of-funnel and buyer-enablement pages assist conversion and AI fan-out verification by design.
  4. **Mandatory Backlink Check (`301` vs. `410` Routing):** Check inbound referring domains and internal links before actioning any candidate. URLs with external backlinks, citations, or historical authority **must 301 redirect** to the nearest live, intent-parity parent or money page; issue **HTTP 410** only on unlinked, zero-impression (`90d`), off-topic or duplicate zombie leaves ([`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.12). The owner approves every 301/410 action at the review gate (directional, unverified; same rule as [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 5).

---

## 3. Information Gain from the Owner's Material

Generic articles add nothing a searcher cannot already read. Write from material only the owner holds.

**Ask the user for, in this order:**

1. Transcripts of their own videos, podcasts, webinars or workshops.
2. Sales and onboarding call recordings or notes (with client consent and names removed).
3. Client questions from email, chat and support.
4. Internal data: results, benchmarks, pricing history, before and after cases.

**Rules**

- Each article draws its main claims from at least one named source file. Record it: `Source: workshop-2026-03.txt, 14:20-19:05`.
- Quote or paraphrase what the owner said. Do not add facts the source does not contain.
- If no source exists for a topic, mark the article `Needs owner input` and ask. Do not fill it with general SERP knowledge.
- Sign each article with a named, real author the owner confirms, linked to a bio page the owner supplies; the visible byline must match the article author markup (module 05). Never invent an author, persona, credential or AI headshot; if none is supplied, publish it unsigned or under the business name.
- Prefer the owner's first-party figures (results, measurable service standards such as response time, uptime or workmanship terms, local pricing) over generic claims, and only ones the owner supplied. Placement follows the BLUF structure in [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md); do not restate it here.
- Do not paste personal data from calls. Remove client names unless they agreed in writing.
- Run the draft through the anti-slop rules in [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) before review.

---

## 4. Calendar

Build two views. Use real owner capacity: ask how many hours a week they have.

**30-day plan**

| Week | Focus | Items |
|---|---|---|
| 1 | Quick wins and money pages | Title and H1 fixes, missing price/risk facts, core schema (module 05) |
| 2 | Gap pages | Comparison page, alternatives page (enforcing the 4-point scorecard check in module 02 §2.1 & [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.50: founder headshot + LinkedIn/X byline, <33d pricing verification timestamp, semantic HTML `<table>`, and symmetrical competitor strengths), cost page |
| 3 | First pillar | Pillar page plus the first 2 to 3 clusters |
| 4 | Measure and adjust | GSC and GA4 check, update the scorecard |

**14-week plan**

| Weeks | Focus |
|---|---|
| 1-2 | Quick wins, money pages, core schema |
| 3-4 | Buyer-gap pages (Cost, Risks, Comparisons, Alternatives) |
| 5-8 | Pillar 1 and its clusters |
| 9-11 | Pillar 2 and its clusters |
| 12-13 | Pillar 3 (and 4 if planned); internal linking pass |
| 14 | Review: re-run modules 03 and the dashboard, re-score |

Adjust to the evidence. Move a fix earlier if its Priority score is high.

**Publishing pace.** Do not release a batch at once. Staging, release pace and network rules are in [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md), `references/module_7_deployment_staging_publishing_velocity_network_isolation.md`. Follow them.

**Expectation.** Rankings move slowly after a change. Do not promise results or dates. Set timing expectations from [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) `references/module_16_post_update_indexing_latency.md`. Check progress with [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) (isolated changelog and 90-day gate, module 15).

---

## 4B. Pre-Publish Existence Litmus, Focus Audit & Topical Mapping Gate (Nov 2026)

*(Run before finalizing the step 2 cluster list — across every candidate including single-article clusters — and before writing the §5 `roadmap.md` output, recording `PASS` results in `roadmap.md` pillar tables (`Existence / Focus` column), `FAIL` / `REJECT` rows in `## Rejected candidates`, and missing-data notes in `"Needs owner input"`; every candidate surviving into drafting still clears the Module 20 `publish-gate.md` check in §2 step 3 above.)*

* **Existence Litmus & 4-Question Page-Focus Audit (working heuristic / house guardrail, directional — not a measured rule):** Before scheduling new clusters or informational articles, evaluate each proposed URL against *"Would this URL exist without search engines?"* (`G7BD0srpnlE` — paired with [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.51 Single Source of Truth (SSOT) & Module 20 `publish-gate.md`) and the **4-Question Page-Focus Audit** ([`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) Module 1 §1.3).
* **Semi-Automated Query Deserves a Page / Heading / Section (`QDP/QDH/QDS`) Topical Map & Wanted/Unwanted Attribute Audit:** Route full Source Context boundary mapping, Cross-Market Top-1% competitor sitemap `QDP/QDH/QDS` topical gap extraction, and `1`-sentence contextual internal-link bridges to [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md).
* **Institutional Lockout SERP Filter & YouTube Vertical Gating (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`, `kb_get("seo.ai_search.multiformat_geo")`):**
  * **Institutional Lockout Filter:** If Page 1 for a planned informational article is held by `DR80+` national domains, `.gov`, NHS, or Reddit, reject the informational post and pivot to a commercial `[town] + [service] + [differentiator]` booking page.
  * **YouTube Vertical Gating:** Prioritize `5–8m` long-form YouTube videos with chapters (`92–94%` of cited videos) for Google AIO (`25.9%` citation share; strong B2B/courses lift), but do **not** rely on YouTube to move local AIOs (`0.3%` — route to GBP, directories, and project pages) or ChatGPT Search (`0.0–0.1%` — route to Bing web, IndexNow, PR, and directories).

---

## 5. Output

Save as `roadmap.md`: money-page table, pillar tables (with `Existence / Focus` flag column per `§4B`: `PASS | FAIL — <one-line reason>`), source-material list, 30-day and 14-week calendars, and a "Needs owner input" list.
