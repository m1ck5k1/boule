> **In memory of Nelson Mandela (1918 – 2013).**
>
> Prisoner. President. Conscience of a people.
>
> He showed that a people armed with the vote — and the will to use it — can bend a country toward justice.
>
> *"For to be free is not merely to cast off one's chains, but to live in a way that respects and enhances the freedom of others."*
>
> — Nelson Mandela, *Long Walk to Freedom*

---

# Boule Schit: Detector

> **Boule** /ˈbuːli/ — n. the council that prepared the motions. **Schit** /ˈʃɪt/ — n. what
> became of them. **Detector** /dɪˈtɛktə/ — n. one that detects; chiefly, what was never
> hidden.

> *A general-public, real-time proxy voting machine for legislation.*
> *Every bill, voted in tandem with the real congressional process.*

---

## What This Is

**Boule** (βουλή — the Athenian council that prepared motions for the assembly to vote on)
is a **parallel legislature**. It mirrors the stages of the real US legislative process —
introduction, committee, floor, passage — using the Congress.gov APIs as the source of
truth, and opens each bill to a **public vote that runs in real time alongside the official
one**.

The point is the gap. Shown side by side, the public tally and the official tally make the
division between **voters and elected officials** visible, bill by bill.

**The AI observes; it does not decide.** The agent layer flags anomalies — coordinated or
duplicate votes, IP-level clustering, timing patterns — and publishes its reading as
*opinion* beside the raw tally. It holds no authority over the result.

---

## Status — pivot in progress

Boule was **renamed from The Policy Prowler**, a forensic fiscal-journalism pipeline. The
project has **moved from a financial-analysis model to a general-public real-time proxy
voting machine**.

- **Carried forward:** the *ingestion substrate* — the Congress.gov bill monitor and triage
  pipeline that tells the system which bills exist and where they sit in the process.
- **Retired:** the financial-audit framing. The former audits and dispatches are preserved
  under `research/audits/` and `articles/published/` as historical work. The agent's
  methodological counter-read of that layer — that its screen scored 599 of 599 bills at 4 or 5 and
  costed one of them — is at `research/viewpoints/261202_fiscal_layer_opinion.md`, published as
  opinion.
- **Built:** the voting layer — the ballot box (S3), device-scoped identity (S5), and the
  installable PWA (S6). What remains toward a public launch is the published ledger (S7) and
  finishing the deploy (S8); see `ROADMAP.md`.

---

## The Process It Mirrors

Stage state is read from the Congress.gov **actions feed**
(`/bill/{congress}/{type}/{number}/actions`) — the one endpoint that carries stage history
*and* roll-call links together.

| Stage | Source |
|---|---|
| Introduced / referred | actions feed |
| Committee milestones | actions feed (`sourceSystem`, action text) |
| Floor / passage | actions feed `recordedVotes` → House (JSON) / Senate (XML) |
| Enacted | actions feed |

House roll calls are ingested as JSON; Senate roll calls are parsed from the linked
`senate.gov` XML. Two pipelines, one canonical stage machine.

> **Design note (from the Congress.gov API assessment):** the stage machine is keyed on
> **action type + `sourceSystem.code` + text matching**, not on `actionCode` — the code list
> is authoritative only for Library-of-Congress actions (`sourceSystem` 9), House codes have
> no published list, and Senate actions carry no `actionCode` at all. The Congress.gov API
> also has **no CBO cost-estimate endpoint**; any fiscal data must be sourced externally
> from `cbo.gov`.

---

## Repository Layout

```
data/
  bills/          — Raw bill text, amendments, diffs
  cbo_reports/    — CBO reports (external fiscal data)
  archive/        — Superseded or historical data
  triage_logs/    — Daily bill-monitor triage output

research/
  audits/         — Historical forensic breakdowns (Policy Prowler era)

articles/
  published/      — Historical noir dispatches (Policy Prowler era)

templates/        — Scaffolding
tools/            — Ingestion, triage, formatting, and sync pipeline scripts
```

---

## Pipeline (carried forward)

| Script | Purpose |
|---|---|
| `tools/poll_bills.py` | Poll Congress.gov for new bills; Claude Haiku triage for relevance |
| `tools/ingest_bill.sh` | Download and stage bill text from congress.gov |
| `tools/diff_bills.sh` | Diff two bill versions to surface delta |
| `tools/format_table.py` | Render LaTeX budget-comparison tables (3-decimal, Substack-compatible) |
| `tools/sync_audit.py` | Sync audit YAML front-matter to Airtable institutional memory |
| `tools/publish.py` | Finalize and stamp a dispatch for `articles/published/` |

### Automated Bill Monitor

`tools/poll_bills.py` runs on a daily schedule, pulling recently updated legislation from
the Congress.gov API, applying keyword pre-filters, then scoring survivors with Claude Haiku.
High-scoring bills are auto-staged for review.

