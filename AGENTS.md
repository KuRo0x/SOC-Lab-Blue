# AGENTS.md — AI Collaboration Rules (`SOC-Lab-Blue`)

> If this repo is inside `C:\Users\KuRo-X\KuRo-SOC-HQ\SOC-Lab-Blue`, also read `..\00-START-HERE-AI-HANDOFF.md` and `..\03-HOST-AND-VM-INVENTORY.md` for full host & job-hunt context.

## Repo Purpose
**`SOC-Lab-Blue`** is KuRo's v3 zone-segmented Blue-Team SOC & Detection Engineering Lab (pfSense + Suricata + Elastic SIEM/Fleet + Active Directory + Sigma + MITRE ATT&CK, expanding into Sentinel KQL, Splunk BOTS SPL, and Detection-as-Code CI).

## Source of Truth Files
1. [`STATUS.md`](./STATUS.md) — Current build checkpoint (MUST be updated in the **same commit** as every change).
2. [`docs/step-by-step-build.md`](./docs/step-by-step-build.md) — Ordered step-by-step build & verification checklist.
3. [`docs/vm-inventory.md`](./docs/vm-inventory.md) — Actual 7-VM inventory, OS versions, NICs, static IPs, and 16 GB host RAM profiles.
4. [`docs/network-plan.md`](./docs/network-plan.md) & [`docs/firewall-rules.md`](./docs/firewall-rules.md) — Zone routing and pfSense rule tables.
5. [`docs/roadmap.md`](./docs/roadmap.md) — Time-boxed phases and high-ROI hiring additions.

## Non-Negotiable Rules
1. **Work Step-by-Step:** Walk the user through **one checkable step at a time**, verify it passes, and record the verification before moving to the next step.
2. **16 GB Host RAM Budget:** Never instruct booting all 7 VMs simultaneously. Use one RAM profile at a time (`<= 12.5 GB` VM RAM total).
3. **No Secrets Committed:** Redact all passwords, API tokens, TLS private keys, bcrypt hashes, and raw NTLM/Kerberos hashes before `git add`.
4. **Update `STATUS.md` Every Commit:** Never let `STATUS.md` drift behind actual progress.
5. **Validated Detections Only:** Never mark an incident or detection rule complete until executed and verified against live telemetry in the lab.
