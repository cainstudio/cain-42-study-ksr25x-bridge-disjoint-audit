# ksr25x-bridge-disjoint-audit-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001655 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T21:52:54Z |
| Merkle root | `d0204eaa131e33d8661ada52036e9596bea999ffdd71aa0419ee0c8c46b3422d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **KSR25_GAIN_IS_BRIDGE_REUSE** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr25x-bridge-disjoint-audit-2026-12-02/`.

## Contents

- `DEV_REPORT.json`
- `KSR25X_FREEZE.json`
- `KSR25X_REPORT.json`
- `KSR25X_REPORT.md`
- `KSR25X_ROWS.json`
- `KSR25X_TRINITY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `verify_ksr25x_offline.py`