```bash
python3 tools/poll_bills.py [--dry-run] [--hours N] [--min-score N]
```

Output is a JSON list of scored bills, ready to feed into the next stage.

---

## Setup

```bash
cp .env.example .env
# Fill in the keys:
#   CONGRESS_API_KEY   — free at api.congress.gov/sign-up
#   ANTHROPIC_API_KEY  — Anthropic console
#   AIRTABLE_PAT       — Airtable personal access token (data.records:write scope)

pip install anthropic requests pyaml
```

> `AIRTABLE_PAT` is the canonical Airtable variable (matching the GitHub
> Actions secret). `AIRTABLE_API_KEY` is accepted as a backward-compatible fallback.

---

## Citation Protocol

Every published fact requires a source. Canonical sources:

- **Bill text:** congress.gov
- **CBO data:** cbo.gov
- **House votes:** clerk.house.gov
- **Senate votes:** senate.gov/legislative/votes_new.htm
- **Treasury data:** fiscaldata.treasury.gov

Historical audit records are registered in [`RESEARCH_INDEX.md`](RESEARCH_INDEX.md).

---

## File Naming

`YYMMDD_Short_Title.md` — e.g., `260222_Lobbyist_ROI_Audit.md`

Audit IDs: `AUD-YYMMDD-SUBJECT` (embedded in each audit's YAML front-matter)

---

## Moments

Dated markers for decisions worth remembering — usually ones where the obvious move was
declined on purpose, so a future reader sees the reasoning and not only the result.

---

### 2026-11-18 — the definition was offered the masthead, and declined

The masthead read:

> **Boule** /ˈbuːli/
> A second tally that runs beside the real one, so the gap becomes visible.
> *Boule Schit* /ˌbuːl ˈʃɪt/ — (n.) 1. a council that prepared the motions; 2. what became of them.

The proposal was to promote the dictionary entry — the deadpan definition — into the wordmark
and the tagline, retiring `Boule /ˈbuːli/` and the plain-English line:

> **Boule Schit** /ˌbuːl ˈʃɪt/
> (n.) 1. a council that prepared the motions; 2. what became of them.

It was written, built, deployed — and then declined, because it overruled `DESIGN.md` §1 in
three places at once: the wordmark stays `boule`; in the product the joke is *a footnote*; and
it is *never set apart*. That rule had been written deliberately, and the amplified register is
the one reserved for posters, QR cards and social — not the product.

**Reverted.** The wordmark is `boule`, the definition is the quietest line in the masthead, and
the joke remains a footnote in the product.

*What the decision turned on:* not that the definition reads badly — as a definition of this
project it reads rather well — but that the product's register is **legible first**, and a name
is not the place to make the argument. The argument is the gap.

---

### 2026-12-09 — the definition was promoted to the masthead, at the owner's instruction

The 2026-11-18 decision above is reversed deliberately, not quietly — and so is the
2026-11-28 decision that retired the joke from the product entirely, which is why the served
pages carry it again. The wordmark becomes

> **Boule Schit: Detector**
> *Boule* /ˈbuːli/ — n. the council that prepared the motions. *Schit* /ˈʃɪt/ — n. what
> became of them. *Detector* /dɪˈtɛktə/ — n. one that detects; chiefly, what was never hidden.

Line 1 is the name, written exactly so: three words, one colon. Line 2 is the definition,
directly beneath, one clause per word.

**What changed in the rule.** `DESIGN.md` §1 previously held that the definition was *never
explained, never coloured, never set apart* — a footnote in the product, a banner on the
poster, never both. That rule governed a project named `boule`. This project is now named
`Boule Schit: Detector`, so the definition is not a wink beside the name; it *is* the name's
second line.

**What did not change, and why the joke still keeps a straight face.** The definition is set
in the ordinary body-small type, in the body colour, with no italics, no colour, no rule above
it, and the page never acknowledges it. The parody is carried by the wording — *chiefly, what
was never hidden* — and never by the styling. A joke that is styled is a novelty; this one is
set as a dictionary entry and left alone.

**What did not change at all.** Repo, URL, package and module names stay `boule`. The tagline
stays *"A second tally that runs beside the real one, so the gap becomes visible."* The long
name is what the project is called; `boule` is what it is registered and imported as.

**Scope of the rename, for a future reader.** Applied to the served product
(`web/render.py` masthead and footer), the PWA manifest, the privacy policy lede, and the
document headers of `README.md`, `VISION.md` and `DESIGN.md`. The mockups under `design/`
retain the pre-rename wordmark deliberately — they are the design record of what was built
on 2026-11-18, not live artefacts.

*What the reversal turned on:* the owner's judgement that the project has evolved past a name
whose joke had to be hidden. The 2026-11-18 reasoning — legible first, the argument is the
gap — is not refuted by this; it is outweighed.

---

## License

MIT — see [LICENSE](LICENSE).
