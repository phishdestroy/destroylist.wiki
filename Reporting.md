<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-reporting.svg" width="900"/>
</div>

---

## Methods

### Telegram Bot — Fastest

Send the domain or URL to [@PhishDestroy_bot](https://t.me/PhishDestroy_bot).

The bot reviews, scans, and adds confirmed domains to `list.json` automatically.

**Scoring system:**

| Action | Points |
|:-------|:------:|
| Correct report (confirmed phishing) | +1 |
| Incorrect report (false positive) | −2 |
| False positive with Trusted status | Reset to 0 |

At **100 points** you unlock:
- Auto-approval — confirmed reports go live without manual review
- Batch report — submit multiple domains at once

### API

```bash
curl "https://api.destroy.tools/v1/check?domain=suspicious-site.xyz"
```

Full API docs: [API Reference](API-Reference)

### GitHub Issue

[Open a Blocklist Addition issue](https://github.com/phishdestroy/destroylist/issues/new?template=blocklist-addition.yml)

Reviewed manually — slower than the bot but useful for submitting evidence or batch requests.

---

## What to Include

- The domain or full URL
- Evidence if available: screenshot, VirusTotal link, URLScan result, transaction hash for crypto drainers

The more evidence, the faster the review.

---

## Response Time

| Stage | Time |
|:------|:----:|
| Bot acknowledgment | Instant |
| Initial automated scan | 2–5 min |
| Verification | 10–15 min |
| Live in blocklist | < 1 hour |
| Registrar abuse report sent | Same day |

---

## What Happens After Submission

1. Domain scanned across DNS, VirusTotal, URLScan, and internal heuristics
2. If confirmed — added to `list.json`
3. Formal abuse complaint sent to registrar and hosting provider
4. Domain published to all feeds and announced on Telegram channel
5. Evidence archived internally for law enforcement use

---

## Reporting Community Sources

Community list domains come from external feeds — we don't control them directly. If a domain in `community/blocklist.json` is a false positive:

- Report to the original source (see [Community Sources](Community-Sources) for links)
- It will be removed from our community feed on the next sync
- Or [submit an appeal](Appeals) to add it to our allowlist immediately
