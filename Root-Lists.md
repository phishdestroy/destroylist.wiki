<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-rootlists.svg" width="900"/>
</div>

Root lists contain only registrable root domains — no subdomains, no hosting platform roots.

---

## Why Root Lists Exist

The main lists contain full hostnames including subdomains on shared platforms:

```
evil-wallet.pages.dev
steal-crypto.vercel.app
phish-site.netlify.app
```

Blocking `pages.dev` or `vercel.app` globally would break thousands of legitimate sites. These entries stay in the main lists but are **excluded** from root lists and separated into `services_domains.json`.

Root lists are safe for DNS resolvers and firewalls that block at the domain level.

---

## Available Root Lists

| List | File | Description |
|:-----|:-----|:------------|
| Primary roots | `rootlist/active_root_domains.json` | All validated primary roots |
| Primary live roots | `rootlist/online_root_domains.json` | DNS-confirmed active primary roots |
| Primary services | `rootlist/services_domains.json` | Phishing subdomains on hosting platforms |
| Community roots | `rootlist/community_root_domains.json` | All community roots |
| Community live roots | `rootlist/community_online_root_domains.json` | DNS-confirmed active community roots |
| Community services | `rootlist/community_services_domains.json` | Community hosting platform subdomains |

Each JSON has a `.txt` sidecar with one domain per line.

---

## Excluded Infrastructure

Hosting platforms excluded from root lists (phishing subdomains on these go to `services_domains.json` instead):

**Multi-tenant hosting:**
`vercel.app` · `netlify.app` · `pages.dev` · `workers.dev` · `github.io` · `render.com` · `onrender.com` · `firebaseapp.com` · `web.app` · `amazonaws.com` · `cloudfront.net` · `amplifyapp.com` · `r2.dev` · `edgeone.dev` · `edgeone.app` · `fly.dev` · `fly.io` · `railway.app` · `herokuapp.com` · `azurewebsites.net` · `replit.dev` · `replit.app` · `surge.sh` · `ngrok.io` · `ngrok-free.app` · `trycloudflare.com` · `glitch.me` · `lovable.app` · `wasmer.app` · `tiiny.host` · `duckdns.org` · `dynv6.net` and more

**Website builders:**
`wixsite.com` · `wixstudio.com` · `weebly.com` · `wordpress.com` · `blogspot.com` (all regional variants) · `webflow.io` · `square.site` · `godaddysites.com` · `framer.app` · `framer.ai` · `bubble.io` · `bubbleapps.io` · `carrd.co` · `created.app` · `canva.site` · `daftpage.com` · `strikingly.com` and more

**Web3 / decentralized storage:**
`ipfs.io` · `cloudflare-ipfs.com` · `dweb.link` · `arweave.net` · `ic0.app` · `ipfs.w3s.link` · `4everland.app` · `eth.limo` · `fleek.co` · `pinata.cloud`

**SaaS:** `teachable.com` · `zapier.app`

> Full list: [`scripts/utils.py → PROVIDER_GROUPS`](https://github.com/phishdestroy/destroylist/blob/main/scripts/utils.py)

---

## Provider Analytics

`rootlist/providers_root_domains.json` and `rootlist/community_providers_root_domains.json` contain per-provider breakdown: how many phishing entries use each hosting platform, with counts and individual subdomains. Useful for abuse reporting to specific providers.
