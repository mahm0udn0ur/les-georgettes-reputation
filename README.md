# Les Georgettes · E-reputation before and after the takeover

Customer review analysis for **Les Georgettes**, a Paris jewellery brand known for interchangeable leather pieces, built during EDC Paris Business School's *AI Compliance Frontier Mission* (company project week, Dec 2026). Prepared for the brand's Marketing & Digital Director.

**Question:** what do customers say about the brand before and after its takeover on 1 October 2024, where does it match the new team's intended identity, and how should the brand communicate?

▶ **[Open the interactive dashboard](https://mahm0udn0ur.github.io/les-georgettes-reputation/)**

> Published with the brand's permission. The dashboard holds aggregated counts only: no review text, no customer names or IDs. Raw company exports are not included.

## Key findings

| Finding | Evidence tier |
|---|---|
| Customers buy the look: design words appear in 79.0% of positive reviews after the takeover, personalisation in 6.6%, French design & making in 0.8% | Report |
| Negative ratings in the last two Christmas peaks (15.2%, 12.2%) were 2–3× the pre-takeover level (5.1%) | Report |
| Negative reviews with a public reply in the export fell from 87.7% to 14.0% | Verify first |
| Packaging mentioned in 18.6% of negative reviews after the takeover, vs 4.5% before | Verify first |

Data: 13,146 approved Bazaarvoice reviews, 25 Nov 2023 – 25 Nov 2026. All comparisons are before/after the takeover (1 Oct 2024); no claim is made about the rebranding's effect.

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

## Repository

```
index.html                 interactive dashboard (single file, also live on GitHub Pages)
```

## Credits

Mahmoud NOUR · Myriam BELLAHCENE · Charlemagne PARE · Carla MERY SOBEUNE · EDC Paris Business School, BACH3 Data Analytics & AI.

*Student analysis prepared for Les Georgettes; not a Les Georgettes publication.*
