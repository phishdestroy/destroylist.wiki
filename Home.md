<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🛡️ PhishDestroy Wiki</h1>
&lt;div align="center"&gt;
<h1><strong>PhishDestroy</strong></h1>
<h3><em>Defending the Internet, One Domain at a Time</em></h3>
<p><a href="https://github.com/phishdestroy/destroylist"><img src="https://img.shields.io/badge/Domains%20Blocked-40K+-red?style=for-the-badge" alt="Domains Blocked"></a>
<a href="https://github.com/phishdestroy/destroylist"><img src="https://img.shields.io/badge/Updated-Hourly-green?style=for-the-badge" alt="Updated"></a>
<a href="https://phishdestroy.io/"><img src="https://img.shields.io/badge/Coverage-Global-blue?style=for-the-badge" alt="Coverage"></a></p>
<p><a href="https://phishdestroy.io/"><strong>Website</strong></a> • <a href="https://t.me/destroy_phish"><strong>Telegram</strong></a> • <a href="https://x.com/Phish_Destroy"><strong>Twitter</strong></a> • <a href="https://mastodon.social/@phishdestroy"><strong>Mastodon</strong></a></p>
&lt;/div&gt;
<hr>
<h2>📖 Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-about-phishdestroy"><strong>About PhishDestroy</strong></a></li>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-quick-start-guide"><strong>Quick Start Guide</strong></a></li>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-data-feeds"><strong>Data Feeds</strong></a></li>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-integration-guides"><strong>Integration Guides</strong></a></li>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-api-documentation"><strong>API Documentation</strong></a></li>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-security-protocols"><strong>Security Protocols</strong></a></li>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-community--support"><strong>Community &amp; Support</strong></a></li>
<li><a href="https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-contributing"><strong>Contributing</strong></a></li>
</ol>
<hr>
<h2>🎯 About PhishDestroy</h2>
<p>PhishDestroy is an advanced threat intelligence platform specializing in real-time detection and neutralization of phishing domains. Since July 1, 2025, we've been protecting users worldwide through automated scanning, verification, and reporting of malicious domains.</p>
<h3>🚀 Key Features</h3>

Feature | Description
-- | --
Real-time Updates | Domains updated every hour with instant threat detection
Multi-source Intelligence | Aggregates data from 50+ security platforms
Automated Verification | DNS checks and live domain validation
Legal Compliance | ICANN-compliant registrar notifications
Community Driven | Open-source with global contributor network


<hr>
<h2>🔧 Integration Guides</h2>
<h3>Pi-hole Integration</h3>
<pre><code class="language-bash"># Add to Pi-hole blocklists
sudo pihole -a adlist add https://github.com/phishdestroy/destroylist/raw/main/dns/hosts.txt
sudo pihole -g
</code></pre>
<h3>pfSense/pfBlockerNG</h3>
<ol>
<li>Navigate to <strong>Firewall → pfBlockerNG → DNSBL</strong></li>
<li>Add new feed:
<ul>
<li><strong>Name</strong>: PhishDestroy</li>
<li><strong>URL</strong>: <code>https://github.com/phishdestroy/destroylist/raw/main/dns/domains.txt</code></li>
<li><strong>Update</strong>: Daily</li>
</ul>
</li>
</ol>
<h3>Nginx/Apache</h3>
<pre><code class="language-nginx"># Nginx configuration
location / {
    if ($http_host ~* (suspicious-domain.com|phishing-site.net)) {
        return 444;
    }
}
</code></pre>
<h3>Windows Hosts File</h3>
<pre><code class="language-powershell"># PowerShell script to update hosts file
$url = "https://github.com/phishdestroy/destroylist/raw/main/dns/hosts.txt"
$hosts = (Invoke-WebRequest -Uri $url).Content
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value $hosts
</code></pre>
<hr>
<h2>🔐 Security Protocols</h2>
<h3>Domain Verification Process</h3>
<pre><code class="language-mermaid">graph LR
    A[Domain Report] --&gt; B[Multi-Platform Scan]
    B --&gt; C{Threat Score}
    C --&gt;|High| D[Add to List]
    C --&gt;|Low| E[Manual Review]
    D --&gt; F[Registrar Notification]
    F --&gt; G[Public Database]
