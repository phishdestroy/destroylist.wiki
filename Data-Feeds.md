<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-feeds.svg" width="900"/>
</div>

All feeds are plain JSON arrays of domain strings unless noted otherwise.

---

## Feed Tiers

### Primary (Curated by PhishDestroy)

| Feed | File | Update | Description |
|:-----|:-----|:------:|:------------|
| Primary | `list.json` | Real-time | Full curated phishing domain list |
| Primary DNS | `dns/active_domains.json` | Every 2h | DNS-verified active subset of Primary |
| Primary Content | `dns/content_active.json` | Every 12h | HTTP content-verified — phishing page confirmed |

### Community (Aggregated)

| Feed | File | Update | Description |
|:-----|:-----|:------:|:------------|
| Community | `community/blocklist.json` | Every 2h | Aggregated from 13+ external sources |
| Community DNS | `community/live_blocklist.json` | Every 2h | DNS-verified active subset of Community |
| Community Content | `community/content_live.json` | Every 24h | HTTP content-verified community subset |

### Allowlist

| Feed | File | Description |
|:-----|:-----|:------------|
| Allowlist | `allow/allowlist.json` | False-positive protection — domains never blocked |

---

## Download Links

| Feed | JSON | TXT |
|:-----|:----:|:---:|
| Primary | [list.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json) | [list.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt) |
| Primary DNS | [active_domains.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/active_domains.json) | [active_domains.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/active_domains.txt) |
| Primary Content | [content_active.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/content_active.json) | [content_active.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/content_active.txt) |
| Community | [blocklist.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/blocklist.json) | [blocklist.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/blocklist.txt) |
| Community DNS | [live_blocklist.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/live_blocklist.json) | [live_blocklist.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/live_blocklist.txt) |
| Community Content | [content_live.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/content_live.json) | [content_live.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/content_live.txt) |

---

## Which Feed to Use

| Use case | Recommended feed |
|:---------|:----------------|
| General DNS/firewall blocking | `dns/active_domains.json` — DNS-verified, lower false positives |
| Maximum coverage | `list.json` + `community/blocklist.json` |
| Confirmed active phishing pages | `dns/content_active.json` |
| SIEM / threat intel enrichment | API — [api.destroy.tools](https://api.destroy.tools) |
| Root-domain blocking (pfSense, BIND) | See [Root Lists](Root-Lists) |

> **Cloaking warning:** Scammers use cloaking to show clean pages to bots. A domain absent from content-verified feeds is NOT necessarily safe — use primary or community lists for full coverage.

---

## Format Files

Each feed is also available in 6 ready-to-use formats under `rootlist/formats/`:

| Format | File | Use with |
|:-------|:-----|:---------|
| Plain domains | `domains.txt` | Custom scripts, any tool |
| Hosts | `hosts.txt` | Pi-hole, `/etc/hosts`, Windows |
| AdBlock | `adblock.txt` | uBlock Origin, AdGuard |
| Dnsmasq | `dnsmasq.conf` | dnsmasq, Pi-hole |
| Unbound | `unbound.conf` | pfSense, OPNsense |
| RPZ | `rpz.zone` | BIND, Knot DNS |

Available for: `primary/`, `primary_active/`, `community/`, `community_active/`

See [Integration](Integration) for subscribe URLs and setup instructions.
