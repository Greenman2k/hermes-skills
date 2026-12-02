---
name: eternal-october-triage
description: Triage Black October / Eternal October vulnerabilities against the user's actual systems, in priority order, with a fix plan. Use when asked to scan for vulnerabilities, check for zero-days, or check Black October or Eternal October.
version: 1.0.2
author: Greenman2k
license: MIT
platforms: [macos, linux]
last-reviewed: 2026-12-01
metadata:
  hermes:
    tags: [security, vulnerability-triage, black-october, eternal-october, cisa-kev]
triggers: ["Black October", "Eternal October", "eternal october triage", "vulnerability scan", "scan my systems", "zero day", "zero-day", "check for vulnerabilities", "is my site safe", "PHP2Shell", "LiteLLM"]
non-triggers: ["opinion", "brainstorm", "draft for review"]
---

# Eternal October Triage

> Public draft, 2026-11-27. This is a generalized version of a private skill.
> It contains no personal inventory. Before using it, fill in the
> inventory template below with your own systems, and check CISA KEV
> for new items — the CVE list in this file was refreshed against
> CISA KEV on November 27, 2026, and is not a live feed.

## Purpose
Turn a broad "scan everything" request into a checked, prioritized list
for the user's actual stack, not a generic CVE dump. Rank by exposure
to the user, active exploitation, and data or financial impact, not by
CVSS alone. A CVSS 10 with no install here ranks below a lower score
that is installed and exploited.

## Your inventory — fill this in first
Do not rank any CVE before this is filled in. Keep it to product names
and versions only — no passwords, API keys, addresses, phone numbers,
or other personal data.

- Public site / hosting: [example: static site on a hosted platform, or self-hosted WordPress — provider and version]
- SaaS you rely on: [example: email, calendar, CRM, payments, accounting — provider names only]
- Local machines: [example: MacBook Pro, Ubuntu laptop — OS and version]
- AI / agent tooling, if any: [example: local LLM host, agent framework — product and version, or "none"]
- Servers / cloud accounts, if any: [example: cloud provider, OS, or "none"]
- Products you do NOT run: [list the major candidates you have checked and ruled out, so a later check that finds one changes the ranking]

If a check finds a product listed as not present, that changes the ranking.

## Terminal access, read this first
Use the Hermes terminal tool for read-only checks, with bounded,
allowlisted commands only. Keep every command read-only.

If the terminal tool is unavailable, fall back to asking the user to
run the checks in their own terminal and paste the output, then
triage from that output. Do not loop trying other tool names.

## Approval rule, for every change
Before any overwrite or permanent change, stop and ask the user first.
A permanent change includes: overwriting or deleting a file, editing
config, memory, or a skill, installing or removing software, rotating
or revoking a key, changing a firewall or gateway, sending a message
or email, publishing, booking, or spending money.

Present this, and wait for explicit approval:
- What it will do, with exact files and exact commands.
- What it will not do.
- What stops if the user declines, in plain words.
- What the user needs to check afterward to confirm it worked.

A yes to checking is not a yes to changing. A yes to one file is not
a yes to the rest. If the user declines, stop that step, keep
everything else as it was, and say what remains undone.

## Workflow
1. Inventory first. List what is actually installed or used before
   ranking any CVE. Do not rank a product the user does not run.
2. Run the version checks yourself with the terminal tool above,
   read-only. Read the captured output as evidence before giving a
   cause. If the user has not pasted output yet, give the priority
   list as provisional, marked unverified for the local items, and
   say exactly which output would confirm each one.
3. Before running any planned fix, send the plan for review first.
   Do not apply a fix until the user approves it after that review.
4. Check the live source for each candidate: vendor advisory, CISA
   Known Exploited Vulnerabilities catalog, or the relevant incident
   report. Prefer the vendor over a search snippet.
5. Map each item to the user: installed, vendor-managed, or not
   present. A hosted platform manages its own servers; a SaaS
   provider manages its own.
6. Rank, then give a fix plan with owner and timing: today, this
   week, ongoing.
7. Say what was not checked. Name the gap instead of implying a
   full scan.

## Local version checks
Run these read-only. Use the correct forms:
`litellm.__version__`, not `litellm.version`. Use two hyphens for
flags, not an em dash.

Check Node, LiteLLM, OpenSSH, and Java:

```
node --version
/opt/homebrew/bin/node --version
ls -d $HOME/.hermes/tools/node-*/
python3 -c "import litellm; print(litellm.__version__)"
pip list | grep -i litellm
ssh -V
java -version
```

If more than one Node install exists — for example a package-manager node
plus an agent tool-store node under `~/.hermes/tools/node-*/` — check
each one by explicit path. A bare `node --version` only reports whichever
install sorts first on PATH, and the two can differ in version, so the PATH
winner check can hide a vulnerable second install.

Check for Docker, PHP, GitLab, Plex, and Ollama presence, even if
the user did not report them. Read-only only:

```
command -v php docker gitlab plex ollama wp
docker ps
php --version
nginx -v
ruby -v
```

