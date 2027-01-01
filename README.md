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

## Developer Quickstart (Example)

Napomena: ovo je primjer dok se ne potvrde konacne API rute na ledgerhy.com.

curl -sS -X POST "https://ledgerhy.com/api/v1/verify" -H "Content-Type: application/json" -d '{"reference_id":"LH-2027-0001"}'

## What the Response Means

- status - Je li zapis potvrden (verified).
- reference_id - Oznaka dokumenta ili posiljke koja se provjerava.
- audit_log - Zapis u lancu (ID unosa, broj bloka i hash prethodnog/trenutnog zapisa).
- consortium_proof - Potvrda da su cvorovi konzorcija potpisali zapis.
