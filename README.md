# hermes-skills

Hermes Agent skills by Bryan Green, shared with the Hermes
Capabilities community. Each skill lives under `skills/<category>/<name>/`.

## Skills

| Skill | Category | What it does |
| --- | --- | --- |
| [eternal-october-triage](skills/security/eternal-october-triage/) | security | Triage Black October / Eternal October vulnerabilities against the user's actual systems, in priority order, with a fix plan. |

## Install

Add this repo as a tap, then install a skill from it:

```
hermes skills tap add Greenman2k/hermes-skills
hermes skills install Greenman2k/hermes-skills/eternal-october-triage
```

Or copy a skill folder into your skills directory, under its
category folder, for example:

```
~/.hermes/skills/security/eternal-october-triage/SKILL.md
```

Then quit and reopen Hermes from the Desktop app to load it.

## Contributing a skill

A shareable skill should:

- Contain no personal inventory, addresses, phone numbers, emails,
  API keys, or other personal data — use a blank template instead.
- Use the community frontmatter format: `name`, `description`,
  `version`, `author`, `license`, `platforms`, and
  `metadata.hermes.tags`.
- Be read-only until the user approves a change, and never read
  `~/.hermes/.env`, `~/.ssh/`, `auth.json`, or `config.yaml`
  contents into chat, memory, or a skill.
- Include a README with what it does, how to install it, and what
  to fill in before using it, and a LICENSE file.

## License

Each skill carries its own LICENSE file. `eternal-october-triage`
is MIT.
