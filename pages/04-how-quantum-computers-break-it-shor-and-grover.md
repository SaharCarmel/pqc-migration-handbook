# 4. How Quantum Computers Break It: Shor and Grover

> Load this page when: you must explain what a quantum computer does to cryptography, why some algorithms are replaced and others only enlarged, or why the work is urgent before such a machine exists.
> Kind: theory. Last checked 2026-12-03. Hardware status and timelines change: take those from page 10, not from here.

## Quick reference

| Target | Quantum algorithm | Speed-up | Effect | Response |
|---|---|---|---|---|
| RSA, DH, ECDH, ECDSA, EdDSA | Shor | Exponential | Broken at every key size | Replace the algorithm |
| AES, ChaCha20 key search | Grover | Square root | Security level in bits is halved, in the simple model | Use 256-bit keys for long-lived data |
| Hash preimage | Grover | Square root | Same halving | Use 256-bit or longer outputs |
| Hash collision | Quantum collision search | No practical gain | None in practice | No change |
| Lattice, hash-based, code-based schemes | None known | None known | Believed safe | These are the replacements |

## A quantum computer is a different machine

A classical bit is 0 or 1. A qubit can be in a mix of both until it is measured. A set of n qubits is described by 2^n numbers called amplitudes. A quantum program changes all of these amplitudes together. A measurement at the end returns only one result, at random, with a chance set by its amplitude (A p.368-372, B p.26-27, 29).

So a quantum program must be built to make the wanted answer likely. This is possible only for problems where someone has found such a method. A quantum computer is not a faster normal computer. It gives no useful speed-up for plain brute-force search of large spaces or for the hardest general problems (A p.368, 375-377).

Two speed-ups matter for cryptography (A p.375-377):

- A square-root speed-up takes about √n steps where a classical search takes about n. Searching one million items takes about 1,000 quantum steps.
- An exponential speed-up turns an impractical problem into a practical one. Only this kind moves a scheme from "safe" to "broken".

## Shor's algorithm

Shor's algorithm finds the period of a function: the smallest w for which f(x + w) = f(x). Classical computers cannot do this efficiently for the functions that matter (A p.377-378, W p.332).

**Factoring.** To factor N, pick a number a and find the period w of f(x) = a^x mod N. Then a^w - 1 is a multiple of N, and it splits into (a^(w/2) - 1) × (a^(w/2) + 1). The greatest common divisor of a^(w/2) - 1 and N is usually a factor of N (A p.378-379). A small illustration, not from the cited books: for N = 15 and a = 7, the powers of 7 modulo 15 are 7, 4, 13, 1, so the period is 4. Then 7^2 - 1 = 48, and the greatest common divisor of 48 and 15 is 3.

**Discrete logarithms.** The same period-finding method solves g^x = y, and it works in every commutative group. Elliptic-curve groups are commutative, so ECDH, ECDSA and EdDSA fall to the same algorithm (A p.379-380).

**Why they fall together.** Factoring and the discrete logarithm are two cases of one general problem, the hidden subgroup problem, which quantum computers solve efficiently for commutative groups. The efficient classical schemes all use this kind of group structure, and the same structure is what Shor's algorithm uses (B p.32-34, B p.10).

**Why larger keys do not help.** The cost is a small power of the key length in bits. Doubling an RSA key adds little work for the attacker (A p.378-379, B p.9-10). One estimate says RSA would need keys of about one terabyte to resist (W p.332).

**The attack needs only the public key.** The attacker does not need to see a ciphertext or a signature first. Every published public key is a target: certificates, key-set endpoints for tokens, SSH host keys (A p.378-379).

## Grover's algorithm

Grover's algorithm searches n candidates in about √n steps. For a k-bit key there are 2^k candidates, so the search costs about 2^(k/2): 2^64 for a 128-bit key and 2^128 for a 256-bit key. The same holds for finding an input that hashes to a given value (A p.380-381, B p.36-37).

The problem stays exponential. That is the whole difference from Shor. A longer key restores the margin. The books give the doubling rule: a 256-bit key gives about 128 bits of strength against a quantum search (A p.380-381, W p.333).

The simple halving overstates the real risk. Grover's algorithm cannot be split cheaply across many machines: running a fraction 1/l of the steps cuts the chance of success by l squared (B p.36-37). NIST therefore still accepts AES-128 and places it in its lowest post-quantum category (IR Table 1, section 4.1.3). Page 5 gives the current position.

