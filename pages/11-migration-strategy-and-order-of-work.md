# 11. Migration Strategy and Order of Work

> Load this page when: you start a migration, you must rank what to do first, or you must write or review a migration plan.
> Kind: procedure. Last checked 2026-12-03. Theory is on pages 3 to 8. Dates are on page 10.

## Quick reference: the order

| Step | Work | Why this position | Page |
|---|---|---|---|
| 0 | Fix present-day defects: keys below 112 bits, RSA key exchange, old protocol versions, weak random generators | They are exploitable now, with no quantum computer | 12 |
| 1 | Build the inventory and rank by data lifetime | Nothing else can be ordered without it | 12 |
| 2 | Prove that normal key and certificate rotation works | A system that cannot rotate cannot migrate | 18 |
| 3 | Move key establishment to hybrid post-quantum: TLS, SSH, VPN, service-to-service | Closes the recorded-traffic exposure | 14, 17 |
| 4 | Move "encrypt to a public key" features and re-wrap long-lived stored keys | Same exposure, for data at rest and in backups | 17 |
| 5 | Move signing keys with the longest life: roots, code signing, firmware | Longest lead time. Cannot be fixed late | 16, 17, 18 |
| 6 | Move the remaining signatures: certificates, tokens | Depends on certificate authorities, libraries and clients | 16, 17 |
| 7 | Remove classical-only paths, then later the classical half of hybrids | A fallback that stays is a weakness that stays | 13 |

## Why key establishment comes first

Encrypted data that an attacker records today can be decrypted later. Nothing done afterwards repairs it. A signature can be re-issued with a new algorithm (A p.391, IR section 3). The sources agree on the consequence: move key establishment and public-key encryption of long-lived data first, and signatures second (A p.391, B p.22, 25, W p.332-333).

One book gives a three-step order for long-lived data that is still a sound outline: move symmetric algorithms to 256-bit security, use hybrid schemes for key exchange and signatures, and use hash-based signatures where they fit (W p.349). Its other advice, to wait for NIST to finish, is out of date (page 20).

## Why some signatures still start now

"Signatures second" does not mean "signatures later". NIST calls the signature transition urgent too, because it takes longer, is more complex and needs more parties to coordinate (IR section 3). Three kinds of signing key have a long lead time:

- **Keys that devices cannot change.** A device that verifies signed code with a key fixed at manufacture cannot be updated. If it will still be in use when a quantum computer exists, it needs quantum-resistant verification from the start (IR section 3.1.1).
- **Root keys and other rarely used keys.** A new root takes many years to reach every client, and many trust stores are never updated (R p.126-128).
- **Signatures that must stay valid for years.** Code, documents and archives signed today are checked long after.

## How to rank by risk

Rank each use of public-key cryptography with three questions.

1. **How long must the data stay secret, or the signature stay trusted?** Use the design rule of system life plus secrecy life (F p.68). Write the number of years.
2. **Is the traffic or data open to recording?** Traffic over a public network is. A database export or a backup that leaves your control is.
3. **How long will the change take?** Count vendors, clients you do not control and hardware.

Then apply Mosca's rule from page 4: if the secrecy years plus the migration years are more than the years to a quantum computer, the item is already late (IR section 3). Since nobody knows the last number, use the policy dates on page 10 as its stand-in.

A threat model comes before any of this. "Secure" only means that named assets are protected against named threats, and a wrong analysis can make a whole project pointless (F p.42-44). Write down, for each class of data, what must stay secret or unforgeable, from whom, and for how long.

## Principles that hold for the whole programme

**Weakest link.** A system is as strong as its weakest part, and an attacker goes for that part. One remaining classical path defeats the migrated ones (F p.37-39).

**The work is mostly not algorithm calls.** Key management is the hardest part of any cryptographic system (F p.46, 301). Changing cryptography across a network is the hard part, and networks keep designs for decades (F p.148). Expect most of the effort in certificates, key stores, rotation, clients you do not control, and vendors.

