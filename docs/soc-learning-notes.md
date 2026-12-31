# SOC learning notes

Notes on the Security Operations Center (SOC) workflow I am studying.

## Triage basics
- Confirm the alert is real: check the source, time, host, and user.
- Look for related events before and after the alert.
- Decide severity based on impact and confidence, not just the alert name.

## Useful log sources
- Authentication logs (failed/successful logins, MFA events)
- Endpoint logs (process creation, file changes)
- Network logs (DNS, proxy, firewall)
- Email gateway logs (phishing, attachments)

## Good analyst habits
- Document what you checked, even when the result is benign.
- Preserve evidence and timestamps in UTC.
- Escalate with a clear summary: what happened, scope, and recommended action.
- Feed false positives back into detection tuning.