**Hash collisions.** A quantum collision method exists on paper, but it needs as much memory as time, and a classical parallel search with the same resources is faster. Hash collision resistance is not an urgent item (A p.381). The 2009 book by Bernstein and others uses the paper figure and so understates SHA-256 (B p.96-97). Page 20 lists this correction.

## What survives

Symmetric ciphers and hash functions survive with at most a size change (B p.9, 13). For public-key cryptography, the families with no known efficient quantum attack are lattice-based, hash-based, code-based and multivariate schemes (A p.383, B p.8-9). Pages 6, 7 and 8 explain them.

The authors of the lattice chapter rate the quantum resistance of lattice problems as "probably yes": no quantum algorithm does much better than classical ones, despite attempts since the 1990s (B p.155-156). This honest level of confidence is one reason for hybrid deployment (page 13).

## Why the threat is urgent before the machine exists

**Recorded traffic.** An attacker can record encrypted traffic today and decrypt it when a quantum computer exists. Data that must stay secret for many years is already exposed if its key exchange is classical (W p.332-333, B p.22, 25, IR section 1). Forward secrecy does not help: the attacker breaks the recorded key exchange itself (A p.391).

**A break is silent.** A cryptographic break leaves no trace, because the attacker's access looks like normal access (F p.36-37). You will not get an alert when recorded traffic is decrypted.

**The attacker has the future.** The attack can come long after the design, with years of research and technology that the designer did not have (F p.39-40).

**Signatures are different.** A forged signature needs the quantum computer at the time of the forgery. A signature that was checked in a live handshake last year cannot be attacked afterwards. So signatures are not exposed to recorded-traffic attacks (IR section 3). Encryption cannot be repaired after the fact, and signatures can be re-issued (A p.391). But the signature migration needs more parties and more time, so it also starts now (IR section 3).

**Changing deployed cryptography is slow.** Past transitions took 10 to 20 years (IR section 1). A protocol change across a network is far harder than a software upgrade on one machine, and widely used systems stay in service for 30 to 50 years (F p.148).

**Mosca's rule.** Let X be the years the data must stay secret, Y the years the migration takes, and Z the years until a quantum computer can break the algorithm. If X + Y is greater than Z, the data is already at risk (IR section 3).

**A second pressure.** On 2026-12-02 a United States government statement said that frontier AI models had solved some previously unsolved mathematics problems with implications for cryptographic systems. It assessed no immediate and widespread threat, and asked for expeditious upgrades (JS). This is a reason beyond quantum computing not to depend on one family of mathematics for long.

## Timeline: what the sources can and cannot tell you

The books cannot date the threat. One gave a 1-in-7 chance that RSA-2048 would be broken by 2026, and that did not happen (W p.347). Another describes hardware with 14 qubits (A p.381-383). Treat every hardware number in the books as history. No cryptanalytically relevant quantum computer is public as of this edition. The planning dates that matter are the policy dates on page 10.

## Quantum key distribution is not the answer

Quantum key distribution is a hardware method to agree on a key over special links. It needs the two sides to authenticate each other first, it does not cover signatures, and it needs dedicated equipment. Post-quantum cryptography is software that runs on existing computers and networks (W p.330-331, B p.20-21).

## Rules

RULE 4.1: Sort every cryptographic finding into one of two responses: "replace" for Shor-broken public-key algorithms, or "check size" for symmetric ciphers and hashes. Never file a symmetric cipher or a hash under "replace because of quantum". WHY: Shor gives an exponential speed-up and Grover only a square-root one (A p.375-381). APPLY: use the quick reference table on this page.

RULE 4.2: For each symmetric key, trace where the key came from. If it came from RSA, DH or an elliptic-curve exchange, the finding is the key exchange, whatever the cipher key length. WHY: a 256-bit AES key that was agreed with a classical exchange is exposed with that exchange (W p.333, 348). APPLY: record the key-establishment method next to each cipher in the inventory (page 12).

RULE 4.3: Do not count forward secrecy from ECDHE as protection against recorded-traffic attacks. WHY: a quantum attacker recovers the session secret from the two recorded public values (A p.391). APPLY: only a post-quantum or hybrid key exchange closes this exposure (pages 13 and 14).

RULE 4.4: Do not propose quantum key distribution or a "quantum encryption" product as the migration path for software systems. WHY: it does not authenticate, does not sign, and needs special links (W p.330-331, B p.20-21). APPLY: the task is a software change to the algorithms on page 9.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. IR = NIST IR 8547. JS = joint statements of 2026-12-02 (page 21).
