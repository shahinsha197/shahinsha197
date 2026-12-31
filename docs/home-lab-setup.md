# Home lab setup notes

## Principles
- Keep lab machines isolated from your home network where possible (separate VLAN or host-only networking).
- Use snapshots so vulnerable VMs can be reset quickly.
- Never expose lab services to the internet.

## Typical components
- A Linux VM for tooling and log analysis
- A Windows VM for endpoint/log practice
- Intentionally vulnerable practice targets from trusted sources
- Centralised log collection for detection practice

## Safety
Only test systems you own. Document each lab's purpose, network settings, and credentials in a password manager — not in this repository.
