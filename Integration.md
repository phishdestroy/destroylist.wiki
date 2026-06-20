<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-integration.svg" width="900"/>
</div>

---

## Pi-hole

Settings → Blocklists → Add:

```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/hosts.txt
```

Then update gravity:
```bash
pihole -g
```

For maximum coverage add community too:
```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/hosts.txt
```

---

## AdGuard Home

Filters → DNS Blocklists → Add blocklist:

```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/adblock.txt
```

Name: `PhishDestroy Primary`

---

## uBlock Origin

Settings → Filter lists → Import:

```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/adblock.txt
```

---

## pfSense / OPNsense (Unbound)

```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/unbound.conf
```

---

## BIND / Knot DNS (RPZ)

```
https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/rpz.zone
```

---

## Dnsmasq

```bash
curl -fsSL https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/dnsmasq.conf \
  -o /etc/dnsmasq.d/phishdestroy.conf
systemctl reload dnsmasq
```

---

## All Format URLs

| Format | Primary Active | Community Active |
|:-------|:--------------|:----------------|
| Hosts | [hosts.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/hosts.txt) | [hosts.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/hosts.txt) |
| AdBlock | [adblock.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/adblock.txt) | [adblock.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/adblock.txt) |
| Dnsmasq | [dnsmasq.conf](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/dnsmasq.conf) | [dnsmasq.conf](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/dnsmasq.conf) |
| Unbound | [unbound.conf](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/unbound.conf) | [unbound.conf](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/unbound.conf) |
| RPZ | [rpz.zone](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/rpz.zone) | [rpz.zone](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/rpz.zone) |
| Domains | [domains.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/primary_active/domains.txt) | [domains.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/formats/community_active/domains.txt) |

---

## Python

```python
import requests

blocklist = set(requests.get(
    "https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json"
).json())

def is_phishing(domain: str) -> bool:
    domain = domain.lower().strip()
    if domain in blocklist:
        return True
    parts = domain.split(".")
    for i in range(1, len(parts) - 1):
        if ".".join(parts[i:]) in blocklist:
            return True
    return False
```

Or use the [API](API-Reference) for real-time scoring without downloading the full list.

---

## curl

```bash
# Download plain list
curl -fsSL https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt -o phishdestroy.txt

# Check if domain is listed
curl -fsSL https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt | grep -q "^suspicious-site.com$" && echo BLOCKED
```

---

## GitHub Actions (auto-update)

```yaml
name: Update PhishDestroy blocklist
on:
  schedule:
    - cron: '0 */6 * * *'
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - name: Download latest list
        run: |
          curl -fsSL https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json \
            -o phishdestroy.json
          echo "Domains: $(jq length phishdestroy.json)"
```
