# 6. Lattice Cryptography: How ML-KEM and ML-DSA Work

> Load this page when: you must explain how the two main NIST algorithms work, why their keys are about a kilobyte, why ML-DSA signing can take a variable time, or why a KEM can reject a ciphertext without an error.
> Kind: theory. Last checked 2026-12-03 against FIPS 203 and FIPS 204. For sizes go to page 9. For use in code go to pages 13, 14 and 17.

## Quick reference

| Question | Short answer |
|---|---|
| What problem protects ML-KEM and ML-DSA? | Solving noisy linear equations in many unknowns (learning with errors) and finding short solutions to linear equations (short integer solution) |
| Why are keys and ciphertexts about 1 KB or more? | They are lists of small numbers modulo q, not single large numbers |
| What shape is ML-KEM? | A KEM: KeyGen, Encaps, Decaps (page 3) |
| What shape is ML-DSA? | A commit, challenge, response signature, like EdDSA, with a retry loop |
| Can decapsulation fail? | Yes, with a designed, negligible chance: about 2^-139 to 2^-175 (F203 Table 1) |
| Are ML-KEM and ML-DSA the same bytes as Kyber and Dilithium? | No. The final standards differ from the round-3 submissions (F203 Appendix C, F204 Appendix D) |

## Lattices and the hard problems

A lattice is a regular grid of points in a space with many dimensions. It is the set of all whole-number combinations of a few basis vectors. The same lattice has many bases: some with short, nearly perpendicular vectors, and some with long, skewed ones (B p.152-154).

Two problems on lattices are believed hard in high dimension: find the shortest non-zero lattice point, and find the lattice point nearest to a given point. The best known methods either take exponential time or run fast and give a very poor answer (B p.153-154, W p.340-343).

Cryptographic schemes use two problems that are simple to state with linear algebra modulo a number q (A p.385-386, B p.158-159, 177):

- **Learning with errors (LWE).** You are given a random matrix A and the vector b = A·s + e, where s is secret and e is a small random error. Find s. Without the error, ordinary equation solving gives s at once. With the error, and in high dimension, no efficient method is known.
- **Short integer solution (SIS).** You are given a random matrix A. Find a short whole-number vector y with A·y = 0 modulo q.

A small picture of LWE: take the secret s = (3, 6) and the public vectors (5, 2) and (2, 0). The exact products are 5·3 + 2·6 = 27 and 2·3 + 0·6 = 6. The published values are these numbers with a small error added to each. From exact values you solve for s. From noisy values, with hundreds of unknowns, you cannot (W p.342-343).

The name "lattice-based" describes the best attack, not the daily arithmetic. The schemes do additions and multiplications of small numbers. A break would need a solution to a lattice problem (W p.340-343). This is also why the schemes are fast: no large-number arithmetic is needed (B p.152, 155).

"Module" in the names ML-KEM and ML-DSA refers to a structured form of these problems that makes keys compact. Plain LWE with a proof needed public keys of megabits. The structured form brought them to about a kilobyte (B p.184, W p.342-343). The structure is a newer assumption than plain LWE (B p.191).

## How encryption is built on LWE

This is the idea inside ML-KEM (W p.343-345, B p.177-180).

1. **Keys.** Pick a random matrix A, a small secret s and a small error e. The public key is A and t = A·s + e. Recovering s from the public key is the LWE problem.
2. **Encrypt.** The sender picks its own small secret r and small errors. It computes a first value u from A and r, which works like a one-time public key. It computes a mask from t and r, and adds the message to the mask. Each message bit is first scaled to about q/2, so a 0 stays near 0 and a 1 lands near q/2.
3. **Decrypt.** The receiver computes its own version of the mask from s and u and subtracts it. The two masks differ only by products of small numbers. What is left is the scaled bit plus a little noise. Rounding to "near 0" or "near q/2" gives the bit back.

Two consequences matter in practice.

**The scheme is encrypt and decrypt shaped.** That is why it is used as a KEM: the "message" is a random secret, and the ciphertext travels to the key owner (W p.343-345).

**Decryption works only because the noise stays small.** A large noise value is unlikely but possible, so there is a designed chance of failure (B p.174-176, 180). For ML-KEM the standard gives the rate: 2^-138.8 for ML-KEM-512, 2^-164.8 for ML-KEM-768 and 2^-174.8 for ML-KEM-1024 (F203 Table 1). No application needs error correction for this.

## From encryption to ML-KEM

The basic encryption scheme resists only a passive attacker. With a decryption service that answers chosen ciphertexts, an attacker can recover the private key (B p.171, 190). Watching whether changed ciphertexts decrypt correctly is enough to attack such schemes (B p.140-142).

FIPS 203 therefore wraps the basic scheme, which it calls K-PKE, in a construction that resists chosen ciphertexts. The standard says K-PKE must not be used as a stand-alone scheme (F203 section 3.2). The wrap works like this:

- Encaps does not pick the encryption randomness freely. It derives it from the random message by hashing, so the same message always gives the same ciphertext.
- Decaps decrypts, then encrypts the result again and compares the new ciphertext with the one it received.
- If they differ, Decaps does not report an error. It returns a different secret, computed as a hash of the ciphertext and a secret value stored in the private key. The standard calls this implicit rejection (F203 section 6.3, Algorithm 18).

So a tampered ciphertext gives the two sides different secrets, and the protocol fails later, at the first message that uses the key. The attacker learns nothing from the failure. The comparison flag itself is secret data and must be destroyed (F203 section 6.3).

FIPS 203 adds implementation requirements. Page 19 turns them into rules:

