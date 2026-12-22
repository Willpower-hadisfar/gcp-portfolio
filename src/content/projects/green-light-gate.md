---
order: 1
title: "Green-Light Gate & OpenCRE Attestation"
subtitle: "Continuous Verification, Signed Audit Receipts & PIAV"
category: "Architecture"
summary: "Enforces one operational rule: nothing runs or stays in active rotation without a valid, signed Green-Light attestation — pairing WORM evidence bundles, hash-chained ledgers, pr_only remediation, and OpenCRE hardware-rooted receipt mapping."
tech: ["Ed25519", "WORM Ledger", "OpenCRE", "IETF RATS", "DORA / NIS2"]
---

# PowerWorks Green-Light Gate & OpenCRE Attestation (PIAV)

*Part of the Powerworks **Pre-Implementation Architecture & Vendor Audit (PIAV)** practice — full overview at [powerworks.global/attestation](https://www.powerworks.global/attestation/).*

Shipping software without continuous verification builds silent security debt: leaked secrets, stale dependencies, drifted configs, and unpatched live containers. The Green-Light Gate replaces honor-system approvals with cryptographic proof: **nothing runs or stays in active rotation without a valid, signed attestation.**

### Core Architecture

- **Gate Runner (`powerworks.yaml`):** Active/passive API checks, secret/history scans, dependency audits, security header validation, and AI/MCP config checks producing `GREEN`, `AMBER`, or `RED` verdicts plus in-memory redacted failure bundles.
- **WORM Store & Hash-Chained Ledger:** Content-addressed evidence bundles with non-exportable KMS/transit Ed25519 signatures chained via `entry_hash = sha256(prev_entry_hash || canonical_json(record))`.
- **Fail-Closed Runtime Enforcer:** Rejects unsigned, 1-byte tampered, or stale-policy artifacts before admitting traffic; rolls back on drift while keeping the persistent data plane untouched.
- **First-Mate Remediation Sandbox (`pr_only`):** Consumes redacted bundles, opens bounded fix PRs back into `CANDIDATE`, locks `protected_paths`, and escalates after 2 retries.

### OpenCRE Hardening (OWASP AI Author Group)

Extends static OpenCRE mappings into runtime enforcement across four leaps: Policy-as-Code signed audit receipts (DSSE / Sigstore / `age`), silicon attestation & hardware roots of trust (TPM 2.0, DICE, SEV-SNP, TDX, CCA via IETF RATS/CoRIM/SPDM), signed version-pinned graph snapshots, and upstream standards anchoring.

### Built for CREST-Certified Auditors

Powerworks Global is not a CREST-accredited testing body and claims no accreditation. This architecture is built to speak independent auditors' language — reproducible `policy_sha256` scope, zero self-grading, and tamper-evident evidence. **Live reference POC details and schemas are available on request** via `info@powerworks.global`.
