<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-pipeline.svg" width="900"/>
</div>

How a phishing domain goes from discovery to publication.

---

## Overview

```
Discovery → Ingestion → Validation → Enrichment → Distribution
```

---

## Step 1: Discovery

Sources:
- **Manual review** — PhishDestroy team monitoring Google Ads, social media (Telegram, Discord, X), CT logs, DNS
- **Community reports** — [@PhishDestroy_bot](https://t.me/PhishDestroy_bot) on Telegram
- **External feeds** — 13+ threat intelligence sources (see [Community Sources](Community-Sources))

---

## Step 2: Ingestion

**Primary list:**
Domains added directly to `list.json` after team review.

**Community list:**
`scripts/smart_aggregator.py` runs every 2 hours:
1. Fetches each configured source URL
2. Parses the feed (JSON array, plain text, hosts file, MetaMask format, Polkadot format, etc.)
3. Normalizes all entries — strips paths, lowercases, removes IPs
4. Drops entries that resolve to known hosting platform roots (`INFRA_ROOTS`)
5. Merges into `community/blocklist.json`

---

## Step 3: Validation & Cleaning

`scripts/validate_and_clean.py` runs after every update:
- Removes invalid entries (bad format, IPs)
- Removes duplicates
- Filters against `allow/allowlist.json` (false positives)
- Handles path-based entries and hosting platform subdomains correctly
- Anomaly detection: warns if count drops >20% unexpectedly

Applied to: `list.json`, `community/blocklist.json`, `community/live_blocklist.json`, `community/content_live.json`, `dns/active_domains.json`, `dns/content_active.json`

---

## Step 4: DNS Verification

`dns/active_domains.py` runs periodically:
- Checks each domain via DNS (A, AAAA records)
- Uses multiple resolvers: Cloudflare, Google, Quad9, OpenDNS
- 24h result cache to avoid re-checking stable results
- Outputs `dns/active_domains.json` — only confirmed-live domains

---

## Step 5: HTTP Content Verification

Separate validator checks actual page content:
- Makes HTTP requests to each domain
- Detects active phishing page (not parked, not blank, not cloaked)
- Outputs `dns/content_active.json` (primary, 12h) and `community/content_live.json` (community, 24h)

> Cloaking-aware: sites that serve clean pages to known scanner IPs may still appear in primary lists.

---

## Step 6: Root List Building

`scripts/build_rootlist.py`:
1. Reads each source list
2. Extracts registrable root domain via `tldextract`
3. Drops hosting platform roots (`INFRA_ROOTS`) — these go to `services_domains.json`
4. Drops allowlisted domains
5. Deduplicates and sorts
6. Writes JSON + TXT to `rootlist/`

---

## Step 7: Format Generation

`scripts/json_to_txt.py` generates 6 format files per list tier under `rootlist/formats/`:
- `domains.txt` — plain list
- `hosts.txt` — `0.0.0.0 domain` format
- `adblock.txt` — `||domain^` AdBlock syntax
- `dnsmasq.conf` — `address=/domain/0.0.0.0`
- `unbound.conf` — `local-zone: "domain" always_nxdomain`
- `rpz.zone` — `domain CNAME .`

---

## Step 8: Statistics & Badges

`scripts/update_counts.py` generates `count.json`, `active_count.json`, `content_active_count.json`, etc. — JSON endpoints consumed by shields.io badges in the README.

---

## Workflows

| Workflow | Trigger | What it does |
|:---------|:--------|:-------------|
| `rootlist.yml` | Every 2h (cron) | Full aggregation + validation + build + push |
| `on_list_update.yml` | Push to list files | Validate + rebuild formats + stats |
| `purge.yml` | Manual dispatch or allowlist push | Clean specific domain from all lists |
| `update_stats.yml` | Scheduled | Update daily/weekly/monthly counters |
