# Module 05: Execution Gate & Dashboard

**Purpose:** Draft the schema and page copy, stop at a human review gate, then build a single-screen dashboard.

Nothing in this module publishes anything until the owner approves it at the review gate (section 3).

---

## 1. JSON-LD: Defer to the Schema Risk Protocol

The source summary suggests generating a broad "digital business card" of schema types. Do not follow that. The schema rules in [`kirby-technical-aeo`](../../kirby-technical-aeo/SKILL.md), "Phase 4: Schema Risk De-escalation Protocol", override it. That protocol is written for penalty and drop recovery. Here, its "Retain Unassailable Entity Core" list is the baseline for all new markup, and its full de-escalation steps apply when the domain has a traffic drop or a structured-data warning (see "Check before delivery"). Read that section before you write any markup.

**Allowed (identity and structural schema only)**

- `Organization` or `Person`, with verified legal name, address and contact details. Phase 4 keeps these two types and no others.
- `sameAs` arrays that link to real profiles the owner controls.
- Breadcrumbs.
- Article author markup that matches the visible byline.
- Where the site's own `Organization` or `Person` entity node carries `sameAs`, put those nodes in one unified `@graph` instead of separate blocks (the `kirby-technical-aeo` Phase 3 rule). This adds no new type and leaves breadcrumbs and author markup page-level. It is identifier hygiene, not a ranking lever (directional, single-source, unverified).

**Not allowed**

- `AggregateOffer`, price ranges or other offer markup written to win rich results.
- Third-party review aggregates or star ratings copied from other sites.
- FAQ markup of any kind. Google officially retired FAQ rich results on **May 7, 2026** (retired GSC report & Rich Results Test **June 2026**; dropped GSC API support **August 2026**). FAQ copy stays plain crawlable HTML page text (avoid JS-only hidden accordions).
- `AggregateRating` of any kind, first-party ratings included. It is outside the allow-list above, so it does not stay in the markup you deliver. If a page already carries one, draft its removal for the review gate (section 3) and do not remove it before the owner approves; the owner decides the timing, not whether it stays. This is deliberately stricter than step 4 below, which only covers a drop or warning. The clear cases are non-ecommerce pages, and local pages whose reviews are unverified or not visible on the page. This is a conservative default (directional, single-source, unverified). No recovery timing is established, so after the approved removal check the page's structured-data report in Search Console and re-check it at the next monthly re-score.
- Any markup built to chase a snippet.

**Check before delivery**

1. Fetch the rendered page. Every value in the JSON-LD must be visible there without a click, tab or accordion.
2. If a value is not on the page, remove it from the markup or add it to the page first.
3. Quote the source URL for each value in the review notes.
4. If the domain has a recent traffic drop or a structured-data warning, run the de-escalation steps in `kirby-technical-aeo` first.

Local business markup and GBP matching: follow [`kirby-local-seo`](../../kirby-local-seo/SKILL.md). Do not add `LocalBusiness` or `WebSite` markup from this module. `LocalBusiness` JSON-LD is an identifier and consistency aid (`kirby-local-seo` Module 6 §6.10). It has no measured ranking lift (directional, single-source, unverified), so keep treating the Google Business Profile as the local lever (a working judgement, not a measured result).

---

## 2. On-Page Assets

Draft these for the pages in the scorecard. Use only facts from `about-my-business.md` and the crawl.

| Asset | Rule |
|---|---|
| Title tag | Names the offer and the buyer's query. Draft within normal display length. Show the current title beside the new one. |
| H1 | One per page. Matches the title's promise. |
| BLUF hero | Bottom line first: what it is, who it is for, price or range, proof. No definition opener. |
| FAQ copy | Real buyer questions from module 02, sales calls/emails, or owner debrief (**Zero-Invention Rule** — never prompt *"Write 50 FAQs"*). Open every answer with a single-sentence **brand-named BLUF** (no orphan `"we"`/`"it"`) in plain crawlable HTML (no JS-only hidden accordions). No FAQ schema (section 1). |

Hand the wording rules (anti-slop, BLUF layout, GEO structure) to [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md).

