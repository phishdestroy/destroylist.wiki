<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&text=Data+Pipeline&fontColor=ffffff&animation=fadeIn&fontSize=44&desc=From+discovery+to+publication&descAlignY=62&descSize=16" width="100%"/>

<p align="center">
<a href="https://github.com/phishdestroy/destroylist"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&pause=1000&color=FF0000&center=true&width=700&lines=Discovery+%E2%86%92+Ingestion+%E2%86%92+Validation+%E2%86%92+DNS+Check+%E2%86%92+HTTP+Check+%E2%86%92+Distribution" alt="Pipeline"/></a>
</p>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Magnifying%20Glass%20Tilted%20Right.png" width="22" height="22" /> Step 1 — Discovery

| Source | Method |
|:-------|:-------|
| **Team monitoring** | Google Ads, Telegram, Discord, X, CT logs, DNS |
| **Community reports** | [@PhishDestroy_bot](https://t.me/PhishDestroy_bot) Telegram bot |
| **External feeds** | 13+ threat intelligence sources (see [Community Sources](Community-Sources)) |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Inbox%20Tray.png" width="22" height="22" /> Step 2 — Ingestion

**Primary list:** Domains reviewed and added directly to `list.json` by the team.

**Community list:** `scripts/smart_aggregator.py` runs every 2 hours:
1. Fetches each configured source URL
2. Parses the feed (JSON array, plain text, MetaMask format, Polkadot format, etc.)
3. Normalizes — strips paths, lowercases, removes IPs
4. Drops entries on known hosting platform roots (`INFRA_ROOTS`)
5. Merges into `community/blocklist.json`

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Gear.png" width="22" height="22" /> Step 3 — Validation & Cleaning

`scripts/validate_and_clean.py` runs after every update:
- Removes invalid entries (malformed domains, raw IPs)
- Removes duplicates
- Filters against `allow/allowlist.json`
- Handles path-based entries and hosting platform subdomains
- Anomaly detection — warns if count drops >20% unexpectedly

Applied to: `list.json`, `community/blocklist.json`, `community/live_blocklist.json`, `community/content_live.json`, `dns/active_domains.json`, `dns/content_active.json`

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Satellite%20Antenna.png" width="22" height="22" /> Step 4 — DNS Verification

`dns/active_domains.py` checks each domain:
- A and AAAA record resolution
- Multiple resolvers: Cloudflare, Google, Quad9, OpenDNS
- 24h result cache — stable results skip re-checking
- Output: `dns/active_domains.json` — confirmed-live domains only

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Globe%20with%20Meridians.png" width="22" height="22" /> Step 5 — HTTP Content Verification

Separate validator checks actual page content:
- Makes HTTP requests to each domain
- Detects active phishing pages (not parked, not blank, not error)
- Cloaking-aware: sites serving clean pages to scanners may still appear in primary lists
- Output: `dns/content_active.json` (primary, 12h) · `community/content_live.json` (community, 24h)

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Card%20Index%20Dividers.png" width="22" height="22" /> Step 6 — Root List Building

`scripts/build_rootlist.py`:
1. Reads each source list
2. Extracts registrable root domain via `tldextract`
3. Drops hosting platform roots → `services_domains.json`
4. Drops allowlisted domains
5. Deduplicates and sorts
6. Writes JSON + TXT to `rootlist/`

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/File%20Folder.png" width="22" height="22" /> Step 7 — Format Generation

`scripts/json_to_txt.py` generates 6 formats per tier under `rootlist/formats/`:

| Format | Syntax |
|:-------|:-------|
| `domains.txt` | `evil.xyz` |
| `hosts.txt` | `0.0.0.0 evil.xyz` |
| `adblock.txt` | `\|\|evil.xyz^` |
| `dnsmasq.conf` | `address=/evil.xyz/0.0.0.0` |
| `unbound.conf` | `local-zone: "evil.xyz" always_nxdomain` |
| `rpz.zone` | `evil.xyz CNAME .` |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="22" height="22" /> Workflows

| Workflow | Trigger | What it does |
|:---------|:--------|:-------------|
| `rootlist.yml` | Every 2h (cron) | Full aggregation → validation → build → push |
| `on_list_update.yml` | Push to list files | Validate → rebuild formats → update stats |
| `purge.yml` | Manual dispatch / allowlist push | Remove domain from all lists |
| `update_stats.yml` | Scheduled | Update daily/weekly/monthly counters |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
