# 2. Decision Matrix

> Load this page when: you have a task and must find which pages to read. This page holds no domain content.

## Task to pages

| If you are doing this | Read these pages |
|---|---|
| Explaining the quantum threat to a person | 3, 4 |
| Explaining how ML-KEM or ML-DSA works | 6, then 9 |
| Explaining hash-based signatures or why state matters | 7, then 18 |
| Answering "is AES or SHA at risk?" | 4, 5 |
| Choosing an algorithm or a parameter set | 9, 5, 8 |
| Checking a deadline or a compliance date | 10 |
| Planning a migration from zero | 11, 12, then the page for each system |
| Scanning a codebase or a config for classical cryptography | 12 |
| Adding post-quantum key exchange to a web server, CDN or load balancer | 14, 15 |
| Diagnosing a slow or failing handshake after a PQC change | 15, 14, 19 |
| Designing or reviewing a hybrid scheme, a combiner or a negotiation | 13 |
| Migrating certificates, a private CA, pins or trust stores | 16 |
| Migrating JWT or other token signing | 17 |
| Migrating "encrypt to a public key" features, envelope encryption or backups | 17 |
| Migrating SSH | 17 |
| Migrating code signing, firmware signing or update channels | 17, 7, 18 |
| Working with an HSM, a KMS, key generation or key rotation | 18 |
| Choosing a library, writing tests or planning a rollout | 19 |
| Reviewing a "quantum-safe" claim from a vendor or a pull request | 20, 13, 9 |
| Reading an older cryptography book or blog post on this topic | 20 |
| Citing a source | 21, 1 |

## Severity scale used by the rules

Each rule in Part III carries one of these levels. The level says what to do, not how the rule feels.

| Level | Action |
|---|---|
| CRITICAL | Block the change or the release until it is fixed. |
| HIGH | Fix before the migration step is called complete. |
| MEDIUM | Fix in the same project. Record an owner and a date. |
| LOW | Record it. Fix when the code is next changed. |

## Rule format

Rules are written as RULE, WHY and APPLY. RULE is the instruction with a measurable value. WHY is the reason in one sentence, with its source. APPLY is how to act on it. Rule numbers start with the page number, so RULE 14.3 is on page 14.

## Reading order for a person who is new to the topic

Pages 3, 4, 5, 6, 7 and 8 in order, then 11. This takes the reader from "what is a hard problem" to "what do we do first".
