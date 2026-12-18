# Module 02: Positioning & Buyer Gap Audit

**Purpose:** Build a verified description of the business, then test the live site against the questions a buyer asks before they buy. Search engines and AI answer engines skip or misdescribe sites that hide these facts.

Both frameworks below are named in the source summary. They are attributed methods, not tested findings.

---

## 1. Positioning Intake: `about-my-business.md`

Method: April Dunford, *Obviously Awesome*. Work as a positioning analyst.

**Steps**

1. Crawl the root domain and the main service or product pages (module 01, section 5).
2. Draft the file from the live site and the user's own words only. End every line in the file with one tag, not only the ICP lines the template shows:
   - `Verified (URL)`: a fact you read on the live page.
   - `User-stated`: a fact the user's request or reply states, in words you can quote. Use this tag only when the user said it, and use it on a whole line or not at all. Never write "User-stated (partly)". If a line mixes what the user said with something else, split it into one line per fact and tag each line on its own.
   - `Missing`: everything else. A fact you infer from a URL, the business type or common sense is not `User-stated`. A `Missing` line keeps its template label and the tag, with nothing in the value position, and at most a note "inferred from [source], unconfirmed". Never put a guessed value or example in it, such as a customer type or a credential. Put hints about what to supply under "Facts the owner must supply".
3. Ask the user to fill every `Missing` line. Voice dictation or pasted text is fine.
4. Do not invent prices, guarantees, case studies or client names to fill a gap.
5. Save the file and use it as context for modules 03 to 05.

**Template**

```markdown
# About My Business: [Domain]
Date: [YYYY-MM-DD]
(End every line below with `Verified (URL)`, `User-stated` or `Missing`.)

## Ideal customer (ICP)
- Who they are: ...                         [Verified (URL) / User-stated / Missing]
- Situation that makes them buy: ...        [Verified (URL) / User-stated / Missing]
- Who it is NOT for: ...                    [Verified (URL) / User-stated / Missing]

## Value proposition
- What it does, in one sentence: ...
- Outcome the buyer gets: ...

## Exact pricing
- Price or price range, per unit, billing frequency: ...
- Where it appears on the site: [URL / not shown]
- Refund, guarantee, cancellation terms: ...

## Alternatives the buyer considers
- Direct competitors: ...
- Substitutes (DIY, agency, in-house, spreadsheet): ...
- Doing nothing: ...

## Differentiators
- What only this business does, and why it matters to the ICP: ...

## Verifiable proof
- Case studies with named clients and results: [URL]
- Reviews and where they live: [URL]
- Credentials, awards, press: [URL]
```

---

## 2. The Big Five Buyer Questions

Method: after Marcus Sheridan, *They Ask, You Answer*. The source summary calls these five questions his "Big Five". His published list is cost, problems, comparisons, reviews and best-of, so Risks and Alternatives are this skill's substitution for Reviews and Best-of. Read the site as a sceptical first-time buyer. For each question, find the page that answers it. If you cannot find one, it is a gap.

| Question | Test | Typical gap |
|---|---|---|
| **Cost** | Is exact pricing, a price range, or what drives price shown before checkout or a sales call? | "Contact us for a quote" with nothing else |
| **Problems** | Does the site say what can go wrong, what it does not do, and who should not buy? | Only benefits listed |
| **Risks** | Are the guarantee, contract length, cancellation, data and delivery terms clear? | Terms buried or absent |
| **Comparisons** | Is there a page that compares the offer with named alternatives, with criteria? | No comparison page |
| **Alternatives** | Does the site discuss other ways to solve the problem, including DIY or an agency? | Competitors never mentioned |

For each gap record: the question, the URL checked, what you found, and the buyer search it fails (for example "[service] cost", "[brand] vs [competitor]"). Label any search that does not come from GSC, keyword data or the user as `candidate (unverified)` in the "Search it fails" column, and give it no volume. Check volume for the rest with module 01 tools. If keyword data is missing, write `[Pending Connection]`.

