# 7. Hash-Based Signatures: How SLH-DSA, LMS and XMSS Work

> Load this page when: you must explain how a signature can be built from a hash function alone, why some of these schemes are "stateful", or why their signatures are so large.
> Kind: theory. Last checked 2026-12-03 against FIPS 205 and NIST SP 800-208. For sizes go to page 9. For how to operate a stateful key go to page 18.

## Quick reference

| Scheme | Standard | State? | Signatures per key | Signature size | Use |
|---|---|---|---|---|---|
| SLH-DSA | FIPS 205 | No | Up to 2^64 | 7,856 to 49,856 bytes | General signing where size and speed allow. Roots of trust |
| LMS, HSS | SP 800-208 | Yes | Fixed at key creation | A few kilobytes | Firmware and software signing in a hardware module |
| XMSS, XMSS-MT | SP 800-208 | Yes | Fixed at key creation | A few kilobytes | Same as LMS |

Sources: F205 Table 2 and section 11. SP208 section 8.1. IR section 2.1.1.

## Why build a signature from a hash

A hash-based signature needs only a secure hash function. It uses no number-theory problem and no lattice problem. Quantum computers do not break hash functions (page 4). So these schemes rest on the most conservative assumption available (W p.334, A p.388-389).

One book states it as a minimum: a hash-based scheme is secure when its hash function is secure, and every signature scheme needs a secure hash anyway. If any signature scheme can exist, a hash-based one can (B p.42-43, 14). The hash function is also replaceable: a weakness in one hash is repaired by a change to another, without a new scheme (B p.42-43).

The price is size, and in some schemes a strict limit on how the key is used.

## Step 1: a signature that works once (Lamport)

To sign one bit, make two random secrets and publish the hash of each. To sign 0, reveal the first secret. To sign 1, reveal the second. The verifier hashes what you revealed and compares it with the published value (W p.334-335).

To sign a 256-bit message digest, use 256 such pairs, one pair per bit. A toy example with a 3-bit digest (1, 0, 1): the signature is the second secret of pair one, the first secret of pair two and the second secret of pair three (B p.43-45).

With a 256-bit hash, one key pair is about 16 KB of public values and one signature is about 8 KB (B p.13-14).

**The key works once.** The second example in the same book shows why. Sign the digests (1,0,1,1) and (1,1,1,0) with one key. In positions two and four you have now revealed both secrets. An attacker can combine the revealed secrets into valid signatures for (1,0,1,0) and (1,1,1,1), which you never signed (B p.43-45). Reuse is a forgery, not a small loss of strength.

## Step 2: shorter one-time signatures (Winternitz)

Winternitz signs several bits with one secret. The secret x is the start of a chain: hash it again and again. The public value is the end of the chain. With chains of length 16, the public value is x hashed 16 times. To sign the 4-bit value 9, reveal x hashed 9 times. The verifier hashes it 7 more times and must arrive at the public value (W p.336-337).

There is a flaw to close. Anyone can hash the revealed value once more and get a valid signature for 10. So the signer also signs a checksum of the message on other chains. To raise a message value, the attacker would have to lower the checksum, and that means going backwards on a chain, which means inverting the hash (W p.336-337, B p.45-47).

The chain length is a dial. Longer chains give shorter signatures and more hashing work (B p.45-46, 80). You see this dial in the parameter sets of LMS, XMSS and SLH-DSA.

A Winternitz key also signs only once.

## Step 3: many one-time keys under one public key (Merkle tree)

Make many one-time key pairs, for example 2^H of them. Hash each one-time public key to get the leaves of a tree. Hash pairs of leaves to get their parents, and repeat to a single value at the top. That top value, the root, is the public key. It is one hash output (B p.47-51, W p.337-338).

To sign message number s, sign it with one-time key s. Attach the one-time public key, the number s, and the sibling of every node on the path from leaf s to the root. This list of siblings is the authentication path. The verifier checks the one-time signature, then hashes up the path and must arrive at the root (B p.49-50).

Three facts follow from this design (B p.47-52):

1. The public key is tiny, and the signature contains a path of hashes.
2. A key signs exactly 2^H messages. Then it is finished. This differs from RSA and ECDSA, where a key signs without limit.
3. The signer must remember which leaf comes next. The scheme has state.

To avoid storing all the one-time keys, they are generated from a seed and the leaf number. The private key is then a seed and a counter that goes up by one for every signature (W p.338-339, B p.51-52).

