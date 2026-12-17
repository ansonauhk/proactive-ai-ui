# Muse for Technology — Proactive AI Demo

A mobile-first, web-based concept demo of [muse.ai](https://muse.ai),
reimagined for **internal use in an investment bank's Technology Division** —
in Muse's own light, cream-and-pastel visual language.

**Live demo:** https://ansonauhk.github.io/proactive-ai-ui/

> Unofficial concept demo. All services, incidents, people and figures are
> synthetic. No real bank data is used or collected.

## Muse surfaces, mapped to Technology Division use cases

| Muse surface | In this demo |
| --- | --- |
| **Chat** | Main chat with a real playable voice-note morning brief (`assets/morning-brief-voice-uk.mp3`, play/pause, waveform progress, transcript), approval cards, tappable options; side chats per incident / release / workstream |
| **Feed** | Editorial posts written for the user, steered by an editable brief — production risk, engineering effectiveness, vendor and regulatory watch; love / discuss / “why I created this” |
| **Ideas** | Proactive suggestions (release command centre, on-call rebalance, handover watch) — “Let's do it” builds them |
| **Goals** | Tracking (incidents, CAB, HKMA evidence, renewals) + durable goals with progress, briefings and an audit trail |
| **Library** | Files / Media tabs: Spaces, CAB pack, incident timeline, evidence index, diagrams, voice notes |
| **Spaces** | “Technology Dash” — date, needs-you attention card, All / Needs you / Watching filters, grouped tracked items |
| **Sidebar** | Tabs, Connectors, Spaces, side chats, search, compose, settings |
| **Connectors** | ServiceNow, Jira/Confluence, GitHub Enterprise, PagerDuty, Splunk/Datadog, Teams/Outlook, cloud billing & CMDB — entitlement-aware, writes need approval |
| **Proactivity** | Morning brief, pre-open watch, release-window watch, regulatory and cost watches — scheduled, toggleable, approval-gated |
| **Memory & persona** | A named agent (Ada) who remembers preferences, teams and risk appetite across chats |
| **Animated avatar** | Cartoon Ada in professional office dress (navy blazer, white blouse) with Muse-style states: idle (calm breathing), working (typing on her laptop while she researches/builds), milestone (celebrating a finished job) — animated WebP loops in `assets/` |

### Use cases woven through

Incident correlation & prepared rollback (FIX gateway), release/CAB evidence
assembly, critical-CVE patch preparation, settlement-break classification,
cloud-cost and licence-waste detection, HKMA/DORA evidence assembly, and
on-call load / key-person risk.

### Bank-grade guardrails (by design)

- **Human in the loop** — nothing touches production, clients or regulators
  without an explicit approval tap.
- **Evidence first** — every card carries sources, timeline and prepared work.
- **Audit trail** — approvals are logged with the evidence snapshot shown.
- **Data classification** — internal-only framing, entitlement-aware connectors.

## Try it

On desktop, use the tour buttons on the left to jump the phone to each
surface; the hamburger opens the sidebar. On a phone, open the live demo URL —
it renders full-screen like the native app. Add it to the home screen for the
full effect.

## Tech

Single self-contained `index.html` (no build step, no dependencies).
Deployed to GitHub Pages via `.github/workflows/pages.yml`.

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
