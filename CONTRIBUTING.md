# Contributing

Thanks for your interest in Boule.

## Ground rules

- **The AI observes; it does not decide.** Anomaly detection is published as *opinion*, never
  as a verdict or as authority over a result.
- **Neutral on policy.** No prior that any bill is good or bad.
- **Zero-trust on data.** Every bill, stage, and vote count carries a source.

## Development

1. Copy the example environment and fill in the keys:
   ```bash
   cp .env.example .env
   pip install anthropic requests pyaml
   ```
2. Run the gates before you push — they are the correctness floor:
   ```bash
   python3 engine/gate_s3.py
   python3 engine/gate_s5.py
   python3 engine/gate_s5_http.py
   python3 engine/gate_s6.py
   ```
   CI runs the same four on every push and pull request
   (`.github/workflows/gates.yml`).

## Pull requests

- Keep the change small and single-purpose.
- If you change something a gate asserts, update the gate.
- No secrets in code or history — configuration goes in `.env` (gitignored).

## Style

Server-rendered, no framework, minimal JavaScript (a service worker and nothing else). The
design system lives in `web/static/boule.css`; the rationale is in `DESIGN.md`.
