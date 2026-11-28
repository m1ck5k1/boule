# Security Policy

Boule is a public voting instrument. The integrity of the tally, and of the published
record, is the whole product — so security reports are taken seriously.

## Reporting a vulnerability

Please report privately through GitHub: **Security → Report a vulnerability**
(<https://github.com/m1ck5k1/boule/security/advisories/new>). Do not open a public issue for a
security matter.

Include what you found, how to reproduce it, and the impact you believe it has. We aim to
acknowledge within a few days.

## In scope

- **Ballot integrity** — double-voting, tally manipulation, or any way to forge or replay a
  reading.
- **The published ledger** — any way a published figure can disagree with the stored record.
- **The ingestion pipeline** — injection or poisoning of bill data.

## Out of scope

The identity model is deliberately lightweight — a per-device key that deters casual
double-voting rather than a cryptographic guarantee. It is documented as such in `DATA.md`,
and "it is only a deterrent" is not, by itself, a vulnerability report.
