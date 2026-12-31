# Python security checklist

A personal checklist for writing safer Python tools.

- [ ] Validate and sanitise all user input; never trust file names or paths.
- [ ] Avoid `eval`, `exec`, and shell=True with untrusted input.
- [ ] Use parameterised queries instead of string-built SQL.
- [ ] Keep secrets in environment variables, never in code or Git history.
- [ ] Pin and update dependencies; check them for known vulnerabilities.
- [ ] Use `secrets` for tokens and strong hashing (for example `hashlib` with a proper KDF) for passwords.
- [ ] Handle errors without leaking stack traces or secrets to users.
- [ ] Log security-relevant events, but never log passwords or tokens.
- [ ] Run tools only on systems you own or have written permission to test.