* **3-Page Operational Trust Split (`/about` vs. `/faq` vs. SSOT), `/trust` Hub & Two-Tier FAQ Check (`kb_get("seo.ai_search.about_and_faq_architecture")`):** While testing **Risks** and **Problems**, verify that the domain separates and populates:
  1. **Root `/about` (External Trust Proof — *why credible*, never nested `/company/about/`):** `<title>` and `<h1>` = **`About [Exact Brand Name]`** (never bare *"About"* / *"About Us"*), fluff-purged, containing all **6 Verifiable Proof Blocks** in plain HTML (never image-only badges/PDFs): exact founding year, named staff/headcount + average tenure, plain-text insurance policy type + financial cap + statutory IDs, job-level reviews/mini-case studies with exact job & outcome, named awards/accreditations **hyperlinked directly to the external listing/registry** (audit `"[Brand]" + [fact/award]` parity to prevent empty `[Brand] + awards` fan-out backfire), and a **2-sentence founder origin story**.
  2. **Two-Tier Conversation-Mined `/faq` (Audience Qualification & Objections — *who you serve and do not serve*):** One master `/faq` opening with *"What is [Brand]?"* / *"Who is it for / not for?"* plus **4–8 page-specific plain-HTML FAQs** on core money pages (no JS-only hidden accordions; single-sentence brand-named BLUF answers; sourced from real calls/emails/forms/owner debrief, never *"Write 50 FAQs"*). Check that headline **numerical tie-breakers** are mirrored across **5+ independent third-party domains** and clear of the **3× Review Complaint Threshold**.
  3. **On-Domain `/trust` Self-Corroboration Hub & SSOT `"My Business Facts"` Page (`/brand-facts` or `/facts`):** `/trust` (`"Can you trust [Brand]?"`, `kirby-aiseo-skill` Module 2 §2.38, **NO `AggregateRating` JSON-LD**) and canonical SSOT (`/facts`, `kirby-aiseo-skill` Module 2 §2.51, zero contradictory numbers across `/about`, `/faq`, and SSOT), with `OAI-SearchBot` and `PerplexityBot` explicitly allowed in `robots.txt` (`§1.22`).
  Record missing, contradictory, unlinked-award, or crawler-blocked `/about`, `/faq`, `/trust`, and `/facts` assets as high-priority AI Search / Risks gaps in `buyer-gap-audit.md`.

### 2.1 BOFU Alternatives & Comparison Page Audit Criteria (Rob Hoffman Scorecard Check)

