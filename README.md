# ZecAudit Public Reports

Signed public audit reports generated with `zecaudit` `v0.2.2`, with decrypted memos redacted by default (`memos_included: false`).

## Issuer Signing Key
- **Algorithm:** Ed25519
- **Public Key (`pub.hex`):** `bc7452302d6bd0701fc9cdabb7b019a0ad4b0b7e2087b2ed60ac90e2edcc9ac2`
- **Fingerprint:** `52401faca5c51341`

> Note: Pinning the issuer key from a separate channel (website or profile) provides stronger assurance than reading it from the same repository as the report.

## Published Reports
- **`reports/2026-12-18/`** — Report ID `zecaudit-fc6761a4-4912-4f8b-823a-376fb37db2c3` (`audit_report.json`, `audit_report.csv`, `audit_report.pdf`)

## How to Verify Offline
1. Download `verifier/verifier.html` from https://github.com/assemdido/zecaudit/tree/main/verifier and open it locally in your browser.
2. Load `audit_report.json` and `audit_report.csv` from the report folder, plus `pub.hex` (or paste the hex key above).
3. Confirm the status reads `VALID (Pinned Key Match)`.