</code></pre>
<h3>Threat Intelligence Sources</h3>
<ul>
<li><strong>Primary</strong>: PhishDestroy Scanner</li>
<li><strong>Secondary</strong>: VirusTotal, URLVoid, Hybrid Analysis</li>
<li><strong>Community</strong>: User reports, honeypots, threat feeds</li>
<li><strong>Validation</strong>: DNS checks, SSL analysis, content scanning</li>
</ul>
<hr>
<h2>🌍 Community &amp; Support</h2>
<h3>Get Help</h3>
<ul>
<li>📱 <strong>Telegram</strong>: <a href="https://t.me/destroy_phish">@destroy_phish</a></li>
<li>🤖 <strong>Bot</strong>: <a href="https://t.me/PhishDestroy_bot">@PhishDestroy_bot</a></li>
<li>🐦 <strong>Twitter</strong>: <a href="https://x.com/Phish_Destroy">@Phish_Destroy</a></li>
<li>🐘 <strong>Mastodon</strong>: <a href="https://mastodon.social/@phishdestroy">@phishdestroy</a></li>
<li>📧 <strong>Email</strong>: contact@phishdestroy.io</li>
</ul>
<h3>Report Phishing</h3>
<p>Found a phishing site? Report it:</p>
<ol>
<li><strong>Via Bot</strong>: Send domain to <a href="https://t.me/PhishDestroy_bot">@PhishDestroy_bot</a></li>
<li><strong>Via Web</strong>: <a href="https://phishdestroy.io/report">phishdestroy.io/report</a></li>
<li><strong>Via Issue</strong>: <a href="https://github.com/phishdestroy/destroylist/issues">GitHub Issues</a></li>
</ol>
<h3>False Positive?</h3>
<p>If your domain was incorrectly flagged:</p>
<ol>
<li>Submit appeal at <a href="https://phishdestroy.io/appeals">phishdestroy.io/appeals</a></li>
<li>Create <a href="https://github.com/phishdestroy/destroylist/issues">GitHub Issue</a> with evidence</li>
<li>Contact via Telegram bot</li>
</ol>
<hr>
<h2>🤝 Contributing</h2>
<h3>How to Contribute</h3>
<ol>
<li><strong>Fork</strong> the repository</li>
<li><strong>Create</strong> feature branch (<code>git checkout -b feature/NewDetection</code>)</li>
<li><strong>Commit</strong> changes (<code>git commit -m 'Add new phishing detection'</code>)</li>
<li><strong>Push</strong> to branch (<code>git push origin feature/NewDetection</code>)</li>
<li><strong>Open</strong> Pull Request</li>
</ol>
<h3>Contribution Areas</h3>
<ul>
<li>🔍 <strong>Detection Methods</strong>: Improve scanning algorithms</li>
<li>📊 <strong>Data Sources</strong>: Add new threat intelligence feeds</li>
<li>🛠️ <strong>Tools</strong>: Build integration scripts</li>
<li>📚 <strong>Documentation</strong>: Enhance guides and tutorials</li>
<li>🌐 <strong>Translations</strong>: Help localize the project</li>
</ul>
<hr>
<h2>📜 License</h2>
<p>MIT License - Free to use, modify, and distribute.</p>
<hr>
&lt;div align="center"&gt;
<h3>💪 Powered by Community, Protected by PhishDestroy</h3>
<p><strong>Together, we make the internet safer.</strong></p>
<p><a href="https://phishdestroy.io/">Website</a> • <a href="https://github.com/phishdestroy">GitHub</a> • <a href="https://t.me/destroy_phish">Telegram</a></p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html>
# 🛡️ PhishDestroy Wiki

<div align="center">
  
# **PhishDestroy**
### *Defending the Internet, One Domain at a Time*