When an alternatives (`/[competitor]-alternatives`) or 1v1 comparison (`/[brand]-vs-[competitor]`) page exists on the live domain, crawl the page and audit it against four mandatory conversion and AI-citation scorecard criteria (canonical architecture: [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.50):

| # | Audit Criterion | Live-Page Pass Condition | Typical Failure (Scorecard Fix Trigger) |
|---|---|---|---|
| **1** | **Founder Headshot & Verified Social Byline** | Hero byline displays a real founder/SME headshot (`<img>`) plus clickable outbound links to verified **LinkedIn** and **X (Twitter)** profiles and a first-person authority statement. | Anonymous "Admin/Team" byline, unlinked author name, or synthetic stock photo. |
| **2** | **Pricing Verification Timestamp (<33 Days Old)** | Explicit pre-table or inline verification timestamp dated within the last **33 days** (e.g., *"Pricing checked against each provider's own pricing page in [Month Year]"*) alongside top/bottom freshness dates. | Undated pricing claims or stale year/month stamps (>33 days old) that AI crawlers discount. |
| **3** | **Responsive Semantic HTML Table (Not a Static Graphic)** | Comparison matrix is rendered in selectable DOM HTML (`<table>`, `<thead>`, `<tbody>`, `<tr>`, `<td>`) with objective columns (`Platform`, `Starting price`, `Contract`, `Turnaround`, `Best for`). | Comparison grid embedded as a static PNG/JPEG/WebP image or unlabelled `<div>` soup unreadable by `OAI-SearchBot` / `PerplexityBot`. |
| **4** | **Symmetrical Competitor Strengths Section** | Includes an explicit first-person bias disclosure (*"Position #1 is our company, discount accordingly"*), a dedicated **`<h2> When [Competitor] May Still Be the Better Fit`** section, and symmetric `Best for` / `Trade-off` bullets for every listed competitor (plus `"Where we fall short"` on the host entry). | One-sided self-promotional slam piece where the host brand wins every row with zero tradeoffs (discounted as self-review spam). |

Record each failed criterion in `buyer-gap-audit.md` with the exact URL and fetch date, and feed it directly into the Module 03 Top-10 Fixes Scorecard.
* **`<1yr` Low-Authority BOFU Tier Carve-Out (`kb_get("seo.ai_search.qfo_bofu_and_rollback")`):** For domains `<1yr` old / low authority, audit against the low-authority BOFU architecture: clean category slug (`/best-x-software`), top-3 rivals in `<title>` + `<h1>`, above-fold feature/price/compatibility matrix, 6–10 rivals reviewed first, and architectural-philosophy critique (no fabricated hands-on claims). High-authority domains can generalize multi-brand slugs via Google synonyms.

---

## 3. AI-Simulation Check

Ask this of the model, using only the crawled pages as the evidence base:

> If an AI search engine (ChatGPT, Perplexity, Google AI Overviews) read only this domain to recommend a [niche] provider to a buyer in [location], which buying criteria could it not answer from the HTML? List each criterion, the page where it should be, and what the AI would have to guess.

Rules for this check:

- List only criteria you can tie to a page you fetched.
- State that this is a simulation. It shows likely omissions. It does not show how any engine actually ranks the site.
- Where `get_ai_visibility_results` is connected, compare the simulation with the real answers (module 03, section 2).

---

## 4. Gap Audit Output Template

Save as `buyer-gap-audit.md` (applying the §5 Buyer-Segment Pain Copy & Entity Boundary checks below before finalizing — do not copy instruction notes into `buyer-gap-audit.md`).

```markdown
# Buyer Question Gap Audit: [Domain]
Date: [YYYY-MM-DD]   Pages crawled: [n]   Data sources: [list, with any [Pending Connection]]

## Summary
- Big Five gaps found: [n of 5]
- Segment gaps found: [m]
- Highest payoff gap: [question] on [URL]

## Gaps

| # | Question | Page checked (URL) | What the page says now | Missing buyer fact | Search it fails | Volume | Payoff (1-5) | Effort (1-5) | Priority | Reason (Payoff / Effort) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Cost | https://... | "Contact us" | Price range and what drives it | "[service] cost" | [Pending Connection] | 5 | 2 | 2.5 | High purchase blocker / owner pricing table only |

## AI-simulation findings
- Criterion the AI could not answer: ... (should live at: URL)

## Facts the owner must supply
- ...
```

Priority = Payoff / Effort. Give both scores and a one-line reason for each.

---

## 5. Buyer-Segment Pain Copy & Entity Boundary Check (Nov 2026)

*Record segment gaps inside `buyer-gap-audit.md`'s `## Gaps` table (using `Question = Segment: <persona> — <question>`, `Payoff`, `Effort`, `Priority = Payoff / Effort`, and the §4 `Reason (Payoff / Effort)` column for the one-line score and eligibility rationale), update `Segment gaps found: [m]` in `## Summary`, and append missing persona/constraint/attribute evidence to `## Facts the owner must supply`.*

* **Segment-Specific Pain, Experience Proof & Eligibility Audit (`qPQ9mnLeoJY` & `OkqtB_ogE9U`, single-source practitioner videos, directional, unverified):** Verify comparison and commercial service pages differentiate persona-specific pain points, compliance constraints, and pricing rules (e.g., `accountant` vs. `landlord` vs. `student`, or SMB vs. enterprise buyers), surface first-hand practitioner proof early ("Experience-Layered-On-Top" — including `Gumloop`'s first-few-lines placement and `SME-draft → writer/AI cleanup` workflow, `OkqtB_ogE9U` / [`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 2 §2.32D) instead of relying on generic umbrella boilerplate.
* **Wanted vs. Unwanted Attribute Boundaries:** Audit core pages for explicit Wanted and Unwanted Entity/Attribute inclusions & exclusions ([`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) Module 1) and run Kasra Dash's 3-Question Pre-Live Gate (`G7BD0srpnlE`: *"Does this page say something only this business could say?"*, *"Would I publish it if there was no search volume?"*, *"Would a customer be glad they landed on it?"*) so search engines and AI fan-outs are less likely to conflate adjacent non-target categories (directional, single-source, unverified).
* **Registry Claim-Mismatch Check, Green/Red Scorecard & `3–5×` Stochastic Trust Fan-Out (`kb_get("seo.core_updates.dec2026_entity_and_topical_map")`):**
  * **Registry Claim-Mismatch Check:** Cross-check site claims against Companies House/registries, directors, filing history, Trustpilot, and scam checkers; flag `sole_trader_to_ltd_gap` (trading-since vs. Ltd date unstated/unlinked) and `warranty_gt_company_age` (guarantee exceeds verifiable age without a linked insurance-backed guarantee provider).
  * **Green/Red Scorecard & `3–5×` Stochastic Trust Fan-Out:** Prompt clean ChatGPT + Gemini (`"What is [Brand] vs [Comp A] vs [Comp B] known for?"`) for a monthly **Green (win) / Red (eliminate)** attribute scorecard, and run `3–5×` clean trust prompts (`"Is [Brand] legit?"` | `"trustworthy"` | `"reviews complaints"`) to inspect fan-out sources and reconcile dissolved entities, dates, or addresses.
* **`"[Brand Name]" -site:yourdomain.com` ("Disappearing Website") Off-Page Audit (`kb_get("seo.ai_search.offpage_topical_map")`, Kasra Dash, Dec 2026 — directional practitioner check):** Run `"[Brand Name]" -site:yourdomain.com` (via connected SERP tool, or mark `[Pending Connection]` and ask the user for the live Page-1 results) to test whether independent third-party domains substantiate the business if the owned domain vanished. Explicitly **exclude all owned, controlled, and paid properties** (Layer-1 owned socials like LinkedIn/Facebook/YouTube/X/Medium, sister domains, paid PR, and self-submitted directory profiles) when counting independent proof. Record each of **who**, **what**, **where**, and **trust** as `Substantiated (<URL>)` (only when the cited URL positively supports the specific claim), `Contradicted/Negative (<URL>)` (for complaints, scam reports, or conflicting records), `Gap`, or `[Pending Connection]`; route off-page corroboration gaps to [`kirby-off-page-seo`](../../kirby-off-page-seo/SKILL.md) Module 16 §16.8.
