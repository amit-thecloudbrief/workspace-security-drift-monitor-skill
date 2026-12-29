# Google Workspace Security Posture & Drift Monitor (Open-Source Agent Skill)

**Automate CIS Google Workspace Benchmark security posture and configuration drift monitoring against a customizable `security-baseline.yaml`** in **Antigravity** or **Gemini Enterprise**. This 100% read-only open-source Agent Skill maps to **SOC 2 Type II (CC6.1, CC6.2, CC6.6, CC6.7, CC7.1, CC7.2)** and **ISO 27001 Annex A (A.8, A.9, A.12.4)**, detects Super Admin sprawl, 2SV gaps, risky Admin Console policy changes, email authentication (SPF/DKIM/DMARC/MTA-STS) regressions, and upcoming default-on Google Workspace features, and writes audit evidence snapshots to a Google Sheet.

Works with **Antigravity**, **Gemini Enterprise**, **Claude Code**, **Codex**, and **Gemini CLI**.

Web guide and full setup reference: [thecloudbrief.com/skills/workspace-security-drift-monitor](https://thecloudbrief.com/skills/workspace-security-drift-monitor)

---

## Why Security Posture Drift Happens in Google Workspace

Most teams harden Google Workspace once before a SOC 2 or ISO 27001 audit. Six months later, an admin temporarily relaxes external Drive sharing for a partner project, exempts a new OU from 2-Step Verification, grants an extra Super Admin seat, or misses a Google Workspace feature turning on by default.

Instead of manual quarterly screenshots, this skill lets you codify your exact security expectations in one **plain, easily tweakable `security-baseline.yaml`**, run a read-only scheduled check, and get alerted only when something drifts.

---

## What This Skill Monitors (100% Read-Only, Zero DWD)

| Security Control | Source / Tool | Drift Caught |
| :--- | :--- | :--- |
| Super Admin count & allowlist | Admin SDK Directory API (`users.list`) | Unexpected new Super Admins or count above `max_super_admins` |
| 2-Step Verification (2SV) coverage | Directory API (`isEnrolledIn2Sv`, `isEnforcedIn2Sv`) | Admins or staff dropping below `min_enrollment_pct` |
| Dormant active accounts | Directory API (`lastLoginTime`) | Active accounts untouched for `max_inactive_days` |
| Admin Console policy changes | Admin SDK Reports API (`applicationName=admin`) | Loosened Drive sharing, OAuth API control edits, 2SV changes, new DWD grants |
| Email authentication (SPF, DKIM, DMARC, MTA-STS) | The Cloud Brief public MCP (`check_email_auth`) | Broken SPF (>10 lookups), missing DKIM, DMARC downgraded below baseline |
| Upcoming default-on Workspace changes | The Cloud Brief public MCP (`get_changes_on_by_default`) | New Google features turning on automatically for your edition |
| Expiring security exceptions | `security-baseline.yaml` (`exceptions`) | Temporary waivers past their `expires_on` date |
| SOC 2 / ISO 27001 evidence snapshots | Google Sheets MCP (`Security Drift Log`) | Timestamped pass/drift history ready for auditors |

---

## Easily Tweakable `security-baseline.yaml`

Copy [templates/security-baseline.example.yaml](templates/security-baseline.example.yaml) to `security-baseline.yaml` and adjust any threshold in seconds:

```yaml
version: 1
profile: "soc2_iso27001"           # essential | soc2_iso27001 | custom
org:
  domain: "example.com"
  workspace_edition: "enterprise-standard"

identity:
  max_super_admins: 3
  approved_super_admins:
    - "breakglass-admin@example.com"
    - "it-director@example.com"
  max_inactive_days: 90

two_step_verification:
  require_100_pct_for_admins: true
  min_enrollment_pct: 98           # Tweak to 100 for strict compliance

email_auth:
  domains: ["example.com"]
  min_dmarc_policy: "reject"       # none | quarantine | reject
  require_mta_sts: true
  require_tls_rpt: true
```

---

## 10-Minute Quickstart

1. **Install the skill** into Antigravity, Claude Code, Codex, Gemini CLI, or Gemini Enterprise.
2. **Connect The Cloud Brief public MCP** (`https://thecloudbrief.com/mcp`, no sign-in required) for live `check_email_auth` and `get_changes_on_by_default` checks, plus your read-only Admin SDK (`gws mcp`) and Sheets/Gmail MCP.
3. **Import the evidence Sheet:** Import [templates/drift-log.csv](templates/drift-log.csv) into a Google Sheet named `Workspace Security Drift Log`.
4. **Customize `security-baseline.yaml`** from [templates/security-baseline.example.yaml](templates/security-baseline.example.yaml).
5. **Run a first check and schedule it:** Follow [references/schedulers.md](references/schedulers.md) for Antigravity (`sidecar.json`) or Gemini Enterprise (Scheduled Routine).

---

## Frequently Asked Questions (FAQ)

### Can this skill accidentally change our Admin Console settings?
No. It is 100% read-only by design and uses only read-only Admin SDK scopes (`admin.directory.user.readonly`, `admin.reports.audit.readonly`) plus read-only public MCP tools.

### Do I need Domain-Wide Delegation (DWD) for security drift monitoring?
No. Standard Internal OAuth 2.0 with a read-only Custom Admin Role covers Directory and Admin Audit Log checks, with zero DWD.

### How does this map to the CIS Google Workspace Benchmark, SOC 2, and ISO 27001?
Super Admin minimization and 2SV enforcement map to **SOC 2 CC6.1, CC6.2** and **ISO 27001 A.9**; OAuth, Drive sharing, and email authentication map to **SOC 2 CC6.6, CC6.7** and **ISO 27001 A.8**; Admin Audit Log drift monitoring maps to **SOC 2 CC7.1, CC7.2** and **ISO 27001 A.12.4**. Every scheduled run appends timestamped `PASS` / `DRIFT` evidence rows to your `Security Drift Log` Google Sheet.

---

## Package Contents

- [SKILL.md](SKILL.md): Baseline builder and scheduled drift detection workflows.
- [templates/security-baseline.example.yaml](templates/security-baseline.example.yaml): Full, commented, tweakable baseline YAML.
- [templates/drift-log.csv](templates/drift-log.csv): Importable audit evidence sheet template.
- [references/checks-and-apis.md](references/checks-and-apis.md): Read-only API queries and MCP calls.
- [references/schedulers.md](references/schedulers.md): Antigravity and Gemini Enterprise scheduler configs.

## License

MIT License. Built for Google Workspace administrators.
