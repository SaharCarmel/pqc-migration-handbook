# 10. Deadlines and Policy

> Load this page when: you need a date, the meaning of "deprecated" or "disallowed", or the positions of governments and industry.
> Kind: reference. Last checked 2026-12-03. Dates are policy and they change. The first six rows of the date table were read in NIST IR 8547 (October 2026). Recheck at each review.
> This is not legal advice. The dates below bind United States federal agencies. Other organisations use them as the reference timeline, and other countries set their own.

## Dates

| Date | What happens | Applies to | Source |
|---|---|---|---|
| August 2024 | FIPS 203, 204 and 205 published | Everyone: the algorithms can be used | IR section 1 |
| 2030-01-02 | TLS 1.3 support required | United States federal agencies | IR section 4 |
| 2030-12-31 | Post-quantum key establishment required | Federal high value assets and high impact systems, and other systems with highly sensitive data | IR sections 1 and 4 |
| 2031-12-31 | Post-quantum digital signatures required | The same systems | IR sections 1 and 4 |
| After 2030 | RSA, ECDSA, EdDSA, DH, ECDH and MQV become **deprecated** | NIST standards and guidelines | IR Tables 2 and 4 |
| After 2035 | The same algorithms become **disallowed** | NIST standards and guidelines | IR Tables 2 and 4 |
| 2030 | Symmetric cryptography at the 112-bit level disallowed. SHA-1 disallowed in FIPS-validated modules | NIST standards | IR section 4.1.3, Table 8 note 4 |
| 2030 to 2032 | Suggested period to address the most critical systems | Financial sector, as guidance only | G7 p.4 |
| 2035 | Overall target to complete migration | United States federal systems. Also the common target in G7 guidance | IR section 4, G7 p.4 |

The federal deadlines come from Executive Order 14412 and OMB Memorandum M-26-15, as described in IR sections 1 and 4. The TLS 1.3 date also rests on Executive Order 14306 (IR section 4). This book did not read the orders themselves.

The window from 2030 to 2035 exists for lower-risk systems and systems with legacy limits. It does not relax the 2030 and 2031 dates for sensitive systems (IR section 4).

## What the status words mean

NIST uses four words (IR section 4.1):

| Word | Meaning |
|---|---|
| Acceptable | Approved for use. |
| Deprecated | May be used, but there is some security risk. The data owner must examine the risk and decide. |
| Disallowed | No longer allowed for the stated purpose. |
| Legacy use | May be used only to process information that is already protected: to decrypt old ciphertext or to verify an old signature. |

"Legacy use" is the status that keeps old data readable. After the disallow date you may still verify a signature made earlier and decrypt data encrypted earlier. You may not make new signatures or new ciphertexts with the old algorithm.

## Which classical algorithms the dates cover

| Family | Standard | Sizes covered | Transition |
|---|---|---|---|
| ECDSA | FIPS 186 | 112 bits of classical strength and more | Deprecated after 2030, disallowed after 2035 |
| EdDSA | FIPS 186 | 128 bits and more | Same |
| RSA signatures | FIPS 186 | 112 bits and more | Same |
| Finite-field DH and MQV | SP 800-56A | 112 bits and more | Same |
| Elliptic-curve DH and MQV | SP 800-56A | 112 bits and more | Same |
| RSA key establishment | SP 800-56B | 112 bits and more | Same |

Source: IR Tables 2 and 4. NIST had planned to disallow 112-bit public-key schemes on 2031-01-01. It replaced that plan with this single schedule for all quantum-vulnerable public-key algorithms (IR section 4.1.1).

For network protocols, NIST says that application-specific guidance may require post-quantum key establishment before the general disallow date, because of recorded-traffic attacks (IR section 4.1.2).

## NIST's position on hybrids

- Hybrid solutions are a hedge against a flaw in one of the component algorithms. They add complexity and cost, and NIST expects them to be temporary, followed by a second transition to post-quantum algorithms only (IR section 3.2).
- NIST leaves the choice to each application. It will accommodate hybrid key establishment and dual signatures in FIPS 140 validation when they are combined with a NIST-approved scheme (IR section 3.2).
- For key establishment, the generic method joins two shared secrets and applies an approved key derivation. A combination can be validated if at least one input comes from an approved scheme, even when the other is disallowed (IR sections 3.2.1 and 4.1.2). SP 800-227 gives the approved key combiners (SP227 section 4.6.2).
- For signatures, a dual signature is two or more signatures on the same message, and the verifier must verify all of them. It is acceptable when at least one component is NIST-approved (IR section 3.2.2).

