# The Security Inversion: Why Premature Post-Quantum Migration Makes Systems Less Secure Today

**Author:** Brandon Cryderman (`@GenericCPU`)  
**Date:** December 2026  
**License:** CC BY 4.0 International  
**Repository:** https://github.com/GenericCPU/case-against-premature-pqc

---

## Abstract

The cryptography and security industry is undergoing a coordinated push to replace elliptic-curve cryptography (ECC) with post-quantum cryptography (PQC) across transport protocols, embedded hardware, and decentralized financial networks. While preparing for long-term cryptographic agility is prudent, this paper argues that **prematurely replacing battle-tested classical digital signatures with standalone post-quantum schemes produces a security inversion: it degrades real-world security today in exchange for defending against a threat that does not yet exist physically**.

We analyze five concrete, classical attack surfaces introduced by rushed PQC deployment: (1) cryptanalytic immaturity of structured-lattice and alternative algebraic assumptions, underscored by the late-stage classical collapse of NIST candidates such as SIKE and Rainbow; (2) severe implementation and side-channel exposure in lattice arithmetic, rejection sampling, and floating-point Gaussian sampling (exemplified by *KyberSlash* and single-trace electromagnetic attacks); (3) 16x–779x key and signature bloat that creates network fragmentation, denial-of-service (DoS), and constrained-hardware failure modes; (4) operational catastrophes in stateful hash-based signatures; and (5) dual-mode migration complexity, downgrade vectors, and consensus-split hazards. Finally, we separate confidentiality—where *Harvest Now, Decrypt Later* justifies **hybrid** key encapsulation—from authentication and UTXO-based systems such as Bitcoin, where address hygiene eliminates offline public-key exposure, and propose an evidence-based engineering framework tied to verifiable fault-tolerant quantum milestones.

---

## 1. Introduction: The Security Inversion Problem

Security engineering is an exercise in total-risk minimization under finite budgets of engineering time, formal audit capacity, bandwidth, memory, and human operational reliability. Every cryptographic migration carries non-zero transition risk: new mathematical assumptions, new codebases, new side channels, new protocol states, and new failure modes. A migration improves net security if and only if the expected risk eliminated exceeds the expected risk introduced.

Current discourse around post-quantum cryptography routinely violates this basic principle by treating quantum risk as binary and infinite while treating the classical attack surface of PQC as zero. In reality, the two risks are deeply asymmetric in time and probability:

- **The quantum threat to 256-bit ECC** requires a fault-tolerant, cryptographically relevant quantum computer (CRQC) capable of executing billions of error-corrected quantum gates across thousands of logical qubits. No such machine exists today, nor is there a demonstrated engineering path that makes one imminent.
- **The classical threat to newly deployed PQC** is immediate, global, and accessible to any adversary with a laptop, a network connection, or an oscilloscope.

When an organization replaces a forty-year-old, constant-time, formally verified elliptic-curve signature stack (`secp256k1`, `Ed25519`) with a standalone post-quantum signature scheme whose algebra, implementations, and protocol integrations have not survived a decade of adversarial production exposure, it does not become “quantum-proof.” It becomes **classically weaker today** in order to hedge against a machine that may not arrive for decades—or may require different countermeasures by the time it does.

This phenomenon is **the security inversion**: an intervention marketed as a security upgrade that increases the probability of catastrophic compromise over the relevant operational horizon.

---

## 2. Threat-Model Asymmetry: Confidentiality vs. Authentication

The single most consequential analytical error in mainstream PQC advocacy is treating **encryption (confidentiality)** and **digital signatures (authentication)** as if they share the same threat timeline. They do not.

### 2.1 Where “Harvest Now, Decrypt Later” Applies—and Why Hybrids Work

For long-lived confidential communications (e.g., diplomatic traffic, medical records, corporate secrets transmitted over TLS), an adversary can record encrypted ciphertexts today and store them indefinitely. If a CRQC is constructed twenty years from now, the adversary can retroactively break the classical Diffie-Hellman key exchange (`X25519`, `P-256`) and decrypt the historical archive.

