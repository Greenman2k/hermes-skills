# Eternal October Triage

A Hermes skill that turns a broad “scan everything” request into a
checked, prioritized list for the user’s actual stack — not a generic
CVE dump. It covers the Black October wave of October 2026 and the
continuing Eternal October wave that followed it.

It ranks by exposure to the user, active exploitation, and data or
financial impact, not by CVSS alone. A CVSS 10 with no install here
ranks below a lower score that is installed and exploited.

## What it covers

- Black October, October 2026: PHP2Shell, LiteLLM 1.107.0, Node.js
  Brotli, GitLab, eMudhra, Oracle E-Business Suite
- Eternal October, November 2026 and ongoing: SSHole, Java4Shell,
  NGINX2Root, Ruby2Shell, phpAfterShell, LiteLLM CVE-2026-40217,
  Adobe Commerce, Plex, and related items in the same window
- Read-only local version checks for Node, LiteLLM, OpenSSH, Java,
  Docker, PHP, GitLab, Plex, and Ollama
- A fix plan by timing, with what was checked, what was not checked,
  and what the user needs to run locally

The CVE list in `SKILL.md` was refreshed against CISA KEV on
November 27, 2026 (public v1.0.1). Check CISA KEV for new items
before relying on it — it is not a live feed.

## Install

This skill is published in the
[Greenman2k/hermes-skills](https://github.com/Greenman2k/hermes-skills)
repo. Install with:

```
hermes skills tap add Greenman2k/hermes-skills
hermes skills install Greenman2k/hermes-skills/eternal-october-triage
```

Or copy the `eternal-october-triage/` folder into your skills
directory, under a `security/` category folder:

```
~/.hermes/skills/security/eternal-october-triage/SKILL.md
```

Then quit and reopen Hermes from the Desktop app to load it.

## Before you use it

Fill in the inventory template at the top of `SKILL.md` with your
own systems first. The skill will not rank a CVE before that is
done.

Keep the inventory to product names and versions only — no
passwords, API keys, addresses, phone numbers, or other personal
data.

## Safety

- Read-only triage until you approve a fix. The skill never patches,
  rotates a key, changes a firewall, or restarts a gateway without
  your approval of that exact step.
- Before any permanent change, it must show what it will do, what it
  will not do, what stops if you decline, and how you verify it
  afterward.
- It never reads `~/.hermes/.env`, `~/.ssh/`, `auth.json`, or
  `config.yaml` contents into chat, memory, or a skill.

## License

MIT — see `LICENSE`.
