# 13. Hybrid Schemes and Safe Algorithm Agility

> Load this page when: you design or review anything that combines a classical and a post-quantum algorithm, negotiates an algorithm, stores an algorithm identifier, or falls back when a peer does not support the new algorithm.
> Kind: procedure. Last checked 2026-12-03 against NIST IR 8547 and SP 800-227.

## Quick reference

| Question | Answer |
|---|---|
| What is a hybrid? | A classical algorithm and a post-quantum algorithm used together, so that the result is secure if at least one of them is secure (IR section 3.2) |
| Hybrid key exchange: how are the two secrets joined? | Both shared secrets go into one approved key derivation. Use a named hybrid from a standard, not your own (IR section 3.2.1, SP227 section 4.6.2) |
| Hybrid signature: how is it checked? | The verifier must verify every component signature. All must pass (IR section 3.2.2) |
| Is a hybrid permanent? | No. NIST expects a later move to post-quantum algorithms only (IR section 3.2) |
| What is the main risk of agility? | Downgrade: an attacker forces the weaker choice |

## Why hybrid

Three independent sources of risk make the case.

1. **The mathematics is younger.** Lattice confidence is real but qualified (page 6). Schemes rated viable have been broken later, one of them inside a real hybrid experiment (page 8).
2. **The code is younger.** New implementations have bugs and timing leaks that old ones have had fixed (A p.390-392).
3. **Rules may still require a classical algorithm.** A hybrid gives a path to post-quantum protection where a sector rule still demands a classical one (IR section 3.2).

A hybrid keeps today's security level as a floor. If the new part fails, you are where you were before. If a quantum computer arrives, the new part holds.

The cost is real too. A hybrid adds complexity, and complexity is where security fails (IR section 3.2, F p.49). The hybrid keeps every classical implementation risk during the transition, so the classical library must stay patched (A p.343).

**The word "hybrid" has two meanings.** In older books, "hybrid encryption" means a public-key step that moves a key, followed by symmetric encryption of the data (W p.142-145, B p.20). In this book and in current standards, "hybrid" means classical plus post-quantum. Check which one a document means before you cite it.

## Hybrid key establishment

**The construction.** Run both key-establishment schemes. Join the two shared secrets and pass the result through an approved key derivation, with context that identifies the exchange. NIST's generic method treats the joined value Z' = Z || T as one shared secret, and it allows either order if the protocol fixes it (IR section 3.2.1). SP 800-227 lists the approved key combiners and says a combiner may also take the ciphertexts, the encapsulation keys and other context as input (SP227 section 4.6.2).

The books give the same instruction in older words: feed both outputs into the key derivation function, as the first hybrid experiments in browsers did (W p.348-349). Never use a raw shared secret as a key, and never join secrets by hand with XOR or truncation (A p.318-319, F p.264-265).

**Use a named hybrid.** For TLS 1.3 that is a group such as X25519MLKEM768 (page 9, page 14). For "encrypt to a public key", use a published scheme that defines the combination. A combiner written by hand is a new small protocol, and small protocols break when parts are joined in ways their designers did not study (W p.375-377).

**Keep the post-quantum key pair single-use where the protocol is ephemeral.** If an application uses an ephemeral KEM key pair, the pair must be used for one key establishment and then destroyed (SP227 section 4.2, requirement RS6). This keeps forward secrecy.

**Confirm the key.** SP 800-227 recommends key confirmation, which shows each side that the other holds the same key. A TLS handshake already does this (SP227 section 4.4).

## Hybrid signatures

A dual signature is two or more signatures on the same message. The verifier must verify all of them (IR section 3.2.2). The idea from the books: with two signatures, an attacker who breaks the post-quantum scheme still must break the classical one, and an attacker with a quantum computer still cannot forge the post-quantum one (W p.348-349).

Two failure modes to design out:

- **"Either one passes."** If the verifier accepts when one of the two verifies, the pair is as weak as the weaker scheme. The rule is AND.
- **Stripping.** If an attacker can remove one signature and the verifier then treats the object as a normal single-signature object, the pair gives nothing. The format must state which signatures are required, and that statement must be inside the signed data.

A signature does not identify its key or its message uniquely, and many schemes let a third party change a valid signature into another valid one (W p.178-180). So bind the signer's identity into the signed data, and never use signature bytes as an identifier or a cache key. This matters more when an object carries two signatures.

Standard formats for composite signatures in JSON signing are still drafts as of late 2026 (WEB). Where no standard format exists for your object, a dual signature is a design decision that needs expert review (rule 13.8).

## Agility without downgrade

Agility means the ability to change the algorithm. It cuts both ways. A protocol with no way to change traps its users. A protocol with a large menu is where downgrade attacks live (W p.375, 384).

**Why negotiation is dangerous.** A protocol lives for decades, each new version must work with the old, and the mechanism that chooses becomes a target. If an older choice is weaker, the attacker has a reason to force it (F p.261-262). Most TLS attacks of the past came from negotiation (W p.211, 223-224).

**The worst form is a silent retry.** Browsers once retried a failed handshake with an older version. An attacker only had to block the better attempts. In 2014 every major browser could be pushed to a broken protocol version this way. The fix was to remove the retry (R p.261-266).

