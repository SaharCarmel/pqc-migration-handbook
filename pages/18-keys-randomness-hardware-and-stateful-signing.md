# 18. Keys, Randomness, Hardware and Stateful Signing

> Load this page when: you generate, store, rotate or retire keys during the migration, you work with an HSM or a cloud KMS, or you must operate an LMS or XMSS signing key.
> Kind: procedure. Last checked 2026-12-03 against FIPS 203, FIPS 204, SP 800-208 and SP 800-227.

## Quick reference

| Topic | The rule in one line |
|---|---|
| Randomness | Keys and signatures come from the operating system's cryptographic generator, after it is seeded, never from an image or a fixed seed |
| Seeds | An ML-KEM or ML-DSA seed is as sensitive as the private key |
| One key, one purpose | Separate keys for each algorithm, each purpose and each system |
| Key life | Six phases. Stop creating before you stop accepting |
| Rotation | Prove it works before the algorithm change |
| Hardware | Ask the HSM and KMS question first: it is often the longest lead time |
| Stateful signing | One hardware module, no export, counter stored before the signature leaves |

## Randomness

Post-quantum key generation starts from a short random seed, and signing needs randomness too. Everything in the new algorithms depends on the generator, as it did in the old ones.

What the standards require:

- ML-KEM key generation and encapsulation each need fresh random bytes from an approved generator, with at least 128, 192 or 256 bits of strength for ML-KEM-512, 768 and 1024 (F203 section 3.3).
- ML-DSA key generation needs a fresh seed from an approved generator, with at least 192 bits of strength for ML-DSA-65 and 256 bits for ML-DSA-87 (F204 section 3.6.1).
- The key-generation seed can be stored in place of the expanded key. It must then get the same protection as the private key (F203 section 3.3).

What history shows:

- **Keys made too early.** An internet-wide scan in 2012 found devices with identical RSA keys, or keys that shared a prime, because the keys were made at first boot before the generator had enough entropy (A p.75-76).
- **Cloned state.** A virtual machine started twice from one image, or a file system restored from a backup, repeats the generator state until fresh entropy arrives (F p.173, 189-190).
- **Wrong generator.** Ordinary library random functions are not cryptographic. A security token made with a general-purpose generator was predicted from a few outputs (A p.74-77, F p.169-172).
- **Sampling bugs.** A good generator behind a faulty sampling loop lost entropy through an off-by-one error (A p.77). Lattice schemes depend on exact sampling, which is one more reason never to write that code yourself.

Use real randomness for one thing: to seed a cryptographic generator. Do not add your own entropy handling during the migration (F p.172-173).

## One key, one purpose

- Use a secret for one thing only. A fielded system was broken because two protocols derived values from the same long-term key (F p.261, 272).
- Do not use one key pair for both signing and encryption (F p.233). The post-quantum algorithms enforce this by design: a KEM key cannot sign.
- Use different keys in different systems. If a key must be shared, the signed data must name the application, so that a signature from one system is never valid in another (F p.320, 330).
- Do not derive the classical key and the post-quantum key of a hybrid from one raw secret without a key derivation that separates them.
- ML-DSA can sign the message directly or sign a digest of it (the pre-hash form). The standard recommends that each key pair be used for only one of the two forms (F204 section 5.4).

## The life of a key

A key passes through six phases: creation, certification, distribution, active use, passive use and expiry (F p.329-330).

- **Distribution before use.** Public keys, and new root certificates above all, should be distributed for some time before the first use.
- **Passive use.** The owner makes nothing new with the key, and others still accept it, so that work in progress can finish.
- **Expiry.** No key should be used without limit. Every use and every stored copy is an exposure, and a short life limits the damage. One source suggests a maximum of about one year, and automation for anything shorter than a month (F p.310-311, 330-331).

For the migration, give each classical key two dates (rule 10.3): the last day it signs or encrypts, and the last day it verifies or decrypts. NIST's "legacy use" status is this second phase stretched over years: after an algorithm is disallowed, it may still verify old signatures and decrypt old data (IR section 4.1). The books describe the passive phase only for days. For long retention, write down which old signatures must stay verifiable and which archives must stay readable, and for how long.

Natural expiry is the cheapest moment to change the algorithm of a key. A key with no expiry needs a forced date.

## Rotation must work first

The largest danger of long-lived keys is that the procedure to change them is never used, and so does not work when it is needed (F p.331). An algorithm change is a rotation with extra difficulty. So prove plain rotation first (rule 11.3).

Automated rotation and revocation are what make a response possible in a crisis (W p.198). The recommended practice for server keys is a new key at every certificate renewal, and rotation at least quarterly on systems without forward secrecy (R p.399-400).

## Hardware: HSM, KMS, secure elements

Hardware modules keep a key from being copied out. They do not stop a compromised application from asking the module to use the key (W p.198, 312-314).

Lead time is the issue for the migration:

- Hardware modules are certified products with a slow release cycle, and their common programming interface is old (W p.312-314).
- NIST says hardware vendors must start post-quantum support at once, because hardware design and manufacture take long (IR section 2.2.3). It is also revising its module validation process to speed up validation of post-quantum modules (IR section 3).
- A new key type must be supported by the module's firmware, by its interface, by the client library, and by your backup and recovery procedure.

