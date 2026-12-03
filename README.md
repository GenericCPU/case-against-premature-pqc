# The Security Inversion: Why Premature Post-Quantum Migration Makes Systems Less Secure Today

**Author:** Brandon Cryderman ([`@GenericCPU`](https://github.com/GenericCPU))  
**Date:** December 2026  
**Full Paper:** [Read `PAPER.md`](./PAPER.md)

---

## Executive Summary

A growing consensus urges immediate, wholesale migration from elliptic-curve cryptography (ECC) to post-quantum cryptography (PQC) across TLS, hardware devices, and financial networks such as Bitcoin. This paper argues that **prematurely replacing battle-tested classical signatures with standalone post-quantum schemes is a net-negative security trade today**.

Security engineering is not about eliminating a single hypothetical threat at any cost—it is about minimizing *total* expected risk under finite engineering and audit budgets. Rushing into immature post-quantum deployments trades a distant, unbuilt physical threat for **immediate, classical, exploitable attack surfaces**:

| Risk Dimension | Battle-Tested ECC (`secp256k1` / `Ed25519`) | Premature Standalone PQC (`ML-DSA`, `FN-DSA`, `SLH-DSA`, `XMSS`) |
|---|---|---|
| **Cryptanalytic Maturity** | ~40 years of intense public scrutiny | ~10–15 years; structured-lattice assumptions still young; Round 3/4 finalists (SIKE, Rainbow) fell to classical laptop attacks |
| **Side-Channel Hardening** | Decades of constant-time hardware & software engineering | Rejection sampling, NTTs, and floating-point Gaussian sampling leak keys (e.g., *KyberSlash*, single-trace EM attacks) |
| **Size & DoS Surface** | 32–33 B pubkey, 64 B signature (~96 B total) | 16x to 779x larger; breaks MTUs, bloats UTXO/mempool validation, overflows hardware-wallet RAM |
| **Operational Fragility** | Stateless, deterministic (`RFC 6979`) | Stateful hash schemes (XMSS/LMS) catastrophically leak private keys on backup restore or state reuse |
| **Migration Complexity** | Single, well-understood verification path | Dual-mode parsers, downgrade paths, and consensus-split differentials |

### Core Takeaways

1. **Stop conflating encryption with signatures.** *Harvest Now, Decrypt Later* (HNDL) applies to long-lived confidentiality, where **hybrid key exchange** (`X25519 + ML-KEM`) is a sound hedge because security holds as long as *either* primitive survives. HNDL does **not** apply to digital signatures or unspent hash-locked Bitcoin outputs (P2PKH without address reuse).
2. **Classical breaks in young math are not hypothetical.** Top NIST candidates—including Round 4's SIKE (broken in ~1 hour on a single CPU core) and Round 3 finalist Rainbow (broken over a weekend on a laptop)—collapsed under classical cryptanalysis just before standardization.
3. **Implementation bugs kill systems today.** Lattice cryptography introduces complex arithmetic, secret-dependent branching/division (*KyberSlash*), and heavy masking requirements that overwhelm constrained hardware.
4. **Migrate on physical evidence, not hype.** Enforce address hygiene (never reuse addresses), maintain cryptographic agility, deploy hybrid KEMs where long-term confidentiality is required, and gate signature migrations on verifiable fault-tolerant quantum milestones.

---

## Contents

- [`PAPER.md`](./PAPER.md) — Full technical paper with quantitative comparisons, attack-surface analysis, and bibliography.
- [`LICENSE`](./LICENSE) — CC BY 4.0 International.

## Citation

```bibtex
@misc{cryderman2026prematurepqc,
  author = {Brandon Cryderman},
  title  = {The Security Inversion: Why Premature Post-Quantum Migration Makes Systems Less Secure Today},
  year   = {2026},
  url    = {https://github.com/GenericCPU/case-against-premature-pqc}
}
```
