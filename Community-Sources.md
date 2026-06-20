<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-sources.svg" width="900"/>
</div>

The community feed aggregates 13+ external threat intelligence sources, updated every 2 hours.

---

## Active Sources

| Source | Type | Focus |
|:-------|:-----|:------|
| [MetaMask](https://github.com/MetaMask/eth-phishing-detect) | JSON (custom format) | Ethereum / crypto phishing |
| [ScamSniffer](https://github.com/scamsniffer/scam-database) | JSON array | Web3 scams |
| [OpenPhish](https://openphish.com) | Plain text URLs | General phishing |
| [SEAL](https://github.com/security-alliance/blocklists) | Plain text | Web3 / DeFi threats |
| [Phishunt](https://phishunt.io) | Plain text URLs | Active phishing feeds |
| [Enkrypt](https://github.com/enkryptcom/phishing-detect) | JSON array | Browser wallet phishing |
| [CryptoFirewall](https://github.com/chartingshow/crypto-firewall) | Plain text | Crypto scam domains |
| [DiscordPhishing (Nikolai)](https://github.com/nikolaischunk/discord-phishing-links) | JSON (domains key) | Discord phishing links |
| [DiscordPhishing (Dogino)](https://github.com/Dogino/Discord-Phishing-URLs) | Plain text | Discord scam URLs |
| [Polkadot JS](https://github.com/polkadot-js/phishing) | JSON (custom format) | Substrate / Polkadot phishing |
| [SPMedia](https://github.com/spmedia/Crypto-Scam-and-Crypto-Phishing-Threat-Intel-Feed) | Plain text URLs | Crypto scam & phishing |
| [Codeesura](https://github.com/codeesura/Anti-phishing-extension) | JSON array | Anti-phishing extension data |

---

## How Sources Are Processed

Each source has a dedicated parser in `scripts/smart_aggregator.py`:

- **`json_list`** — simple JSON array of domains or URLs
- **`text_lines`** — plain text, one entry per line
- **`urls_list`** — URLs parsed to extract hostname
- **`metamask`** — MetaMask config format with `blacklist` key
- **`polkadot`** — Polkadot format with `deny` list
- **`json_key_domains`** — JSON with a `domains` key

After parsing:
1. Each entry is normalized: lowercased, stripped of paths and protocols
2. IPs are dropped
3. Entries resolving to hosting platform roots are moved to services tracking
4. Allowlisted domains are removed
5. All sources are merged and deduplicated into `community/blocklist.json`

---

## Adding a New Source

If you maintain a public, regularly updated phishing feed and want it added:

1. Open a [GitHub issue](https://github.com/phishdestroy/destroylist/issues/new) with:
   - Feed URL
   - Format (JSON array, plain text, hosts file, etc.)
   - Update frequency
2. We review and add it to `scripts/smart_aggregator.py`

Requirements:
- Publicly accessible without auth
- Updated at least weekly
- Focused on phishing / scam domains

---

## State Tracking

`community/state.json` tracks the last-seen hash of each source. If a source is unchanged since the last sync, it's skipped. This avoids redundant processing and keeps the commit history clean.
