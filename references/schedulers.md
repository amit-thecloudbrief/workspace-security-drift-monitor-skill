# Scheduled Drift Monitoring: Antigravity & Gemini Enterprise

## Option 1: Antigravity Weekly Monitor (`sidecar.json`)

Save as `<configDir>/sidecars/workspace-security-drift-weekly/sidecar.json` (starts disabled until test-verified):

```json
{
  "builtin": "schedule",
  "enabled": false,
  "args": [
    "CRON_TZ=Asia/Kolkata 30 8 * * 1",
    "agentapi",
    "new-conversation",
    "--",
    "Use the workspace-security-drift-monitor skill (Workflow 2: Scheduled Drift Detection & Evidence Snapshot). Load security-baseline.yaml, run all enabled read-only checks (Directory Super Admins & 2SV, Admin Audit Log drift events, The Cloud Brief MCP check_email_auth and get_changes_on_by_default), check exception expiry dates, append evidence rows to the Security Drift Log Sheet, and email the posture diff to security_email."
  ]
}
```

## Option 2: Gemini Enterprise Scheduled Routine

1. Approve your read-only Admin SDK MCP connector, Sheets/Gmail connector, and The Cloud Brief public MCP connector (`https://thecloudbrief.com/mcp`) in **Admin Console > Generative AI > Gemini Enterprise > Connectors**.
2. Create a weekly Monday `08:30` Scheduled Routine attached to `SKILL.md`, `references/checks-and-apis.md`, and your customized `security-baseline.yaml`.
3. Use this prompt:

```text
Follow the workspace-security-drift-monitor skill (Workflow 2) using the attached security-baseline.yaml.
Run strictly read-only posture checks, compare results against every enabled threshold and exception expiry date, append evidence rows to the Security Drift Log Sheet, and send a concise posture diff highlighting any DRIFT or EXPIRED EXCEPTION items.
```