Crucially, key exchange admits a **strictly additive hedge**: a **hybrid Key Encapsulation Mechanism (KEM)** combining a classical exchange with a post-quantum KEM (e.g., `X25519 + ML-KEM-768`) via a secure key combiner. In a hybrid KEM, confidentiality holds as long as *either* component remains unbroken. If a classical shortcut breaks `ML-KEM` tomorrow, `X25519` still protects the session. The remaining costs—larger handshakes, packet fragmentation, and parser bugs—are real and must be engineered carefully, but the *cryptographic* downside of a mathematical break in the new primitive is bounded.

### 2.2 Why “Harvest Now, Forge Later” Does Not Exist for Signatures

Digital signatures do not have a retroactive decryption problem. A TLS handshake authenticated today, a software release verified today, or a Bitcoin transaction mined into a block today cannot be “harvested” and forged twenty years later to rewrite past verification. To forge a signature, a quantum adversary must possess an operational CRQC **at the time the signature is accepted**.

This distinction is even sharper in UTXO-based systems like Bitcoin:

1. **Unspent public keys are hidden behind hashes.** Standard Pay-to-Public-Key-Hash (`P2PKH`) outputs commit only to `RIPEMD160(SHA256(pubkey))`. Shor's algorithm does not break cryptographic hash functions; Grover's algorithm offers at most a quadratic speedup—still leaving 160-bit and 256-bit hashes far beyond practical quantum preimage attacks when accounting for serial circuit depth and error-correction overhead.
2. **Address hygiene eliminates offline exposure.** When a wallet never reuses addresses, an output's public key is never revealed on-chain until the owner broadcasts a spending transaction. A quantum adversary cannot spend years offline factoring or computing discrete logarithms against unspent funds; they would have to break `secp256k1` **inside the mempool-to-block confirmation window** (minutes)—requiring a vastly faster, lower-latency CRQC than an offline attack.
3. **Standalone PQ signatures invert the hybrid safety property.** Unlike hybrid encryption, replacing ECC signatures with standalone PQ signatures means a classical break in the PQ scheme immediately compromises every user. Conversely, requiring *dual* (hybrid) signatures doubles verification complexity, compounds signature bloat, and inherits the worst operational properties of both schemes.

Conflating HNDL confidentiality risk with signature urgency is the primary driver of premature PQC mandates.

---

## 3. Cryptanalytic Immaturity: What Broken NIST Candidates Taught Us

Cryptographic confidence is not conferred by a standards body's stamp; it is earned through decades of failed attacks by motivated adversaries. Elliptic-curve cryptography (introduced independently by Koblitz and Miller in 1985) has survived roughly forty years of intensive cryptanalysis, with `secp256k1` and `Curve25519` among the most scrutinized mathematical objects in computer science. RSA and finite-field Diffie-Hellman have survived nearly fifty.

By contrast, the modern post-quantum portfolio is mathematically young—and the NIST PQC standardization process (2016–2024) demonstrated just how fragile young algebraic assumptions can be even after years of global review.

### 3.1 High-Profile Classical Collapses on Commodity Hardware

Several flagship NIST candidates—schemes that survived multiple rounds of expert peer review and were poised for global deployment—were completely shattered by *classical* algorithms running on ordinary computers:

- **SIKE (Supersingular Isogeny Key Encapsulation) — NIST Round 4 Alternate:** Widely praised for having the smallest key sizes of any PQC candidate, SIKE survived six years of NIST evaluation and reached Round 4. In July 2022, Wouter Castryck and Thomas Decru published an algebraic key-recovery attack using Kani's reducibility criterion on genus-2 abelian surfaces (Richelot isogenies) [1]. `SIKEp434` (NIST Security Level 1) fell in **62 minutes on a single CPU core**, and `SIKEp751` (Level 5) fell in roughly 21 hours—later generalized by Maino, Martindale, and Robert into a polynomial-time classical break for arbitrary starting curves [2].
- **Rainbow (Multivariate Signature) — NIST Round 3 Finalist:** One of only three signature finalists under consideration for standardization. In February 2022, Ward Beullens demonstrated a rectangular MinRank / intersection attack that recovered the secret key of Rainbow-Ia in **53 hours on a standard laptop** [3].
- **GeMSS & LUOV — NIST Round 3 / Round 2 Candidates:** Both multivariate signature schemes suffered devastating classical key-recovery attacks during standardization (Tao, Petzoldt, and Ding at CRYPTO 2021 [4]; Ding & Schmidt 2019 and Beullens 2020 [5]).

