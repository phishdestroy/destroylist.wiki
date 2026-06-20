<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&text=Integration+Guide&fontColor=ffffff&animation=fadeIn&fontSize=40&desc=Add+PhishDestroy+to+your+stack&descAlignY=62&descSize=16" width="100%"/>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Puzzle%20Piece.png" width="22" height="22" /> Pi-hole

```bash
sudo pihole -a adlist add https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/hosts.txt
sudo pihole -g
```

Or via web UI: **Group Management → Adlists → Add**

| List | URL |
|:-----|:----|
| Primary (hosts) | `https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/hosts.txt` |
| Community (hosts) | `https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/hosts.txt` |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Shield.png" width="22" height="22" /> AdGuard Home

1. **Settings → DNS blocklists → Add blocklist → Add a custom list**
2. Name: `PhishDestroy Primary`
3. URL:
```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/hosts.txt
```

For maximum coverage add Community too:
```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/hosts.txt
```

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Laptop.png" width="22" height="22" /> uBlock Origin / AdGuard Browser

1. Open extension settings → **Filter lists → Import**
2. Add URL:
```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/adblock.txt
```

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Gear.png" width="22" height="22" /> DNS Resolvers

**Unbound** (`unbound.conf`):
```bash
include: "/etc/unbound/phishdestroy.conf"
```
Download: `https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/unbound.conf`

**Dnsmasq**:
```bash
conf-file=/etc/dnsmasq.d/phishdestroy.conf
```
Download: `https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/dnsmasq.conf`

**BIND RPZ**:
```bind
response-policy { zone "phishdestroy.rpz"; };
```
Download: `https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/rpz.zone`

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals%20and%20Nature/Snake.png" width="22" height="22" /> Python

```python
import requests

def load_blocklist() -> set:
    r = requests.get("https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json")
    return set(r.json())

def is_phishing(domain: str, blocklist: set) -> bool:
    parts = domain.lower().split(".")
    for i in range(len(parts)):
        if ".".join(parts[i:]) in blocklist:
            return True
    return False

blocklist = load_blocklist()
print(is_phishing("scam-site.xyz", blocklist))  # True / False
```

Or use the [API](API-Reference) for single lookups without downloading the full list.

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Globe%20with%20Meridians.png" width="22" height="22" /> JavaScript / Node.js

```javascript
const res = await fetch("https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json");
const blocklist = new Set(await res.json());

function isPhishing(domain) {
  const parts = domain.toLowerCase().split(".");
  return parts.some((_, i) => blocklist.has(parts.slice(i).join(".")));
}
```

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="22" height="22" /> GitHub Actions — Auto-update

```yaml
name: Update PhishDestroy Blocklist
on:
  schedule:
    - cron: '0 */6 * * *'
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Download PhishDestroy list
        run: |
          curl -sSL https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json \
            -o phishing.json
          echo "Loaded $(jq '. | length' phishing.json) domains"
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
