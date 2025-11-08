<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PhishDestroy - Phishing Domain Blocklist</h1>
<p><img src="https://img.shields.io/badge/Domains-40,000+-red?style=for-the-badge" alt="Domains">
<img src="https://img.shields.io/badge/Updated-Daily-green?style=for-the-badge" alt="Updated">
<img src="https://img.shields.io/badge/Formats-7-blue?style=for-the-badge" alt="Format"></p>
<p>Community-driven phishing domain blocklist with real-time updates.</p>
<p><a href="https://t.me/destroy_phish">Telegram Channel</a> • <a href="https://t.me/PhishDestroy_bot">Report Phishing Bot</a> • <a href="https://phishdestroy.io/">Website</a></p>
<hr>
<h2>Available Blocklists</h2>
<h3>Main Lists</h3>

List | Description | Format | Update Frequency
-- | -- | -- | --
list.json | Complete phishing database | JSON array | Every commit
list.txt | Plain text list | One per line | Every commit


<hr>
<h2>How to Use</h2>
<h3>Pi-hole</h3>
<p>Add to your blocklists:</p>
<pre><code class="language-bash"># Via command line
sudo pihole -a adlist add https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt
sudo pihole -g

# Or add via Admin Panel &gt; Group Management &gt; Adlists
</code></pre>
<h3>AdGuard Home</h3>
<ol>
<li>Go to <strong>Filters</strong> → <strong>DNS blocklists</strong></li>
<li>Click <strong>Add blocklist</strong> → <strong>Add a custom list</strong></li>
<li>Enter URL: <code>https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/adblock.txt</code></li>
<li>Name: <code>PhishDestroy</code></li>
</ol>
<h3>uBlock Origin</h3>
<ol>
<li>Open uBlock settings</li>
<li>Go to <strong>Filter lists</strong> tab</li>
<li>Scroll to <strong>Import</strong></li>
<li>Add: <code>https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/adblock.txt</code></li>
</ol>
<h3>pfSense pfBlockerNG</h3>
<ol>
<li>Go to <strong>Firewall</strong> → <strong>pfBlockerNG</strong> → <strong>DNSBL</strong></li>
<li>Add new DNSBL feed:
<ul>
<li><strong>URL</strong>: <code>https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/domains.txt</code></li>
<li><strong>Header/Label</strong>: PhishDestroy</li>
</ul>
</li>
</ol>
<h3>Windows Hosts File</h3>
<pre><code class="language-powershell"># Run as Administrator
$url = "https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt"
$hosts = (Invoke-WebRequest -Uri $url).Content
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value $hosts
</code></pre>
<h3>Linux/Mac Hosts File</h3>
<pre><code class="language-bash"># Backup original
sudo cp /etc/hosts /etc/hosts.backup

# Append PhishDestroy list
curl -s https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt | sudo tee -a /etc/hosts
</code></pre>
<h3>Python Script</h3>
<pre><code class="language-python">import requests
import json

# Download list
response = requests.get('https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json')
phishing_domains = set(response.json())

# Check if domain is phishing
def check_domain(domain):
    if domain in phishing_domains:
        return True
    # Check if subdomain of phishing domain
    parts = domain.split('.')
    for i in range(1, len(parts)):
        parent = '.'.join(parts[i:])
        if parent in phishing_domains:
            return True
    return False

# Usage
domain = input("Enter domain to check: ")
if check_domain(domain):
    print(f"⚠️ {domain} is a known phishing domain!")
else:
    print(f"✅ {domain} is not in our database")
</code></pre>
<h3>Nginx Blocking</h3>
<pre><code class="language-nginx"># Download list to map file
# wget -O /etc/nginx/phishing.map https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt

# nginx.conf
map $host $blocked_domain {
    include /etc/nginx/phishing.map;
}

server {
    if ($blocked_domain) {
        return 444;
    }
}
</code></pre>
<h3>DNS Server (Unbound)</h3>
<pre><code class="language-bash">#!/bin/bash
# Update script for Unbound

wget -O - https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/domains.txt | \
awk '{print "local-zone: \""$1"\" always_nxdomain"}' &gt; /etc/unbound/phishdestroy.conf

# Add to unbound.conf:
# include: "/etc/unbound/phishdestroy.conf"