The lesson of SIKE and Rainbow is not merely that “the NIST process worked by filtering them out.” The lesson is that **schemes can pass years of elite peer review and still hide fatal classical shortcuts**—and had organizations rushed to deploy SIKE or Rainbow in production ahead of schedule, they would have traded an unbuilt quantum threat for total classical compromise on a laptop.

### 3.2 The Structured-Lattice Bet

NIST's primary standardized schemes—`ML-KEM` (FIPS 203, formerly Kyber) [6], `ML-DSA` (FIPS 204, formerly Dilithium) [7], and draft `FN-DSA` (formerly Falcon)—all rest on **structured lattices**: Module-LWE, Module-SIS, and NTRU lattices over cyclotomic polynomial rings.

This is a deliberate engineering trade-off:

- **Unstructured lattices** (plain LWE/SIS) enjoy strong worst-case-to-average-case reductions, but require megabyte-scale keys that are impractical for most protocols.
- **Structured lattices** introduce algebraic ring structure to shrink keys to kilobytes and enable fast Number Theoretic Transforms (NTTs).

In cryptanalysis, **extra algebraic structure is where shortcuts live**. History already offers warning shots: subfield lattice attacks broke “overstretched” NTRU parameters (Albrecht, Bai, and Ducas, CRYPTO 2016 [8]), and attacks against the Principal Ideal Problem in cyclotomic fields (Cramer, Ducas, Peikert, and Regev, EUROCRYPT 2016 [9]) forced careful parameter margins. While `ML-KEM` and `ML-DSA` resist all currently known classical and quantum attacks, their underlying concrete hardness estimates (core-SVP models, BKZ sieving costs) continue to be refined every year. Betting the entire global signature infrastructure on ~10–15 years of structured-lattice cryptanalysis—while discarding ~40 years of ECC maturity—is an unnecessary concentration of systemic risk.

---

## 4. The Implementation and Side-Channel Attack Surface

Even if the underlying mathematics of `ML-KEM`, `ML-DSA`, and `FN-DSA` never falls, **most real-world cryptographic failures are implementation failures, not mathematical breaks**. It took the industry more than two decades to learn how to implement ECC in constant time, resistant to cache-timing, power, electromagnetic (EM), and fault-injection attacks, culminating in clean designs like `Ed25519` and deterministic `RFC 6979` signing [10].

Post-quantum lattice schemes dramatically expand the implementation attack surface.

### 4.1 KyberSlash: Constant-Time Fragility in Reference Code

In December 2023—*after* Kyber had already been selected as NIST's flagship KEM—Daniel J. Bernstein, Karolina Varner, and collaborators disclosed **KyberSlash** [11]. Across the official reference C implementation, PQClean, `liboqs`, and numerous production ports in Rust, Go, and C, secret-dependent integer division (`/` on secret polynomial coefficients during message decoding/decompression) compiled to variable-time CPU division instructions.

Because hardware division takes different cycle counts depending on operand values, timing measurements leaked secret key material—enabling full key recovery in widely deployed, actively audited libraries. If subtle constant-time regressions slipped through the most scrutinized PQC reference code on Earth, the long tail of third-party wallets, embedded firmware, and protocol libraries faces far worse exposure.

### 4.2 Rejection Sampling, NTTs, and Fault Injection

Unlike deterministic ECDSA/Schnorr signing—which executes a fixed sequence of scalar multiplications—lattice signature schemes introduce inherently leaky control flow and arithmetic:

- **Rejection sampling (`ML-DSA`):** Signing generates candidate signatures in a loop and rejects any candidate whose coefficients exceed norm bounds (to prevent the signature from leaking the secret key). The number of iterations, timing of aborts, and memory access patterns must be strictly isolated from observers. Fault-injection attacks (such as inducing a single-bit flip during NTT or nonce generation) have been shown to recover full secret keys from deterministic Dilithium implementations [12], and side-channel-assisted existential forgery attacks have been demonstrated against unprotected and partially protected implementations [13].
- **Floating-point Gaussian sampling (`FN-DSA` / Falcon):** Falcon achieves the smallest lattice signatures (~666 bytes), making it attractive to bandwidth-constrained protocols like blockchains. However, Falcon signing requires **53-bit IEEE-754 double-precision floating-point FFTs and discrete Gaussian sampling** over trapdoor bases. Making floating-point operations constant-time, bit-exact, and side-channel resistant across x86, ARM, RISC-V, and hardware secure elements is notoriously difficult. Karabulut and Aysu (2021) demonstrated electromagnetic side-channel key recovery against Falcon's floating-point multiplication on an ARM Cortex-M4 microcontroller [14].

### 4.3 The Hardware-Wallet and Constrained-Device Cliff

High-assurance key custody relies on hardware security modules (HSMs), smart cards, and hardware wallets—devices intentionally built with minimal attack surfaces, tiny RAM budgets (often 32 KB to 256 KB), and simple, verifiable silicon.

Lattice signing with side-channel masking (Boolean and arithmetic masking to resist Differential Power Analysis) multiplies RAM usage and cycle counts dramatically. Forcing PQC onto constrained hardware creates a perverse security outcome: vendors must either **omit side-channel countermeasures** to fit in memory, **upgrade to larger, more complex general-purpose microcontrollers** with vastly bigger firmware attack surfaces, or **offload cryptographic preparation to untrusted host computers**. Every one of those workarounds makes key theft *easier today*.

---

## 5. Protocol, Network, and Consensus Attack Surfaces

Cryptography does not run in isolation; it runs inside packets, mempools, consensus parsers, and backup systems. Post-quantum primitives are an order of magnitude (or two) larger than elliptic-curve primitives, and that size delta breaks assumptions baked into decades of protocol engineering.

### 5.1 Quantitative Size Bloat Across Standardized Primitives

| Scheme | Category | Public Key | Signature / Ciphertext | Combined Auth / Exchange | Ratio vs. ECC (`secp256k1` / `X25519`) |
|---|---|---:|---:|---:|---:|
| **ECDSA / Schnorr (`secp256k1`)** | Classical Signature | 32–33 B | 64 B | 96–97 B | **1x (baseline)** |
| **Ed25519** | Classical Signature | 32 B | 64 B | 96 B | **1x** |
| **FN-DSA-512 (Falcon-512)** | Lattice Signature (Draft FIPS 206) | 897 B | ~666 B | ~1,563 B | **~16x** |
| **ML-DSA-44 (FIPS 204, L2)** | Lattice Signature | 1,312 B | 2,420 B | 3,732 B | **~39x** |
| **ML-DSA-65 (FIPS 204, L3)** | Lattice Signature | 1,952 B | 3,309 B | 5,261 B | **~55x** |
| **ML-DSA-87 (FIPS 204, L5)** | Lattice Signature | 2,592 B | 4,627 B | 7,219 B | **~75x** |
| **SLH-DSA-128s (FIPS 205)** | Stateless Hash Sig (Small) | 32 B | 7,856 B | 7,888 B | **~82x** |
| **SLH-DSA-128f (FIPS 205)** | Stateless Hash Sig (Fast) | 32 B | 17,088 B | 17,120 B | **~178x** |
| **SLH-DSA-256f (FIPS 205)** | Stateless Hash Sig (L5 Fast) | 32 B | 49,856 B | 49,888 B | **~520x** (779x sig-only) |
| **X25519** | Classical KEM | 32 B | 32 B | 64 B | **1x (baseline)** |
| **ML-KEM-768 (FIPS 203, L3)** | Lattice KEM | 1,184 B | 1,088 B | 2,272 B | **~35.5x** |

*Note: `SLH-DSA` [15] avoids lattice assumptions entirely—relying only on hash functions—but pays an extreme price in signature size (7.8 KB to 49.9 KB) or signing latency.*

### 5.2 Fragmentation, Amplification, and Denial-of-Service