Check Apache only if it is installed:

```
command -v apache2 httpd
apache2 -v 2>/dev/null || httpd -v 2>/dev/null || true
```

macOS only, if applicable:

```
ls /Applications | grep -i plex
```

Additional read-only checks for this scan: OS version, listening
ports, firewall state, and browser version. Do not run a full home
directory search. Bound any repo search to folders the user names.

## Black October core, Oct 2026
PHP2Shell, CVE-2026-109618 and CVE-2026-109619, CVSS 9.2,
unauthenticated RCE in PHP core. Fix: PHP 8.2.35, 8.3.36, 8.4.27,
or 8.5.12. CISA KEV Oct 26, due Oct 29. Check: does the user run
PHP anywhere, including an old WordPress subdomain or PHP form
handler? A hosted site that does not run PHP is not applicable.
Re-patch, Nov 19: PHP shipped a second batch, including
phpAfterShell CVE-2026-126714, CVE-2026-115560, and CVE-2026-129289
(PHP-FPM request smuggling), all CVSS 9.2 in some ratings. Fix:
PHP 8.2.36, 8.3.37, 8.4.28, 8.5.13, or 8.6.0. No live attacks
reported as of Nov 20, and none of these were in CISA KEV as of
Nov 27 — but the October fix alone is not enough.
LiteLLM 1.107.0, Oct 21, PyPI 11:39 to 13:23 UTC, Docker to 14:20
UTC. Poisoned release with credential stealer and remote-access
loader. Last clean: 1.106.2. Fix is rebuild plus rotate everything
that host touched. Check: is LiteLLM installed? This is the pattern
that matters most for an LLM agent with tools and keys.
LiteLLM, second KEV entry: CVE-2026-40217, added to CISA KEV
Nov 18, 2026, due Dec 2, 2026. Sandbox escape via bytecode
rewriting at POST /guardrails/test_custom_code, CVSS 8.8. Affected:
1.81.8 through 1.83.9. Fix: upgrade to 1.83.10 or later (1.83.11
or later recommended), or block that endpoint at the reverse proxy.
Requires proxy-admin credentials, but chained with privilege
escalation in the wild. Check: LiteLLM proxy version, and whether
the guardrail test endpoint is exposed.
Node.js Brotli, CVE-2026-111497, out-of-bounds write, RCE. Fix:
Node 22.23.4, 24.22.1, or 26.12.1, and Brotli 1.0.10, 1.1.1, or
1.2.1. CISA KEV Oct 27, due Nov 10. Check: every local Node install by
explicit path (the PATH winner alone can hide a second, older install),
browsers, and any vendor-managed Node backend. Each install must be at or
above the fixed version for its major line.
GitLab CVE-2026-110264, CVSS 10.0, unauthenticated RCE on
self-managed instances from 7.0. Fix: 19.5.1, 19.4.3, 19.3.6, and
backports. Sibling CVE-2026-97229 is KEV Oct 29. Check: self-managed
GitLab only — GitLab.com was already patched.
eMudhra, Oct 17. Eight intermediate CA keys with insufficient
randomness. Chrome blocked via CRLSet, Firefox via OneCRL, eMudhra
exited TLS Oct 22. Check: update browsers; a hosted site provider
manages its own site certificate.
Oracle E-Business Suite CVE-2026-101767, Oct 20, unauthenticated
SQL injection, RCE, financial and payroll data. Check: only if the
user runs E-Business Suite or PeopleSoft. Otherwise, the Oracle
risk is account hardening: MFA, keys, and open ports.

## Eternal October, Nov 2026, still ongoing
SSHole, CVE-2026-123158, OpenSSH auth bypass on musl libc without
PAM, password auth enabled. Fix: OpenSSH 10.6p2 or patched Alpine
packages, restart sshd, or disable password auth. Exploited within
hours, Nov 6 to 7. Check: Ubuntu uses glibc, not musl, so a Ubuntu
system is not in the vulnerable shape. Risk only if Alpine
containers are used, including Alpine Docker images.
Java4Shell, CVE-2026-114938, Nov 17 to 18, Base64 decoder overflow
on x86-64 AVX-512 VBMI, pre-auth RCE on Jira, Jenkins, Keycloak,
Confluence, Artifactory, PingFederate. Fix: Java 17.0.21.1,
21.0.13.1, 25.0.5.1, 27.0.1.1. Check: ARM systems are immune to
that path. Check once for Java apps, then close.
Adobe Commerce CVE-2026-48356, CVSS 9.3, KEV Oct 27, due Nov 10.
Plex, four CVEs, KEV Oct 20, fix 1.43.3.10861 or later. Ivanti,
Cisco, Arista, Linux kernel CVE-2026-98432, and EDK II PXE
CVE-2026-97631 were also in the window. Check: none of these should
rank above an installed item.
Update this section when CISA KEV adds a new item. Do not treat the
Oct 21 list as closed.

