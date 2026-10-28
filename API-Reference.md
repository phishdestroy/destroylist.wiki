<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&fontColor=ffffff&animation=fadeIn&text=API+Reference&fontSize=44&desc=Free+%C2%B7+No+key+required+%C2%B7+api.destroy.tools&descAlignY=62&descSize=16" width="100%"/>

<p align="center">
<img src="https://img.shields.io/badge/Base%20URL-api.destroy.tools-FF0000?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Auth-None%20required-00AA00?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Rate%20Limits-Per%20IP-0088FF?style=for-the-badge"/>
</p>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

The [OpenAPI specification](https://api.destroy.tools/openapi.json) is the current contract. No API key is required. Per-IP quotas are **300 data units/minute**; intelligence routes have **30 units/minute and 1,000/day**. Costs vary by endpoint. On HTTP 429, respect `Retry-After`.

Confirmed additions and deletions reach the API within about a minute; repository changes synchronize within minutes. A full re-read runs daily. Source feeds have their own refresh schedules.

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Satellite%20Antenna.png" width="22" height="22" /> Endpoints

| Method | Endpoint | Description |
|:------:|:---------|:------------|
| `GET` | `/v1/check?domain=` | Single domain lookup |
| `POST` | `/v1/check/bulk` | Bulk check up to 500 domains |
| `GET` | `/v1/search?q=` | Keyword search across blocked domains |
| `GET` | `/v1/feed/{list}` | Download full feed (`primary`, `community`, and their `_active` / `_content` subsets) |
| `GET` | `/v1/stats` | Live statistics |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Magnifying%20Glass%20Tilted%20Right.png" width="22" height="22" /> Single Domain Check

```bash
curl "https://api.destroy.tools/v1/check?domain=suspicious-site.xyz"
```

**Illustrative listed-domain response:**
```json
{
  "domain": "suspicious-site.xyz",
  "threat": true,
  "severity": "critical",
  "risk_score": 85,
  "listed_in": "confirmed_and_community",
  "lists": {"primary": true, "community": true, "primary_active": true},
  "active": true,
  "serving": false,
  "flags": ["curated_blocklist", "community_reported", "dns_active", "multi_source"],
  "matched_domain": "suspicious-site.xyz",
  "checked_at": "2026-10-28T00:00:00.000Z"
}
```

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Card%20Index%20Dividers.png" width="22" height="22" /> Bulk Check

```bash
curl -X POST "https://api.destroy.tools/v1/check/bulk" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["site1.com", "site2.xyz", "site3.top"]}'
```

Up to **500 domains per request**.

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Bar%20Chart.png" width="22" height="22" /> Threat Scoring

Listed-domain results include `risk_score` (0–100), `severity`, `lists` and `flags`. The API evaluates curated/community listings, liveness, multiple sources and naming patterns. Use the returned verdict rather than reconstructing it from a hardcoded table of weights.

Severity values are **critical**, **high**, **medium** and **low**. Unlisted names may return separate `heuristic_score` and `heuristic_flags` fields. An unlisted result is not a safety guarantee. Response shapes and supported fields are documented in the [OpenAPI specification](https://api.destroy.tools/openapi.json).

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals%20and%20Nature/Snake.png" width="22" height="22" /> Code Examples

**Python:**
```python
import requests

def check_domain(domain: str) -> dict:
    r = requests.get("https://api.destroy.tools/v1/check", params={"domain": domain}, timeout=30)
    r.raise_for_status()
    return r.json()

result = check_domain("suspicious-site.xyz")
if result["threat"]:
    print(f"BLOCKED — {result['severity']} (score: {result['risk_score']})")
```

**Bulk Python:**
```python
import requests

domains = ["site1.com", "site2.xyz", "site3.top"]
r = requests.post(
    "https://api.destroy.tools/v1/check/bulk",
    json={"domains": domains},
    timeout=30,
)
r.raise_for_status()
for domain, result in r.json()["results"].items():
    if result.get("threat"):
        print(f"{domain} — {result.get('severity', 'listed')}")
```

**JavaScript:**
```javascript
async function checkDomain(domain) {
  const r = await fetch(`https://api.destroy.tools/v1/check?domain=${encodeURIComponent(domain)}`);
  if (!r.ok) throw new Error(`API returned HTTP ${r.status}`);
  const data = await r.json();
  if (data.threat) console.warn(`PHISHING: ${data.severity} (${data.risk_score})`);
  return data;
}
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