- Inputs must be checked before Encaps and Decaps run: the encapsulation key gets a length check and a modulus check, and the decapsulation key and ciphertext get length checks and a hash check (F203 sections 7.2 and 7.3).
- Randomness must come from an approved generator with at least 128, 192 or 256 bits of strength for ML-KEM-512, 768 and 1024 (F203 section 3.3).
- Intermediate values must be destroyed. The key-generation seed is as sensitive as the private key (F203 section 3.3).
- Floating-point arithmetic must not be used (F203 section 3.3).

The shared secret that ML-KEM returns is 32 bytes and can be used as a key without further derivation (F203 Table 3, IR section 3.2.1).

## How ML-DSA signs

ML-DSA follows the commit, challenge, response template from page 3, moved to lattices (W p.345-347, F204 section 3.3).

1. **Keys.** The public key is A and t = A·s1 + s2. The small vectors s1 and s2 are the private key.
2. **Commit.** The signer picks a random vector y and computes a commitment from A·y.
3. **Challenge.** The challenge c is a hash of the message and the commitment. Nobody can choose it.
4. **Response.** The signer computes z = y + c·s1.
5. **Verify.** The verifier recomputes the commitment from A, z, c and t, and checks that the hash matches and that z is small.

**The abort step.** The response z mixes the secret s1 with the random y. If the signer released every z, the collected signatures would slowly leak s1. So the signer checks that each number in z lies inside a fixed range. If one is outside, the signer discards this attempt and starts again with a new y. FIPS 204 calls this rejection sampling and names the construction Fiat-Shamir with Aborts (F204 section 3.3). A second check of the same kind keeps the scheme correct.

This step has a history. Early lattice signatures did not hide the key in this way. Each signature leaked a little, and enough signatures gave the private key (B p.185-188). The exact sampling and rejection logic is the security of the scheme.

Two practical consequences:

- **Signing time varies.** The number of attempts is random. Do not assume a constant signing time in a tight loop or a short timeout (W p.345-347).
- **The randomness y must never repeat or be guessable.** FIPS 204 states this directly (F204 section 3.4).

**Hedged and deterministic signing.** By default ML-DSA derives y from both fresh randomness and a value stored in the private key. This is the hedged variant. Fresh randomness helps against side-channel and fault attacks. The stored value protects against a weak random generator at signing time. A fully deterministic variant is allowed for signers with no randomness source, but it is harder to protect against fault attacks. Both variants verify with the same algorithm (F204 section 3.4).

**Context string.** Sign and Verify take a context string of at most 255 bytes, empty by default (F204 section 5.2). It separates signatures made for different purposes with one key.

**Pre-hash variant.** HashML-DSA signs a digest of the message, for messages too large to hand to the signing module (F204 section 5.4).

**Randomness strength.** The generator must give at least 192 bits for ML-DSA-65 and 256 bits for ML-DSA-87. For ML-DSA-44 it should give 192 bits and must give at least 128 (F204 section 3.6.1).

## Kyber is not ML-KEM, Dilithium is not ML-DSA

The books describe the round-3 candidates, and one says they are "still in flux" (W p.344). The final standards changed details. FIPS 203 lists its differences from CRYSTALS-Kyber (F203 Appendix C). FIPS 204 lists its differences from CRYSTALS-Dilithium, including longer internal values that correct a security flaw in the round-3 submission (F204 Appendix D.1). An implementation of the round-3 schemes does not interoperate with the standards.

## How much confidence

Lattice schemes have reductions to hard problems and many years of public attack. That is less history than RSA has (A p.88-93). The books are open about the limits:

- A proof for the general problem does not cover the exact parameters in use. Parameters come from the best known attacks (B p.155, 181).
- New schemes are less understood, and early implementations will have bugs and timing leaks (A p.390-392).
- Better attacks on LWE may appear and push sizes up (W p.347).

One advance against lattices would affect ML-KEM and ML-DSA together, because both rest on the same family of problems (B p.153-159). Page 8 and page 13 turn this into the case for hybrid deployment and for a second signature family.

## Rules

RULE 6.1: Use ML-KEM only through the KeyGen, Encaps and Decaps interface of a library. Never call or expose the inner encryption scheme, and never write code that crafts, edits or parses KEM ciphertexts by hand. WHY: the inner scheme alone gives up the private key to an attacker who can submit chosen ciphertexts (F203 section 3.2, B p.171, 190). APPLY: severity CRITICAL in review.

RULE 6.2: Do not add an error path that tells a peer "decapsulation failed". Let the protocol fail at the first use of the key, with the same error as any other key mismatch. WHY: implicit rejection exists so that the attacker cannot see whether a changed ciphertext was accepted (F203 section 6.3, B p.140-142). APPLY: check logs, error codes, response times and retry behaviour for a difference between the two cases.

RULE 6.3: Use the hedged (default) signing mode of ML-DSA. Use the deterministic mode only when the signer has no randomness source, and record why. WHY: the deterministic variant is harder to protect against fault attacks (F204 section 3.4). The same class of fault attack recovers RSA keys from deterministic signatures (A p.295-296). APPLY: never pass your own random value or seed into a signing call.

RULE 6.4: Treat code, test vectors, keys or documents that say "Kyber", "Dilithium" or "SPHINCS+" as pre-standard until proven otherwise. WHY: the final standards are not byte-compatible with the round-3 schemes (F203 Appendix C, F204 Appendix D). APPLY: require the names ML-KEM, ML-DSA and SLH-DSA and a statement of FIPS 203, 204 or 205 conformance. Page 19 gives the test.

RULE 6.5: Do not put a fixed timeout on ML-DSA signing that is sized from the average signing time. WHY: signing repeats until the response passes its range check, so the time varies (F204 section 3.3, W p.345-347). APPLY: size timeouts from a measured high percentile on your hardware.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F203, F204 = FIPS 203 and 204. IR = NIST IR 8547.