Ask early: does this HSM or KMS, at the firmware and API version we run, generate and use ML-KEM and ML-DSA keys? Is that mode validated? Can keys be backed up and restored? If the answer is no, the hardware sets your date.

Stored secrets must stay secret and must not be lost, and these two aims conflict. Keep a copy that is easy to use and a separate, very reliable backup, and remember that the backup is a target too (F p.333, 342-343). Test the recovery of a post-quantum private key before you depend on it.

Devices with a verification key fixed in ROM cannot be changed in the field (W p.314-317). Rule 17.6 covers them.

## Private keys in software

- Destroy intermediate values as soon as they are not needed. Only the designated output may stay in memory after an ML-KEM operation ends (F203 section 3.3, SP227 requirement RS5).
- An ephemeral KEM key pair is used for one key establishment and then destroyed (SP227 requirement RS6).
- A compiler can remove a memory wipe on a variable that is never read again. Use a wipe function that the compiler cannot remove, and check that it runs (F p.153).
- Debuggers, core dumps, shared memory and administrators can read key material. Include logs and crash dumps in the review (F p.159-160).
- Post-quantum private keys are larger and pass through more buffers: 2,400 bytes for ML-KEM-768 and 4,032 bytes for ML-DSA-65 (page 9).

## Operating a stateful signing key (LMS, XMSS)

Page 7 explains why reuse of one leaf allows forgery. These are the operating rules, from SP 800-208:

- Key generation and signing run only inside a hardware cryptographic module with physical security at FIPS 140 Level 3 or higher (SP208 section 8.1).
- The module must not allow export of private key material (SP208 section 8.1). So there is no backup of the key as a file.
- When the module accepts a request to sign, it must increase the leaf number and store it in non-volatile storage before it returns the signature or accepts another request (SP208 section 8.1).
- A plain file write is not enough, because the operating system may cache it. If the device loses power between the signature leaving and the write reaching storage, the same leaf can be used again after restart (SP208 section 9.1).
- For redundancy without export, SP 800-208 describes a scheme with several trees, where separate modules each hold their own lower-level keys under one top-level key (SP208 section 7).

In plain words: a stateful key lives in one device, cannot be cloned, and has a fixed number of signatures. If you cannot guarantee all three, use SLH-DSA (rule 7.1).

One gap in the sources: the 2009 academic volume explains the mechanism but says nothing about lost, rolled-back or cloned state (page 20). The operating rules above come from SP 800-208 and from W p.338-339.

## Rules

RULE 18.1 (CRITICAL): Generate every post-quantum key at run time, on the machine that will hold it, from the operating system's cryptographic generator, after the system has entropy. Never generate a key in an image build, a container layer, a snapshot or from a fixed seed. WHY: cloned images and early-boot generation have produced identical and related keys in real deployments (A p.75-76, F p.173, 189-190). APPLY: search build files and templates for key-generation commands. Regenerate any key found in an image.

RULE 18.2 (CRITICAL): Store and handle a key-generation seed with the same protection as the private key it expands to. WHY: the seed computes the private key (F203 section 3.3). APPLY: a seed in a log, an environment variable or a test fixture that reaches production is a key leak.

RULE 18.3 (HIGH): Use a separate key pair for each algorithm, each purpose and each system. Do not reuse a key between the classical and the post-quantum form of a protocol, or between signing and key establishment. WHY: shared keys have let one protocol leak another's secrets (F p.261, 272, 233). APPLY: the inventory lists every key with exactly one purpose.

RULE 18.4 (HIGH): Give each classical key a date for the end of active use and a later date for the end of passive use, and destroy the private key only after the second date and after everything that still needs it has been re-wrapped, re-encrypted or re-signed. WHY: a key has a phase in which it creates nothing new but is still accepted (F p.329-330), and NIST allows legacy use for already protected information (IR section 4.1). APPLY: write both dates in the inventory row.

RULE 18.5 (HIGH): Confirm in writing, before you set any date that depends on it, that your HSM or KMS supports the chosen algorithm and parameter set at your firmware and API version, including backup and recovery. WHY: hardware has long lead times, and NIST tells vendors to start now for that reason (IR section 2.2.3). APPLY: test key generation, use and recovery in a non-production module.

RULE 18.6 (CRITICAL): An LMS or XMSS private key exists in one hardware module that does not export it and that stores the new leaf number before each signature leaves. No file copy, no virtual-machine snapshot, no second replica. WHY: these are the conformance requirements, and reuse of one leaf allows forgery (SP208 section 8.1, W p.338-339). APPLY: if any of these cannot be shown, the design must use a stateless algorithm.

RULE 18.7 (MEDIUM): Wipe shared secrets, decapsulation keys and seeds with a function that the compiler cannot remove, and confirm in a test or by inspection that the wipe happens. WHY: the standards require destruction of intermediate values, and compilers remove ordinary wipes (F203 section 3.3, F p.153). APPLY: prefer a library that does this for you, and check its documentation.

RULE 18.8 (MEDIUM): Keep the sign-then-verify check in signing services after the algorithm change: verify each new signature before it is released, and abort on failure. WHY: a computation fault can leak a private key through a bad signature (F p.280-281). APPLY: a failed self-check is logged and treated as an incident, not retried silently.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. F203, F204 = FIPS 203 and 204. SP208 = NIST SP 800-208. SP227 = NIST SP 800-227. IR = NIST IR 8547.
