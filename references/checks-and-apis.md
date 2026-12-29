# Security Drift Checks, Read-Only APIs & MCP Calls

All checks below are strictly **read-only** and require **zero Domain-Wide Delegation**.

## Minimal GCP APIs & Scopes

```bash
gcloud services enable admin.googleapis.com
gcloud services enable sheets.googleapis.com
gcloud services enable gmail.googleapis.com
```

Required scopes:
- `https://www.googleapis.com/auth/admin.directory.user.readonly`
- `https://www.googleapis.com/auth/admin.reports.audit.readonly`
- `https://www.googleapis.com/auth/spreadsheets` (for writing `Security Drift Log`)
- `https://www.googleapis.com/auth/gmail.send` (for drift alert emails)

---

## Check-by-Check Reference

### 1. Super Admins, 2SV & Dormant Accounts (Directory API)
```bash
gws admin directory users list --params '{"customer":"my_customer","maxResults":500,"projection":"basic","fields":"users(primaryEmail,isAdmin,isDelegatedAdmin,suspended,isEnrolledIn2Sv,isEnforcedIn2Sv,lastLoginTime,orgUnitPath)"}'
```
- Compare active `isAdmin == true` accounts against `identity.max_super_admins` and `identity.approved_super_admins`.
- Compute 2SV enrollment percentage across active non-exempt users and verify 100% on admins.
- Flag active users with `lastLoginTime` older than `identity.max_inactive_days`.

### 2. Admin Console Policy Drift (Admin SDK Reports API)
```bash
gws admin reports activities list --params '{"userKey":"all","applicationName":"admin","startTime":"2026-12-22T00:00:00Z"}'
```
Watch for high-risk policy events:
- `CHANGE_APPLICATION_SETTING` (Drive external sharing, Gmail routing, 2SV enforcement, Gemini settings)
- `GRANT_ADMIN_PRIVILEGE` / `ASSIGN_ROLE`
- `ADD_DOMAIN_WIDE_DELEGATION` / `CHANGE_DOMAIN_WIDE_DELEGATION` / `AUTHORIZE_API_CLIENT_ACCESS`
- `CHANGE_OAUTH_ACCESS_CONTROL`

### 3. Email Authentication Posture (The Cloud Brief Public MCP)
Call `check_email_auth` on `https://thecloudbrief.com/mcp` (no sign-in needed) for each domain in `email_auth.domains`:
- Verify MX, SPF (<= 10 DNS lookups, no syntax error), DKIM, DMARC policy (`>= min_dmarc_policy`), MTA-STS, and TLS-RPT.

### 4. Upcoming Default-On Google Workspace Changes (The Cloud Brief Public MCP)
Call `get_changes_on_by_default` (`status: "coming"` and `status: "rolling"`) on `https://thecloudbrief.com/mcp`:
- Flag any upcoming default-on change relevant to `org.workspace_edition` or `default_on_watch.areas` so IT can opt out before rollout.
