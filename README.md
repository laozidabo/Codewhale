# Catalog refresh contribution evidence — 2026-12-09

This dedicated evidence branch is not a source-code integration branch.

- [Six-file fix commit](https://github.com/laozidabo/Codewhale/commit/31140e39c04a6c7ee7060065344257648eab7a80)
- [Source branch](https://github.com/laozidabo/Codewhale/tree/contribution/catalog-refresh-20261209)
- [Download complete offline evidence](./catalog-refresh-evidence-20261209.zip)
- [Patch](./catalog-refresh-20261209.patch)
- The complete English and Chinese technical reports are inside the ZIP.

The ZIP extracts to `catalog-refresh-evidence/` and includes the real source snapshot, standalone Python reproduction helper, full field-level data audit, and executed-check logs. Repository-local and runtime path labels in public reports/logs are redacted; original snapshot and patch bytes are unchanged. The original snapshot hash and patch hash below are verified against the locally reviewed package.

Base: `fbfb04730783a5ba2242b3307939c3cda58a951e`.

Executed: final Python 22/22, intended baseline failure with four conflicts, preservation of the previous lock after rejection, exact source/lock/seed reconstruction, website facts check, and isolated local workflow computation replay. Rust compilation/tests/rustfmt and hosted CI were not executed. The remote Catalog refresh workflow remained manually disabled at the audit.

## Reproduce

In a clean Codewhale checkout at the base, with the ZIP extracted alongside it:

```sh
git apply --check ../catalog-refresh-evidence/catalog-refresh-20261209.patch
git apply ../catalog-refresh-evidence/catalog-refresh-20261209.patch
python3 ../catalog-refresh-evidence/reproduce_offline.py --repo . --baseline-red
```

Python 3.11+ and a recent Git supporting `--no-lazy-fetch` are needed. The helper reads local bytes and writes only temporary verification files. `EXPECTED RED` proves the original defect; the helper's final exit status should be zero.

## Integrity

- Public bundle SHA-256: `912cb70ec370d1611c278647a2d47cb41f22f64d7fefb3109c51e1d9c96c2eb1`
- Patch SHA-256: `3e73cc658a9504f4062582f7b41af5fbdd4728f96c7e1c07340a30c1d4c69e6f`
- Source snapshot SHA-256: `34f7a810d11a2a05b1b641dc3a594fcf6b06b5c2d059254811c86f97a3495d2e`

The extracted package contains `SHA256SUMS` for all its other files. The technical report was prepared during the local verification phase; the eventual Contribution issue is the submitted record.

Code changes and original contribution material are offered under the project's MIT license. The archive also preserves publicly retrieved source data and GitHub evidence with provenance links.
