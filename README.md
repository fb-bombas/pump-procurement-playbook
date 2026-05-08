# Industrial Pump Procurement Playbook

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC--BY--4.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)

How to specify, source, evaluate, and accept industrial pumps without
getting burned. Written by engineers at [FB Bombas](https://www.fbbombas.com.br)
who sit on both sides of the table — we sell pumps, and we have bought
plenty over 80 years.

CC BY 4.0 — copy this, paste it into your procurement SOP, change the
parts you disagree with.

---

## Why this playbook

Industrial pumps are bought once and operated for 15-30 years. The lowest
bid almost never wins on lifecycle cost. The cheapest pumps fail at FAT,
fail at site acceptance, fail in the first year, and end up replaced at 2-3×
the original CAPEX in unplanned outage.

Yet most procurement teams evaluate pump bids the way they evaluate
commodity steel: lowest price wins, technical scoring is a tiebreaker.
This is the inverse of what works.

This playbook is a counter-procedure. It treats the pump as the long-life
capital asset it is, and structures the buy-decision around lifecycle,
not CAPEX.

---

## How to use

The playbook is six sections. Walk them in order for a new project, or
jump to a section to retrofit an existing process:

1. [Specifying — what to put in the RFQ](./playbook/01-specifying.md)
2. [Vendor short-listing — who to even ask for a bid](./playbook/02-shortlisting.md)
3. [Bid evaluation — TCO framework and scoring matrix](./playbook/03-bid-evaluation.md)
4. [Contract terms — clauses that protect the buyer](./playbook/04-contract-terms.md)
5. [Factory acceptance — FAT witness rights](./playbook/05-factory-acceptance.md)
6. [Site acceptance and warranty — the next 12 months](./playbook/06-site-acceptance.md)

Plus ready-to-edit templates:

- [`templates/rfq-skeleton.md`](./templates/rfq-skeleton.md) — RFQ structure with required-fields checklist
- [`templates/evaluation-matrix.md`](./templates/evaluation-matrix.md) — Weighted scoring matrix template
- [`templates/tco-worksheet.md`](./templates/tco-worksheet.md) — 15-year TCO worksheet
- [`templates/contract-clauses.md`](./templates/contract-clauses.md) — Buyer-protective clause library

---

## The four numbers that decide the buy

If you only read one section: most pump procurement decisions come down to
four numbers, and the buy is wrong if any one of them is wrong.

| Number | Why it dominates | Section |
|--------|------------------|---------|
| **Lifecycle energy cost** | A 75% efficient pump running 8.000 h/yr at 50 kW costs ~R$ 2 million in electricity over 15 years. A 5-percentage-point efficiency difference is a R$ 130.000 swing — bigger than typical CAPEX delta. | [§3](./playbook/03-bid-evaluation.md) |
| **Spare-parts lead time** | A critical-service pump with 16-week parts lead time means 16 weeks of unplanned outage if a bearing fails. Local manufacturer spare-part availability (4-8 weeks) is a multimillion-real annual hedge. | [§2](./playbook/02-shortlisting.md), [§3](./playbook/03-bid-evaluation.md) |
| **HI 14.6 grade** | Acceptance grade 1U vs 1B vs 2B is the difference between ±5% and ±10% flow tolerance — for energy budgeting, that's directly proportional to lifecycle cost. Grade 1U is non-negotiable for API 610 / fire-pump duty. | [§1](./playbook/01-specifying.md), [§5](./playbook/05-factory-acceptance.md) |
| **NPSH margin at duty** | NPSHa - NPSHr < 1 m means cavitation risk under any process upset. Vendors quote NPSHr at rated flow — buyers must check at 110-150% flow because that is where pumps actually run during demand spikes. | [§1](./playbook/01-specifying.md) |

Get these four right and the rest of the procurement process is hygiene.
Get any of them wrong and the rest does not save you.

---

## Brazilian and Latin American context

This playbook is written for industrial pump procurement anywhere, but
where Brazilian or Latin American context matters substantially —
INMETRO certification chains, BNDES financing, Bombeiros acceptance,
import-duty math — those sections are flagged.

For LATAM-specific country-by-country procurement detail (Mexico,
Argentina, Chile, Colombia, Peru), see
[fb-bombas/latam-pump-buyers-guide](https://github.com/fb-bombas/latam-pump-buyers-guide).

---

## About FB Bombas

[FB Bombas](https://www.fbbombas.com.br) is a Brazilian industrial pump
manufacturer in Cabreúva, São Paulo. Continuous operation since 1944.

Where this playbook references our own catalog as a concrete example, it
is because the model class is useful for grounding a discussion — never
as a sales pitch. The procurement methodology applies to any
manufacturer's equipment.

- [FBCN — centrifugal](https://www.fbbombas.com.br/produtos/serie-fbcn)
- [FBE — external gear](https://www.fbbombas.com.br/produtos/serie-fbe)
- [FBEI — internal gear](https://www.fbbombas.com.br/produtos/serie-fbei)
- [FBOT — thermal oil](https://www.fbbombas.com.br/produtos/serie-fbot)
- [FBFS — fire fighting](https://www.fbbombas.com.br/produtos/sistemas-incendio)
- comercial@fbbombas.com.br · +55 11 4898-9200

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copy, adapt,
and redistribute with attribution to **FB Bombas**.


---

## More from the FB Bombas open knowledge base

All knowledge-base sites are hosted on GitHub Pages and licensed under
CC BY 4.0 (or CC BY-ND 4.0 for the manuals mirror).

- [`pump-engineering-handbook`](https://fb-bombas.github.io/pump-engineering-handbook/) — Open knowledge base on industrial pumping fundamentals — centrifugal, gear, thermal-oil, fire-fighting
- [`nfpa20-fire-pump-checklist`](https://fb-bombas.github.io/nfpa20-fire-pump-checklist/) — 47-item NFPA-20 / NBR-16704 fire-pump compliance checklist
- [`pump-glossary-multilang`](https://fb-bombas.github.io/pump-glossary-multilang/) — Trilingual pump glossary — PT / EN / ES with gotchas and standard references
- [`latam-pump-buyers-guide`](https://fb-bombas.github.io/latam-pump-buyers-guide/) — Country-by-country LATAM procurement guide — Brazil, Mexico, Argentina, Chile, Colombia, Peru
- [`fb-bombas-technical-manuals`](https://fb-bombas.github.io/fb-bombas-technical-manuals/) — Official FB Bombas technical manuals (PDF) — FBCN, FBE, FBEI, FBOT

Canonical FB Bombas: [www.fbbombas.com.br](https://www.fbbombas.com.br) · [Manuais técnicos](https://www.fbbombas.com.br/manuais-tecnicos)
