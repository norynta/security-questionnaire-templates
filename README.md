# Security Questionnaire Templates (SIG Lite, CAIQ v4, VSAQ) + `SECURITY.md`

[![Auto-Fill with TrustPacket](https://img.shields.io/badge/Auto--Fill%20in%205%20Min-TrustPacket-0f172a?style=flat-square)](https://norynta.com/trust)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

Clean, open-source starter CSV templates for enterprise security questionnaires (**SIG Lite**, **CAIQ v4**, **VSAQ**) plus a reusable `SECURITY.md` knowledge-base template — maintained by **[Norynta, Inc.](https://norynta.com/trust)** (US Delaware C-Corp).

## What's Inside

| Template | File | Use Case | Auto-Fill Now |
|---|---|---|---|
| **SIG Lite (25-Row Starter)** | [`templates/sig-lite-25-starter.csv`](templates/sig-lite-25-starter.csv) | Standard enterprise procurement & TPRM intake | [Auto-Fill with TrustPacket](https://norynta.com/trust) |
| **CSA CAIQ v4 (25-Row Starter)** | [`templates/caiq-v4-25-starter.csv`](templates/caiq-v4-25-starter.csv) | Cloud Security Alliance CCM v4 assessments | [Auto-Fill with TrustPacket](https://norynta.com/trust) |
| **VSAQ (25-Row Starter)** | [`templates/vsaq-25-starter.csv`](templates/vsaq-25-starter.csv) | Web app & SaaS vendor security reviews | [Auto-Fill with TrustPacket](https://norynta.com/trust) |
| **Vendor `SECURITY.md` KB** | [`templates/SECURITY.md`](templates/SECURITY.md) | Single source of truth for auto-filling any buyer sheet | [Generate Trust Center](https://norynta.com/trust) |

## How to Clear a 300-Row Security Questionnaire in < 5 Minutes

1. Document your actual security controls once in [`templates/SECURITY.md`](templates/SECURITY.md) (or gather your existing policies/architecture notes).
2. Open **[TrustPacket](https://norynta.com/trust)** (zero sales calls, zero annual contract — free 10-row live preview, $199 One-Time Deal Pass, or $499/mo Pro).
3. Upload your docs + your buyer's `.xlsx` or `.csv` questionnaire.
4. Export the filled `.xlsx`/`.csv` with:
   - Structured status per row (`YES`, `NO`, `PARTIAL`, `NEEDS_HUMAN`)
   - **Verbatim source citations** from your uploaded docs (never fabricated)
   - Confidence scores & strict refusal when evidence is missing
5. Publish your instant **NDA-gated Trust Center** (`/trust/t/<slug>`) and embeddable SVG badge to share with enterprise procurement teams.

## CLI & MCP Automation

Want to auto-fill questionnaires directly from your repo's `SECURITY.md` and `/docs` via CLI, GitHub Actions, or Claude/Cursor MCP?
See **[`norynta/trustpacket-cli`](https://github.com/norynta/trustpacket-cli)**.

## Contact & License

- Maintained by **Norynta, Inc.** (Zach Chen, `support@norynta.com`).
- MIT Licensed — free to fork, adapt, and use in your security & compliance workflow.