**It is not a drop-in change.** NIST said from the start that there would be no simple drop-in replacement (W p.333). Interfaces change from key exchange to KEM, values grow by a factor of 13 to 61 (page 9), and encodings change.

**Do not let the migration displace ordinary security.** Most real failures are outside the cryptography. Teams argue about key lengths while the application has ordinary holes (F p.36, W p.381).

**Do not design cryptography.** Use published constructions and reviewed libraries. A design made without cryptographers failed in every part (F p.355-357). An agent must not invent a combiner, a key derivation or a protocol change (page 13).

**Favour the conservative choice, and pay for it.** The engineering literature puts security far ahead of speed, and says that after a failure the right move is a more conservative design (F p.46-48). Do not weaken a parameter set or drop half of a hybrid to save bytes.

**Treat every compatibility fallback as a weakness with an owner and an end date.** Securing a system step by step while staying compatible with insecure peers makes good security very hard (F p.48-49).

**Make it a standing process.** The G7 roadmap ends with continuous validation and the intake of new standards (G7 p.3). The algorithms and parameter sets will be revised again (F p.49-50).

## A plan outline

Use the six phases of the G7 roadmap as the outline (G7 p.3, page 10). A plan that an agent writes must contain at least:

1. The threat model: data classes, secrecy years, who the attacker is.
2. The inventory (page 12), with an owner for each row.
3. The target state for each row: algorithm, parameter set, hybrid or not, and the control that covers a failure of the new algorithm (page 8, rule 8.4).
4. The order, with the reason for each position.
5. For each change: the test, the rollout steps, the measure of success and the way back (page 19).
6. The dates from page 10 that apply, and the date for removing each classical fallback.
7. Vendor and third-party dependencies, with their stated roadmaps (page 19).
8. What stays out of scope, and why.

## Rules

RULE 11.1 (CRITICAL): Order the work by data lifetime, not by ease. Any system whose data must stay secret for 10 years or more, and whose traffic or stored form can be recorded, moves its key establishment in the first wave. WHY: recorded ciphertext cannot be repaired later (A p.391, IR section 1). APPLY: write the secrecy years for each data class before you assign any wave.

RULE 11.2 (HIGH): Do step 0 first and do not merge it into the post-quantum work. WHY: keys below the 112-bit classical level and key exchange without forward secrecy can be attacked today (A p.97, R p.90-92). APPLY: these findings get their own tickets and their own dates.

RULE 11.3 (HIGH): Before you change an algorithm, show that ordinary key and certificate rotation runs end to end in production. WHY: a change-key path that is never used fails when it is needed (F p.331). APPLY: rotate one real key of each kind with the current algorithm first. Fix what breaks.

RULE 11.4 (HIGH): Give every long-life signing key its own plan in the first quarter of the programme: root and intermediate certificate keys, code-signing and firmware keys, and keys fixed in devices. WHY: these have the longest lead time, and a fixed verification key cannot be changed later (IR section 3.1.1, R p.126-128). APPLY: for devices that ship now and will be in use after 2035, design post-quantum signature verification in before manufacture.

RULE 11.5 (MEDIUM): Record, for every protocol you migrate, what it still trusts that is classical. WHY: a post-quantum key exchange that is authenticated by a classical certificate still depends on classical signatures, and every trust point is a business risk (F p.249-250). APPLY: this is acceptable for a period, because signatures cannot be attacked from recordings. The record keeps it from being forgotten.

RULE 11.6 (MEDIUM): Reject the claim "we added ML-KEM, so we are quantum-safe" unless the plan also covers key storage, authentication and the remaining classical paths. WHY: cryptography added to one link gives no security when another link is weaker (F p.37-39, 44). APPLY: ask for the inventory rows that are still open.

RULE 11.7 (MEDIUM): Use non-critical systems as the first pilots, and then move the critical ones on the faster timeline. WHY: this is the risk-based approach in the G7 roadmap, and it builds experience before the important change (G7 p.2). APPLY: a pilot must be a real production path with real clients.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. IR = NIST IR 8547. G7 = G7 Cyber Expert Group roadmap.