**Delivery format** (save as `onpage-assets.md`). In the Schema line, give the URL and date of the rendered-HTML check. If no rendered page exists yet, write `[Pending Connection]` and hold the schema until the check can run. A value that fails the check is removed or added to the page first, as section 1 says.

```markdown
## [URL]
- Current title: ...
- Proposed title: ...
- Current H1: ...
- Proposed H1: ...
- Proposed hero (BLUF): ...
- FAQ items: ...
- Evidence for each fact: [URL / owner file / E-number]
- Schema: [core type] - values checked against rendered HTML at [URL] on [date]
```

---

## 3. Human Review Gate

No auto-publish. No CMS write, no repo push, no deploy until the owner approves.

1. Present the assets and any code diff as files or a patch. Do not apply them.
2. List what each change affects (URL, element, risk).
3. Ask for a clear "approved" for each item or batch.
4. After approval, apply only what was approved. Use the release rules in [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md).
5. Log each live change with its date, so results can be matched to it. The change-log method is in [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) (isolated SEO changelog protocol).
   Skip any URL under a `FREEZE` entry (new or single-page tool pages that have just started getting impressions; directional, single-source, not a Google rule) unless the change is a defect fix or already filed there; log the skip. See `kirby-seo-telemetry` Module 15 §15.2.

If the owner uses a coding agent or CMS plugin, give the diff as a prompt for it. Say that the gate still applies.

---

## 4. Dashboard

Build one screen. A single HTML or React artifact, saved as `dashboard.html` (or the React equivalent). Plain-English labels. Readable on a laptop and a phone.

**Tiles**

1. Organic trend: last 7 days and last 30 days (clicks and sessions).
2. Top 10 queries: query, clicks, impressions, CTR, position.
3. Top landing pages: URL, sessions, key events.
4. 30-day milestone checklist: from the roadmap, with done/not done.
5. Top 3 actions this week: from the scorecard, highest Priority first, each with its evidence.

**Data rules**

- Every tile reads from a named source (GSC, GA4, scorecard, roadmap).
- If the source is missing, the tile shows `[Pending Connection]` and the name of the source. No placeholder numbers. No sample data. Do not show a zero in place of missing data. A zero the source actually reports is real and is shown.
- Show the date range and last refresh time on every data tile.
- `dashboard.html` holds the client's GSC and GA4 figures. Save it to a path the repo ignores, or outside the repo (for example `~/.seo-audits/<client>/dashboard.html`). Adding a `.gitignore` entry is a change that needs the owner's approval, like any other. Do not commit, publish or share the file, an exported copy (PDF, screenshot) or its figures without the owner's approval.
- The checklist and actions tiles use the user's own roadmap and scorecard files. If those do not exist, they show `[Pending Connection]` too.
- A static page cannot call a connector. State whether the numbers are a snapshot (pulled now, with the date) or live. Do not call a snapshot live.

**Layout**

- Header: domain, date range, refresh time.
- Row 1: organic trend tile.
- Row 2: top queries and top landing pages side by side.
- Row 3: milestone checklist and top 3 actions.
- Light and dark mode. No decoration that hides data.

---

## 5. Ongoing Cadence

- Weekly: refresh the dashboard, tick the checklist, take the next 3 actions (skip URLs inside a `FREEZE` window, §3 step 5).
- Monitoring, GSC triage, drops and attribution: [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md).
- Monthly: re-run modules 03 and 04 with fresh data and re-score (read-only for frozen URLs).
- After 14 weeks: repeat the full audit from the dispatcher.
- **Recovery & Conversion Verification Gate:** Before closing core-update recovery or conversion rate optimization (CRO) remediation items (skipping URLs inside active `FREEZE` windows), confirm affected URLs clear [`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 16 §16.2 settle-window rules and Module 15 §15.2 90-day evaluation gate (record `[Pending Connection]` when telemetry data is absent), review against [`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §21's advisory **10-Point Service Page / Blog Post Checklists** (record per-item status; pass §10's 11-point Hero Gate where applicable), and log latest core-update baseline competitor-context DOM diff comparisons ([`kirby-seo-telemetry`](../../kirby-seo-telemetry/SKILL.md) Module 16 §16.3, read-only hypothesis logging rather than a pass/fail gate).
