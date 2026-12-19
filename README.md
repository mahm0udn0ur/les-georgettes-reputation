# Les Georgettes · E-reputation before and after the takeover

Customer review analysis for **Les Georgettes**, a Paris jewellery brand known for interchangeable leather pieces, built during EDC Paris Business School's *AI Compliance Frontier Mission* (company project week, Dec 2026). Prepared for the brand's Marketing & Digital Director.

**Question:** what do customers say about the brand before and after its takeover on 1 October 2024, where does it match the new team's intended identity, and how should the brand communicate?

> **Data and deliverables are confidential.** The analysis used the brand's own exports, which cannot be published. This repository describes the approach only. The report and dashboard can be shown on request, with the brand's permission.

## Approach

| Step | What we did |
|---|---|
| 1 · Collect | Company exports only (product reviews, returns, CRM surveys, competitor price sheet). No scraping |
| 2 · Verify | Rebuilt a broken review export, kept approved reviews only, added automatic checks on every total |
| 3 · Protect | Removed names, handles, e-mails, phones and order numbers; hashed IDs; dashboard holds aggregates only |
| 4 · Label | Team codebook (sentiment, 9 themes, identity), transparent keyword baseline, 40-review human check planned |
| 5 · Diagnose | Before/after comparisons in matched calendar months, with a coverage rule (≥ 100 reviews per period to compare) and three evidence tiers: *Report*, *Verify first*, *Don't report* |

## What we delivered

- A **report** with five graded findings: seasonal negative-review peaks, reply rate to unhappy customers, perceived vs intended brand identity, complaint themes, price positioning.
- An **interactive dashboard** (single HTML file): date filters, period comparisons with fairness warnings, a daily alert when negative reviews pass a threshold over 28 days.
- A **prioritised action plan** with owners, costs and KPIs, plus a daily monitoring routine.
- A **compliance assessment**: GDPR, collection rules, AI tools, EU AI Act, consumer law, bias checks, top-3 risks.

## Skills shown

Data cleaning and validation · before/after analysis with sample-size rules · text analysis with keyword baselines · dashboard design · GDPR and AI Act compliance · turning findings into a costed action plan.

## Credits

Mahmoud NOUR · Myriam BELLAHCENE · Charlemagne PARE · Carla MERY SOBEUNE · EDC Paris Business School, BACH3 Data Analytics & AI.

*Student analysis prepared for Les Georgettes; not a Les Georgettes publication.*
