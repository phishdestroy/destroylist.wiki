<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-home.svg" width="900"/>
</div>

**PhishDestroy** — real-time phishing and scam domain threat intelligence, operating since 2019.

Destroylist is the open data layer: every domain we discover, verify, report to registrars, and publish here automatically.

---

## Navigation

| Page | What's inside |
|:-----|:--------------|
| [Data Feeds](Data-Feeds) | All lists, formats, update schedules, download links |
| [Root Lists](Root-Lists) | Registrable root domains — what they are and when to use them |
| [Integration](Integration) | Pi-hole, AdGuard, uBlock, pfSense, BIND, Python, curl |
| [API Reference](API-Reference) | Live API endpoints, scoring, bulk check, examples |
| [Data Pipeline](Data-Pipeline) | How domains flow from discovery to publication |
| [Community Sources](Community-Sources) | The 13+ feeds we aggregate and how they're processed |
| [Reporting](Reporting) | How to report a phishing domain (bot, API, GitHub) |
| [Appeals](Appeals) | False positive? How to get a domain removed fast |

---

## What This Is

A continuously updated blocklist in multiple formats — for DNS resolvers, firewalls, browser extensions, and security tooling.

Three data tiers:

**Primary** — domains curated and verified directly by PhishDestroy. Real-time updates.

**Community** — aggregated from 13+ external threat intelligence feeds. Synced every 2 hours. Filtered and deduplicated automatically.

**Content-Verified** — subset of both tiers where active phishing page content was confirmed via HTTP. Tightest signal, slowest update.

---

## Quick Links

- Repository: [github.com/phishdestroy/destroylist](https://github.com/phishdestroy/destroylist)
- API: [api.destroy.tools](https://api.destroy.tools)
- Report bot: [@PhishDestroy_bot](https://t.me/PhishDestroy_bot)
- Telegram channel: [@destroy_phish](https://t.me/destroy_phish)
- Website: [phishdestroy.io](https://phishdestroy.io)
- Appeals: [phishdestroy.io/appeals](https://phishdestroy.io/appeals)
