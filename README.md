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

# Boule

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

## License

MIT — see [LICENSE](LICENSE).
