<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&text=Appeals&fontColor=ffffff&animation=fadeIn&fontSize=50&desc=False+positive%3F+We+fix+it+fast+%C2%B7+Free+%C2%B7+No+fees&descAlignY=62&descSize=16" width="100%"/>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/High%20Voltage.png" width="22" height="22" /> Option 1 — Appeals Form (Fastest)

<p align="center">
<a href="https://phishdestroy.io/appeals"><img src="https://img.shields.io/badge/Submit%20Appeal-phishdestroy.io%2Fappeals-FF0000?style=for-the-badge&logo=google-chrome&logoColor=white"/></a>
</p>

Fill in your domain and explain your business. Review within **24–48 hours**.

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Memo.png" width="22" height="22" /> Option 2 — GitHub Issue

<p align="center">
<a href="https://github.com/phishdestroy/destroylist/issues/new?template=appeal.yml"><img src="https://img.shields.io/badge/Open-Appeal%20Issue-333333?style=for-the-badge&logo=github"/></a>
</p>

Include:
- Your domain
- Why it was likely flagged (similar name, shared hosting, etc.)
- Business context or ownership proof

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Gear.png" width="22" height="22" /> What Happens After Approval

1. Domain added to `allow/allowlist.json`
2. `validate_and_clean.py` removes it from all lists automatically on next run
3. Protected from re-addition by community sources

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Card%20Index%20Dividers.png" width="22" height="22" /> Primary vs Community Lists

**Primary list** (`list.json`) — we control this directly. Appeals resolved fast.

**Community list** (`community/blocklist.json`) — aggregated from external sources. We add your domain to the allowlist immediately, but the original source may still list it. For permanent removal from external feeds, contact the source directly — see [Community Sources](Community-Sources).

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Magnifying%20Glass%20Tilted%20Right.png" width="22" height="22" /> Transparency

We never charge for appeals. Every removal is documented in the commit history of `allow/allowlist.json`.

Verify a domain's current status:
```bash
curl "https://api.destroy.tools/v1/check?domain=yourdomain.com"
```

Or check the [commit history](https://github.com/phishdestroy/destroylist/commits/main/) directly.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
