<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&text=API+Reference&fontColor=ffffff&animation=fadeIn&fontSize=44&desc=Free+%C2%B7+No+key+required+%C2%B7+api.destroy.tools&descAlignY=62&descSize=16" width="100%"/>

<p align="center">
<img src="https://img.shields.io/badge/Base%20URL-api.destroy.tools-FF0000?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Auth-None%20required-00AA00?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Rate%20Limit-Open-0088FF?style=for-the-badge"/>
</p>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Satellite%20Antenna.png" width="22" height="22" /> Endpoints

| Method | Endpoint | Description |
|:------:|:---------|:------------|
| `GET` | `/v1/check?domain=` | Single domain lookup |
| `POST` | `/v1/check/bulk` | Bulk check up to 500 domains |
| `GET` | `/v1/search?q=` | Keyword search across blocked domains |
| `GET` | `/v1/feed/{list}` | Download full feed (`primary`, `community`, `active`) |
| `GET` | `/v1/stats` | Live statistics |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Magnifying%20Glass%20Tilted%20Right.png" width="22" height="22" /> Single Domain Check

```bash
curl "https://api.destroy.tools/v1/check?domain=suspicious-site.xyz"
```

**Response:**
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
| 70–100 | 🔴 Critical |
| 40–69 | 🟠 High |
| 20–39 | 🟡 Medium |
| 1–19 | 🟢 Low |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals%20and%20Nature/Snake.png" width="22" height="22" /> Code Examples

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

**JavaScript:**
```javascript
async function checkDomain(domain) {
  const r = await fetch(`https://api.destroy.tools/v1/check?domain=${domain}`);
  const data = await r.json();
  if (data.threat) console.warn(`PHISHING: ${data.severity} (${data.risk_score})`);
  return data;
}
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