## The two statements of 2026-12-02

**Industry.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle stated strong support for the United States government guidance that urges organisations to move to the algorithms in the NIST post-quantum standards and to speed up the migration as soon as possible (JS).

**Government.** The Office of the National Cyber Director, the NSA and CISA said that frontier AI models from United States companies have solved some previously unsolved mathematics problems, with implications for cryptographic systems, and that some cryptography in use has been affected by discoveries those companies disclosed. Their assessment is that this is not an immediate and widespread threat. They ask industry and government to upgrade digital infrastructure expeditiously (JS).

Neither statement contains a technical recommendation list. The technical guidance is in the NIST documents on this page.

## The G7 roadmap

The G7 Cyber Expert Group published a roadmap for the financial sector in January 2026. It is guidance, not a requirement (G7 p.1). Its six phases are a usable plan outline for any organisation (G7 p.3):

1. Awareness and preparation: executive awareness, a first strategy, key roles, a map of critical systems and sensitive data.
2. Discovery and inventory: a full inventory of cryptographic assets, protocols and third-party dependencies.
3. Risk assessment and planning: migration plans for critical and less critical functions.
4. Migration execution: deploy step by step, starting with priority functions.
5. Migration testing: test the migrated functions.
6. Validation and monitoring: continuous validation, and take in new standards.

The phases can overlap and repeat (G7 p.3). The roadmap asks for a risk-based approach, with faster timelines for the most critical areas and non-critical systems as early pilots (G7 p.2). It says the roadmap must not delay organisations that already deploy, and names hybrid key exchange in web infrastructure as an example (G7 p.3). It tells organisations to manage third-party dependencies actively and to get vendor roadmaps (G7 p.2).

## Other countries

The United Kingdom's NCSC gives three milestones: complete discovery and planning by 2028, migrate the highest-priority services by 2031, and complete migration by 2035 (WEB). Check the national guidance that applies to you.

## Deployment status that affects planning (late 2026)

| Item | Status | Source |
|---|---|---|
| Hybrid key exchange in TLS 1.3 | Standardised as RFC 10024, August 2026. On by default in OpenSSL 3.5 and later | WEB |
| Hybrid key exchange in SSH | Default in OpenSSH since version 10.0, April 2025 | WEB |
| ML-DSA in X.509 certificates | Encoding standardised in RFC 9881, October 2025 | WEB |
| ML-DSA in publicly trusted web certificates | Not yet permitted by the CA/Browser Forum rules. Ballots are in draft | WEB |
| ML-DSA in JSON and CBOR signing | Standardised in RFC 9964, 2026 | WEB |
| Maximum life of public web certificates | 200 days from March 2026, 100 days from March 2027, 47 days from March 2029 | WEB |

Every row marked WEB came from search results on 2026-12-03 and must be confirmed in the named document before you depend on it.

## Rules

RULE 10.1: Plan to the earliest date that applies, in this order: a contract or regulator date, then 2030-12-31 for post-quantum key establishment and 2031-12-31 for post-quantum signatures on sensitive systems, then "after 2030" as the date after which each remaining classical use needs a recorded risk decision, then 2035 as the end. WHY: deprecated means the data owner must examine the risk and decide (IR section 4.1). APPLY: put these dates in the migration plan, with a system list for each.

RULE 10.2: For data that must stay secret past 2030, do not wait for 2030. Move its key establishment now. WHY: NIST calls the migration a current operational priority because of recorded-traffic attacks, and says protocol guidance may require this before the general dates (IR sections 1 and 4.1.2). APPLY: page 11 gives the order.

RULE 10.3: Keep the ability to verify old signatures and decrypt old data after you stop creating new ones with a classical algorithm. Give each classical key two dates: last use to sign or encrypt, and last use to verify or decrypt. WHY: NIST defines "legacy use" for this purpose (IR section 4.1), and a key has a phase in which it is still accepted but makes nothing new (F p.329-330). APPLY: page 18 gives the key-life rules.

RULE 10.4: State the source and the date when you report any date or status from this page to a person, and say when it carries the WEB mark. WHY: policy dates and deployment status changed several times between 2024 and 2026. APPLY: for a compliance statement, read the cited document itself.

Keys: F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. IR = NIST IR 8547. SP227 = NIST SP 800-227. G7 = G7 Cyber Expert Group roadmap. JS = joint statements of 2026-12-02. WEB = web-checked, see page 21.
