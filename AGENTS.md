# CYBORG AI Agents

## Overview
CYBORG AI Agents are autonomous modules designed to extend the capabilities of the CYBORG i1a AI model. They enable specialized tasks such as code generation, data analysis, and interactive agent-based systems.

## Agent Types
- **Code Agent**: Assists with programming tasks and code reviews
- **Data Agent**: Performs statistical analysis and data visualization
- **Research Agent**: Supports academic research with literature synthesis
- **Community Agent**: Facilitates collaboration and contribution management

## Contribution Guide
We welcome contributions from the community to enhance CYBORG AI Agents. To participate:

1. Fork the repository
2. Create a new branch for your feature or bugfix
3. Submit a pull request with detailed descriptions
4. Follow our coding standards and testing requirements

## Timeline
- **Q3 2026**: Beta release of core agent framework
- **Q4 2026**: Public API launch and community integration
- **Q1 2027**: Advanced agent orchestration and marketplace launch

All contributions are officially organized and will be recognized in the project's contributors list.


## Mandatory SYMBIOTYC RemoteView Wiki-first policy

Before any task involving RemoteView, OAuth, MCP, remote devices, pairing, heartbeat, remote execution or diagnostics, read:
https://github.com/SYMBIOTYC/SYMBIOTYC-CLOUD-WIKI/blob/main/docs/remoteview-agent-wiki-first-policy-2026-12-04.md

Then read the Wiki README and the canonical integration standard, architecture/protocol runbook, ecosystem connection inventory and current OAuth staging record linked there. Treat the Wiki as normative for contracts, security boundaries and acceptance criteria; verify live implementation state separately and record the Wiki and code revisions used.

Run the six acceptance gates in order: (1) OAuth discovery and protected HTTP ingress; (2) JWT regression cases for missing, malformed, expired, not-yet-valid, wrong issuer/audience, unknown key, invalid signature and valid signature; (3) authenticated MCP initialize and tools/list; (4) all five tools remote_pair, remote_status, remote_execute, remote_job_result and remote_job_cancel; (5) authorized iMac pairing and two consecutive heartbeat samples each strictly younger than 20 seconds; (6) read-only system_info and controlled diagnostics with audit correlation and redaction.

Update the relevant Wiki document in the same change whenever RemoteView contracts, implementation, security, deployment, schemas, runbooks or acceptance criteria change. CI green, deployment, or configuration read-back is not runtime acceptance. Mark unavailable tests BLOCKED, never PASS; do not invent results or bypass authorization, RBAC, tenant scope or audit. Never commit tokens, assertions, client secrets, pairing codes or device credentials.

These instructions do not grant access or authorization. Host platform system/developer instructions and explicit device authorization remain controlling.
