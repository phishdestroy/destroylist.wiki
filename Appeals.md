<img src="https://capsule-render.vercel.app/api?type=waving&color=0:030810,100:8B0000&height=200&fontColor=ffffff&animation=fadeIn&text=Appeals&fontSize=50&desc=False+positive%3F+Free+%C2%B7+No+fees&descAlignY=62&descSize=16" width="100%"/>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/High%20Voltage.png" width="22" height="22" /> Option 1 — Appeals Form (Fastest)

<p align="center">
<a href="https://phishdestroy.io/appeals"><img src="https://img.shields.io/badge/Submit%20Appeal-phishdestroy.io%2Fappeals-FF0000?style=for-the-badge&logo=google-chrome&logoColor=white"/></a>
</p>

Send the domain and a short explanation. **No evidence or proof of ownership is required.** Clear cases are approved automatically. If an operator has not decided within **24 hours**, the form approves the appeal automatically. Keep your appeal ID to track the outcome.

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Memo.png" width="22" height="22" /> Option 2 — GitHub Issue

<p align="center">
<a href="https://github.com/phishdestroy/destroylist/issues/new?template=appeal.yml"><img src="https://img.shields.io/badge/Open-Appeal%20Issue-333333?style=for-the-badge&logo=github"/></a>
</p>

Include:
- The domain
- A short explanation of what you think is wrong

Screenshots and links are optional. We do the verification; no proof of ownership is required. For automated review and an appeal tracking ID, use the form above.

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Gear.png" width="22" height="22" /> What Happens After Approval

1. Approved appeals remove the domain from our published data.
2. Operator-confirmed false positives are also added to `allow/allowlist.json`; the cleaner applies those exclusions to our primary and community copies.
3. Automatic approval does not itself add a permanent allowlist entry. External services refresh their own copies on their own schedules.

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Card%20Index%20Dividers.png" width="22" height="22" /> Primary vs Community Lists

**Primary list** (`list.json`) — we control this directly. Appeals resolved fast.

**Community list** (`community/blocklist.json`) — aggregated from external sources. An approved correction removes the domain from our published copy. Operator-confirmed false positives also receive an allowlist exclusion, but the original source may still list the domain. For permanent removal from external feeds, contact the source directly — see [Community Sources](Community-Sources).

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Magnifying%20Glass%20Tilted%20Right.png" width="22" height="22" /> Transparency

We never charge for appeals. Published removals can be inspected in the repository commit history. Operator-confirmed false-positive exclusions are recorded separately in `allow/allowlist.json`.

Verify a domain's current status:
```bash
curl "https://api.destroy.tools/v1/check?domain=yourdomain.com"
```

Or check the [commit history](https://github.com/phishdestroy/destroylist/commits/main/) directly.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B0000,100:030810&height=80&section=footer" width="100%"/>