- **Transport protocols (TLS / QUIC / DNSSEC):** A hybrid `X25519 + ML-KEM-768` ClientHello routinely exceeds a single 1,500-byte Ethernet MTU, forcing TCP segmentation or QUIC Initial packet fragmentation. Fragmented handshakes break legacy middleboxes, complicate stateless retry cookies, and worsen UDP amplification ratios in protocols like DNSSEC where multi-kilobyte PQ signatures are returned in response to tiny queries.
- **Blockchain & UTXO networks:** Replacing ~96 bytes of per-input authentication with 3.7 KB–17 KB of PQ authentication dramatically inflates transaction weight, block propagation latency, mempool memory consumption, and initial block download (IBD) storage. Higher verification and relay costs lower effective throughput and create asymmetric CPU/bandwidth DoS vectors against full nodes and miners.

### 5.3 Stateful Hash-Based Signatures: The Operational Death Trap

Because structured lattices are young and stateless hash-based signatures (`SLH-DSA`) are enormous, engineers are periodically tempted by **stateful hash-based signatures** (`XMSS` [RFC 8391] and `LMS` [RFC 8554]) [16], which offer compact keys and purely hash-based security.

In practice, stateful signatures are an **operational catastrophe** for general-purpose wallets and servers. Every signature consumes a one-time leaf index in a Merkle tree; **reusing a leaf index even once leaks the private key**. In real deployments, state reuse is almost guaranteed over time:

- Restoring a wallet from a seed phrase or an older disk backup.
- Rolling back a virtual machine snapshot or container image.
- Running two devices or failover replicas from the same credential store.
- Experiencing an unclean crash between signing and persisting the incremented counter to durable storage.

Replacing stateless `secp256k1` with stateful signatures trades a hypothetical quantum adversary for a **deterministic, self-inflicted classical key loss**.

### 5.4 Migration Complexity, Parser Differentials, and Governance Risk

Transitions are the most dangerous phase in any protocol's lifecycle:

1. **Doubled state machines and downgrade attacks:** Supporting classical and post-quantum suites simultaneously doubles handshake negotiation, certificate chains, and verification paths—historically a rich source of downgrade bugs and algorithm-confusion vulnerabilities.
2. **Consensus-split parser differentials:** In decentralized networks, two node implementations that disagree on a single edge case of a complex PQ encoding (e.g., non-canonical polynomial coefficients, malformed hint vectors in `ML-DSA`, or rounding edge cases in `FN-DSA`) can split the chain. Strict canonical encoding rules for 2,400–49,000-byte structured objects are vastly harder to specify and audit than 64-byte Schnorr signatures.
3. **Forced-migration and confiscation proposals:** In Bitcoin, premature alarmism has already inspired proposals to freeze, deprecate, or confiscate older UTXOs under the banner of “quantum protection.” Introducing coercive social-layer interventions to burn or seize user coins creates an *immediate* property-rights and governance attack that is far more dangerous than any physical quantum processor.

---

## 6. Calibrating the Physical Quantum Threat

A rigorous risk analysis must distinguish between **Noisy Intermediate-Scale Quantum (NISQ)** devices and a **Fault-Tolerant, Cryptographically Relevant Quantum Computer (CRQC)**.

### 6.1 What Breaking 256-Bit ECC Physically Requires

Shor's algorithm breaks elliptic-curve discrete logarithms in polynomial time—*given a fault-tolerant quantum computer*. Concrete quantum resource estimates quantify the gap between today's hardware and a CRQC:

- **Logical resources:** Roetteler et al. (ASIACRYPT 2017) [17] and Häner et al. (PQCrypto 2020) [18] estimate that computing a discrete logarithm on a 256-bit elliptic curve requires roughly **2,330 to ~3,000 logical qubits** and **billions of fault-tolerant T-gates** executed coherently.
- **Physical error-correction overhead:** Because physical qubits decohere rapidly and suffer gate errors around `10^-3`, fault tolerance requires quantum error-correcting codes (such as surface codes) that bundle hundreds to thousands of physical qubits per logical qubit, plus dedicated “magic state factories” to distill T-gates and real-time classical decoding with microsecond latency. Breaking 256-bit ECC within a realistic window requires **millions of coherent physical qubits**—and breaking it within a Bitcoin mempool window (minutes) requires an order of magnitude more parallelism and speed.
- **Where hardware actually stands:** Landmark experiments—such as Google Quantum AI's 2024 demonstration of below-threshold quantum error correction on Willow [19]—represent genuine scientific progress, but demonstrated **a single logical qubit acting as quantum memory**, not thousands of logical qubits executing deep universal arithmetic circuits. Physical qubit counts advertised in press releases (hundreds to ~1,000 noisy qubits) cannot run Shor's algorithm at cryptographic scale; without fault-tolerant logical gate depth, noisy qubits do not scale to breaking ECC.

