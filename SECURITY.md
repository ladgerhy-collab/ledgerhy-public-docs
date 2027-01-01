# Security Policy

## Entity & Non-Custodial Scope

**LedgerHy LLC** (Wyoming Filing ID: `2026-002120363`, 30 N Gould St Ste N, Sheridan, WY 82801, USA) is an independent enterprise software provider building multi-chain validation, cryptographic audit logs, and hybrid consortium ledger infrastructure.

* **Non-custodial architecture:** LedgerHy LLC is not a bank, custodian, or broker-dealer. Client cryptographic keys are generated and controlled client-side (`wallet.ledgerhy.com`), and LedgerHy never holds, pools, or unilaterally moves client funds.
* **Public verification boundary:** The public verification endpoint (`POST https://ledgerhy.com/api/v1/verify`) operates strictly in read-only mode against permissioned consortium attestation streams (`lh_lot_attestations`).
* **Privacy & audit logging:** Operational audit trails store cryptographic SHA-256 digests and on-chain transaction references rather than raw sensitive payloads.

## Supported Assets & Scope

Security reports are welcomed for the following production surfaces:

| Surface | URL / Identifier | Scope |
| --- | --- | --- |
| Corporate & Verification Portal | `https://ledgerhy.com` | Public web application, `/verify` portal, and `POST /api/v1/verify` API |
| Enterprise Console / dApp | `https://wallet.ledgerhy.com` | Client-side key management and consortium state interface |
| Public Documentation | `https://github.com/ledgerhy/ledgerhy-public-docs` | Public API specifications and documentation |

## Reporting a Vulnerability

If you discover a security vulnerability, cryptographic flaw, or abuse vector affecting LedgerHy services, please report it privately before any public disclosure:

* **Security Contact:** `support@ledgerhy.com` (subject prefix: `[SECURITY]`)
* **Include in your report:**
  * Affected endpoint, domain, or component
  * Clear reproduction steps or proof-of-concept request/response
  * Potential security impact and any suggested remediation

### Response Targets

* **Initial acknowledgment:** Within 2 business days
* **Triage and severity assessment:** Within 5 business days
* **Remediation & coordinated disclosure:** Prioritized by severity; we coordinate disclosure timing with the reporter once a fix is deployed.

## Responsible Disclosure Rules

Please follow standard coordinated disclosure practices when testing LedgerHy surfaces:

* Do not perform denial-of-service (DoS/DDoS), volumetric stress testing, or automated brute-force attacks that bypass published rate limits.
* Do not attempt to access, modify, or exfiltrate data belonging to other tenants or organizations.
* Do not use social engineering, phishing, or physical attacks against LedgerHy personnel or service providers.

## Brand Disambiguation

LedgerHy LLC (`ledgerhy.com`) is an independent US software company and is **not** affiliated with Ledger SAS (`ledger.com`) or any hardware wallet manufacturer.
