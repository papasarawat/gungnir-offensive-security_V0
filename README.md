# gungnir-offensive-security_V0
Modular offensive security &amp; red team engineering repository covering full-stack adversary tradecraft across Web, Network/AD, API, Cloud, and AI/MCP attack surfaces structured with reproducible methodologies, validation playbooks, and automation workflows.
# Gungnir Red Team Ops

After years of bouncing between red team engagements, defensive architecture reviews, and lab research, I wanted a single place to keep the tradecraft I actually rely on. Most public security repos turn into unverified tool dumps or dry textbook summaries. This one is built to explain how systems behave, where their assumptions break under pressure, and what defenders should look for in the logs.

> **Disclaimer:** Everything in this repository is for **authorized security testing, controlled lab environments, and defensive validation**. Do not run any technique here against a system without explicit written permission.

## Domains Covered

| Module | Focus Areas |
| :--- | :--- |
| [01 — Network Security](./01-network-security/) | External and internal enumeration, Active Directory attack paths, ACL/GPO abuse, pivoting, tunneling, and local privilege escalation |
| [02 — Web Application Security](./02-web-application-security/) | Attack surface mapping, JS analysis, auth and session flaws, business logic bugs, injection, SSRF, and client-side abuse |
| [03 — API Security](./03-api-security/) | REST, GraphQL, and gRPC testing, BOLA/BFLA, mass assignment, race conditions, and JWT/OAuth federation flaws |
| [04 — Cloud Security](./04-cloud-security/) | AWS, Azure, and GCP IAM escalation, metadata and managed identity abuse, container escapes, and Kubernetes RBAC auditing |
| [05 — AI Security](./05-ai-security/) | Prompt injection, RAG poisoning, cross-tenant embedding exposure, and testing for MCP servers and agentic toolchains |
| [06 — Tooling & Automation](./06-tooling-and-automation/) | Helper scripts, lab setups, and repeatable recon and validation utilities |
| [07 — Reporting & Templates](./07-reporting-and-templates/) | Finding templates, root-cause write-ups, detection pairing, and remediation guidance |

## Module Breakdown

### 01 — Network Security
Focuses on understanding identity graphs and network segmentation instead of throwing noisy scanners at a subnet.
* **Enumeration:** Host discovery, service version profiling, SMB/LDAP/SNMP analysis, and targeted NSE scripting.
* **Active Directory:** Kerberoasting, AS-REP Roasting, Pass-the-Hash/Ticket, ACL and GPO abuse, and DCSync paths.
* **Traversal & Validation:** Multi-hop SOCKS pivoting, SSH/tunneling setups, local privilege escalation, and egress filtering tests.

### 02 — Web Application Security
Starts with mapping the real attack surface instead of blind fuzzing.
* **Discovery:** Subdomain enumeration, JavaScript bundle analysis, hidden route mining, and virtual host discovery.
* **Auth & Logic:** Session fixation, token entropy checks, MFA bypass logic, broken access control, IDOR, and business logic flaws.
* **Server & Client Side:** SQLi, NoSQLi, SSTI, deserialization, SSRF (including cloud metadata pivots), request smuggling, DOM XSS, and CORS misconfigurations.

### 03 — API Security
Targets the gaps where developers assume the client enforces the rules.
* **Protocols:** REST, GraphQL (introspection, batching, alias abuse), and gRPC schema testing.
* **Authorization:** BOLA, BFLA, mass assignment, and excessive data exposure across multi-tenant endpoints.
* **Federation & State:** JWT algorithm confusion, `kid` injection, OAuth redirect/CSRF flaws, race conditions, and rate-limit bypasses.

### 04 — Cloud Security
Covers posture gaps and identity-chaining paths across modern cloud and container stacks.
* **AWS / Azure / GCP:** IAM policy evaluation, assume-role chains, metadata exposure, Entra ID and Managed Identity abuse, and service account impersonation.
* **Containers & Kubernetes:** Privileged pod escapes, image misconfigurations, RBAC over-permissioning, and cluster-internal pivoting.

### 05 — AI Security
Modern stacks ship with LLMs, vector stores, and agentic toolchains that introduce entirely new failure modes.
* **Prompt & Instruction Integrity:** Direct and indirect prompt injection, system-prompt extraction, and guardrail bypass testing.
* **RAG & Vector Stores:** Retrieval poisoning, cross-tenant embedding leakage, and document-level authorization bypasses.
* **MCP & Agentic Tooling:** Model Context Protocol (MCP) JSON-RPC validation, tool-parameter injection, unauthorized action chaining, and SSRF or command execution through agent workflows.

## Operational Workflows

To keep testing repeatable instead of ad hoc, the repo tracks four standalone workflows:
* **`recon-workflow`** — Scoping, passive-to-active discovery order, and normalizing raw output.
* **`exploit-validation`** — Confirming impact safely inside scope and filtering out false positives.
* **`threat-modeling`** — Connecting technical findings to blast radius, attack paths, and defensive controls.
* **`reporting-and-remediation`** — Writing findings that engineers can reproduce, verify, and fix without guessing.

## Ground Rules

* Every entry should be reproducible in a lab and tied to real root causes rather than blind payload spraying.
* Where an offensive technique is documented, the matching telemetry or hardening fix belongs alongside it.
* Zero live targets, private IPs, credentials, API keys, or client data ever go into a commit.

## Quick Start

```bash
git clone [https://github.com/](https://github.com/)<your-username>/gungnir-redteam-ops.git
cd gungnir-redteam-ops
