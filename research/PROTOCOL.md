# Country deep-review protocol

The standard every country must meet before `narrative.last_deep_review` is set. `scripts/validate.py` enforces the mechanical parts. The judgement parts are up to the researcher.

## 1. Scope: what counts

Include **official government or official-body publications** that govern, steer or set expectations for AI:

| Category key | Include |
|---|---|
| `binding-law` | AI-specific laws, regulations and decrees. Also general laws with explicit AI provisions. |
| `strategy` | National AI strategies, action plans, and digital strategies with an AI pillar |
| `government-governance` | AI governance frameworks, adoption frameworks, national AI bodies' founding instruments |
| `ethics` | AI ethics principles, responsible-AI frameworks |
| `risk-assurance` | Risk-management frameworks, impact assessments, assurance and audit guidance |
| `public-sector` | Rules and guidance for government use of AI |
| `procurement` | AI procurement guidance, model clauses, tender rules |
| `cyber-security` | AI security guidance from the national cyber authority |
| `data-privacy` | Data protection law and the regulator's AI guidance (the law itself counts: it governs AI training and use) |
| `transparency` | Algorithm registers, transparency or labelling standards |
| `standards` | National standards body adoptions (e.g. ISO/IEC 42001 and 5339) |
| `sandbox` | Regulatory sandboxes that cover AI |
| `index-readiness` | Government-published AI indices or maturity assessments |
| `sectoral` | Sector regulators' AI rules (health, finance, education, telecoms, media) |
| `generative-ai` | Generative or agentic AI guidance |
| `drafts` | Drafts and public consultations (never labelled binding) |
| `international` | Treaties or regional instruments the country has signed or ratified |
| `historical` | Superseded strategies and laws, kept for the timeline |

Exclude news articles, press releases with no document, think-tank reports, and private-sector codes. Exclude announcements of intent unless an official document exists.

### Source rule: official documents only

A record's `source_url` must be **the document itself** (PDF, or a gazette or legislation page with the full text), or **an official page of the issuing body that carries the full text or a download link**. Allowed `source_kind` values are `official_document`, `official_publication`, `legislation_portal` and `consultation_portal`.

The following are **never** sources, even when official:

- news agencies, including state agencies (SPA, WAM, QNA, BNA, KUNA, ONA)
- newspapers
- aggregators (OECD.AI, regulations.ai, Digital Policy Alert)
- law-firm notes
- social media

`validate.py` rejects them. If a document is known to exist but no official full text is online yet, record it under `leads` in the country file (not as an instrument) and promote it once the document is published.

A file hosted by a third party counts as official only if the issuing body's own official page names that host as where it publishes the document. `source_url` is then the issuer's page.