## Eternal October, Nov 18-19 wave — KEV refresh, Nov 27, 2026
NGINX2Root, Nov 18. Five NGINX memory-corruption flaws, lead
CVE-2026-123007, plus CVE-2026-113425, CVE-2026-121810,
CVE-2026-123633, and CVE-2026-123634, in HTTP/2 and HTTP/3 code.
Fix: NGINX 1.30.7 or 1.31.9. Not in CISA KEV as of Nov 27, but a
public proof of concept exists. Check: NGINX version, restart
NGINX after upgrading — a config reload keeps the old binary
running.
Ruby2Shell, CVE-2026-132825, Nov 18. One-byte heap overflow in
Ruby string case conversion, possible RCE, reportedly reachable
without authentication in default Rails apps. Fix: Ruby 3.3.14,
3.4.13, or 4.0.10. Not in CISA KEV as of Nov 27. Check: Ruby
version — updating gems is not enough.
Apache mod_http2, CVE-2026-119618, Nov 11. Apache HTTP Server
2.4.55 to 2.4.70. Reported exploited by VulnCheck, not in CISA KEV
as of Nov 27. Check: Apache version and distribution packages,
which lagged upstream by a day.

## Other CISA KEV additions, Nov 18-26, 2026 — check if installed
These are not Black October core items, but they are actively
exploited, so check them against the inventory and rank any
installed one above a not-present core item:
- Nov 18: Synology DSM CVE-2024-10441; Apache Axis CVE-2026-90436;
  REDCap CVE-2026-90817; LiteLLM CVE-2026-40217 (above, due Dec 2).
- Nov 20: SAP NetWeaver CVE-2025-42884; Cisco Expressway
  CVE-2026-76466; VMware vCenter CVE-2026-123890; Apache Roller
  CVE-2026-129448.
- Nov 24: Drupal Core CVE-2026-132165, exploited on live sites
  since Nov 19, fix 10.6.22 / 11.3.22 / 11.4.13, due Nov 27;
  Idunno AntiCsrf CVE-2026-131914, no patch — remove it;
  Optimizely Web Experimentation CVE-2026-132224, fixed by the
  vendor Nov 17, check logs.
- Nov 26: HPE Juniper Session Smart CVE-2026-103406; Mitel MiCollab
  CVE-2026-133275, CVE-2026-133303, CVE-2026-133311,
  CVE-2026-133323, CVE-2026-133324; Vates Xen Orchestra
  CVE-2026-133469; Danfoss AK-SM 800A CVE-2023-25914,
  CVE-2023-25915, CVE-2025-41450.
- Nov 9-10, for completeness: OpenSSH CVE-2026-123158 is SSHole
  (above); GPUStack CVE-2026-102895; SignalWire FreeSwitch
  CVE-2026-116779; IBM Aspera CVE-2026-123218; Cisco BroadWorks
  CVE-2026-20320; Barracuda CVE-2026-111560 and CVE-2026-116606;
  Microsoft Outlook CVE-2026-124194; Google Chromium
  CVE-2026-125350.

## Prioritization rule
Order by: installed and exploited first, then installed and patch
available, then vendor-managed with a check owed, then not present.
State the evidence for each rank: version found, vendor statement,
or no install found.
The usual order is: AI agent credential theft pattern, Node Brotli
on the local machine, browser trust updates, SSH hardening,
Java4Shell check, PHP2Shell and GitLab as not applicable with
verification, account hardening, then secrets and MFA, which is not
a CVE but is the highest everyday risk.

## Output Contract
Lead with the priority list, one line per item: name, CVE if any,
whether it applies to the user, and the fix. Then give: what was
checked and how, what was not checked, what the user needs to run
locally, and the fix plan by timing. Include source and date checked
for each exploited item. Do not present a search result as a
confirmed install, and do not present a failed fetch as proof
something does not exist.

## Operating Rules
- Terminal is allowed for read-only checks by default. For any
  write, overwrite, delete, install, config change, key rotation,
  or gateway restart, follow the Approval rule above first. Never
  skip it because the change looks small.
- Never read `~/.hermes/.env`, `~/.ssh/`, `auth.json`, or
  `config.yaml` contents into chat, memory, or a skill. Do not list
  `.env` variable names. If a key may have leaked, tell the user to
  rotate it at the issuer first, then replace it locally, then
  revoke the old one. The user checks the file themselves if needed.
- Never delete or remove memory without the user approving the exact
  old text first. Show the full text, say what will be lost, and wait.
- Read-only triage until the user approves a fix. Never patch,
  rotate a key, change a firewall, or restart a gateway without the
  user approving that exact step.
- Never store PHI, names, dates of birth, addresses, phone numbers,
  passwords, API keys, or card numbers in this skill, memory, or
  files. Placeholders and version numbers only.
- Never put secrets in chat. If a key may have leaked, tell the user
  to rotate it at the issuer first, then replace it locally, then
  revoke the old one.
- If a form, site, or version looks different from this template,
  stop and ask the user before continuing.
- Verify a command exists before handing it over, and verify a
  config change by reading it back.
