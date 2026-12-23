# Grounded SEO & AI Search Auditor - Dispatcher

**Purpose:** Run an SEO and AI search (GEO) audit that rests on live data and a crawl of the live page, not on model memory. Output a gap audit, a scored top-10 fixes list, a content roadmap, reviewed on-page assets and a dashboard.
**Source:** Eliot Prince, "Claude Just Changed SEO & AI Search Forever" (YouTube, `setxOzrPVkU`), received as a Gemini summary in Oct 2026. Second-hand and unverified. The tool names, the Dunford and Sheridan frameworks and the stage order come from that summary. Treat them as a working method, not as tested fact.
**Nov 2026 Extension Sources (all practitioner YouTube summaries, directional and unverified):** `qPQ9mnLeoJY` (Kasra Dash, "Topical Authority Is Getting Sites CRUSHED (Do This Instead)", 2026-11-18); `OkqtB_ogE9U` (Brian Dean / Semrush, "The Content Google Rewards in 2027 (That AI Can't Copy)", 2026-11-10); `eEQP8D3R7i4` (Edward Sturm feat. Jonathan Berthold / Moz Ep. 1,233, "Affiliates Are Hijacking Perplexity With Google Docs (16% of Citations)", 2026-11-19); `G7BD0srpnlE` (Kasra Dash, "I Studied 3 Websites CRUSHED by Google", 2026-11-17); `-KXTD5XEN34` (Kasra Dash, "Google's NEW Core Update Is HERE (5 SEO Mistakes to AVOID)", 2026-11-12); `HfRNZZIlZ6w` (Kasra Dash, "This SEO Mistake Is Absolutely EVERYWHERE", 2026-11-06).
**Related:** On-page GEO and anti-slop rules: [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md). Schema risk rules: [`kirby-technical-aeo`](../../kirby-technical-aeo/SKILL.md). Ongoing monitoring: [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md). Publishing and deploy: [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md). Local and GBP work: [`kirby-local-seo`](../../kirby-local-seo/SKILL.md). Core entity & topical mapping architecture (`QDP/QDH/QDS`: Query Deserves a Page / Heading / Section): [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md). Bottom-of-funnel (BOFU) comparison & Decision Engine Optimization (DEO) positioning/pricing-gate audits: [`kirby-decision-engine-optimization`](../../kirby-decision-engine-optimization/SKILL.md). Conversion rate optimization (CRO) wireframe checks: [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md).

---

## Core Operating Principles

These apply in every module. A module may add rules. It may not relax these.

1. **Never invent metrics.** Search volume, clicks, impressions, CTR, rankings, CPC, backlinks and citation counts come from a connected tool or a file the user supplies. Nothing else.
2. **Missing source means `[Pending Connection]`.** If a connector is not available, write the literal string `[Pending Connection]` where the number would go. Then ask the user for a manual GSC or GA4 export (CSV or pasted table) and stop analysing that metric until it arrives. Do not estimate. Do not use training-set averages. Use this one literal marker for every value that a source could not supply, text as well as numbers (a title, an H1, a position, a schema check). Do not write "not fetched", "not assessed", "unknown" or "N/A" in its place. If the source worked and the page truly has none (no H1, no JSON-LD), that is a finding: write "none found" with the URL and the fetch date. A judgement cell (Payoff, Effort, Priority) in a blocked gap-audit or roadmap row reads `not scored`. That is a status, not a value from a source, so it is allowed (see principle 6). The `Missing` tag in `about-my-business.md` is a different thing: it marks a line with no verified or user-stated source. When the crawl failed, tag those lines `Missing` and show the failure as `[Pending Connection]` in the file's data-sources line.
3. **Crawl the live page first.** Fetch the current page before any on-page advice. Quote what is on the page now (title, H1, hero, price, schema). If the page cannot be fetched, say so and give no on-page advice for it.
4. **Cite evidence.** Every recommendation names a specific URL, query or data point. A recommendation with no evidence is deleted, not softened. Cite an evidence-log row only for the exact URL, query or project it covers (module 01, section 6).
5. **No auto-publish.** Nothing goes to a CMS, repo or live site without a human review gate. See module 05.
6. **Score every fix the same way.** `Priority = Business Payoff (1-5) / Implementation Effort (1-5)`. Higher is better. Show both inputs and the result. A blocked gap-audit or roadmap row, which records a test still to run, shows `not scored` in its Payoff, Effort and Priority cells and is never estimated. The top-10 scorecard lists only fixes that have evidence (module 03), so it never shows `not scored`.
7. **Plain English.** Explain jargon the first time it appears. Short sentences.
8. **Mark the source.** When you cite a number, name the tool and the date range it came from.
9. **Respect the credit gate.** Any tool that spends credits follows the running-total approval rule in module 01, section 4, in every module and on every re-run.