[![Domains Blocked](https://img.shields.io/badge/Domains%20Blocked-40K+-red?style=for-the-badge)](https://github.com/phishdestroy/destroylist)
[![Updated](https://img.shields.io/badge/Updated-Hourly-green?style=for-the-badge)](https://github.com/phishdestroy/destroylist)
[![Coverage](https://img.shields.io/badge/Coverage-Global-blue?style=for-the-badge)](https://phishdestroy.io)

[**[Website](https://phishdestroy.io/)**](https://phishdestroy.io) • [**[Telegram](https://t.me/destroy_phish)**](https://t.me/destroy_phish) • [**[Twitter](https://x.com/Phish_Destroy)**](https://x.com/Phish_Destroy) • [**[Mastodon](https://mastodon.social/@phishdestroy)**](https://mastodon.social/@phishdestroy)

</div>

---

## 📖 Table of Contents

1. [**[About PhishDestroy](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-about-phishdestroy)**](#-about-phishdestroy)
2. [**[Quick Start Guide](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-quick-start-guide)**](#-quick-start-guide)
3. [**[Data Feeds](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-data-feeds)**](#-data-feeds)
4. [**[Integration Guides](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-integration-guides)**](#-integration-guides)
5. [**[API Documentation](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-api-documentation)**](#-api-documentation)
6. [**[Security Protocols](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-security-protocols)**](#-security-protocols)
7. [**[Community & Support](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-community--support)**](#-community--support)
8. [**[Contributing](https://claude.ai/chat/fbd7c65d-c591-4023-a15c-a8cc86a0f3c5#-contributing)**](#-contributing)

---

## 🎯 About PhishDestroy

PhishDestroy is an advanced threat intelligence platform specializing in real-time detection and neutralization of phishing domains. Since July 1, 2025, we've been protecting users worldwide through automated scanning, verification, and reporting of malicious domains.

### 🚀 Key Features

| Feature | Description |
|---------|------------|
| **Real-time Updates** | Domains updated every hour with instant threat detection |
| **Multi-source Intelligence** | Aggregates data from 50+ security platforms |
| **Automated Verification** | DNS checks and live domain validation |
| **Legal Compliance** | ICANN-compliant registrar notifications |
| **Community Driven** | Open-source with global contributor network |

### 📊 Impact Statistics

```
🔴 40,000+ Active Phishing Domains Tracked
🟡 500,000+ Historical Threat Archive
🟢 24/7 Automated Monitoring
⚡ <1 Hour Response Time
```

---

## ⚡ Quick Start Guide

### 1️⃣ Choose Your Feed

```bash
# Core Phishing List (Recommended)
wget https://github.com/phishdestroy/destroylist/raw/main/list.json

# Active DNS-Verified Domains
wget https://github.com/phishdestroy/destroylist/raw/main/dns/active_domains.json

# Community Aggregate
wget https://github.com/phishdestroy/destroylist/raw/main/community/blocklist.json
```

### 2️⃣ Basic Integration Example

```python
import requests
import json

# Fetch latest phishing domains
response = requests.get('https://github.com/phishdestroy/destroylist/raw/main/list.json')
phishing_domains = json.loads(response.text)

# Check if domain is malicious
def is_phishing(domain):
    return domain in phishing_domains

# Example usage
if is_phishing("suspicious-site.com"):
    print("⚠️ Phishing domain detected!")
```

---

## 📡 Data Feeds

### Primary Feeds

| Feed | Format | Update Frequency | Use Case |
|------|--------|-----------------|----------|
| **[[list.json](https://github.com/phishdestroy/destroylist/raw/main/list.json)](https://github.com/phishdestroy/destroylist/raw/main/list.json)** | JSON | Real-time | Core protection |
| **[[list.txt](https://github.com/phishdestroy/destroylist/raw/main/list.txt)](https://github.com/phishdestroy/destroylist/raw/main/list.txt)** | Plain text | Real-time | Firewall rules |
| **[[active_domains.json](https://github.com/phishdestroy/destroylist/raw/main/dns/active_domains.json)](https://github.com/phishdestroy/destroylist/raw/main/dns/active_domains.json)** | JSON | Hourly | DNS filtering |

### DNS Format Feeds

Perfect for Pi-hole, AdGuard, and other DNS-based blockers:

| Format | Link | Compatible With |
|--------|------|----------------|
| **Hosts** | [[hosts.txt](https://github.com/phishdestroy/destroylist/raw/main/dns/hosts.txt)](https://github.com/phishdestroy/destroylist/raw/main/dns/hosts.txt) | Pi-hole, AdGuard |
| **AdBlock** | [[adblock.txt](https://github.com/phishdestroy/destroylist/raw/main/dns/adblock.txt)](https://github.com/phishdestroy/destroylist/raw/main/dns/adblock.txt) | uBlock, AdBlock Plus |
| **Domains** | [[domains.txt](https://github.com/phishdestroy/destroylist/raw/main/dns/domains.txt)](https://github.com/phishdestroy/destroylist/raw/main/dns/domains.txt) | DNSmasq, Unbound |
| **RPZ** | [[rpz.txt](https://github.com/phishdestroy/destroylist/raw/main/dns/rpz.txt)](https://github.com/phishdestroy/destroylist/raw/main/dns/rpz.txt) | BIND RPZ |

### Community Feeds

| Feed | Description | Note |
|------|-------------|------|
| **[[blocklist.json](https://github.com/phishdestroy/destroylist/raw/main/community/blocklist.json)](https://github.com/phishdestroy/destroylist/raw/main/community/blocklist.json)** | Aggregated from 50+ sources | Auto-synced hourly |
| **[[live_blocklist.json](https://github.com/phishdestroy/destroylist/raw/main/community/live_blocklist.json)](https://github.com/phishdestroy/destroylist/raw/main/community/live_blocklist.json)** | DNS-verified active threats | Live domains only |

---

## 🔧 Integration Guides

### Pi-hole Integration

```bash
# Add to Pi-hole blocklists
sudo pihole -a adlist add https://github.com/phishdestroy/destroylist/raw/main/dns/hosts.txt
sudo pihole -g
```

### pfSense/pfBlockerNG

1. Navigate to **Firewall → pfBlockerNG → DNSBL**
2. Add new feed:
   - **Name**: PhishDestroy
   - **URL**: `https://github.com/phishdestroy/destroylist/raw/main/dns/domains.txt`
   - **Update**: Daily

### Nginx/Apache

```nginx
# Nginx configuration
location / {
    if ($http_host ~* (suspicious-domain.com|phishing-site.net)) {
        return 444;
    }
}
```

### Windows Hosts File

```powershell
# PowerShell script to update hosts file
$url = "https://github.com/phishdestroy/destroylist/raw/main/dns/hosts.txt"
$hosts = (Invoke-WebRequest -Uri $url).Content
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value $hosts
```

---

## 🔐 Security Protocols

### Domain Verification Process

```mermaid
graph LR
    A[Domain Report] --> B[Multi-Platform Scan]
    B --> C{Threat Score}
    C -->|High| D[Add to List]
    C -->|Low| E[Manual Review]
    D --> F[Registrar Notification]
    F --> G[Public Database]
```

### Threat Intelligence Sources

- **Primary**: PhishDestroy Scanner
- **Secondary**: VirusTotal, URLVoid, Hybrid Analysis
- **Community**: User reports, honeypots, threat feeds
- **Validation**: DNS checks, SSL analysis, content scanning

---

## 🌍 Community & Support

### Get Help

- 📱 **Telegram**: [[@destroy_phish](https://t.me/destroy_phish)](https://t.me/destroy_phish)
- 🤖 **Bot**: [[@PhishDestroy_bot](https://t.me/PhishDestroy_bot)](https://t.me/PhishDestroy_bot)
- 🐦 **Twitter**: [[@Phish_Destroy](https://x.com/Phish_Destroy)](https://x.com/Phish_Destroy)
- 🐘 **Mastodon**: [[@phishdestroy](https://mastodon.social/@phishdestroy)](https://mastodon.social/@phishdestroy)
- 📧 **Email**: contact@phishdestroy.io

### Report Phishing

Found a phishing site? Report it:

1. **Via Bot**: Send domain to [[@PhishDestroy_bot](https://t.me/PhishDestroy_bot)](https://t.me/PhishDestroy_bot)
2. **Via Web**: [[phishdestroy.io/report](https://phishdestroy.io/report)](https://phishdestroy.io/report)
3. **Via Issue**: [[GitHub Issues](https://github.com/phishdestroy/destroylist/issues)](https://github.com/phishdestroy/destroylist/issues)

### False Positive?

If your domain was incorrectly flagged:

1. Submit appeal at [[phishdestroy.io/appeals](https://phishdestroy.io/appeals)](https://phishdestroy.io/appeals)
2. Create [[GitHub Issue](https://github.com/phishdestroy/destroylist/issues)](https://github.com/phishdestroy/destroylist/issues) with evidence
3. Contact via Telegram bot

---

## 🤝 Contributing

### How to Contribute

1. **Fork** the repository
2. **Create** feature branch (`git checkout -b feature/NewDetection`)
3. **Commit** changes (`git commit -m 'Add new phishing detection'`)
4. **Push** to branch (`git push origin feature/NewDetection`)
5. **Open** Pull Request

### Contribution Areas

- 🔍 **Detection Methods**: Improve scanning algorithms
- 📊 **Data Sources**: Add new threat intelligence feeds
- 🛠️ **Tools**: Build integration scripts
- 📚 **Documentation**: Enhance guides and tutorials
- 🌐 **Translations**: Help localize the project

---

## 📜 License

MIT License - Free to use, modify, and distribute.

---

<div align="center">

### 💪 Powered by Community, Protected by PhishDestroy

**Together, we make the internet safer.**

[[Website](https://phishdestroy.io/)](https://phishdestroy.io) • [[GitHub](https://github.com/phishdestroy)](https://github.com/phishdestroy) • [[Telegram](https://t.me/destroy_phish)](https://t.me/destroy_phish)

</div>