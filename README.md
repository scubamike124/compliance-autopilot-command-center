# Compliance Autopilot Command Center

Premium SaaS / orchestration surface for **Compliance Autopilot**.

**FIND IT. FIX IT. PROVE IT. KEEP IT FIXED.**

This repository documents the Command Center. It **consumes** the Compliance Autopilot API and existing Amber APIs — it does **not** copy API source code.

## Production

- UI: https://hq.amberoneai.com/dashboard/compliance-autopilot
- Health API: `GET /api/v1/compliance-autopilot/health`
- Resolve: `POST /api/v1/compliance-autopilot/resolve`
- Replay: `GET /api/v1/compliance-autopilot/replay/{findingId}`
- Pricing: https://hq.amberoneai.com/pricing
- Free X-Ray funnel: https://hq.amberoneai.com/compliance-xray

## Connected systems (reuse, do not rebuild)

| System | Integration |
|--------|-------------|
| Compliance Autopilot API | Six modules + twin / evidence / remediation |
| Cybersecurity | Existing Security Control Center rollup |
| DPP Autopilot | Existing `/api/v1/dpp/*` |
| Amber Autonomous | Existing `/api/v1/autonomous/jobs` |

## Customer experience

- LIVE COMPLIANCE HEALTH (critical findings never hidden in averages)
- RESOLVE EVERYTHING POSSIBLE (GREEN auto; YELLOW approval; RED escalate)
- Compliance Replay — prove the fix
- ROI estimates with methodology labels
- Free X-Ray → package recommendation → Stripe → connect systems

## Legal

Health scores are not formal legal compliance determinations or government certifications.
