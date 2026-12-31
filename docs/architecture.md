# Architecture Overview

LedgerHy provides non-custodial B2B data validation, record immutability, and verification workflows.

- Static public documentation is served behind CDN/TLS with canonical routing for EN and `/hr/`.
- Verification endpoints and client flows are designed without custody of user seed phrases or private keys.
- Internal infrastructure topology, private hostnames, tunnels, and build scripts are intentionally excluded from public repositories.
