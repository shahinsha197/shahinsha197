# Log analysis basics

## What to look for
- Repeated failed logins, especially followed by a success
- Logins at unusual times or from unusual locations
- New admin accounts or privilege changes
- Processes spawning shells or downloading files
- Large outbound data transfers

## Workflow
1. Normalise timestamps to UTC.
2. Filter to the host/user/time window of interest.
3. Build a timeline and look for cause and effect.
4. Compare against a baseline of normal activity.
5. Document findings with exact timestamps and log sources.

## Tips
Keep raw logs unchanged, work on copies, and note every query you run so results can be reproduced.
