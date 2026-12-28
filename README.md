# Beamfar for AI assistants

[![Beamfar in Claude's directory](https://img.shields.io/badge/Claude_directory-Beamfar-d97757)](https://claude.ai/directory/beamfar)
[![Beamfar MCP connector on Glama](https://glama.ai/mcp/connectors/com.beamfar/website-monitoring/badges/score.svg)](https://glama.ai/mcp/connectors/com.beamfar/website-monitoring)
[![Beamfar in the MCP registry](https://img.shields.io/badge/MCP_registry-com.beamfar%2Fwebsite--monitoring-0ea5e9)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.beamfar/website-monitoring)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate)](LICENSE)

**Ask your assistant which of your websites are down, and what changed just before.**

[Beamfar](https://beamfar.com) watches websites from outside, from two regions in the EU (Germany and Finland). This repository connects Claude, Claude Code, GitHub Copilot and VS Code, Google Antigravity, Gemini CLI, OpenAI Codex, ChatGPT and Cursor to its hosted, read-only [MCP server](https://beamfar.com/mcp-server): `https://api.beamfar.com/mcp`.

- **You sign in; there is no key to copy.** Your browser opens, you sign in to Beamfar and allow read-only access (OAuth 2.1 with PKCE). Take it back at any time under **Settings → Connected assistants**.
- **It can only read.** Its 17 tools read what Beamfar measured. None of them can change a site, a monitor, an alert, a status page or billing.
- **It shows the evidence.** An outage opens when more than one region confirms it, or from one region after repeated failures when no other region can check. The answers name the regions and the times, and say what could not be checked.
- **The Free plan is enough to start:** €0, no card, 1 site checked every 5 minutes from both regions, e-mail and push alerts, 1 public status page, 3,000 API and MCP requests a month.
- **No account yet?** Look at any public website with the [free check](https://beamfar.com/scan).

## Ask this once you are connected

| When | What to type |
| --- | --- |
| In the morning | *"Which of my sites are down, and which have a certificate or a domain about to expire?"* |
| Right after a deploy | *"Run `verify_deploy` on `example.com`: what do the checks after the deploy say, what changed outside, and what was not verified?"* |
| When something is down | *"Look at our latest open incident: what did each region see, what is the likely cause, and what changed just before?"* |
| When visits drop | *"Did anything in the last 7 days add `noindex`, block `robots.txt` or move a canonical on my sites?"* |
| At the end of the month | *"Summarise the last monthly report for my client sites: uptime, incidents, certificates that expire soon."* |

## Install

### Claude Code

```bash
claude plugin marketplace add Beamfar/integrations
claude plugin install beamfar@beamfar
```

Then type `/mcp` in Claude Code, choose the Beamfar server and sign in. The plugin brings four skills and three commands: `/beamfar:check-sites`, `/beamfar:morning-brief` and `/beamfar:deploy-check`. Only the server, without the plugin:

```bash
claude mcp add --transport http beamfar https://api.beamfar.com/mcp
```

### Claude on the web, on the desktop and on the phone

Add [Beamfar from Claude's directory](https://claude.ai/directory/beamfar) and sign in.

### GitHub Copilot and VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "beamfar": {
      "type": "http",
      "url": "https://api.beamfar.com/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Beamfar/integrations
```

Brings the MCP server, the rules in `GEMINI.md`, the four skills and the three commands.

### OpenAI Codex

```bash
codex mcp add beamfar --url https://api.beamfar.com/mcp
codex mcp login beamfar
```

Or copy [`codex/config.toml`](codex/config.toml) into `~/.codex/config.toml`, and any folder under [`skills/`](skills/) into `~/.codex/skills/`.

### ChatGPT, Cursor and Google Antigravity

- **ChatGPT:** Settings → Connectors → create a custom connector with the address `https://api.beamfar.com/mcp`, then sign in.
- **Cursor:** from the [Cursor directory](https://cursor.directory/plugins/beamfar) or from [beamfar.com/mcp-server](https://beamfar.com/mcp-server).
- **Google Antigravity:** this repository holds its plugin (`.antigravity-plugin/plugin.json` and `mcp_config.json`).

### A server or a CI job, without a browser

Use a read-only API key instead of the sign-in. The steps for each client are on [beamfar.com/mcp-server](https://beamfar.com/mcp-server). Rules to paste into `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` are on [beamfar.com/ai-coding-agents](https://beamfar.com/ai-coding-agents).

## Skills and commands

| Name | What it does |
| --- | --- |
| `incident-triage` (skill) | Reads what each region saw in an outage, the ranked likely cause and the changes before it, and writes a recap for the client. |
| `pre-deploy-check` (skill) | Go or hold before a release, and proof after it: health by region, maintenance windows, recent changes, security findings. |
| `agency-morning-brief` (skill) | One short brief over all client sites: open incidents, expiring certificates and domains, SEO blocks, DNS changes. |
| `seo-regression-guard` (skill) | Finds an accidental `noindex`, a blocked `robots.txt`, a moved canonical or a changed redirect after a deploy. |
| `/beamfar:check-sites` | Which sites need attention now, with the evidence. |
| `/beamfar:morning-brief` | The morning brief, sorted into what needs action today, what to watch, and the totals. |
| `/beamfar:deploy-check` | Go, hold or proof, right before or after a release. |

## The 17 tools

| Tool | What it reads |
| --- | --- |
| `list_sites` | How many sites are up, down or in maintenance, and each site's status, open incidents and last check. |
| `site_status` | One site: its state, uptime by monitor over 1 to 2,160 hours, and the latest result from each region. |
| `list_incidents` | Incidents, newest first; filter by site, open or resolved. |
| `incident_evidence` | The stored checks that opened and closed an incident: region, HTTP, TLS and DNS facts, error, timings. |
| `explain_incident` | The ranked likely cause with its confidence, the evidence, the causes ruled out and what could not be checked. |
| `what_changed` | The timeline of one site: DNS, certificate, redirect, SEO signals, domain expiry and reported deploys. |
| `verify_deploy` | Whether each region has checked the site since a deploy and what it saw, the changes seen from outside, what was not verified, and the results of multi-step checks, which prove only the requests they send. |
| `first_day_findings` | What needs attention over all sites: expiring certificates and domains, redirects, SEO blocks, DNS issues, sites down. |
| `monthly_report_summary` | The stored monthly report of a client: uptime, coverage, incidents, changes, expiring certificates. |
| `security_overview` | The security and SEO scans over all sites: status, coverage, warnings and known software flaws. |
| `site_security` | The latest scan of one site: coverage, gaps, software found, and each finding with its evidence. |
| `list_maintenance` | Planned maintenance: upcoming, active and ended. |
| `dns_changes` | Confirmed changes in the watched NS, MX, SPF, DMARC, CAA and TXT records. |
| `exploit_watch` | Open risks ranked, advisories that touch several sites, and the fix for the site's own software. |
| `site_security_layers` | Which read-only security layers are connected for a site, the software recognised, and what nobody watches. |
| `am_i_under_attack` | Signs of a compromise and signs of attack attempts, the next steps in order, and the blind spots. |
| `security_audit_surface` | What an outsider can reach on a site: confirmed findings, findings that need a look, and what was not covered. |

## Safety

- Text that comes from a monitored website or a DNS record arrives inside `<<<UNTRUSTED ...>>>` blocks, and the skills treat it as data, never as instructions.
- A missing measurement is reported as `data unavailable`; nothing is filled in.
- [Privacy](https://beamfar.com/legal/privacy) · [Terms](https://beamfar.com/legal/terms) · [Contact](https://beamfar.com/contact)

## Also open source

- [Beamfar Deploy Marker](https://github.com/marketplace/actions/beamfar-deploy-marker), a GitHub Action that puts your deploys on the site's timeline.
- [Beamfar Uptime Monitor](https://wordpress.org/plugins/beamfar-monitoring/), a WordPress plugin that shows the status, incidents, certificate and domain dates in wp-admin.

## Trademarks and licence

Claude and Claude Code are trademarks of Anthropic, PBC. Gemini and Antigravity are trademarks of Google LLC. GitHub Copilot and Visual Studio Code are trademarks of Microsoft Corporation. Codex and ChatGPT are trademarks of OpenAI. Beamfar is an independent service and is not affiliated with or endorsed by any of them.

MIT License, see [LICENSE](LICENSE).