unbound-control reload
</code></pre>
<hr>
<h2>Data Sources</h2>
<p>PhishDestroy aggregates data from multiple sources:</p>
<ul>
<li><strong>MetaMask/eth-phishing-detect</strong> - Crypto phishing domains</li>
<li><strong>mitchellkrogza/Phishing.Database</strong> - Large phishing database</li>
<li><strong>PhishTank</strong> - Community-reported phishing</li>
<li><strong>OpenPhish</strong> - Automated phishing detection</li>
<li><strong>URLhaus</strong> - Malware distribution sites</li>
<li><strong>Community Reports</strong> - Via Telegram bot <a href="https://t.me/PhishDestroy_bot">@PhishDestroy_bot</a></li>
<li><strong>Manual Research</strong> - Security team findings</li>
</ul>
<hr>
<h2>Report Phishing Domain</h2>
<p>Found a phishing site? Report it:</p>
<ol>
<li><strong>Telegram Bot</strong>: Send domain to <a href="https://t.me/PhishDestroy_bot">@PhishDestroy_bot</a></li>
<li><strong>GitHub Issue</strong>: <a href="https://github.com/phishdestroy/destroylist/issues/new">Create issue</a></li>
<li><strong>Website</strong>: <a href="https://phishdestroy.io/report">phishdestroy.io/report</a></li>
</ol>
<p>Include:</p>
<ul>
<li>Domain/URL</li>
<li>Screenshot (if possible)</li>
<li>Target brand being impersonated</li>
<li>Where you found it</li>
</ul>
<hr>
<h2>False Positive?</h2>
<p>If your domain was incorrectly flagged:</p>
<ol>
<li>Submit removal request: <a href="https://phishdestroy.io/appeals">phishdestroy.io/appeals</a></li>
<li>Or create <a href="https://github.com/phishdestroy/destroylist/issues">GitHub issue</a> with:
<ul>
<li>Your domain</li>
<li>Proof of ownership</li>
<li>Explanation of legitimate use</li>
</ul>
</li>
</ol>
<p>We review appeals within 24-48 hours.</p>
<hr>
<h2>Automation</h2>
<h3>GitHub Actions Daily Update</h3>
<pre><code class="language-yaml">name: Update PhishDestroy Blocklist
on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Download latest blocklist
        run: |
          wget -O blocklist.txt https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt
          echo "Downloaded $(wc -l &lt; blocklist.txt) domains"
      
      - name: Process blocklist
        run: |
          # Your processing logic here
          sort -u blocklist.txt -o blocklist.txt
</code></pre>
<h3>Automatic Updates (Linux)</h3>
<pre><code class="language-bash">#!/bin/bash
# /etc/cron.daily/phishdestroy-update

BLOCKLIST_URL="https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt"
HOSTS_FILE="/etc/hosts"
TEMP_FILE="/tmp/phishdestroy.txt"

# Download latest
wget -q -O "$TEMP_FILE" "$BLOCKLIST_URL"

if [ -s "$TEMP_FILE" ]; then
    # Remove old PhishDestroy entries
    sed -i '/# PhishDestroy/,/# End PhishDestroy/d' "$HOSTS_FILE"
    
    # Add new entries
    echo "# PhishDestroy Blocklist" &gt;&gt; "$HOSTS_FILE"
    cat "$TEMP_FILE" &gt;&gt; "$HOSTS_FILE"
    echo "# End PhishDestroy" &gt;&gt; "$HOSTS_FILE"
    
    # Restart DNS cache
    systemctl restart systemd-resolved 2&gt;/dev/null || service dnsmasq restart 2&gt;/dev/null
fi

rm -f "$TEMP_FILE"
</code></pre>
<hr>
<h2>Statistics</h2>
<ul>
<li><strong>Active Domains</strong>: ~40,000</li>
<li><strong>Total Processed</strong>: 500,000+</li>
<li><strong>Daily Additions</strong>: 500-1,000</li>
<li><strong>False Positive Rate</strong>: &lt;0.1%</li>
<li><strong>Sources Monitored</strong>: 50+</li>
<li><strong>Update Frequency</strong>: Continuous</li>
</ul>
<hr>
<h2>Contributing</h2>
<p>Help us fight phishing:</p>
<ol>
<li><strong>Report domains</strong> via Telegram bot</li>
<li><strong>Submit pull requests</strong> with new domains</li>
<li><strong>Share the project</strong> with others</li>
<li><strong>Integrate</strong> into your security tools</li>
<li><strong>Provide feedback</strong> on false positives</li>
</ol>
<hr>
<h2>Links</h2>
<ul>
<li><strong>Repository</strong>: <a href="https://github.com/phishdestroy/destroylist">github.com/phishdestroy/destroylist</a></li>
<li><strong>Telegram Channel</strong>: <a href="https://t.me/destroy_phish">@destroy_phish</a></li>
<li><strong>Report Bot</strong>: <a href="https://t.me/PhishDestroy_bot">@PhishDestroy_bot</a></li>
<li><strong>Website</strong>: <a href="https://phishdestroy.io/">phishdestroy.io</a></li>
<li><strong>Twitter</strong>: <a href="https://x.com/Phish_Destroy">@Phish_Destroy</a></li>
</ul>
<hr>
<h2>License</h2>
<p>MIT License - Free to use in any project, commercial or non-commercial.</p>
<hr>
<p><em>Maintained by the PhishDestroy team. Together we make the internet safer.</em></p></body></html><!--EndFragment-->
</body>
</html>
# PhishDestroy - Phishing Domain Blocklist

