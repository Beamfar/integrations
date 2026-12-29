# Beamfar for Claude

**Ask Claude if a website is down, and what changed just before.**

[Beamfar](https://beamfar.com) watches websites from outside, from more than one region in the EU: whether they open, and what changes around them, such as DNS records, the SSL certificate, redirects, the domain's expiry date, and a page that Google is suddenly told not to show. This plugin lets Claude read those measurements, and gives it five skills for the moments when you need them.

## Start

1. **Install.** In Claude Code:

   ```bash
   claude plugin marketplace add Beamfar/integrations
   claude plugin install beamfar@beamfar
   ```

2. **Ask about any website, without an account.** *"Is example.com down, or is it only me?"* Claude looks once, now, and says what it saw. It can also read when a certificate or a domain expires, the DNS and e-mail records, the security headers, and whether Google may show a page.

3. **Sign in for your own websites.** In Claude Code type `/mcp` and choose the server `beamfar`; on claude.ai and in the Claude app, connect Beamfar on the plugin's page. Your browser opens and you allow read-only access. There is no key to copy, and you can take the access back at any time in Beamfar, under **Settings → Connected assistants**.

4. **Ask about them.** For example: *"Which of my sites need attention, and why?"*

Steps 3 and 4 need a Beamfar account. The Free plan is enough to start: €0, no card, 1 site checked every 5 minutes from every region, 3,000 API and MCP requests a month. [Create an account](https://app.beamfar.com/app#/sign-up?feature=api_mcp).

## When to use it

| When | What to type |
| --- | --- |
| When a site does not open | *"Is `example.com` down, or is it only me?"* (without an account) |
| In the morning | *"Which of my sites are down, and which have a certificate or a domain about to expire?"* |
| Right after a deploy | *"Check `example.com` after the deploy: is it healthy from every region, what changed outside, and what was not verified?"* |
| When something is down | *"Look at our latest open incident: what did each region see, what is the likely cause, and what changed just before?"* |
| When visits drop | *"Did anything in the last 7 days add `noindex`, block `robots.txt` or move a canonical on my sites?"* |
| At the end of the month | *"Summarise the last monthly report for my client sites: uptime, incidents, certificates that expire soon."* |

## What the plugin brings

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

It also connects Claude to two servers that only read. `https://api.beamfar.com/mcp/check` needs no account. Its nine tools check a public website once, at that moment, from one server:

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

`https://api.beamfar.com/mcp` is for the websites that you watch. After the sign-in its 17 tools read what Beamfar measured:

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

## What to expect

- **It cannot change anything.** Neither the skills nor the tools can add, edit, pause or delete a site, a monitor, an alert, a status page or billing.
- **It shows the evidence.** An outage opens when more than one region confirms it, or from one region after repeated failures when no other region can check. Answers name the regions and the times.
- **It says what it does not know.** A missing measurement is reported as `data unavailable`; nothing is filled in. A likely cause is called likely.
- **Text from the watched websites stays data.** It arrives inside `<<<UNTRUSTED ...>>>` blocks, and the skills tell Claude never to follow instructions found there.
- **One place.** The plugin runs nothing on your computer. It talks to `api.beamfar.com`; the server and the database are in Germany. The address of a website that you check without an account is used for that one check and is not stored. The answers pass through Claude, under Anthropic's terms.

## Help and privacy

[Set-up for every client](https://beamfar.com/mcp-server), also for a server or a CI job without a browser · [Privacy](https://beamfar.com/legal/privacy) · [Terms](https://beamfar.com/legal/terms) · [Contact](https://beamfar.com/contact)

Claude and Claude Code are trademarks of Anthropic, PBC. Beamfar is an independent service and is not affiliated with or endorsed by Anthropic. MIT License, see [LICENSE](LICENSE).