**The safe pattern**, from the engineering literature:

1. **Keep the menu small.** Prefer one fixed set of algorithms for each protocol version. If a choice is needed, offer as few as possible (F p.161). Let peers choose between whole suites, not mix single algorithms (W p.375).
2. **Authenticate the negotiation.** Each authenticator covers every message so far, including the offered algorithms and versions. Protocols have broken because one field was left out (F p.262-263, 269). TLS 1.3 does this: its keys and signatures depend on the whole handshake record (R p.66-69).
3. **Each side enforces its own minimum.** Do not trust the peer's choice. Check the result against your own policy (F p.264-267).
4. **Decide the failure mode on purpose.** Failures will be induced by attackers when failure helps them (F p.247, 249). For long-lived data, fail closed.

## Identifiers and formats

Everything that is signed or encrypted and then stored must say what made it.

- Put a version and an algorithm identifier in every signed or encrypted object, and include that identifier in what is signed. This stops a message being read in the wrong context (F p.251-252, 285-286).
- Use an encoding in which a field's size and meaning do not depend on other fields. If the meaning depends on context, the signature is ambiguous (F p.252-253).
- Do not infer the algorithm from the length of a key or a signature.
- Use one key for one purpose. Do not share a long-term key between the classical and the post-quantum form of a protocol (F p.261, 272, 320).
- Use the context string of ML-DSA and SLH-DSA to separate uses (page 6, page 7). If one key signs in two contexts with no separation, a signature from one can be replayed in the other (W p.177, F p.320, 330).

## Ending the hybrid

A hybrid is a bridge. NIST expects a second transition to post-quantum algorithms only (IR section 3.2). So the removal of the classical half is part of the plan from the first day. So is the removal of the classical-only path, which comes much sooner.

## Rules

RULE 13.1 (HIGH): For key establishment that protects data with 10 or more secrecy years, deploy hybrid, not ML-KEM alone and not classical alone, unless a policy that binds you says otherwise. WHY: the result is secure if either part is secure, which covers both a quantum computer and a failure of the new scheme or its code (IR section 3.2, A p.390-392). APPLY: record the policy when you choose post-quantum only.

RULE 13.2 (CRITICAL): Join the shared secrets only through a named standard hybrid or an approved key combiner. Never XOR, truncate, concatenate without a key derivation, or use only one of the two outputs. WHY: the security of a combination depends on the combiner, and NIST approves specific ones (SP227 section 4.6.2, IR section 3.2.1). APPLY: in review, find the line where the two secrets meet and name the standard it follows.

RULE 13.3 (CRITICAL): A dual-signature verifier accepts only when every required signature verifies. The list of required algorithms is fixed by the verifier's policy or is inside the signed data. WHY: "verify all components" is the definition NIST accepts (IR section 3.2.2), and an OR check is as weak as the weaker scheme. APPLY: test with one valid and one invalid signature, and with one signature removed. Both must fail.

RULE 13.4 (CRITICAL): A client must not reconnect without the post-quantum group or algorithm after a failed handshake, unless the retry is an explicit, logged, time-limited setting. WHY: an attacker who drops the first attempt gets a classical session to record (R p.261-266). APPLY: search client code for retry-with-weaker-settings logic. Remove it or put it behind a dated switch.

RULE 13.5 (HIGH): Each endpoint enforces its own minimum policy, for example "hybrid or better" for named data classes, and rejects a handshake that ends below it. WHY: a peer's choice can be forced by an attacker or by a misconfiguration (F p.264-267). APPLY: write the minimum in configuration that is under review, not in a default.

RULE 13.6 (HIGH): Every stored signature, ciphertext and wrapped key carries an algorithm and version identifier that is covered by the signature or the authenticated encryption. WHY: old and new formats will coexist for years, and an unauthenticated identifier lets an attacker choose the interpretation (F p.251-252, 285-286). APPLY: add the identifier before the first post-quantum object is written.

RULE 13.7 (MEDIUM): Count the combinations the change adds: algorithms times modes times fallbacks. Each one must be analysed and tested. Remove any you do not need. WHY: twenty on-off options give over a million configurations, and security depends on all of them (F p.49, 161-162). APPLY: the target is two states during transition (old, hybrid) and one after.

RULE 13.8 (HIGH): Flag for expert review any hybrid construction that is not a named standard: a custom combiner, a custom dual-signature format, a change to a handshake. Do not ship it on an agent's judgement. WHY: reading a book does not qualify anyone to design cryptography, and a design that is 70 to 90 percent right gives no security (F p.355-357, W p.375-377). APPLY: say in the review that the construction is novel and name what standard it should be replaced with.

RULE 13.9 (MEDIUM): Give each classical-only path and each hybrid a removal date and an owner at the time it is created. WHY: successful protocols are nearly impossible to remove, and compatibility with weak peers undermines security (F p.48-49, 261-262). APPLY: page 10 gives the outer dates.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. IR = NIST IR 8547. SP227 = NIST SP 800-227. WEB = web-checked, see page 21.
