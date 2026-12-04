# e427n-byzantine-index-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Union, not majority: completeness is a set property.

| | |
|---|---|
| OMEGA seal | OMEGA-000000592 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T16:36:29Z |
| Merkle root | `ef84ceaff7b0afca58c0e7e6790abd4c9be9ec5b5ba3b1a2259bbeca3463970e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **BYZANTINE_INDEX_UNION_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e427n-byzantine-index-2026-11-27/`.

## Contents

- `E427N_ACCEPTANCE_REGISTRY.json`
- `E427N_DEVIATIONS.json`
- `E427N_EXTERNAL_REVIEW_STATUS.json`
- `E427N_FINAL_REPORT.md`
- `E427N_LIMITATIONS.md`
- `E427N_MANIFEST.json`
- `E427N_NEXT_PLAN.md`
- `E427N_OMEGA_SEAL.json`
- `E427N_PREREGISTRATION.json`
- `E427N_PREREGISTRATION_FREEZE.json`
- `E427N_PUBKEY.pem`
- `E427N_PUBLIC_SUMMARY.md`
- `E427N_RUN_REPORT.json`
- `E427N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e427n_offline.py`
