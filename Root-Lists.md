<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&text=Root+Lists&fontColor=ffffff&animation=fadeIn&fontSize=44&desc=Registrable+root+domains+%C2%B7+Infrastructure+excluded&descAlignY=62&descSize=16" width="100%"/>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Card%20Index%20Dividers.png" width="22" height="22" /> What are Root Lists?

Root lists contain only **registrable root domains** — no subdomains, no paths. If the blocklist has `phishing.vercel.app`, the root list skips it entirely (Vercel is infrastructure, not a phishing domain). If it has `evil-wallet.xyz`, the root list includes `evil-wallet.xyz`.

This makes root lists ideal for:
- **DNS-level blocking** (Unbound, BIND RPZ, pfSense)
- **Firewall rules** where wildcard matching covers all subdomains
- **Deduplication** — one entry blocks the whole domain

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/File%20Folder.png" width="22" height="22" /> Downloads

| | All Roots | Services Only |
|:--|:-:|:-:|
| 🔴 **Primary** | [![JSON](https://img.shields.io/badge/JSON-FF0000?style=flat-square&logo=json&logoColor=white)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/active_root_domains.json) [![TXT](https://img.shields.io/badge/TXT-333333?style=flat-square)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/active_root_domains.txt) | [![JSON](https://img.shields.io/badge/JSON-555555?style=flat-square&logo=json&logoColor=white)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/services_domains.json) [![TXT](https://img.shields.io/badge/TXT-333333?style=flat-square)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/services_domains.txt) |
| ⚫ **Community** | [![JSON](https://img.shields.io/badge/JSON-990000?style=flat-square&logo=json&logoColor=white)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/community_root_domains.json) [![TXT](https://img.shields.io/badge/TXT-333333?style=flat-square)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/community_root_domains.txt) | [![JSON](https://img.shields.io/badge/JSON-555555?style=flat-square&logo=json&logoColor=white)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/community_services_domains.json) [![TXT](https://img.shields.io/badge/TXT-333333?style=flat-square)](https://raw.githubusercontent.com/phishdestroy/destroylist/main/rootlist/community_services_domains.txt) |

**Format files** (domains.txt / hosts / adblock / dnsmasq / unbound / rpz):

| | Primary | Primary Live | Community | Community Live |
|:--|:-:|:-:|:-:|:-:|
| **formats/** | [📁](https://github.com/phishdestroy/destroylist/tree/main/rootlist/formats/primary) | [📁](https://github.com/phishdestroy/destroylist/tree/main/rootlist/formats/primary_active) | [📁](https://github.com/phishdestroy/destroylist/tree/main/rootlist/formats/community) | [📁](https://github.com/phishdestroy/destroylist/tree/main/rootlist/formats/community_active) |

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Gear.png" width="22" height="22" /> Infrastructure Exclusion

Hosting platforms are **excluded from root lists** — they aren't phishing domains themselves, just infrastructure being abused. Entries on these platforms go to the **Services** list instead.

Excluded categories:

| Category | Examples |
|:---------|:---------|
| **Cloud hosting** | `vercel.app`, `netlify.app`, `pages.dev`, `workers.dev`, `fly.dev`, `railway.app`, `render.com`, `herokuapp.com` |
| **Site builders** | `wixsite.com`, `weebly.com`, `wordpress.com`, `webflow.io`, `carrd.co`, `framer.app`, `bubble.io` |
| **Cloud storage** | `amazonaws.com`, `azurewebsites.net`, `digitaloceanspaces.com`, `r2.dev` |
| **Dev/preview** | `ngrok.io`, `trycloudflare.com`, `glitch.me`, `replit.app`, `gitpod.io` |
| **Decentralized** | `ipfs.io`, `arweave.net`, `eth.limo`, `fleek.co`, `ic0.app` |

The **Services** list captures these separately — useful for monitoring abuse on specific platforms.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