### 6.2 Opportunity Cost Is a Security Vulnerability

Every engineering hour spent auditing complex lattice masking, rewriting hardware-wallet firmware, debugging fragmented handshakes, and coordinating high-risk consensus migrations is an hour *not* spent fixing the vulnerabilities that actually drain funds and compromise systems today: memory-safety bugs, phishing and signing-UI deception, supply-chain attacks, key-backup loss, address reuse, and access-control failures.

Misallocating finite security budgets toward the loudest theoretical threat while starving defenses against active classical exploits is itself a major failure mode.

---

## 7. A Risk-Minimizing Engineering Strategy

Rejecting premature standalone PQC migration is **not** an argument for complacency. It is an argument for disciplined, risk-proportional engineering built on four pillars:

### Pillar 1: Separate Confidentiality from Authentication
- **Use hybrid KEMs where long-term secrecy matters.** For TLS connections or archives protecting data that must remain confidential for 15–30+ years, deploy **hybrid** key exchange (`X25519 + ML-KEM-768`) with a vetted combiner. Never drop the classical component.
- **Hold the line on classical signatures.** Keep battle-tested `secp256k1` / `Ed25519` for digital signatures until PQ signature schemes and their constant-time, masked implementations survive years of adversarial production scrutiny.

### Pillar 2: Enforce Cryptographic Hygiene Today
- **Eliminate address reuse in Bitcoin and UTXO wallets.** Never reusing addresses keeps unspent public keys hidden behind cryptographic hashes (`P2PKH`) until the moment of spend. This single, zero-bloat, classical best practice neutralizes offline quantum harvesting *today* with zero new attack surface.
- **Keep deterministic, stateless signing.** Preserve `RFC 6979` / `Ed25519` and avoid stateful hash-based schemes (`XMSS`/`LMS`) in any environment where backups, snapshots, or multi-device restores exist.

### Pillar 3: Build Cryptographic Agility—Not Premature Swap-Outs
- Design protocols, key derivation, and wallet abstractions with clean versioned algorithm identifiers so a future transition can be executed cleanly *if and when* physical evidence warrants it.
- Keep PQ verification and signing paths isolated in experimental/research builds and testnets so implementations mature in the open without endangering production custody.

### Pillar 4: Gate Signature Migration on Verifiable Physical Milestones
Migration decisions should be triggered by **observable physics**, not marketing headlines or raw noisy-qubit counts:

| Milestone Tier | Observable Physical Evidence | Appropriate Engineering Action |
|---|---|---|
| **Tier 0 (Current)** | Noisy physical qubits; single/few logical qubit memories | Enforce address hygiene; use hybrid KEMs for long-lived confidentiality; keep ECC signatures; mature PQC implementations in research/testnets |
| **Tier 1 (Early FTQC)** | Demonstrated fault-tolerant universal logical gate sets across dozens of logical qubits with sustained T-gate distillation | Finalize production-hardened, formally verified, side-channel-masked PQ signature stacks and opt-in migration specifications |
| **Tier 2 (Scaling FTQC)** | Demonstrated scaling roadmap to hundreds of logical qubits executing deep modular arithmetic | Deploy opt-in hybrid or PQ signature paths in production protocols with multi-year deprecation windows—never coercive confiscation |

---

## 8. Conclusion

Post-quantum cryptography is an essential long-term research investment, and hybrid key encapsulation is already a practical hedge for long-lived encrypted traffic. **Standalone post-quantum signature migration today is neither.**

Rushing to replace forty years of hardened elliptic-curve signatures with young structured-lattice math, leaky rejection-sampling and floating-point implementations, 39x–520x larger payloads, and fragile migration state machines does not make systems “quantum-proof.” It makes them **less secure right now** against real, classical adversaries—while solving a threat that remains physically unbuilt and, for hash-locked unspent Bitcoin outputs, largely neutralized by basic address hygiene.

