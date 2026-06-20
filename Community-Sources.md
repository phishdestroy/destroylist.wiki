<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&text=Community+Sources&fontColor=ffffff&animation=fadeIn&fontSize=40&desc=13%2B+threat+intelligence+feeds+%C2%B7+updated+every+2+hours&descAlignY=62&descSize=16" width="100%"/>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/People/Busts%20in%20Silhouette.png" width="22" height="22" /> Active Sources

| Source | Format | Focus |
|:-------|:------:|:------|
| [MetaMask](https://github.com/MetaMask/eth-phishing-detect) | `metamask` | Ethereum / crypto phishing |
| [ScamSniffer](https://github.com/scamsniffer/scam-database) | `json_list` | Web3 scams |
| [OpenPhish](https://openphish.com) | `text_lines` | General phishing |
| [SEAL](https://github.com/security-alliance/blocklists) | `text_lines` | Web3 / DeFi threats |
| [Phishunt](https://phishunt.io) | `urls_list` | Active phishing feeds |
| [Enkrypt](https://github.com/enkryptcom/phishing-detect) | `json_list` | Browser wallet phishing |
| [CryptoFirewall](https://github.com/chartingshow/crypto-firewall) | `text_lines` | Crypto scam domains |
| [DiscordPhishing (Nikolai)](https://github.com/nikolaischunk/discord-phishing-links) | `json_key_domains` | Discord phishing links |
| [DiscordPhishing (Dogino)](https://github.com/Dogino/Discord-Phishing-URLs) | `text_lines` | Discord scam URLs |
| [Polkadot JS](https://github.com/polkadot-js/phishing) | `polkadot` | Substrate / Polkadot phishing |
| [SPMedia](https://github.com/spmedia/Crypto-Scam-and-Crypto-Phishing-Threat-Intel-Feed) | `urls_list` | Crypto scam & phishing |
| [Codeesura](https://github.com/codeesura/Anti-phishing-extension) | `json_list` | Anti-phishing extension data |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Gear.png" width="22" height="22" /> How Sources Are Processed

Each source has a dedicated parser in `scripts/smart_aggregator.py`:

| Parser | Description |
|:-------|:------------|
| `json_list` | Simple JSON array of domains or URLs |
| `text_lines` | Plain text, one entry per line |
| `urls_list` | URLs parsed to extract hostname |
| `metamask` | MetaMask config format with `blacklist` key |
| `polkadot` | Polkadot format with `deny` list |
| `json_key_domains` | JSON object with a `domains` key |

**After parsing:**
1. Each entry normalized — lowercased, stripped of paths and protocols
2. IPs dropped
3. Entries on hosting platform roots moved to services tracking
4. Allowlisted domains removed
5. All sources merged and deduplicated into `community/blocklist.json`

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="22" height="22" /> Adding a New Source

Open a [GitHub issue](https://github.com/phishdestroy/destroylist/issues/new) with:
- Feed URL
- Format (JSON array, plain text, hosts file, etc.)
- Update frequency

**Requirements:**
- Publicly accessible without auth
- Updated at least weekly
- Focused on phishing / scam domains

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Floppy%20Disk.png" width="22" height="22" /> State Tracking

`community/state.json` tracks the last-seen hash of each source. If a source is unchanged since the last sync, it's skipped — avoiding redundant processing and keeping the commit history clean.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