To allow very large numbers of signatures, trees are stacked. The leaves of an upper tree sign the roots of lower trees. Only the trees on the current path are built. The cost is one more one-time signature and one more path for each layer (W p.338-339, B p.76-79). This is XMSS-MT and HSS.

## Stateful schemes: LMS and XMSS

LMS, HSS, XMSS and XMSS-MT are the standardised forms of step 3 (SP208, IR section 2.1.1).

Their weakness is operational. If the same leaf signs two different messages, an attacker can forge. This happens without any attack when the counter goes backwards or is copied: a file system restored from a snapshot, a virtual machine started twice from one image, or the same key on several servers (W p.338-339).

NIST's rules for these schemes are strict for this reason. Key generation and signing must run inside a hardware cryptographic module with physical security at FIPS 140 Level 3 or higher. The module must not allow export of private key material. Before it returns a signature, the module must increase the leaf number and store it in non-volatile storage (SP208 section 8.1). The same document warns that a normal file write is not enough, because the operating system can cache the write and lose it in a crash (SP208 section 9.1).

NIST says these schemes are not for general use. They fit software and firmware signing (IR section 2.1.1). Page 18 gives the operating rules.

## Stateless: SLH-DSA

SLH-DSA, which the books call SPHINCS or SPHINCS+, keeps the stacked trees and removes the counter. Three changes do this (W p.339-340):

1. The leaf is not "the next one". It is chosen from the private key and the message, so the same message always takes the same path.
2. The structure is made so large that two different messages almost never land on the same leaf.
3. The bottom layer does not use a one-time signature. It uses a few-time signature, whose security goes down gradually as it signs more, not all at once on the second use. FIPS 205 calls this component FORS (F205 section 8).

The result is a key that can be copied, backed up and used on several servers like any other signature key. The parameter sets in FIPS 205 are designed for up to 2^64 signatures per key (F205 section 11).

The cost is size and time. The smallest signature is 7,856 bytes and the largest is 49,856 bytes, with public keys of 32 to 64 bytes (F205 Table 2). Each security level has an "s" set with smaller signatures and slower signing, and an "f" set with faster signing and larger signatures (F205 section 11). This is the dial from step 2.

SLH-DSA also has a hedged signing mode, which is the default, and a deterministic mode for platforms with no random source (F205 section 9.2). It takes a context string of at most 255 bytes (F205 section 10.2).

## Where hash-based signatures fit

- **As the fallback that depends on no new mathematics.** If lattices are weakened, ML-DSA falls and SLH-DSA does not (B p.14, IR section 2.1.1 lists both as approved).
- **For signatures that are made rarely and checked often, and must last a long time:** root keys, firmware, software updates (B p.42-43, W p.348-349).
- **Not where the signature must be small.** A signature of 8 KB or more does not fit in many token headers, cookies, database columns or single packets (W p.340).

## Rules

RULE 7.1: Choose SLH-DSA, not LMS or XMSS, unless the signing key will live in one hardware module that meets SP 800-208 and the use is software or firmware signing. WHY: reuse of one leaf allows forgery, and ordinary operations such as a restore or a second replica cause reuse (W p.338-339, SP208 section 8.1). APPLY: if an answer to "can this key ever be restored, cloned or load-balanced?" is yes or unknown, the scheme must be stateless.

RULE 7.2: Before you choose any hash-based signature, measure every place the signature is stored or sent against the size in page 9. The minimum is 7,856 bytes for SLH-DSA. WHY: the signature is a one-time signature plus one or more paths of hashes (F205 Table 2, W p.340). APPLY: check token headers, cookies, HTTP header limits, database column widths, message queues and packet sizes.

RULE 7.3: For a stateful key, size the tree for the whole signing volume of the key's life, and monitor the signatures that remain. WHY: a key of height H signs exactly 2^H messages and then cannot sign (B p.47-48). APPLY: alert at a fixed fraction used, for example 80 percent, and plan the next key before that.

RULE 7.4: Pick the "s" or the "f" variant from a measurement, not by default. Use "s" when signature bytes are the limit and signing is rare. Use "f" when signing time is the limit. WHY: the variants trade signature size against signing work (F205 section 11, B p.45-46). APPLY: record the measured signing time and the size limit that decided it.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F205 = FIPS 205. SP208 = NIST SP 800-208. IR = NIST IR 8547.
