# blurt — privacy policy

The published privacy policy for the **blurt** Android app.

**Live at:** https://adityajvora.github.io/blurt-privacy/

**Support page:** https://adityajvora.github.io/blurt-privacy/support/ (the
`support/index.html` file). The support email appears there twice; change it
alongside the policy's.

This repository is public because GitHub Pages requires it on a free account.
It contains **only** this policy page — no product code. The blurt source
repository remains private.

---

## ⚠️ One thing to change before launch

The policy currently publishes a **personal Gmail address** as the privacy and
Grievance Officer contact.

The intent was `privacy@blurt.app`, but **`blurt.app` is registered to an
unrelated company** ("Blurt | Write better & more"), so that address cannot be
created. A privacy policy that lists an unreachable contact is worse than one
listing a personal address — under GDPR and India's DPDP Rules the contact must
actually work.

Once you own a domain, change it in **one place**:

```
index.html — search for "sentinelthoughtworks@gmail.com" (appears twice)
```

Replace with `privacy@<your-domain>`, commit, and the live page updates within
about a minute.

## Why the policy says what it says

Every claim was verified against the source before it was written:

- **Only three outbound hosts exist** in the app: `huggingface.co` (model
  downloads), `api.notion.com` and `hooks.slack.com` (both only when the user
  taps Send on a specific note).
- **No analytics, crash-reporting, advertising or tracking SDK** is present —
  confirmed absent from the app's dependencies.
- The optional product-update email is **stored as a local flag and never
  transmitted**; there is no send path in the code.

If the app's behaviour changes, this policy must change with it.

## Legal review

This policy was drafted to address the GDPR, UK GDPR, CCPA/CPRA and India's
DPDP Act 2023 / DPDP Rules 2025. It has **not been reviewed by a lawyer.**
Before taking payment or launching publicly, have a qualified practitioner
review it — particularly the India DPDP obligations, whose operational
requirements become enforceable in May 2027.