![Domains](https://img.shields.io/badge/Domains-40,000+-red?style=for-the-badge)
![Updated](https://img.shields.io/badge/Updated-Daily-green?style=for-the-badge)
![Format](https://img.shields.io/badge/Formats-7-blue?style=for-the-badge)

Community-driven phishing domain blocklist with real-time updates.

[[Telegram Channel](https://t.me/destroy_phish)](https://t.me/destroy_phish) • [[Report Phishing Bot](https://t.me/PhishDestroy_bot)](https://t.me/PhishDestroy_bot) • [[Website](https://phishdestroy.io/)](https://phishdestroy.io)

---

## Available Blocklists

### Main Lists

| List | Description | Format | Update Frequency |
|------|-------------|--------|------------------|
| [[list.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json) | Complete phishing database | JSON array | Every commit |
| [[list.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt) | Plain text list | One per line | Every commit |

### DNS Blocking Formats

| Format | File | Use With |
|--------|------|----------|
| **Hosts** | [[hosts.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt) | Pi-hole, Windows/Linux hosts file |
| **AdBlock** | [[adblock.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/adblock.txt)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/adblock.txt) | uBlock Origin, AdBlock Plus |
| **Domains** | [[domains.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/domains.txt)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/domains.txt) | Pi-hole, AdGuard Home, DNSmasq |
| **RPZ** | [[rpz.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/rpz.txt)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/rpz.txt) | BIND Response Policy Zones |
| **Wildcards** | [[wildcard.txt](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/wildcard.txt)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/wildcard.txt) | DNSmasq wildcard blocking |

### Active Domains Only

| List | Description | Note |
|------|-------------|------|
| [[active_domains.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/active_domains.json)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/active_domains.json) | DNS-verified active domains | Checked daily |

### Community Aggregated

| List | Sources | Update |
|------|---------|--------|
| [[blocklist.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/blocklist.json)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/blocklist.json) | MetaMask, PhishTank, OpenPhish + others | Hourly |
| [[live_blocklist.json](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/live_blocklist.json)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/community/live_blocklist.json) | Same as above but DNS-verified | Hourly |

---

## How to Use

### Pi-hole

Add to your blocklists:
```bash
# Via command line
sudo pihole -a adlist add https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt
sudo pihole -g

# Or add via Admin Panel > Group Management > Adlists
```

### AdGuard Home

1. Go to **Filters** → **DNS blocklists**
2. Click **Add blocklist** → **Add a custom list**
3. Enter URL: `https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/adblock.txt`
4. Name: `PhishDestroy`

### uBlock Origin

1. Open uBlock settings
2. Go to **Filter lists** tab
3. Scroll to **Import**
4. Add: `https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/adblock.txt`

### pfSense pfBlockerNG

1. Go to **Firewall** → **pfBlockerNG** → **DNSBL**
2. Add new DNSBL feed:
   - **URL**: `https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/domains.txt`
   - **Header/Label**: PhishDestroy

### Windows Hosts File

```powershell
# Run as Administrator
$url = "https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt"
$hosts = (Invoke-WebRequest -Uri $url).Content
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value $hosts
```

### Linux/Mac Hosts File

```bash
# Backup original
sudo cp /etc/hosts /etc/hosts.backup

# Append PhishDestroy list
curl -s https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt | sudo tee -a /etc/hosts
```

### Python Script

```python
import requests
import json

# Download list
response = requests.get('https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.json')
phishing_domains = set(response.json())

# Check if domain is phishing
def check_domain(domain):
    if domain in phishing_domains:
        return True
    # Check if subdomain of phishing domain
    parts = domain.split('.')
    for i in range(1, len(parts)):
        parent = '.'.join(parts[i:])
        if parent in phishing_domains:
            return True
    return False

# Usage
domain = input("Enter domain to check: ")
if check_domain(domain):
    print(f"⚠️ {domain} is a known phishing domain!")
else:
    print(f"✅ {domain} is not in our database")
```

### Nginx Blocking

```nginx
# Download list to map file
# wget -O /etc/nginx/phishing.map https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt

# nginx.conf
map $host $blocked_domain {
    include /etc/nginx/phishing.map;
}

server {
    if ($blocked_domain) {
        return 444;
    }
}
```

### DNS Server (Unbound)

```bash
#!/bin/bash
# Update script for Unbound

wget -O - https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/domains.txt | \
awk '{print "local-zone: \""$1"\" always_nxdomain"}' > /etc/unbound/phishdestroy.conf

# Add to unbound.conf:
# include: "/etc/unbound/phishdestroy.conf"

unbound-control reload
```

---

## Data Sources

PhishDestroy aggregates data from multiple sources:

- **MetaMask/eth-phishing-detect** - Crypto phishing domains
- **mitchellkrogza/Phishing.Database** - Large phishing database
- **PhishTank** - Community-reported phishing
- **OpenPhish** - Automated phishing detection
- **URLhaus** - Malware distribution sites
- **Community Reports** - Via Telegram bot [[@PhishDestroy_bot](https://t.me/PhishDestroy_bot)](https://t.me/PhishDestroy_bot)
- **Manual Research** - Security team findings

---

## Report Phishing Domain

Found a phishing site? Report it:

1. **Telegram Bot**: Send domain to [[@PhishDestroy_bot](https://t.me/PhishDestroy_bot)](https://t.me/PhishDestroy_bot)
2. **GitHub Issue**: [[Create issue](https://github.com/phishdestroy/destroylist/issues/new)](https://github.com/phishdestroy/destroylist/issues/new)
3. **Website**: [[phishdestroy.io/report](https://phishdestroy.io/report)](https://phishdestroy.io/report)

Include:
- Domain/URL
- Screenshot (if possible)
- Target brand being impersonated
- Where you found it

---

## False Positive?

If your domain was incorrectly flagged:

1. Submit removal request: [[phishdestroy.io/appeals](https://phishdestroy.io/appeals)](https://phishdestroy.io/appeals)
2. Or create [[GitHub issue](https://github.com/phishdestroy/destroylist/issues)](https://github.com/phishdestroy/destroylist/issues) with:
   - Your domain
   - Proof of ownership
   - Explanation of legitimate use

We review appeals within 24-48 hours.

---

## Automation

### GitHub Actions Daily Update

```yaml
name: Update PhishDestroy Blocklist
on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Download latest blocklist
        run: |
          wget -O blocklist.txt https://raw.githubusercontent.com/phishdestroy/destroylist/main/list.txt
          echo "Downloaded $(wc -l < blocklist.txt) domains"
      
      - name: Process blocklist
        run: |
          # Your processing logic here
          sort -u blocklist.txt -o blocklist.txt
```

### Automatic Updates (Linux)

```bash
#!/bin/bash
# /etc/cron.daily/phishdestroy-update

BLOCKLIST_URL="https://raw.githubusercontent.com/phishdestroy/destroylist/main/dns/hosts.txt"
HOSTS_FILE="/etc/hosts"
TEMP_FILE="/tmp/phishdestroy.txt"

# Download latest
wget -q -O "$TEMP_FILE" "$BLOCKLIST_URL"

if [ -s "$TEMP_FILE" ]; then
    # Remove old PhishDestroy entries
    sed -i '/# PhishDestroy/,/# End PhishDestroy/d' "$HOSTS_FILE"
    
    # Add new entries
    echo "# PhishDestroy Blocklist" >> "$HOSTS_FILE"
    cat "$TEMP_FILE" >> "$HOSTS_FILE"
    echo "# End PhishDestroy" >> "$HOSTS_FILE"
    
    # Restart DNS cache
    systemctl restart systemd-resolved 2>/dev/null || service dnsmasq restart 2>/dev/null
fi

rm -f "$TEMP_FILE"
```

---

## Statistics

- **Active Domains**: ~40,000
- **Total Processed**: 500,000+
- **Daily Additions**: 500-1,000
- **False Positive Rate**: <0.1%
- **Sources Monitored**: 50+
- **Update Frequency**: Continuous

---

## Contributing

Help us fight phishing:

1. **Report domains** via Telegram bot
2. **Submit pull requests** with new domains
3. **Share the project** with others
4. **Integrate** into your security tools
5. **Provide feedback** on false positives

---

## Links

- **Repository**: [[github.com/phishdestroy/destroylist](https://github.com/phishdestroy/destroylist)](https://github.com/phishdestroy/destroylist)
- **Telegram Channel**: [[@destroy_phish](https://t.me/destroy_phish)](https://t.me/destroy_phish)
- **Report Bot**: [[@PhishDestroy_bot](https://t.me/PhishDestroy_bot)](https://t.me/PhishDestroy_bot)
- **Website**: [[phishdestroy.io](https://phishdestroy.io/)](https://phishdestroy.io)
- **Twitter**: [[@Phish_Destroy](https://x.com/Phish_Destroy)](https://x.com/Phish_Destroy)

---

## License

MIT License - Free to use in any project, commercial or non-commercial.

---

*Maintained by the PhishDestroy team. Together we make the internet safer.*