Regulator decisions cite the decision itself, not the media release about it.
Central-government publication portals (e.g. France's vie-publique.fr and ia.numerique.gouv.fr) count as official channels for documents of that government's own bodies.

An official gazette copy hosted by another state body (e.g. a central bank or a national legal information institute run by the state) counts as official. The same applies to an official copy of any other government document hosted by another state body (e.g. a state planning institute's repository) when the issuer's own site cannot be reached; say in `current_status` where the copy is hosted.

Scope test: an instrument is included only if it governs, steers or sets expectations for AI. An institution's internal plan to use AI, or a general instrument that only mentions AI in passing (e.g. on a form), goes to leads. Single institutions' internal policies (e.g. one university's AI-use policy) are leads, and so are curricula unless they meet the next rule; sector-wide rules from a regulator or ministry are records. National skills, training and education standards frameworks (including national curriculum frameworks) issued by a national authority are records only if they are specifically about AI (or explicitly 'data and AI'); general digital or ICT skills frameworks that mention AI in passing are leads.

Owner decisions of 22 Dec 2026: general government plans, industrial strategies and data strategies whose AI content is only a pillar or action line are leads (UK *Hope for Britain*, Luxembourg industry strategy, Latvia data governance strategy); digital strategies with an AI pillar are unchanged. Studies and reports are leads even when they make recommendations (Colombia SIC study). Alerts, warnings and threat bulletins are leads (Switzerland BACS, Italy CSIRT). General laws are records for their explicit AI provisions; provisions on computer-generated, digitally generated or manipulated likenesses (deepfakes) count even without the word "AI" (Denmark's Copyright Act amendment on personal characteristics, Malaysia Act 889 s.23). AI funding or grant schemes adopted as legal acts are records (Estonia). Georgia's ratification resolution of 9 Dec 2026 stays a lead until Georgia's deposit is confirmed. Sites that refuse automated access in robots.txt or a stated notice are not fetched (see WEEKLY_TASK_PROMPT.md, Fetching).

## 2. Where to search (every country, every time)

1. National AI body or AI office, if any
2. Ministry responsible for digital, ICT or communications
3. Official gazette or legislation portal (search "artificial intelligence" in the **official language**)
4. Parliament (bills, committee reports)
5. Data protection authority
6. National cybersecurity authority
7. National standards body
8. Central procurement authority
9. Sector regulators: central bank or financial regulator, health, telecoms, education
10. Government open-consultation portal
11. **Discovery aids only:** OECD.AI policy database, UNESCO RAM country reports, regional bodies (AU, ASEAN, GCC, OAS). Use them to find documents, but always record the official government source, never the aggregator.

Also search each major ministry or department's own AI strategy, policy, guidance and playbooks, not only central-government and regulator documents.

Search in the official language(s) **and** English. Record every query in `coverage_audit.search_queries`.

## 2a. Levels of government

Each instrument has a `government_level`:

| Level | Meaning | Extra field |
|---|---|---|
| `national` | Central government | — |
| `subnational` | State, province, emirate, Land, region, devolved government | `subnational_unit`, e.g. "Colorado", "Dubai", "Bavaria", "Scotland" |
| `local` | City or municipality, e.g. New York City Local Law 144 | `subnational_unit`, e.g. "New York City" |
| `regional` | Stored once in `data/regional/` and shown in every member country automatically | — |

Subnational and local instruments live in the **country's** file. The site lists them under "State, provincial & local".

**Federal and devolved countries** need a subnational pass in their deep review: USA (50 states plus major cities), Canada (provinces), Australia (states), Germany (Länder), India (states), China (provinces and major cities), UAE (emirates), Brazil, Mexico, Spain (autonomous communities), UK (Scotland, Wales, Northern Ireland), Switzerland (cantons). Search each state legislature and executive portal for AI laws, executive orders and guidance.

China: Hong Kong SAR and Macao SAR are recorded as subnational units (owner's decision, 4 Nov 2026).

## 2b. Regional and international instruments

Instruments from the EU, GCC, AU, ASEAN, UNESCO and similar bodies are stored **once** in `data/regional/<body>.json`. Each file lists its `members`. Each instrument has an `applies_to` value:

- `"members"`: applies to every member (e.g. the EU AI Act → all 27 EU states)
- a list of country codes: applies only to those countries (e.g. treaty signatories or parties)
- `"none"`: not yet attached to any country, pending verification

`build.py` attaches each instrument to every country it applies to. The country page then lists it with the national documents, marked "<body> level · applies here", and its dated changes appear in the country's Changes tab.

**Convention 108:** when a country's own official ratification or accession act is found in its gazette during a deep review, record it as the source and add the country to the Convention 108 record's `applies_to` (create that record the first time; Tunisia acceded in 2017). For countries that ratify treaties by executive act (e.g. Ireland, the UK), the government's official treaty series or foreign ministry treaty record counts as the source for Convention 108.

Never copy a regional instrument into a country file. A country's own **transposition or implementing law** (e.g. a national law designating AI Act authorities) is a national instrument and goes in the country file.

## 3. Record standard (each instrument)

Required for a deep-reviewed country:

- `official_title`: the full title in the original language. Never a page fragment or the site name.
- `english_title`: an accurate English title (official translation if one exists)
- `issuing_authority`: the institution's name, not its web domain
- `publication_date`: ISO date (`YYYY-MM-DD`, or `YYYY-MM` / `YYYY` if that is all the source states)
- `effective_date`: for binding instruments, when it applies (null for guidance)
- `legal_status`: one of `binding_law`, `binding_regulation`, `administrative_policy_mandatory_in_scope`, `administrative_guideline`, `nonbinding_guidance`, `voluntary_code`, `national_strategy`, `subnational_strategy`, `consultation_draft`, `regulatory_opinion`, `enforcement_decision`, `international_treaty`
  `enforcement_decision`: binding decisions or orders of a regulator or authority addressed to a single named organisation (fines, sanctions, orders); not general rules. **Not recorded for now (owner decision, 8 Nov 2026):** such decisions are kept off the site in `research/pending/enforcement_decisions.json` (complete records, restorable) pending a later decision; new ones go there too, not into country files. It does not take the `binding-law` category. Court judgments are not enforcement decisions (courts are not regulators).
  Court and judicial-council AI rules (practice directions, notices, judicial codes) are classed `administrative_policy_mandatory_in_scope` (binding on courts and court users only), not general regulations.
  `subnational_strategy`: AI strategies of states, provinces, regions and cities (government_level subnational or local); `national_strategy` is for central government only (owner rule, 8 Nov 2026).
  Education guidance for schools, teachers or universities is `nonbinding_guidance` unless the document itself directs them ("must", "shall", required steps), in which case it is `administrative_guideline` (owner rule, 8 Nov 2026). Formal legal acts and curricula keep their own status.
  Bills pending in a legislature are leads, not records (owner rule, 8 Nov 2026); government consultation drafts not yet introduced to a legislature are records (`consultation_draft`).
  Draft strategies or policies not yet approved by the competent authority: primary `category` = `drafts`, with `strategy` second in `categories` (owner rule, 17 Nov 2026). The final adopted version becomes a new record under `strategy`.
- `lifecycle`: `draft` | `consultation` | `consultation_closed` (the status says the consultation has closed and no final text is recorded; still counted as a draft; optional `consultation_closes` = last day for comments as printed, which `scripts/due_consultations.py` uses to flip the lifecycle the day after) | `published` | `adopted` | `in_force` | `superseded` | `repealed`
- `summary`: 2–3 sentences specific to this document, covering what it does, who it binds or guides, and any key obligations. **No boilerplate.**
- `language`: ISO 639-1 code
- `supersedes` / `superseded_by`: instrument ids, where applicable
- `source_url`: the official page; `official_pdf_url` if a PDF exists
- `verification_level`: `reviewed_primary_metadata` once the fields above have been checked against the source

Also for the country:

- `narrative.summary`: 4–6 sentences covering the country's AI-governance approach, main instruments, lead institutions and current direction
- `narrative.lead_institutions`: names of the bodies leading AI governance
- `narrative.review_notes`: **public text**, shown to readers. In plain language, say which institutions were searched, which official sites could not be accessed, and what is pending (documents held as leads, gaps to fill later). Use 1–2 sentences. Do not include HTTP, TLS or proxy errors, tool names, run or agent vocabulary, or the names of commercial or aggregator sites. Put those technical details in `coverage_audit.technical_note` (kept in the data file for researchers; not shown on public pages).
- `coverage_audit.no_material_found_note`: **public text** too (the main text on a country page with no documents): at most 3 plain sentences on what was searched and found to be empty. Technical details go in `coverage_audit.technical_note`. `validate.py` rejects research-log wording in `current_status`, `summary`, `review_notes` and `no_material_found_note`.
- `coverage_audit.categories_with_findings` and `categories_where_no_material_was_found`: **every one of the 18 categories must be in one of these two lists**, so `categories_requiring_review` ends up empty
- `narrative.last_deep_review`: the review date. Set it last, only when everything above is done.

"Searched, nothing found" is a valid, valuable result. Record it, never leave it blank.

## 4. Verification rules

- Every fact must come from the official source document or page. If a fact is not stated there, leave it null.
- Do not infer legal effect. A strategy is not binding. A draft is not adopted until an official source says so.
- If two official sources conflict (e.g. dates), record the primary legal text's value and add a note in `current_status`.
- Never use file metadata (creation or modification dates) as a publication date.
- A re-issued cover is last_amended_date, not publication_date. When an issuer republishes a document with a new cover date or edition, `publication_date` stays the first issue and the new cover date goes in `last_amended_date`; say both in `current_status` (e.g. "First issued January 2024; current edition version 1 dated May 2025 (SDAIA-P115).").
- Effective dates computed from an instrument's own commencement clause and its official publication date are allowed, with the clause cited. Only file metadata is excluded.
- Keep instrument ids stable. When updating a record, edit it in place; never delete and re-create it.
- **Accuracy before count (owner rule, 8 Nov 2026).** A record needs its official document confirmed at a working official link. If the link is dead (404/410), redirects to a home or listing page without the document, or the site cannot be opened even from a desktop browser, and no copy is found at an official location, the record moves to `leads` with a note saying what was checked (`python3 scripts/move_to_leads.py PLAN.json`). It comes back as a record once the document is confirmed. Bot blocking alone (403/406/429 to automated checkers while the page opens in a browser) is not a reason to move a record.

## 5. Logging changes

`scripts/log_changes.py` logs radar events (added, corrected, link, removed) and infers status changes automatically. For a new record whose publication date gives at least the month (YYYY-MM or YYYY-MM-DD), it also logs the publication as a world event (published, adopted, or put to consultation; detail "Published by <issuer>."), so the document appears in Updates; a year-only date gets none, because it cannot be placed in the Updates time windows (month-only dates count as the 28th of the month). If you enter a world event for the record by hand, the automatic one is not added. Translate the new event details into Arabic with the rest of the record ("الجهة الناشرة: …", "الجهة المعتمِدة: …", "الجهة التي طرحتها للاستشارة العامة: …"). `scripts/add_publication_events.py` backfills these events for older records. When the source gives a precise date for any other **government action**, add the world event by hand in the country's `changes`:

```json
{"date": "2025-08-02", "kind": "world", "type": "applied", "jurisdiction_id": "EU",
 "instrument_id": "i-1c0d85e38d12", "title": "AI Act: GPAI obligations apply",
 "detail": "…", "source_url": "https://…", "needs_review": false}
```

The types are `published`, `revised`, `consultation`, `adopted`, `applied`, `superseded` and `repealed`. Set `needs_review: false` only after checking the event against the source.

**Partial commencement of a broad law (Faisal, 24 Nov 2026).** For an omnibus or broad law that is a record because of some AI provisions, log `applied` events only for provisions whose own text concerns AI (AI systems, models, generators, algorithmic or automated decision-making, or a technology the text defines in those terms). Do not log provisions passed alongside them that are technology-neutral, even if their political background is AI. Read the section itself before logging. Example: UK Crime and Policing Act 2026 — events for ss.72-74, 99 and 248-249; none for ss.75-76 (possession of guidance about CSA images; no AI wording). The record's summary and status describe only the AI provisions.

## 6. Review tiers and run size

Every country gets the **same standard** (§1–§5): all 18 categories closed, official sources only. Tiers only set how much work to expect, and so how many countries fit in one run. They are listed in `research/queue.json` under `tiers`.

| Tier | Who | Extra work | Per run |
|---|---|---|---|
| A | Federal or devolved countries, and the largest AI-policy producers (USA, China, India, Germany, UK, France, Japan, Korea, Singapore…) | Subnational pass (§2a) where relevant; expect 15+ instruments and a large sector-regulator layer | 1 country. The USA may take several runs (federal; then states in groups); add it to `done` only when every part is finished |
| B | Most countries | — | Up to 6 |
| C | Small states and countries with little published AI policy | — | Up to 12 |

`python3 scripts/next_batch.py` prints the next run's countries; `--plan` prints every remaining run.

**Subnational pass:** full for USA, CAN, AUS, BRA, IND, CHN (including Hong Kong SAR and Macao SAR); top 3–5 regions only for DEU, ESP, CHE, BEL, AUT, MYS, NGA, RUS; none for other countries unless a notable regional or city AI instrument appears in the national search. Such an instrument is recorded as a subnational record (example: PER Arequipa Regional Ordinance 562, kept by Faisal's decision, 21 Oct 2026); it does not start a regular subnational sweep for that country. Cap any subnational part at 30 minutes.

**Changing tiers.** If a tier C country turns out to have 6 or more national instruments, finish it, then move it to B in `queue.json` and say so in the PR. If a tier B country needs a subnational pass or clearly exceeds a run, stop after it, move it to A and list the rest of the batch as not started.

**Working in parallel.** In a run with several countries, each country may be researched by its own sub-agent. Give each one this protocol in full and its country file. The lead researcher then runs `validate.py`, opens at least two `source_url`s per country to spot-check them, and writes the PR.

## 7. Country photos

18. Photos come from Wikimedia Commons under PD, CC0, CC BY or CC BY-SA (licence and author read from the Commons file page), are credited "(cropped and resized)" and show no identifiable people, watermarks, conflict damage, military, police or protests. No politically disputed sites: no Jerusalem sites for Israel; for the State of Palestine, Jerusalem sites are allowed (owner's decision, 19 October 2026). Slots and the per-country list are in `research/photo_shotlist.md`.
