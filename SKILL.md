---
name: workspace-security-drift-monitor
description: Monitor Google Workspace security posture against a customizable security-baseline.yaml on a schedule in Antigravity or Gemini Enterprise. Detects Super Admin sprawl, 2SV enforcement gaps, risky Admin Console policy changes, email authentication (SPF/DKIM/DMARC/MTA-STS) regressions, and upcoming default-on Workspace changes, and exports SOC 2 / ISO 27001 evidence snapshots.
---

# Google Workspace Security Posture & Drift Monitor

Use this skill when a Google Workspace administrator wants to:
- Define their organization's target Google Workspace security posture in a single, human-readable **`security-baseline.yaml`** file (easily tweaked for startup, mid-market, or regulated SOC 2 / ISO 27001 standards).
- Run a **100% read-only** weekly or daily posture check in **Antigravity** or **Gemini Enterprise** that detects drift from that baseline.
- Combine **Google Admin SDK read-only checks** (Super Admins, 2SV enrollment/enforcement, Admin Audit Log policy changes, suspended accounts with active licenses) with **The Cloud Brief's free public MCP tools** (`check_email_auth` for DNS email security and `get_changes_on_by_default` for upcoming default-on Google changes).
- Append timestamped compliance evidence rows to a `Security Drift Log` Google Sheet for SOC 2 / ISO 27001 audits.

Reference files bundled with this skill:
- `templates/security-baseline.example.yaml`: Ready-to-tweak baseline YAML covering identity, 2SV, Admin Console drift events, email authentication, default-on Google changes, and compliance exceptions.
- `references/checks-and-apis.md`: Exact read-only Admin SDK APIs, `gws` commands, and The Cloud Brief MCP tool calls mapped to each baseline section.
- `references/schedulers.md`: Copy-pasteable Antigravity (`sidecar.json`) and Gemini Enterprise Scheduled Routine setups.
- `templates/drift-log.csv`: Importable Google Sheet template for drift alerts and audit evidence snapshots.

---

## Hard Safety Guardrails (Never Bypass)

1. **Strictly read-only by design.** This skill only inspects posture and reports drift; it never modifies Admin Console settings, users, OUs, or DNS records automatically.
2. **Never invent posture values or pretend a setting was checked if an API or MCP tool failed.** Mark unavailable checks as `UNCHECKED` with the exact error or missing scope.
3. **Honor `exceptions` with expiry dates.** Ignore documented exceptions in `security-baseline.yaml` only while `expires_on >= today`. Flag expired exceptions as `DRIFT (EXPIRED EXCEPTION)`.
4. **Never log passwords, tokens, or private user content** in drift reports or evidence sheets.

---

## Workflow 1: Interactive Baseline Builder (Tweak Your YAML)

Run when the admin says "set up Workspace security drift monitoring" or "create my security baseline YAML":

1. Ask 3 short questions:
   - **Compliance profile preset:**
     - `essential` (Small teams: 2-4 Super Admins, 100% 2SV on admins, DMARC `p=quarantine` or `p=reject`, default-on alerts).
     - `soc2_iso27001` (Audited orgs: <= 3 Super Admins, 100% 2SV enforced org-wide, DMARC `p=reject` + MTA-STS, strict Admin Console policy-change alerting, weekly evidence snapshot).
     - `custom` (Edit any threshold directly in `security-baseline.yaml`).
   - **Primary domain(s) to monitor** for email authentication (`SPF`, `DKIM`, `DMARC`, `MTA-STS`, `TLS-RPT`, `BIMI`).
   - **Workspace edition** (for example `business-plus` or `enterprise-standard`) so default-on feature alerts filter to changes that actually affect the tenant.
2. Write `security-baseline.yaml` from `templates/security-baseline.example.yaml`, clearly commenting every knob so the admin can tweak limits anytime without touching code.
3. Output the minimal read-only scopes needed (`admin.directory.user.readonly`, `admin.reports.audit.readonly`, `spreadsheets`, `gmail.send`, with **zero Domain-Wide Delegation**).

---

## Workflow 2: Scheduled Drift Detection & Evidence Snapshot

Run on schedule (recommended: weekly Monday 08:30 or daily) or on demand:

1. **Load `security-baseline.yaml`** and verify any documented `exceptions` for expired dates.
2. **Check Identity & Privileged Access (Directory API read-only):**
   - Count active Super Admins (`isAdmin: true`) against `identity.max_super_admins` and compare against `identity.approved_super_admins`. Flag any unexpected Super Admin as **P0 DRIFT**.
   - Check 2-Step Verification (`isEnrolledIn2Sv`, `isEnforcedIn2Sv`) across active non-exempt users and 100% of admins against `two_step_verification.min_enrollment_pct`.
   - Flag active accounts with no login for `identity.max_inactive_days` (default 90).
3. **Check Admin Console Policy Drift (Reports API `applicationName=admin`):**
   - Scan Admin Audit Logs since the last run for high-risk setting changes listed in `admin_audit_watch` (for example: loosening Drive external sharing, disabling 2SV enforcement, changing OAuth App Access Control, adding Domain-Wide Delegation, changing Gmail routing/compliance rules).
   - Flag every matching event with actor, timestamp, OU, old value, and new value.
4. **Check Email Authentication Drift (The Cloud Brief MCP `check_email_auth`):**
   - For each domain in `email_auth.domains`, call `check_email_auth` and verify SPF pass (<= 10 lookups), DKIM present, DMARC policy meets `email_auth.min_dmarc_policy` (`quarantine` or `reject`), and MTA-STS / TLS-RPT status matches baseline.
5. **Check Upcoming Default-On Google Changes (The Cloud Brief MCP `get_changes_on_by_default`):**
   - Call `get_changes_on_by_default` (`status: "coming"` and `status: "rolling"`) and flag any upcoming feature turning on automatically that affects `org.workspace_edition` or `default_on_watch.areas`.
6. **Score, Log & Notify:**
   - Compute overall posture status: `PASS`, `WARN`, or `DRIFT_DETECTED`.
   - Append one evidence row per check to the `Security Drift Log` Google Sheet (`templates/drift-log.csv`).
   - Send a concise posture diff email/Chat summary to `notifications.security_email` highlighting only what drifted (or a clean green confirmation when `notify_on_pass: true`).
