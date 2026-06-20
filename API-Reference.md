<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-api.svg" width="900"/>
</div>

**Base URL:** `https://api.destroy.tools` — free, open, no API key required.

---

## Endpoints

| Method | Endpoint | Description |
|:------:|:---------|:------------|
| `GET` | `/v1/check?domain=` | Single domain check |
| `POST` | `/v1/check/bulk` | Bulk check up to 500 domains |
| `GET` | `/v1/search?q=` | Keyword search across blocklisted domains |
| `GET` | `/v1/feed/{list}` | Download full feed (`primary`, `community`, `active`) |
| `GET` | `/v1/stats` | Live statistics and domain counts |

---

## Single Domain Check

```bash
curl "https://api.destroy.tools/v1/check?domain=suspicious-site.xyz"
```

Response:
```json
{
  "domain": "suspicious-site.xyz",
  "threat": true,
  "severity": "critical",
  "risk_score": 85,
  "sources": ["primary", "community"],
  "dns_active": true
}
```

---

## Bulk Check

```bash
curl -X POST "https://api.destroy.tools/v1/check/bulk" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["site1.com", "site2.xyz", "site3.top"]}'
```

Up to **500 domains per request**.

---

## Threat Scoring

Every domain gets a risk score (0–100):

| Signal | Points |
|:-------|:------:|
| In primary (curated) list | +40 |
| In community list | +20 |
| DNS currently active | +30 |
| Confirmed by multiple sources | +10 |
| Suspicious keywords (wallet, airdrop, metamask…) | +5 each |
| Risky TLD (.xyz, .top, .club, .icu…) | +5 |

| Score | Severity |
|:-----:|:---------|
| 70–100 | Critical |
| 40–69 | High |
| 20–39 | Medium |
| 1–19 | Low |

---

## Code Examples

**Python:**
```python
import requests

def check_domain(domain: str) -> dict:
    r = requests.get(f"https://api.destroy.tools/v1/check?domain={domain}")
    return r.json()

result = check_domain("suspicious-site.xyz")
if result["threat"]:
    print(f"BLOCKED — {result['severity']} (score: {result['risk_score']})")
```

**JavaScript:**
```javascript
async function checkDomain(domain) {
  const r = await fetch(`https://api.destroy.tools/v1/check?domain=${domain}`);
  const data = await r.json();
  if (data.threat) {
    console.warn(`PHISHING: ${data.severity} (score: ${data.risk_score})`);
  }
  return data;
}
```

**Bulk Python:**
```python
import requests

domains = ["site1.com", "site2.xyz", "site3.top"]
r = requests.post(
    "https://api.destroy.tools/v1/check/bulk",
    json={"domains": domains}
)
for result in r.json():
    if result["threat"]:
        print(f"{result['domain']} — {result['severity']}")
```
