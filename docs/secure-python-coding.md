# Secure Python coding notes

## Input handling
Validate type, length, and range for every external input. Reject unexpected values early instead of trying to clean them later.

## Files and paths
Resolve paths and confirm they stay inside the intended directory before reading or writing. Never build file paths directly from untrusted input.

## Subprocesses
Prefer argument lists over shell strings. If you must call external tools, pass arguments separately and validate them against an allow-list.

## Secrets
Read secrets from environment variables or a secret manager. Add `.env` to `.gitignore` and rotate any secret that was committed.

## Dependencies
Pin versions, review changelogs before upgrading, and remove unused packages to reduce attack surface.
