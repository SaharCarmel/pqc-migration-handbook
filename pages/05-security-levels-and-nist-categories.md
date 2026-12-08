# 5. Security Levels and NIST Categories

> Load this page when: you must compare the strength of algorithms, read a parameter-set name correctly, or choose between category 1, 3 and 5.
> Kind: theory with reference tables. Last checked 2026-12-03 against NIST IR 8547 (October 2026).

## Quick reference

| NIST category | Defined as "at least as hard to break as" | Post-quantum parameter sets in this category |
|---|---|---|
| 1 | Key search on AES-128 | ML-KEM-512, SLH-DSA 128s and 128f |
| 2 | Collision search on SHA-256 | ML-DSA-44 |
| 3 | Key search on AES-192 | ML-KEM-768, ML-DSA-65, SLH-DSA 192s and 192f |
| 4 | Collision search on SHA-384 | none of the three standards |
| 5 | Key search on AES-256 | ML-KEM-1024, ML-DSA-87, SLH-DSA 256s and 256f |

Source: IR Table 1, Table 3 and Table 5. ML-DSA-44 drops to category 1 if its random bit generator gives less than 192 bits of security (IR Table 3, note 2).

## What "n-bit security" means

A scheme has n-bit security when the best known attack needs about 2^n operations. To get the figure, take the base-2 logarithm of the attack cost: an attack of one million operations is about 20 bits (A p.83-84).

Three things follow.

**Key length is not security level.** A key of n bits gives at most n bits. Public-key schemes give much less than their key length, by design. The numbers in "ML-KEM-768" and "ML-DSA-65" are not bit strengths at all (A p.83). Read the level from the tables on this page and on page 9.

**The unit matters.** "One operation" can be cheap or costly, so two schemes at the same nominal level can differ in real attack cost (A p.83-84). Real cost also depends on whether the attack can be run in parallel, how much memory it needs, and how many targets exist. With M targets, finding one key costs about 2^n divided by M (A p.84-86).

**The NIST categories fix the unit.** Lattice attack costs are hard to state as a single bit count (A p.390-391). NIST does not publish a bit count for post-quantum security. It defines five categories, each tied to a well-understood attack on AES or SHA (IR section 4.1, Table 1). So choose a category. Do not tune parameters.

## Classical equivalences

Use this table to state what the classical half of a system provides today. Every public-key row is zero against a large quantum computer.

| Classical strength | Symmetric | RSA or DH modulus | Elliptic curve | Examples |
|---|---|---|---|---|
| 80 bits | (retired) | 1,024 | 160 | Broken or retired. Fix now |
| 112 bits | 3DES (retired) | 2,048 | 224 | RSA-2048 |
| 128 bits | AES-128 | 3,072 | 256 | P-256, X25519, Ed25519 |
| 192 bits | AES-192 | 7,680 | 384 | P-384 |
| 256 bits | AES-256 | 15,360 | 512 | P-521 |

Source: the NIST SP 800-57 figures as reproduced in R p.39-40, with curve examples from W p.134-137 and A p.333-334. Two of the books give lower, personal estimates for RSA (A p.83, 263-264, 278) and one gives a dated size-by-year table (F p.220-222). Use the NIST figures in compliance statements.

One of the tables in R p.39-40 also shows a "quantum defence" row with 15,424-bit RSA and 512-bit curves. Do not use that row. No RSA or curve size resists Shor's algorithm (page 4, page 20).

## How to choose a level

**128 or 256 for symmetric keys.** The practical choice is between 128-bit and 256-bit security. Lower levels are not enough, and more than 256 is not needed (A p.87-88).

**Size by data lifetime.** One design rule from the books: a system may run for 30 years and its data may need 20 years of secrecy after that, so design for 50 years (F p.68). Data that must stay secret for decades needs the stronger keys today, because the level needed is set by the data's lifetime, not by the key's lifetime (F p.221-222).

**The books' doubling rule against the NIST position.** The books say to move to 256-bit symmetric keys and longer hashes (W p.333, 349, A p.380-381, F p.92). NIST says its approved symmetric primitives with at least 128 bits of classical security meet at least category 1, and it does not plan a transition away from them (IR section 4.1.3). Both are consistent in practice: AES-128 is acceptable, and AES-256 is the conservative choice for long-lived data. Some policies, for example for United States national security systems, require AES-256 (WEB).

**What NIST does remove on the symmetric side.** Symmetric cryptography at the 112-bit level is disallowed in 2030. SHA-1 is disallowed in FIPS-validated modules after 2030 (IR section 4.1.3, Table 8 note 4). These dates are not caused by quantum computers.

**Category for the post-quantum algorithms.** NIST recommends ML-KEM-768 as the default parameter set, because it gives a large security margin at a reasonable cost (IR section 4.1.2). Lattice parameters are set from the best known attacks, not from proofs, so a better attack lowers every estimate at once (B p.160-161, 181-183). A higher parameter set turns such an advance into a loss of margin, not a break.

**A system is as strong as its weakest scheme.** A common finding is one scheme at 256 bits beside another at 100 bits (A p.98). Aim for consistent levels across key establishment, signature, cipher, hash and key derivation.

## Rules

RULE 5.1: Never read a security level from a key length, a parameter-set name, a comment or a variable name. Read the real parameters (modulus bits, curve name, parameter set) and map them with the tables on this page and page 9. WHY: developers who were told to use "128-bit security" have deployed 128-bit RSA moduli, which factor at once (A p.270). APPLY: the inventory records the real parameter, the classical level and the NIST category in separate fields.

RULE 5.2: Use ML-KEM-768 (category 3) as the default for key establishment. Use ML-KEM-1024 where a policy demands category 5. Use ML-KEM-512 only when a size limit forces it and the choice is recorded. WHY: NIST names ML-KEM-768 as the default (IR section 4.1.2). APPLY: page 9 gives the sizes.

RULE 5.3: For data that must stay secret for 10 years or more, use 256-bit symmetric keys (AES-256 or ChaCha20) and a hash of 384 bits or more where the hash protects that data. WHY: the doubling rule keeps at least 128 bits against a quantum search, and the level must match the data's lifetime (A p.380-381, F p.221-222). APPLY: this is a parameter change. Do it in the same pass as the key-exchange change. AES-128 elsewhere is acceptable (IR section 4.1.3).

RULE 5.4: Use only the parameter sets named in FIPS 203, 204 and 205. Do not accept custom or "optimised" lattice parameters or variants. WHY: the special structure that makes a variant faster can also make it weak, and schemes with many settings get misconfigured (B p.24, 38, A p.91-92). APPLY: reject a library that asks you to pick a dimension, a modulus or a noise level.

RULE 5.5: Remove every public-key size below the 112-bit classical level (RSA or DH below 2,048 bits, curves below 224 bits) as a present-day defect, separate from the quantum work. WHY: such keys are within reach of classical attack now, and in 2015 public servers still accepted 512-bit parameters kept for old clients (A p.97, 264). APPLY: severity CRITICAL. Do not wait for the post-quantum change.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. IR = NIST IR 8547. WEB = web-checked, see page 21.
