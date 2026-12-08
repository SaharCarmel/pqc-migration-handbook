# 8. Code-Based and Multivariate Schemes, and Why to Hedge

> Load this page when: you must explain the post-quantum families outside lattices and hashes, judge a scheme that is not a NIST standard, or justify why a design keeps a second algorithm.
> Kind: theory. Last checked 2026-12-03. The book sources here date from 2009 to 2021. Facts about later breaks are marked.

## Quick reference

| Family | Example | Strength | Weakness | Status in 2026 |
|---|---|---|---|---|
| Lattice | ML-KEM, ML-DSA | Fast, about 1 to 5 KB sizes | Newer assumption, one family for both standards | Standardised (page 6) |
| Hash-based | SLH-DSA, LMS, XMSS | Needs only a hash function | Large signatures, or state | Standardised (page 7) |
| Code-based | Classic McEliece, HQC | Oldest unbroken public-key idea | Very large public keys for McEliece | HQC selected by NIST as a second KEM. Its FIPS is in development (IR section 2.1.2) |
| Multivariate | Rainbow, HFEv- | Short signatures | Long record of breaks | Not standardised. Do not use |
| Isogeny | SIKE | Small keys | Broken by a classical attack in 2022 (WEB) | Do not use |

## Code-based cryptography

An error-correcting code adds redundancy to a message, so that the receiver can remove a limited number of errors. The simplest example repeats each bit three times: 010 is sent as 000111000, and a majority vote in each group corrects one wrong bit (A p.384-385).

McEliece turns this around. The private key is a code with a fast decoder, plus secret scrambling. The public key is a scrambled description of the code that looks random. To encrypt, encode the message with the public key and then add errors on purpose. The key owner removes the scrambling, runs the fast decoder and gets the message. An attacker sees a code with no visible structure and must solve the general decoding problem, for which only exponential-time methods are known (B p.101-105, A p.384-385).

What the record shows:

- **Age.** The system dates from 1978. After thirty years, attacks had improved by large factors but had not changed the basic cost of the attack, and quantum computers appear to help the attacker very little (B p.10, 120-121).
- **Key size is the one obstacle.** The public key is a whole matrix: from about 100 KB to megabytes. Ciphertexts are tiny (B p.101, 139). Security was never the reason it stayed out of use (B p.10).
- **Shortcuts failed.** Almost every attempt to shrink the key with a different code family was broken (B p.129, 132-133). The 2009 book rated quasi-cyclic codes, which shrink the key a great deal, as too new to trust (B p.138-140). HQC, the scheme NIST has selected, uses quasi-cyclic structure. Its security record therefore starts well after 1978 (WEB for the HQC design; the caution is B p.138-140).
- **Raw McEliece can be manipulated.** Like raw lattice encryption, it must be wrapped in a construction that resists chosen ciphertexts before use (B p.140-142).
- **No practical signature.** The family gives key establishment only (B p.102, 120).

For a migration, the meaning is simple. A code-based KEM is the backup that does not depend on lattices. Until HQC has a final standard and library support, it is a thing to track, not to deploy.

## Multivariate cryptography

The hard problem is to solve a system of many quadratic equations in many unknowns. For a random system this is very hard (A p.386-388).

A signature scheme needs a system that the signer can solve. So the private key is an easy system, hidden between two secret changes of variables. The public key is the result, which looks random. To sign, undo the changes and solve the easy system. To verify, put the signature into the public equations and check the result. Verification is fast and signatures are short (B p.198-199, A p.386-388).

The weakness is that the public system is not random. It hides a structure, and attackers look for the structure instead of solving the equations (B p.197-198, 219). The record is a twenty-year chain of breaks and patches (B p.207-209, 213-215). Two cases are worth remembering:

- **SFLASH.** A European standards project accepted it as a security standard for smart cards. In 2007 an attack defeated the whole family (B p.213). Standardisation did not protect it.
- **Rainbow and HFEv-.** The 2009 book presents both as viable (B p.203, 205, 233). Both were broken later, Rainbow in 2022 while it was a finalist in the NIST process (WEB).