A **money page** is a URL that sells: a service, product, course or booking page.

---

## Module Routing

Read only the module you need.

| If the request is about | Read |
|---|---|
| Which tools to use, connecting GSC/GA4/DataForSEO/crawler, what to do when a tool is missing | [`01_tool_stack_and_grounding.md`](01_tool_stack_and_grounding.md) |
| Building the business positioning file, "what do buyers ask that the site does not answer", pricing/comparison/risk gaps, 4-point BOFU comparison & alternatives page audit criteria, segment-specific pain & entity boundary checks, why AI search skips the brand | [`02_positioning_and_buyer_gap_audit.md`](02_positioning_and_buyer_gap_audit.md) |
| Branded vs unbranded traffic, AI citation benchmark, multi-run AI fan-out, template cloning, core-update DOM diff & `kirby-text-first-cro` §21 conversion-check triage, BOFU alternatives/comparison scorecard checks, the top-10 fixes scorecard | [`03_multi_vector_audit_scorecard.md`](03_multi_vector_audit_scorecard.md) |
| Money-page rewrite plan, pillar and cluster map, pre-publication Existence Litmus & semantic drift screening hook (Module 20 / `kirby-source-context-topical-architect` router), content from the owner's own material, 30-day and 14-week calendar | [`04_roadmap_and_information_gain.md`](04_roadmap_and_information_gain.md) |
| JSON-LD, title/H1/hero/FAQ copy, review gate, `kirby-text-first-cro` §21 Service vs. Blog conversion verification & recovery check, dashboard, weekly cadence | [`05_execution_gate_and_dashboard.md`](05_execution_gate_and_dashboard.md) |

Requests that belong to a sibling skill:

| Request | Go to |
|---|---|
| Anti-slop rules, BLUF, on-page GEO structure, pre-publication semantic drift gate (Module 20) | [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) |
| Schema removal after a drop, `sameAs` triangulation | [`kirby-technical-aeo`](../../kirby-technical-aeo/SKILL.md) |
| Publishing speed, staging, batch release | [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) |
| GSC triage, change logs, post-launch monitoring, core-update freeze & Ahrefs outlier forensics (Module 16) | [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) |
| GBP, map pack, service-area audits | [`kirby-local-seo`](../../kirby-local-seo/SKILL.md) |
| Core entity & wanted/unwanted attribute maps | [`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) |
| BOFU comparison/alternative pages & pricing-gate DEO | [`kirby-decision-engine-optimization`](../../kirby-decision-engine-optimization/SKILL.md) |
| Two-layer off-page topical map, third-party corroboration & buried review push | [`kirby-off-page-seo`](../../kirby-off-page-seo/SKILL.md) |

---

## Stage Order for a Full Audit

Run the stages in this order. Do not skip ahead: later stages use the output of earlier ones.

1. **Ground** (module 01). List connected tools. Mark each missing one `[Pending Connection]`. Confirm the domain and the money pages.
2. **Position** (module 02). Crawl the live site. Draft `about-my-business.md`. Ask the user to fill every gap you cannot verify.
3. **Gap audit** (module 02). Test the site against the Big Five buyer questions. Run the AI-simulation check.
4. **Score** (module 03). Pull the branded/unbranded split and the AI citation benchmark. Build the top-10 fixes scorecard.
5. **Plan** (module 04). Money-page changes, pillars and clusters, source material, calendar.
6. **Draft and gate** (module 05). Draft on-page assets and core schema. Stop at the human review gate.
7. **Dashboard** (module 05). Build the single-screen view. Hand ongoing monitoring to `kirby-seo-telemetry`.

A partial request (for example "just the scorecard") runs stage 1 plus the stage it names. Say which stages you skipped.

---

## Output Rules

- Save each stage output as its own markdown file so the user can review it: `about-my-business.md`, `buyer-gap-audit.md`, `fixes-scorecard.md`, `roadmap.md`, `onpage-assets.md`. The dashboard (module 05) is the one HTML file: `dashboard.html`.
- Start each file with the domain, the date, and the list of data sources used, with any `[Pending Connection]` items.
- End the audit with a short list of what you could not verify and what the user must supply.

## Canonical Knowledge Base (`agent-kb`)
Pull compact ground-truth audit thresholds via `kb_get("seo.ai_search.qfo_bofu_and_rollback")`, `kb_get("seo.core_updates.dec2026_entity_and_topical_map")`, `kb_get("seo.ai_search.offpage_topical_map")`, `kb_get("seo.ai_search.multiformat_geo")`, `kb_get("seo.ai_search.anti_bias_and_multibrand")`, `kb_get("seo.technical.indexation_and_architecture")`, `kb_get("seo.onpage.geo_and_ctr")`, `kb_get("seo.testing.telemetry_and_decay_guardrails")`, and `kb_get("seo.ai_search.external_map_and_social_sprint")`.
