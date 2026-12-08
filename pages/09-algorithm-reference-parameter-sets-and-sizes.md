# 9. Algorithm Reference: Parameter Sets and Sizes

> Load this page when: you need the exact size of a key, ciphertext or signature, the default parameter set, or the mapping from a classical algorithm to its replacement.
> Kind: reference. Every size on this page was read from the final standards on 2026-12-03. Sizes are in bytes.

## Replacement map

| Classical use | Classical algorithms | Replace with | Notes |
|---|---|---|---|
| Key exchange in a protocol | ECDH, X25519, DH | ML-KEM, normally in a hybrid with X25519 or P-256 | Page 14 for TLS, page 17 for SSH |
| Encrypt a key to a public key | RSA-OAEP, RSA PKCS#1 v1.5, ECIES | ML-KEM plus a symmetric cipher | Page 17 |
| Signature, general | RSA, ECDSA, EdDSA | ML-DSA | Page 16 for certificates, page 17 for tokens |
| Signature, most conservative | RSA, ECDSA | SLH-DSA | Large signatures. Page 7 |
| Firmware and software signing in hardware | RSA, ECDSA | LMS or XMSS (stateful), or SLH-DSA, or ML-DSA | Pages 7 and 18 |
| Data encryption | AES, ChaCha20 | No change. 256-bit keys for long-lived data | Page 5 |
| Hash, MAC, key derivation | SHA-2, SHA-3, HMAC, HKDF | No change | Page 5 |

Approved post-quantum algorithms per NIST: ML-KEM for key establishment (IR Table 5). ML-DSA, SLH-DSA, LMS, HSS, XMSS and XMSS-MT for signatures (IR Table 3). NIST states that ML-KEM is the only approved post-quantum key-establishment scheme at this time and that HQC will be approved after publication (IR section 4.1.2).

## ML-KEM (FIPS 203)

| Parameter set | NIST category | Encapsulation key (public) | Decapsulation key (private) | Ciphertext | Shared secret | Decapsulation failure rate |
|---|---|---|---|---|---|---|
| ML-KEM-512 | 1 | 800 | 1,632 | 768 | 32 | 2^-138.8 |
| ML-KEM-768 | 3 | 1,184 | 2,400 | 1,088 | 32 | 2^-164.8 |
| ML-KEM-1024 | 5 | 1,568 | 3,168 | 1,568 | 32 | 2^-174.8 |

Sources: F203 Table 3 and Table 1. Categories from IR Table 5. **Default: ML-KEM-768** (IR section 4.1.2).

Required random-generator strength: 128 bits for ML-KEM-512, 192 bits for ML-KEM-768, 256 bits for ML-KEM-1024 (F203 section 3.3).

## ML-DSA (FIPS 204)

| Parameter set | NIST category | Public key | Private key | Signature |
|---|---|---|---|---|
| ML-DSA-44 | 2 | 1,312 | 2,560 | 2,420 |
| ML-DSA-65 | 3 | 1,952 | 4,032 | 3,309 |
| ML-DSA-87 | 5 | 2,592 | 4,896 | 4,627 |

Sources: F204 Table 2. Categories from IR Table 3. ML-DSA-44 is category 1 if the random generator gives less than 192 bits (IR Table 3, note 2).

NIST names no default for ML-DSA in the documents read for this book. Match the category to the ML-KEM set in use: ML-DSA-65 with ML-KEM-768. ML-DSA-44 is the choice when signature bytes are the limit, for example in a certificate chain (page 15).

## SLH-DSA (FIPS 205)

| Parameter sets (SHA2 and SHAKE forms) | NIST category | Public key | Signature |
|---|---|---|---|
| SLH-DSA-128s | 1 | 32 | 7,856 |
| SLH-DSA-128f | 1 | 32 | 17,088 |
| SLH-DSA-192s | 3 | 48 | 16,224 |
| SLH-DSA-192f | 3 | 48 | 35,664 |
| SLH-DSA-256s | 5 | 64 | 29,792 |
| SLH-DSA-256f | 5 | 64 | 49,856 |

Source: F205 Table 2. Each row exists in a SHA2 form and a SHAKE form with the same sizes, for 12 parameter sets in total. "s" means smaller signatures and slower signing. "f" means faster signing and larger signatures (F205 section 11). The sets are designed for up to 2^64 signatures per key (F205 section 11).

## Stateful hash-based signatures (SP 800-208)

LMS, HSS, XMSS and XMSS-MT are approved with SHA-256 or SHAKE256, at 192-bit output (category 3) or 256-bit output (category 5) (IR Table 3). Sizes depend on the tree height and the Winternitz setting chosen at key creation, so read them from SP 800-208 for the exact parameter set. They must run in a hardware module that does not export the key (SP208 section 8.1).

