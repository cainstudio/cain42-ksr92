# KSR-92 — Shared mechanism discovery: no shared operator; class reuse works; no second-order gain

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED** · sealed **OMEGA-000002065** · 0 model calls · not peer reviewed

**Question.** Are KSR-91's four "distinct" operators one mechanism seen through different coordinates, and can a discovery process find, inherit, transfer and improve a reusable mechanism?

**Answers (preregistered, 20 seeds × 10 generations × 13 executable arms).**
- **No shared operator.** The KSR-82 generator draws each generation independently. Two of KSR-91's four operators are the *same* hidden operator in two coordinate systems; the others are different draws. Under four explicit symmetry groups (up to AGL(2,5) + output affine), operators from one lineage share an orbit at chance or below.
- **What is reusable is the class** (low-degree polynomial structure): held-out cost 0.153 of a full table vs 1.0 for memorising — CONFIRMED; its carrier/arity invariance is causal — CONFIRMED.
- **Not supported:** beating strong per-task search, a human-designed shared model, the frozen predecessor (second order), or the same data used once non-recursively (compounding) — all INFORMATIVE_NULL; cross-domain transfer UNDERPOWERED; reliability FAIL (1.43% false identifications vs 1% gate).

**Verify offline** (stdlib only, imports no CAIN code; recomputes every test, the orbits from scratch, the verdicts, manifest and Merkle root):

```
python3 -I bundle/verify_ksr92_offline.py bundle
```

The sealed files are in `bundle/`, byte-identical to the sealed bundle. Read `bundle/KSR92_FINAL_REPORT.md` first, then `KSR92_PHASE0.json` (reproduction of KSR-88/90/91 and recorded discrepancies), `KSR92_HYPOTHESIS_REGISTRY.json`, `KSR92_FAILURE_REGISTRY.json`, `KSR92_RAW_RESULTS.json`.

Seal: https://clawx.click/evidence/omega-publication-seals/seals/ksr92-shared-mechanism-discovery-2026-12-07.json · Page: https://clawx.click/ksr92.html

Engine source is withheld (FIRME AI CORPORATION IP rule); its SHA-256 hashes are in the preregistration. External novelty review and independent reproduction: **NOT OBTAINED**. FIRME AI CORPORATION — Vincent Noriega (founder) and his two co-founders.
