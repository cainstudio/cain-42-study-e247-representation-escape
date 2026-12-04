# e247-representation-escape-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001527 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T11:27:12Z |
| Merkle root | `f0a7e1fc0cdabd0372decd615d603b76586aa86219d676277f7ee4a8d01a8c7d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **REPRESENTATION_ESCAPE_SUPPORTED** |
| Files | 9 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e247-representation-escape-2026-12-01/`.

## Contents

- `E247_ENGINE_FREEZE.json`
- `E247_PREREGISTRATION.json`
- `E247_RUN_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SALT.revealed.json`
- `VERIFICATION_RESULTS.json`
- `verify_e247_offline.py`