One author in the same book argues that a family should not be judged by its weakest member (B p.17). That is fair, and it is also the lesson: judge the exact scheme and parameter set, and prefer the member with the longest record.

## Three lessons that apply to every new scheme

**1. "Based on a hard problem" protects less than it sounds.** A public key must hide a trapdoor, so it is never a truly random instance of the hard problem (B p.197-198). Problems that are hard in general can be easy for the instances a cryptosystem uses. An early knapsack-based scheme fell this way (A p.91-92, 255-261). Proofs can also be wrong: the proof for a well-known RSA padding stood for seven years before a flaw was found (A p.97).

**2. Confidence is earned by time under public attack.** A new system can be broken "as soon as a cryptanalyst takes the time to look" (B p.19). Users often cannot afford the old, large, trusted systems and take newer, smaller, faster ones. Efficiency and confidence pull in opposite directions (B p.19, 101, 155).

**3. A good algorithm is not yet a safe system.** RSA began as a bare mathematical function. It needed years of work on padding and key encapsulation, with serious failures on the way, and then implementations free of timing leaks (B p.19-20). Post-quantum schemes are code like any other, with heavy arithmetic that makes timing leaks more likely. One author expects them to be less secure in practice at first than the classical schemes they replace (A p.390-392).

## What the lessons mean: hedge

The breaks after these books were written confirm the lessons. A hybrid key-exchange experiment that one book describes used the isogeny scheme SIKE as its post-quantum half (W p.348-349). SIKE was broken by a classical attack in 2022 (WEB). The sessions in that experiment stayed safe for one reason: the other half was a classical exchange, and a quantum computer did not exist.

Hedging has three parts. Page 13 gives the procedures.

- **Hybrid.** Use a classical algorithm and a post-quantum algorithm together, so that the attacker must break both. This covers a mathematical break of the new scheme and a bug in its new code (A p.390-392, B p.19). The older engineering form of the same idea is to combine two independent mechanisms with independent keys (F p.91) and to strengthen more than one link (F p.39).
- **Different families.** The families fail independently. Shor's algorithm removed every group-based scheme at once and left the others untouched (B p.8-10). So spread the risk: a lattice KEM for general use, and a hash-based signature where a wrong bet would cost the most.
- **The ability to change.** Design so that an algorithm can be disabled and replaced by configuration, including on devices already in use (B p.213 for the reason).

## Rules

RULE 8.1: Deploy only algorithms that are in a final NIST standard: ML-KEM, ML-DSA, SLH-DSA, and LMS or XMSS under SP 800-208. WHY: these came through a public competition with years of attack, which is the selection method the engineering literature trusts (F p.353-354), and schemes outside it have a record of breaks (B p.207-209, 213-215). APPLY: track HQC and the Falcon-derived signature. Do not deploy them from a draft.

RULE 8.2: Reject any multivariate or isogeny-based scheme in a dependency, a vendor product or a design. This includes Rainbow, GeMSS, HFEv- and SIKE. WHY: these were broken after being rated viable (B p.203, 205, 233, and WEB for the breaks). APPLY: severity CRITICAL if found in use. Replace it.

RULE 8.3: Give no credit to the phrases "based on an NP-hard problem" or "provably secure" when you judge a scheme. Ask how long the exact scheme and parameter set have been under public attack and who standardised them. WHY: the trapdoor adds structure that the hardness result does not cover, and proofs cover one model and can be wrong (B p.197-198, 219, A p.91-92, 97). APPLY: use this in vendor reviews (page 19).

RULE 8.4: For each use of a post-quantum algorithm that has less than a decade of deployment, name the control that covers its failure: a hybrid partner, a second family, a short key life, or a tested path to replace it. WHY: the efficient choices are the less-studied ones (B p.19). APPLY: record the control next to the algorithm in the inventory. "None" is a HIGH finding for data that must stay secret for 10 years or more.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. IR = NIST IR 8547. WEB = web-checked, see page 21.