Real security follows evidence, not hype. Until fault-tolerant quantum hardware crosses verifiable physical thresholds—and post-quantum signature math and implementations earn their battle scars in the open—the most secure engineering choice is clear: **hedge long-term encryption with hybrids, eliminate address reuse, maintain cryptographic agility, and refuse to trade proven classical security for immature post-quantum risk.**

---

## References

1. W. Castryck and T. Decru, *An efficient key recovery attack on SIDH*, IACR Cryptology ePrint Archive 2022/975 (2022); EUROCRYPT 2023.
2. L. Maino, C. Martindale, L. Panny, G. Pope, and B. Wesolowski, *A direct key recovery attack on SIDH*, EUROCRYPT 2023; D. Robert, *Breaking SIDH in polynomial time*, EUROCRYPT 2023.
3. W. Beullens, *Breaking Rainbow Takes a Weekend on a Laptop*, CRYPTO 2022; IACR ePrint 2022/214.
4. C. Tao, A. Petzoldt, and J. Ding, *Efficient Key Recovery for All HFE Signature Variants* (GeMSS), CRYPTO 2021.
5. J. Ding and D. Schmidt, *Cryptanalysis of LUOV*, IACR ePrint 2019; W. Beullens, *Improved Cryptanalysis of UOV and Rainbow*, EUROCRYPT 2020.
6. National Institute of Standards and Technology (NIST), *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM)*, August 2024.
7. National Institute of Standards and Technology (NIST), *FIPS 204: Module-Lattice-Based Digital Signature Standard (ML-DSA)*, August 2024.
8. M. Albrecht, S. Bai, and L. Ducas, *A Subfield Lattice Attack on Overstretched NTRU Assumptions*, CRYPTO 2016.
9. R. Cramer, L. Ducas, C. Peikert, and O. Regev, *Recovering Short Generators of Principal Ideals in Cyclotomic Rings*, EUROCRYPT 2016.
10. T. Pornin, *Deterministic Usage of the Digital Signature Algorithm (DSA) and Elliptic Curve Digital Signature Algorithm (ECDSA)*, IETF RFC 6979, August 2013.
11. D. J. Bernstein, K. Varner, et al., *KyberSlash: Exploiting secret-dependent division timings in Kyber implementations*, December 2023–2024, https://kyberslash.cr.yp.to/.
12. L. G. Bruinderink and P. Pessl, *Differential Fault Attacks on Deterministic Lattice Signatures*, IACR Transactions on Cryptographic Hardware and Embedded Systems (TCHES), 2018(3).
13. P. Ravi, M. P. Jhanwar, J. Howe, A. Chattopadhyay, and S. Bhasin, *Side-channel assisted existential forgery attack on Dilithium*, IACR ePrint 2018/821.
14. E. Karabulut and A. Aysu, *Falcon Down: Breaking Falcon Post-Quantum Signature Scheme through Side-Channel Attacks*, 58th ACM/IEEE Design Automation Conference (DAC), 2021.
15. National Institute of Standards and Technology (NIST), *FIPS 205: Stateless Hash-Based Digital Signature Standard (SLH-DSA)*, August 2024.
16. A. Huelsing, D. Butin, S. Gazdag, J. Rijneveld, and A. Mohaisen, *XMSS: eXtended Merkle Signature Scheme*, IETF RFC 8391 (2018); D. McGrew, M. Curcio, and S. Fluhrer, *Leighton-Micali Hash-Based Signatures (LMS)*, IETF RFC 8554 (2019).
17. M. Roetteler, M. Naehrig, K. M. Svore, and K. Lauter, *Quantum Resource Estimates for Computing Elliptic Curve Discrete Logarithms*, ASIACRYPT 2017.
18. T. Häner, S. Jaques, M. Naehrig, M. Roetteler, and M. Soeken, *Improved Quantum Circuits for Elliptic Curve Discrete Logarithms*, PQCrypto 2020.
19. Google Quantum AI and Collaborators, *Quantum error correction below the surface code threshold*, Nature 638, 920–926 (2025; arXiv:2408.13687).
