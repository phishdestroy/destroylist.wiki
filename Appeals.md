<div align="center">
<img src="https://raw.githubusercontent.com/phishdestroy/destroylist/main/.github/wiki-banner-appeals.svg" width="900"/>
</div>

If a legitimate domain was blocked by mistake, we fix it fast. No fees, no bureaucracy.

---

## How to Appeal

### Option 1: Appeals Form (Fastest)

[phishdestroy.io/appeals](https://phishdestroy.io/appeals)

Fill in your domain and explain your business. Review within 24–48 hours.

### Option 2: GitHub Issue

[Open an Appeal issue](https://github.com/phishdestroy/destroylist/issues/new?template=appeal.yml)

Include:
- Your domain
- Why it was likely flagged (similar name to a known phishing site, shared hosting, etc.)
- Business context or ownership proof

---

## What Happens After Approval

1. Domain added to `allow/allowlist.json`
2. `validate_and_clean.py` removes it from all lists automatically on next run
3. Stays protected from re-addition by community sources

---

## Primary vs Community Lists

**Primary list** (`list.json`) — we control this directly. Appeals are fast.

**Community list** (`community/blocklist.json`) — aggregated from external sources. We add your domain to our allowlist immediately, but the original source may still list it. For permanent removal from external feeds, contact the source directly (see [Community Sources](Community-Sources)).

---

## Transparency

We never charge for appeals. Every removal is documented in the commit history of `allow/allowlist.json`. To verify a domain's current status:

```bash
curl "https://api.destroy.tools/v1/check?domain=yourdomain.com"
```

Or check the [commit history](https://github.com/phishdestroy/destroylist/commits/main/) directly.
