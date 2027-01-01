# LedgerHy Public Documentation

Public reference documentation and transparency notes for **LedgerHy LLC** (`https://ledgerhy.com/`), maintained at `https://github.com/ledgerhy/ledgerhy-public-docs`.

## Entity & Non-Affiliation Notice
- **Legal Entity:** LedgerHy LLC (Wyoming Secretary of State Filing ID: `2026-002120363`)
- **Registered Address:** 30 N Gould St Ste N, Sheridan, WY 82801, USA
- **Scope:** Independent non-custodial software and verification infrastructure provider. Not a bank, custodian, or broker-dealer.
- **Non-Affiliation:** LedgerHy LLC is **not** affiliated with, endorsed by, or associated with Ledger SAS (`ledger.com`) or hardware wallet manufacturers.

## Canonical Endpoints
- English portal: https://ledgerhy.com/
- Croatian portal (`/hr/`): https://ledgerhy.com/hr/
- Sitemap: https://ledgerhy.com/sitemap.xml
- AI/LLM manifest: https://ledgerhy.com/llms.txt
- Robots policy: https://ledgerhy.com/robots.txt

## Repository Contents
- `CHANGELOG.md` — High-level public release notes
- `SECURITY.md` — Vulnerability reporting guidelines

## Developer Quickstart

Verify a lot, attestation, or document reference against the public LedgerHy verification API (`POST /api/v1/verify`):

```bash
curl -sS -X POST "[https://ledgerhy.com/api/v1/verify](https://ledgerhy.com/api/v1/verify)" \
  -H "Content-Type: application/json" \
  -d '{"reference_id":"E2E-LOT-VALID-20261225200557-b8bbbc"}'
```

* **Optional Turnstile check:** Public read-only verification does not require a token, but if a Turnstile token is supplied, it must pass server-side verification (invalid tokens return `403`, unavailable verification returns `503`).
* **Allowed origins:** Browser requests from `https://ledgerhy.com` and `https://www.ledgerhy.com` are allowed; other `Origin` headers are rejected with `403`.
* **Rate limiting:** 60 requests per 60 seconds per client IP (`429` with `Retry-After`).

## Response Schema

Every response returns four top-level keys (`status`, `reference_id`, `audit_log`, `consortium_proof`), plus error metadata on non-`200` responses.

| HTTP Status | `status` | Notes |
| --- | --- | --- |
| `200` | `"verified"` / `"revoked"` / `"unconfirmed"` | Populated `audit_log` and `consortium_proof` from the on-chain attestation stream (`REVOKED` takes precedence in chain order). |
| `400` | error | Invalid `Content-Type`, malformed JSON, body over 8 KB, or invalid `reference_id` (`^[A-Za-z0-9][A-Za-z0-9._:/-]{0,127}$`). |
| `403` | error | Disallowed `Origin` or failed Turnstile token check. |
| `404` | `"not_found"` | Reference not found on-chain; `audit_log` and `consortium_proof` are `null`. |
| `405` | error | Non-`POST` method (includes `Allow: POST`). |
| `429` | error | Rate limit exceeded (`Retry-After`). |
| `503` | error | Upstream verification check unavailable. |

### `200 OK` Example (`verified`)

```json
{
  "status": "verified",
  "reference_id": "E2E-LOT-VALID-20261225200557-b8bbbc",
  "audit_log": {
    "entry_id": "d1346137-f981-4a18-809d-85f6e884e194",
    "txid": "9c566ccd435306de8d1e4dedee5c42921e9f65fa4dc70bd6959ea85fec0adfb8",
    "stream": "lh_lot_attestations",
    "block_number": 421093,
    "block_hash": "0023a45b9340f0021741ed05de286d2b3c3e8e6559bead33fd5fcb897d4573f2",
    "previous_block_hash": "002d518af7ddcc94b46aee4fdecedf70b0a443eb485207a4bc90e2642e5dc621",
    "previous_hash": "002d518af7ddcc94b46aee4fdecedf70b0a443eb485207a4bc90e2642e5dc621",
    "current_hash": "9f9380a4130559dfbfcb85e1846d1453600531b5916104efe293fb51656ba6a5",
    "confirmations": 37021,
    "timestamp": 1798229194
  },
  "consortium_proof": {
    "confirmed": true,
    "signed": true,
    "consensus": "permissioned-multichain",
    "chain": "mychain",
    "miner": "19UwNY1rfmSykzfrzmSSMcCsFP3JMDbyGDRQ65",
    "miner_authorized": true,
    "permitted_signers": 5,
    "block_number": 421093,
    "block_hash": "0023a45b9340f0021741ed05de286d2b3c3e8e6559bead33fd5fcb897d4573f2"
  }
}
```

### `404 Not Found` Example

```json
{
  "status": "not_found",
  "reference_id": "LH-2027-0001",
  "audit_log": null,
  "consortium_proof": null,
  "error": "reference_not_found",
  "message": "No verification record found for the supplied reference_id."
}
```

## What the Response Means

- status - Je li zapis potvrden (verified).
- reference_id - Oznaka dokumenta ili posiljke koja se provjerava.
- audit_log - Zapis u lancu (ID unosa, broj bloka i hash prethodnog/trenutnog zapisa).
- consortium_proof - Potvrda da su cvorovi konzorcija potpisali zapis.
