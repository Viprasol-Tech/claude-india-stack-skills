<div align="center">

<img src=".github/social-preview.png" alt="Claude India Stack Skills: Claude Code skills for building in India - UPI, GST, Aadhaar, Account Aggregator, DPDP." width="100%">

# Claude India Stack Skills: UPI, GST, Aadhaar and DPDP

Claude Code skills for building products in India.

**UPI · GST & e-invoicing · PAN / GSTIN / IFSC / Aadhaar · eKYC & DigiLocker · Account Aggregator · RBI rules · DPDP Act**<br>
Generic AI coding tools don't know NPCI circulars, Rule 46 or the Aadhaar Data Vault. These skills do.

[![Stars](https://img.shields.io/github/stars/Viprasol-Tech/claude-india-stack-skills?style=for-the-badge&logo=github&color=d9ae58)](https://github.com/Viprasol-Tech/claude-india-stack-skills/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-25342f?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skills_%2B_plugin-d97757?style=for-the-badge)](https://code.claude.com/docs/en/skills)
[![Skills](https://img.shields.io/badge/skills-7-765820?style=for-the-badge)](#-whats-inside)
[![CI](https://img.shields.io/github/actions/workflow/status/Viprasol-Tech/claude-india-stack-skills/ci.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/Viprasol-Tech/claude-india-stack-skills/actions/workflows/ci.yml)

[Quick start](#-quick-start) · [What's inside](#-whats-inside) · [Examples](#-just-ask) · [Scripts](#-bundled-scripts) · [Questions](#-questions-people-ask) · [Changelog](CHANGELOG.md)

</div>

---

## 💬 Just ask

Install once, then talk to Claude Code normally. The right skill loads by itself.

```text
> Add UPI checkout to our Next.js store: intent on mobile, QR on desktop, no double fulfilment.
> Our UPI orders get stuck in "pending". How often may we call check-status?
> Build GST invoices: we're in Maharashtra, the buyer is in Karnataka. Which tax applies?
> Validate GSTIN, PAN and IFSC on our vendor onboarding form.
> We need e-invoicing - our turnover just crossed 5 crore. What changes?
> Design KYC with DigiLocker and Aadhaar offline XML. What may we store?
> Pull 6 months of bank statements through an Account Aggregator for loan underwriting.
> Are we ready for the DPDP Rules? Review our signup, consent and deletion flows.
```

## 📦 What's inside

| Skill | What it does |
| --- | --- |
| 📲 **`upi-payments`** | `upi://pay` links and QR, intent vs. QR vs. collect, NPCI's 2026 status-check rules (first check after 60 s, max 3), 15-second timeouts, peak-hour limits, UPI Lite, AutoPay mandates, refunds and RBI reversal timelines. |
| 🧾 **`gst-invoicing`** | CGST+SGST vs. IGST vs. UTGST from place of supply, GST 2.0 slabs (from 22 Sep 2025), Rule 46 fields and 16-character numbering, HSN digits, e-invoicing with IRN/QR, the 30-day IRP limit, e-way bills and rounding. |
| ✅ **`india-data-validation`** | GSTIN with its mod-36 check character, PAN entity codes, IFSC, Aadhaar Verhoeff check and masking, UPI VPA, PIN, +91 mobile, lakh/crore formatting and IST. |
| 🪪 **`aadhaar-ekyc`** | Who may authenticate (s.4(4) and the 2025 rules), offline XML and Secure QR, the HSM-backed Aadhaar Data Vault with reference keys, masking, DigiLocker OAuth with PKCE, RBI OTP e-KYC limits and video KYC. |
| 🔗 **`account-aggregator`** | FIU/FIP/AA roles, RBI's NBFC-AA Directions 2025, consent artefacts, revocation, ReBIT v2 flows, Sahamati certification and available FI types. |
| 🏦 **`rbi-payment-rules`** | No card storage and tokenisation, payment data localisation, the 2025 Payment Aggregator Directions, 2026 e-mandate and authentication rules, failed-transaction compensation. |
| 🔒 **`dpdp-privacy`** | DPDP Act 2023 + Rules 2025: commencement dates, notice and consent, security and log retention, 72-hour breach reports, 3-year erasure, children's data, SDF duties and penalties. |

Every regulatory fact links to its official source (NPCI, RBI, CBIC/GSTN, NIC
IRP, UIDAI, NeGD/API Setu, ReBIT, Sahamati, MeitY) and was **checked in
November 2026**.

## ⚡ Quick start

**Option A: Claude Code plugin (recommended)**

```bash
claude plugin marketplace add Viprasol-Tech/claude-india-stack-skills
claude plugin install india-stack@claude-india-stack-skills
```

Skills are then available as `/india-stack:<skill>` and load automatically when
your request matches.

Want every Viprasol plugin? Add the [Viprasol marketplace](https://github.com/Viprasol-Tech/claude-plugins) once:
`claude plugin marketplace add Viprasol-Tech/claude-plugins`, then
`claude plugin install <plugin>@viprasol`.

**Option B: the open `skills` installer** ([skills.sh](https://skills.sh), needs Node.js)

```bash
npx skills add Viprasol-Tech/claude-india-stack-skills --agent claude-code
```

Choose all skills when it asks: some of them share a script.

**Option C: installer** (copies the skills to `~/.claude/skills`)

```bash
git clone https://github.com/Viprasol-Tech/claude-india-stack-skills
cd claude-india-stack-skills
bash install.sh                                        # macOS / Linux
powershell -ExecutionPolicy Bypass -File install.ps1   # Windows
```

No API keys, no accounts, no network calls. The scripts need only Python 3.10+.

## 🧰 Bundled scripts

**`gst.py`** - invoice maths with the right tax type:

```text
$ python gst.py calc --supplier-state 27 --pos 29 --item "Consulting,1,100000.40,18" --round-total
Tax type: IGST  (supplier 27 -> place of supply 29)
Taxable value  ₹1,00,000.40
IGST           ₹18,000.07
Round off      -0.47
Invoice total  ₹1,18,000.00
Rupees One Lakh Eighteen Thousand Only
```

**`india_validate.py`** - catch typos before they reach the GST portal or a payout:

```text
$ python india_validate.py auto 27AAPFU0939F1ZX HDFC0001234 ABCPE1234F
gstin   27AAPFU0939F1ZX     INVALID  (state: Maharashtra; ...)
        - check character is X, expected V (typo?)
ifsc    HDFC0001234         VALID  (bank_code: HDFC)
pan     ABCPE1234F          VALID  (entity: individual; ...)
```

Aadhaar is only ever printed masked (`XXXX XXXX 1234`).

**`upi_link.py`** - build and inspect UPI links and QR payloads:

```text
$ python upi_link.py build --pa shop@okaxis --pn "Asha Stores" --am 499 --tr ORD-1001 --mode 01
upi://pay?pa=shop@okaxis&pn=Asha%20Stores&tr=ORD-1001&am=499.00&cu=INR&mode=01
```

## ❓ Questions people ask

### How many times can I call UPI Check Transaction Status, and when?

At most 3 times, preferably within 2 hours. The first call should come no earlier than 60 seconds after initiation, per NPCI's 2026 consolidated circular, as of November 2026. An April 2025 circular said 90 seconds. Errors listed as final in NPCI Annexure C mean failed, so stop checking.
[More on this](plugins/india-stack/skills/upi-payments/SKILL.md)

### Why does the GST e-invoice portal (IRP) reject my invoice for late reporting?

Taxpayers with annual aggregate turnover of ₹10 crore or more cannot report an invoice, credit note or debit note to the IRP more than 30 days after its date, and the IRP enforces this. E-invoicing is mandatory once turnover exceeded ₹5 crore in any financial year since 2017-18, as of November 2026.
[More on this](plugins/india-stack/skills/gst-invoicing/SKILL.md)

### Can my Indian merchant site store customers' card numbers?

No. Since 1 October 2022, only card issuers and card networks may store card data. Merchants and payment aggregators may keep only the last four digits and the card issuer's name for tracking and reconciliation. Saved cards use card-on-file tokenisation, created with explicit customer consent and AFA. Checked as of November 2026.
[More on this](plugins/india-stack/skills/rbi-payment-rules/SKILL.md)

### What is the DPDP Act deadline to report a data breach in India?

Under the DPDP Rules, tell the Data Protection Board without delay and send a detailed report within 72 hours of becoming aware, unless the Board allows more time. Tell each affected person without delay too. Breach reporting and most other obligations start around 13 May 2027, as of November 2026.
[More on this](plugins/india-stack/skills/dpdp-privacy/SKILL.md)

Answers come from the linked skills, checked in November and December 2026. Rules, fees and limits change, so confirm one before you rely on it.

## 🗂️ Repository layout

```text
.claude-plugin/marketplace.json          marketplace manifest
plugins/india-stack/
  .claude-plugin/plugin.json             plugin manifest
  skills/<skill>/SKILL.md                one folder per skill
  skills/gst-invoicing/scripts/          gst.py, inr.py
  skills/india-data-validation/scripts/  india_validate.py
  skills/upi-payments/scripts/           upi_link.py
tests/validate_repo.py                   CI: manifests, frontmatter, links, scripts
```

## ⚠️ Disclaimer

These skills are **engineering guidance**, not legal, tax or compliance advice.
NPCI, RBI, GST, UIDAI and data-protection rules change frequently; confirm the
current circular, notification or rule before relying on a limit, rate or
deadline, and consult a qualified professional. Format checks do not prove an
identifier is genuine. Never paste real Aadhaar, PAN, bank or card details into
a chat. Viprasol Tech is not affiliated with NPCI, RBI, GSTN, UIDAI, NeGD,
Sahamati, MeitY, Anthropic or any payment provider mentioned here.

## 🤝 Contributing

Corrections with a link to the official circular or notification are the most
valuable contribution. See [CONTRIBUTING.md](CONTRIBUTING.md) and run
`python tests/validate_repo.py` before opening a PR. More free Claude Code packs
from Viprasol:
[claude-image-editing-skills](https://github.com/Viprasol-Tech/claude-image-editing-skills) ·
[claude-youtube-analytics-skills](https://github.com/Viprasol-Tech/claude-youtube-analytics-skills) ·
[claude-mt5-skills](https://github.com/Viprasol-Tech/claude-mt5-skills) ·
[claude-trading-risk-skills](https://github.com/Viprasol-Tech/claude-trading-risk-skills) ·
[claude-execution-tca-skills](https://github.com/Viprasol-Tech/claude-execution-tca-skills) ·
[claude-discord-bot-skills](https://github.com/Viprasol-Tech/claude-discord-bot-skills) ·
[claude-freqtrade-skills](https://github.com/Viprasol-Tech/claude-freqtrade-skills) ·
[claude-whatsapp-business-skills](https://github.com/Viprasol-Tech/claude-whatsapp-business-skills) ·
[claude-telegram-bot-skills](https://github.com/Viprasol-Tech/claude-telegram-bot-skills) ·
[claude-broker-api-skills](https://github.com/Viprasol-Tech/claude-broker-api-skills) ·
[claude-backtesting-skills](https://github.com/Viprasol-Tech/claude-backtesting-skills) ·
[claude-prediction-market-skills](https://github.com/Viprasol-Tech/claude-prediction-market-skills) ·
[claude-audio-editing-skills](https://github.com/Viprasol-Tech/claude-audio-editing-skills) ·
[claude-ml-trading-skills](https://github.com/Viprasol-Tech/claude-ml-trading-skills) ·
[claude-ai-trading-agent-skills](https://github.com/Viprasol-Tech/claude-ai-trading-agent-skills) ·
[claude-market-data-skills](https://github.com/Viprasol-Tech/claude-market-data-skills) ·
[claude-prop-firm-skills](https://github.com/Viprasol-Tech/claude-prop-firm-skills) ·
[claude-options-trading-skills](https://github.com/Viprasol-Tech/claude-options-trading-skills) ·
[claude-tradingview-automation-skills](https://github.com/Viprasol-Tech/claude-tradingview-automation-skills) ·
[claude-crypto-bot-skills](https://github.com/Viprasol-Tech/claude-crypto-bot-skills) ·
[claude-voice-agent-skills](https://github.com/Viprasol-Tech/claude-voice-agent-skills) ·
[claude-fintech-skills](https://github.com/Viprasol-Tech/claude-fintech-skills) ·
[claude-trading-skills](https://github.com/Viprasol-Tech/claude-trading-skills) ·
[claude-video-editing-skills](https://github.com/Viprasol-Tech/claude-video-editing-skills).

## 📬 Contact — Viprasol Tech Private Limited

Building a UPI, lending, wealth or GST product for India? We design and build
fintech platforms end to end.

- 🌐 Website: [viprasol.com](https://viprasol.com)
- ✉️ Email: [support@viprasol.com](mailto:support@viprasol.com)
- 💬 Telegram: [t.me/viprasol_help](https://t.me/viprasol_help) · 📱 WhatsApp: +91 96336 52112
- 🐙 GitHub: [@Viprasol-Tech](https://github.com/Viprasol-Tech) · 💼 [LinkedIn](https://www.linkedin.com/in/viprasol/) · 𝕏 [@viprasol](https://twitter.com/viprasol)

## License

[MIT](LICENSE) © 2026 Viprasol Tech Private Limited
