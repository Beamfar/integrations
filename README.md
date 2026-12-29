# Beamfar for AI assistants

[![Beamfar in Claude's directory](https://img.shields.io/badge/Claude_directory-Beamfar-d97757)](https://claude.ai/directory/beamfar)
[![Beamfar MCP connector on Glama](https://glama.ai/mcp/connectors/com.beamfar/website-monitoring/badges/score.svg)](https://glama.ai/mcp/connectors/com.beamfar/website-monitoring)
[![Beamfar in the MCP registry](https://img.shields.io/badge/MCP_registry-com.beamfar%2Fwebsite--monitoring-0ea5e9)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.beamfar/website-monitoring)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate)](LICENSE)

**Ask your assistant if a website is down, and what changed just before.**

[Beamfar](https://beamfar.com) watches websites from outside, from more than one region in the EU. This repository connects Claude, Claude Code, GitHub Copilot and VS Code, Google Antigravity, Gemini CLI, OpenAI Codex, Hermes Agent, ChatGPT and Cursor to its hosted, read-only [MCP server](https://beamfar.com/mcp-server): `https://api.beamfar.com/mcp`.

- **It answers without an account.** The second server, `https://api.beamfar.com/mcp/check`, looks at any public website once and nobody signs in: *"Is example.com down, or is it only me?"*
- **Sign in for your own websites; there is no key to copy.** Your browser opens, you sign in to Beamfar and allow read-only access (OAuth 2.1 with PKCE). Take it back at any time under **Settings → Connected assistants**.
- **It can only read.** Its 17 tools read what Beamfar measured. None of them can change a site, a monitor, an alert, a status page or billing.
- **It shows the evidence.** An outage opens when more than one region confirms it, or from one region after repeated failures when no other region can check. The answers name the regions and the times, and say what could not be checked.
- **The Free plan is enough to start:** €0, no card, 1 site checked every 5 minutes from every region, e-mail and push alerts, 1 public status page, 3,000 API and MCP requests a month.

## Ask this

| When | What to type |
| --- | --- |
| When a site does not open | *"Is `example.com` down, or is it only me?"* (without an account) |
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

Checking any public website works at once. For your own websites type `/mcp` in Claude Code, choose the server `beamfar` and sign in. The plugin brings six skills and three commands: `/beamfar:check-sites`, `/beamfar:morning-brief` and `/beamfar:deploy-check`. Only the servers, without the plugin:

```bash
claude mcp add --transport http beamfar https://api.beamfar.com/mcp
claude mcp add --transport http beamfar-check https://api.beamfar.com/mcp/check
```

### Claude on the web, on the desktop and on the phone

Add [Beamfar from Claude's directory](https://claude.ai/directory/beamfar) and sign in. For checks without an account: Settings → Connectors → Add custom connector, with the address `https://api.beamfar.com/mcp/check`.

### GitHub Copilot and VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "beamfar": {
      "type": "http",
      "url": "https://api.beamfar.com/mcp"
    },
    "beamfar-check": {
      "type": "http",
      "url": "https://api.beamfar.com/mcp/check"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/Beamfar/integrations
```

Brings both servers, the rules in `GEMINI.md`, the six skills and the three commands.

### OpenAI Codex

```bash
codex plugin marketplace add Beamfar/integrations
codex plugin add beamfar@beamfar
```

Brings both servers and the six skills. Only the servers, without the plugin:

```bash
codex mcp add beamfar-check --url https://api.beamfar.com/mcp/check
codex mcp add beamfar --url https://api.beamfar.com/mcp
codex mcp login beamfar
```

Or copy [`codex/config.toml`](codex/config.toml) into `~/.codex/config.toml`.

### Hermes Agent

```bash
hermes plugins install Beamfar/integrations
hermes plugins enable beamfar
```

Brings both servers and the six skills, and checking any public website works at once. For your own websites sign in once: `hermes mcp login beamfar`.

### ChatGPT, Cursor, Google Antigravity and others

- **ChatGPT:** Settings → Connectors → create a custom connector with the address `https://api.beamfar.com/mcp`, then sign in. For checks without an account use `https://api.beamfar.com/mcp/check` and no authentication.
- **Cursor:** press the button on [beamfar.com/mcp-server](https://beamfar.com/mcp-server).
- **Google Antigravity:** this repository holds its plugin (`.antigravity-plugin/plugin.json` and `mcp_config.json`).
- **Perplexity, Mistral, Grok, Lovable, Devin, Factory, Amp, Notion, Linear, Dust:** add either address as a custom MCP server. For your own websites your browser opens and you sign in.

### A server or a CI job, without a browser

For one look at a public website a program needs neither an account nor a key:

```bash
curl "https://api.beamfar.com/check/v1/is_website_down?url=example.com"
```

For your own websites use a read-only API key instead of the sign-in. The steps for each client are on [beamfar.com/mcp-server](https://beamfar.com/mcp-server). Rules to paste into `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` are on [beamfar.com/ai-coding-agents](https://beamfar.com/ai-coding-agents).

## Skills and commands

| Name | What it does |
| --- | --- |
| `check-a-website` (skill) | Checks any public website once, without an account: down or not, certificate, domain, DNS, e-mail records, Google, headers. |
| `check-after-deploy` (skill) | After a merge or a deploy: reads what went out from the repository, looks at the public address from outside, and names the change that fits what is wrong. Without an account. |
| `incident-triage` (skill) | Reads what each region saw in an outage, the ranked likely cause and the changes before it, and writes a recap for the client. |
| `pre-deploy-check` (skill) | Go or hold before a release, and proof after it: health by region, maintenance windows, recent changes, security findings. |
| `agency-morning-brief` (skill) | One short brief over all client sites: open incidents, expiring certificates and domains, SEO blocks, DNS changes. |
| `seo-regression-guard` (skill) | Finds an accidental `noindex`, a blocked `robots.txt`, a moved canonical or a changed redirect after a deploy. |
| `/beamfar:check-sites` | Which sites need attention now, with the evidence. |
| `/beamfar:morning-brief` | The morning brief, sorted into what needs action today, what to watch, and the totals. |
| `/beamfar:deploy-check` | Go, hold or proof, right before or after a release. |

## The tools

Without an account, `https://api.beamfar.com/mcp/check` has nine tools. Each checks a public website once, at that moment, from one server:

| Tool | What it looks at |
| --- | --- |
| `is_website_down` | Whether the site answers now, how fast, where its address leads, and its certificate and DNS. |
| `check_website` | One page, for the usual problems: down, redirects, certificate, DNS, `noindex`, `robots.txt`, canonical, end of the domain. |
| `check_ssl_certificate` | Whether browsers accept the certificate, its end date and the days left. |
| `check_domain_expiry` | When the registration of the domain name ends, from the registry's public record. |
| `check_dns_records` | A, AAAA, CNAME, NS and MX records, and whether public DNS services agree. |
| `check_email_dns` | SPF, DKIM, DMARC and the other DNS records that protect e-mail. |
| `check_search_visibility` | Whether search engines may show the page. |
| `check_security_headers` | Which security headers the page sends, and which are missing or weak. |
| `how_to_watch_a_site` | Looks at nothing: it says how a person can have a site watched. |

After the sign-in, `https://api.beamfar.com/mcp` has 17 tools for the websites that you watch:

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

- The packages hold text: two addresses, the skills and the commands. No program of ours runs on your computer, nothing works in the background, and there is no telemetry.
- Every call goes over HTTPS to `api.beamfar.com`, which we run, and carries what your assistant passes: the address to check, or the site and the period that you ask about. For a check without an account our server then looks at that public website from Germany. The address is used for that one check; it is not stored and not logged.
- The tools live on our server, so they can change without a new version of these files. All of them only read.
- Text that comes from a monitored website or a DNS record arrives inside `<<<UNTRUSTED ...>>>` blocks, and the skills treat it as data, never as instructions.
- A missing measurement is reported as `data unavailable`; nothing is filled in.
- [Privacy](https://beamfar.com/legal/privacy) · [Terms](https://beamfar.com/legal/terms) · [Contact](https://beamfar.com/contact)

## Also open source

- [Website checks as skills](https://github.com/Beamfar/skills): five text files for any assistant that reads `SKILL.md`. No server to add and no account: is it down, SSL and domain expiry, a page that is not on Google, SPF/DKIM/DMARC, the site after a deploy.
- [Website Check](https://github.com/Beamfar/website-check-mcp), an MCP server that you run yourself. It asks from your own connection and from ours at the same moment, so it can say whether a site is down only for you.
- [Website Check After Deploy](https://github.com/Beamfar/website-check-action), a GitHub Action that opens your public website after a deploy and fails the job when visitors would find it broken. No account.
- [Beamfar Deploy Marker](https://github.com/marketplace/actions/beamfar-deploy-marker), a GitHub Action that puts your deploys on the site's timeline.
- [Beamfar Uptime Monitor](https://wordpress.org/plugins/beamfar-monitoring/), a WordPress plugin that shows the status, incidents, certificate and domain dates in wp-admin.

## Trademarks and licence

Claude and Claude Code are trademarks of Anthropic, PBC. Gemini and Antigravity are trademarks of Google LLC. GitHub Copilot and Visual Studio Code are trademarks of Microsoft Corporation. Codex and ChatGPT are trademarks of OpenAI. Hermes Agent is a project of Nous Research. Beamfar is an independent service and is not affiliated with or endorsed by any of them.

MIT License, see [LICENSE](LICENSE).
