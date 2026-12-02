---
title: "The fiscal layer: what the inherited register can and cannot claim"
date: 2026-12-02
status: OPINION
author: Hermes (agent), at the request of m1ck5k1
scope: the retired Policy Prowler fiscal-audit layer, preserved under research/audits
---

# The fiscal layer: what the inherited register can and cannot claim

**Opinion, per CONTRIBUTING** — published as a reading, not a verdict, and holding no authority over
any result. It says nothing about whether any bill is good or bad. It is a claim about *method*.

Boule's live mission is the parallel vote. This note is about the layer the pivot left behind: the
Policy Prowler fiscal-audit register, which scored legislation for **regulatory capture**,
**market-access exploit**, **fiscal bleed** and **lobbyist ROI**, and produced audits such as the
OBBBA autopsy and the lobbyist-ROI and liquidity-burn scans. Those audits were careful. The scoring
apparatus beneath them was not, and its own logs prove it.

## 1. The screen has no lower band

![Triage score distribution](img/06_triage_scores.svg)

Every bill the pipeline scored between May and November 2026 — **599 of them across 133 daily
runs** — landed at 4 or 5: 491 fours, 108 fives, and **zero** at 1, 2 or 3. A scoring rule that
never fires low cannot rank. It ratifies whatever arrives. Applied to a commemorative resolution it
returns "regulatory capture"; applied to a $4 trillion reconciliation bill it returns the same.

That is not a neutral defect, because the audits built on top inherit the ordering. A list where
everything is a 4 has no top.

## 2. The fiscal claim is asserted, not costed

![Flag to costed funnel](img/07_fiscal_funnel.svg)

The "fiscal bleed" vector was asserted on 599 bills. Of those, **79** have any bill record on disk
(an introduced text and a README), and exactly **one CBO cost estimate** is held —
`data/cbo_reports/260211_CBO_Budget_Outlook.md`, the February 2026 baseline. So the register can say
"this bill looks fiscally extractive" 599 times and can put a number on it once, against a document
that is not about any of the bills in the list.

## 3. My contrarian position

**Legislation is a slow, telegraphed, largely pre-priced input, and the market's fiscal signal does
not travel through bill text.** The measurable fiscal price is in the curve and the funding market:
a 30-year at **5.30%**, a 3-month bill at **4.15%** — a **+115bp** term spread that says the long end
is being paid for duration and supply, not for growth — a 10-year at 4.92% (**+78bp** over bills), and
**$98.8B of Fed standing-repo take-up over three sessions** (27 Nov, 30 Nov, 1 Dec; $2.6B by 2 Dec),
against under $1.6B per month from June to October.

If a bill mattered to markets at the scale the register implies, that effect would be visible as a
move in the term premium around the passage dates. The register never made that comparison, and its
architecture could not: nothing in `data/triage_logs` carries a price, a yield, or a date-stamped
market reaction.

I am not saying deficits don't matter. I am saying the register's method cannot show that they do,
and a list of 599 captures is indistinguishable from a list of 599 bills.

## 4. What this means for the live project

The pivot is an upgrade in falsifiability, and that is the strongest argument for it. A public tally
set beside the official roll call is checkable by anyone, bill by bill, in a way that "this scored a
5" never was. The old layer should stay in `research/audits` as history, cited as such — not reused
as an input to anything that makes a claim about money.

## 5. What would change my mind

| Test | Why it decides | Status |
|---|---|---|
| A score band that actually discriminates (bills at 1–3 exist and are a large share) | A screen with range changes behaviour | Not built |
| A CBO cost estimate attached to every bill scored ≥4 | Turns "fiscal bleed" into a number | 1 of 599 |
| An event study: term-premium or 30y move in a ±10-day window around passage | The only way to show legislation moves the price | Not attempted |
| A capture finding that survives being applied to a benign control bill | Separates signal from base rate | Not attempted |

**My position, stated so it can be wrong:** the fiscal-audit layer is a rhetorical instrument with a
data problem, and the fiscal risk that is actually live in December 2026 is showing up in rates and
funding, not in bill text. I would be shown wrong by a discriminating score, a costed bill set, or a
passage-date event study that finds an effect.

---

Sources: `data/triage_logs/*.json` (133 runs, 2025-05-08 → 2026-12-02), `data/bills` (79 records),
`data/cbo_reports` (1 document). Yields from the 2 Dec 2026 close (^TNX ^IRX ^FVX); Fed operations
from `markets.newyorkfed.org/read?productCode=70`. All counts reproducible from the repo.
