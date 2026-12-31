# Threat detection basics

## Start with behaviour, not just indicators
IP addresses and hashes change quickly. Detections based on behaviour (for example, Office spawning a shell, or many failed logins followed by a success) last longer.

## A simple detection workflow
1. Pick a technique to detect and map it to MITRE ATT&CK.
2. Identify the log source that would show it.
3. Write the query/rule and test it in a lab.
4. Tune out known-good activity to reduce false positives.
5. Document what the alert means and the first response steps.

## Measure quality
Track true positives, false positives, and time to triage. A noisy rule that analysts ignore is worse than no rule.
