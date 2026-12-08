# Security Posture & Knowledge Base (`SECURITY.md`)

> Fill this single Markdown file once with your real security controls, then upload it to [TrustPacket](https://norynta.com/trust) alongside any buyer's `.xlsx` or `.csv` questionnaire (SIG Lite, CAIQ v4, VSAQ, custom) to auto-fill answers with verbatim source citations in under 5 minutes.

## 1. Organization & Governance
- **Legal Entity:** [Your Company, Inc. — e.g. Delaware C-Corp]
- **Security Contact:** security@yourdomain.com
- **Security Policy Review Cadence:** Annually (last reviewed: YYYY-MM-DD)
- **Executive Owner:** [CTO / VP Engineering]

## 2. Hosting & Infrastructure
- **Cloud Providers:** [e.g. Cloudflare Workers/D1, AWS us-east-1, Hetzner]
- **Environment Isolation:** Production is logically isolated from development and staging accounts.
- **Network Protection:** Edge WAF, automated DDoS mitigation, strict firewall ingress rules.

## 3. Encryption & Secrets
- **In Transit:** TLS 1.2+ enforced on all public endpoints (HSTS enabled).
- **At Rest:** AES-256 encryption enabled across production databases and object storage.
- **Secrets Management:** Stored exclusively in managed encrypted secrets vaults; never committed to Git.

## 4. Identity & Access Management
- **MFA:** Enforced for all administrative access to cloud accounts, source control, and production databases.
- **Least Privilege:** Role-based access control (RBAC); access revoked within 24 hours of offboarding.
- **Access Reviews:** Conducted quarterly.

## 5. Application Security & SDLC
- **Code Review:** Required peer review and automated CI checks before merging to `main`.
- **Vulnerability Scanning:** Automated dependency and CVE scanning in CI; critical CVEs patched within 72 hours.
- **OWASP Controls:** Parameterized SQL queries, output encoding, CSRF protection, and strict HTTP security headers.

## 6. AI & Data Privacy
- **Model Training:** Customer data is **never** used to train shared or third-party AI foundation models.
- **Data Deletion:** Customer data permanently deleted within 30 days of written request or termination.
- **DPA & Subprocessors:** Standard DPA available upon request; subprocessors listed in our Trust Center.

## 7. Logging, Backups & Incident Response
- **Audit Logging:** Authentication, administrative, and sensitive access events are logged with UTC timestamps.
- **Backups:** Automated daily encrypted backups with periodic restore verification.
- **Incident Notification:** Affected customers notified within 72 hours of confirming a security incident involving customer data.