## The classical sizes you are replacing

| Item | Size | Source |
|---|---|---|
| X25519 public value (TLS key share) | 32 | R p.56 |
| Ed25519 public key, signature | 32, 64 | W p.347 |
| ECDSA P-256 signature | 64 | A p.336-338 |
| RSA-2048 signature | 256 | Arithmetic: the signature is as long as the modulus |
| RSA-4096 signature | 512 | A p.336-338 |

## Growth factors

These ratios are arithmetic on the tables above.

| Change | Before | After | Factor |
|---|---|---|---|
| Key share, X25519 to ML-KEM-768 encapsulation key | 32 | 1,184 | 37 |
| Signature, Ed25519 or P-256 to ML-DSA-44 | 64 | 2,420 | 38 |
| Signature, Ed25519 or P-256 to ML-DSA-65 | 64 | 3,309 | 52 |
| Signature, RSA-2048 to ML-DSA-65 | 256 | 3,309 | 13 |
| Public key, Ed25519 to ML-DSA-65 | 32 | 1,952 | 61 |
| Signature, Ed25519 to SLH-DSA-128s | 64 | 7,856 | 123 |

The cost of the lattice algorithms is in bytes, not in processor time. They use only small-number arithmetic and are fast (B p.152, 155). Classical baselines for comparison, measured on one core with a 2020 server processor: RSA-2048 about 1,000 signatures and 22,000 verifications per second, ECDSA P-256 about 20,500 signatures and 6,500 verifications per second (R p.354-356, 455-456). Measure the post-quantum algorithms on your own hardware with the same tool (page 19). This book gives no speed numbers for them, because none was read in a primary source.

## Hybrid key exchange in TLS 1.3

| Group name | Parts | Client share | Server share |
|---|---|---|---|
| X25519MLKEM768 | X25519 and ML-KEM-768 | 1,216 (1,184 + 32) | 1,120 (1,088 + 32) |
| SecP256r1MLKEM768 | P-256 ECDH and ML-KEM-768 | 1,249 (1,184 + 65) | 1,153 (1,088 + 65) |
| SecP384r1MLKEM1024 | P-384 ECDH and ML-KEM-1024 | 1,665 (1,568 + 97) | 1,665 (1,568 + 97) |

The group names are defined in RFC 10024, "Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3", a Proposed Standard dated August 2026 (WEB). The share sizes are arithmetic from F203 Table 3 plus the classical share: 32 bytes for X25519, and 65 and 97 bytes for uncompressed P-256 and P-384 points. Confirm the code points and the byte order in the RFC before you parse or build a share. A library does this for you.

## Other algorithm status

| Algorithm | Status | Source |
|---|---|---|
| HQC (code-based KEM) | Selected. FIPS in development. Not yet approved | IR sections 2.1.2 and 4.1.2 |
| Signature derived from Falcon | FIPS in development | IR section 2.1.1 |
| More signature schemes | Under evaluation by NIST | IR section 2.1.1 |
| More SLH-DSA parameter sets with lower signing limits | Specified in SP 800-230, per a note in FIPS 205 | F205 section 11 note |

NIST says it does not expect to standardise any more signature or key-establishment algorithms that are not quantum-resistant (IR sections 4.1.1 and 4.1.2).

## Rules

RULE 9.1: Take every size from this page or from the standard. Do not take sizes from a book, a blog post or memory. WHY: the books give round figures for the round-3 candidates, for example "about 1 kilobyte" and "about 3 KB" (W p.345, 347), and the final sizes differ by parameter set. APPLY: when a size is a buffer length, a column width or a protocol limit, use the exact number from the tables.

RULE 9.2: Size every buffer, column, header limit and message limit for the largest parameter set you may ever switch to, not for the one you deploy first. For signatures that means 4,627 bytes for ML-DSA and 49,856 bytes for SLH-DSA. WHY: a system that cannot hold a larger value must be re-engineered at the moment it needs to change (F p.222, 235, 266). APPLY: never infer the algorithm from the length of a value. Store an algorithm identifier next to it (page 13).

RULE 9.3: Do not deploy HQC or a Falcon-derived signature in production from a draft. WHY: neither has a final standard, and a draft can change in ways that break compatibility, as Kyber and Dilithium did (F203 Appendix C, F204 Appendix D). APPLY: recheck their status at each review of this book.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. F203, F204, F205 = FIPS 203, 204, 205. SP208 = NIST SP 800-208. IR = NIST IR 8547. WEB = web-checked, see page 21.
