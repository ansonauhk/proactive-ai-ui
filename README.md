# Muse for Technology — Proactive AI Demo

A mobile-first, web-based concept demo of [muse.ai](https://muse.ai)-style
proactive AI, reimagined for **internal use in an investment bank's Technology
Division**.

**Live demo:** https://ansonauhk.github.io/proactive-ai-ui/

> Unofficial concept demo. All services, incidents, people and figures are
> synthetic. No real bank data is used or collected.

## The idea

Instead of another chatbot that waits to be asked, the assistant watches
production, change, risk and cost signals continuously, prepares the work,
and surfaces only the decisions that need a human — each with its evidence
attached.

### Use cases in the demo

| Area | Proactive behaviour |
| --- | --- |
| Incident management | Correlates a latency spike to a config change, shifts traffic, prepares rollback + comms, asks for one approval |
| Change & release | Assembles the CAB pack, finds the one change missing rollback evidence, drafts conditional approval |
| Cyber / vulnerability | Matches a critical CVE against the SBOM, drafts patch PRs, sequences by exposure |
| Operations | Classifies overnight settlement breaks, assigns the one genuine break with context |
| Cost | Finds idle non-prod cloud capacity and unused market-data licences before renewal |
| Regulatory / audit | Maps an HKMA evidence request to existing control evidence, chases gap owners |
| People | Detects on-call load concentration and noisy alerts before burnout / key-person risk |

### Bank-grade guardrails (by design)

- **Human in the loop** — nothing touches production, clients or regulators
  without an explicit approval tap.
- **Evidence first** — every card carries sources, timeline and confidence.
- **Audit trail** — approvals are logged with the evidence snapshot shown.
- **Data classification** — internal-only framing, entitlement-aware by design.

## Try it

- **Scenario switcher** (desktop, left panel): Morning brief · Live incident ·
  Release day · Audit week — the phone feed re-prioritises live.
- **Today** — proactive feed with filters; tap any card for timeline + evidence.
- **Chat** — ask about the incident, release, savings or audit pack.
- **Ops** — production health at a glance.
- **Approvals** — make decisions; watch the audit trail build.

On a phone, open the live demo URL — it renders full-screen like a native app.
Add it to the home screen for the full effect.

## Tech

Single self-contained `index.html` (no build step, no dependencies).
Deployed to GitHub Pages via `.github/workflows/pages.yml`.

```bash
# run locally
python3 -m http.server 8000
# then open http://localhost:8000
```
