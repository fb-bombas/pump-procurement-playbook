# 2. Vendor short-listing — who to even ask for a bid

The RFQ is going to receive whatever bids arrive. Decide upfront who
qualifies to bid — not by pure pricing power, but by whether their
delivery model can survive the actual lifecycle of the pump.

## 2.1 Filter 1 — relevant model class

Skip vendors whose nearest model class is more than ±20% from the duty
point in flow or head. They can quote anyway, but they will be
oversizing or undersizing, and the operating point will sit far from
their BEP.

In practice for water-like duty in Brazil, the active vendor pool for
typical industrial sizes (10-1.000 m³/h) includes roughly:

- Local manufacturers with continuous Brazilian production: KSB Brasil,
  Imbil, FB Bombas, Dancor (smaller end), among others.
- International majors with Brazilian assembly or service: Sulzer,
  Grundfos, Flowserve, Xylem.
- Specialty importers: Netzsch (PD), Wilden (diaphragm), Mouvex.
- Distributor-resold OEMs without local engineering presence — usually
  the right pick only when service is not critical.

For fire pumps under NBR 16704: the manufacturer must hold a UL listing
or FM approval AND have INMETRO-recognized acceptance documentation.
This narrows the pool considerably. (See
[`fb-bombas/nfpa20-fire-pump-checklist`](https://github.com/fb-bombas/nfpa20-fire-pump-checklist).)

## 2.2 Filter 2 — local spare-parts ecosystem

For any critical-service pump, the spare-parts question is binary:

- **Local stock with 4-8 week replenishment** — acceptable
- **Import-only with 16+ week lead time** — only acceptable for
  non-critical service or when a redundant pump is installed

To validate a vendor's spare-parts claim, ask three questions:

1. "What is the typical replenishment lead time for an impeller of model X?"
2. "Do you stock that impeller in Brazil today?"
3. "Can I see the inventory ledger entry, or the supplier purchase order?"

A vendor who answers (1) but stalls on (2) or (3) is selling a marketing
story, not a service capability.

## 2.3 Filter 3 — references at scale

Ask for **three references** at similar duty in similar industry, with:

- Equipment delivered in the last 5 years
- Reference contact authorized to discuss
- Permission to call without sales-rep present

Most vendors hand over reference lists. Few are willing to let buyers
call without a sales handler in the loop. Insist on direct reference
calls — what you learn in 15 minutes from a real operator is worth more
than 50 pages of glossy brochures.

Specific questions to ask references:

- "What was the as-tested performance versus spec — within tolerance, or
  did vendor demand re-test?"
- "How many pump replacements / major rebuilds in the first 5 years?"
- "Was the documentation package complete on first delivery, or did you
  need to chase missing items?"
- "How responsive is the vendor when you have a warranty claim?"
- "If you were doing this purchase again, would you pick the same vendor?"

## 2.4 Filter 4 — financial and continuity stability

A 15-year asset life means the vendor must outlive the pump, or the buyer
risks orphaned equipment without spare-parts support.

Indicators of vendor longevity:

| Signal | Strength |
|--------|----------|
| Continuous operation > 30 years under same ownership | Strong |
| Public financials available (listed company or registered with regulators) | Strong |
| In-house engineering and manufacturing (vs trading-house resellers) | Strong |
| ISO 9001-style audit trail (process maturity, not product standard) | Moderate |
| New-entrant disruptor with VC funding | Weak — high upside, high orphan risk |
| Sole-distributorship of foreign brand without owned facility | Weak — exits market easily |

For Brazilian buyers, **CRCC Petrobras registration** is a meaningful
financial-and-quality signal: the registry process audits both technical
capability and financial-statement reliability. A vendor on CRCC has been
through that process.

## 2.5 Putting the short-list together

Aim for **3-5 bidders** in the final RFQ distribution:

- Too few (1-2) — no real competition, vendors set the price
- Too many (8+) — bidders sense low win probability, submit hedged bids
- 3-5 — sweet spot; bidders compete seriously, evaluation team can give
  each bid the analysis it deserves

Within the 3-5, mix:

- 1-2 local-presence manufacturers (cost and lead-time advantage)
- 1-2 international manufacturers with local engineering/service (depth and global references)
- 1 wildcard if the project has unusual specs (sealless, high-temperature, sanitary, etc.)

## 2.6 Documenting the short-list rationale

Whatever short-list logic you use, document it. In Brazilian
public-sector procurement, this is mandatory under Lei 14.133/2021. In
private-sector procurement, it is best practice for audit-defensibility:
if the procurement is later challenged (compliance, fraud, internal
audit), the rationale for the bidder pool is the first document that gets
requested.

A one-paragraph "Short-list rationale" memo in the procurement file is
the right artifact.

---

Next section: [Bid evaluation — TCO framework and scoring matrix](./03-bid-evaluation.md).
