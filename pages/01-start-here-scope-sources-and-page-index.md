# 1. Start Here: Scope, Sources and Page Index

> Load this page when: you open this book for the first time, you need the citation keys, or you must judge if a claim in this book is still current.

Edition: 2026 edition, version 1.0, built 2026-12-03.

Reviewed: 2026-12-03. Next review: 2027-03-01, or sooner when NIST, the IETF or the CA/Browser Forum publishes a change that page 20 lists as open.

Checked against: FIPS 203, 204 and 205, NIST IR 8547 (October 2026), SP 800-208 and SP 800-227.

Licence: CC BY 4.0

**Scope:** migration of software systems from RSA, Diffie-Hellman and elliptic-curve cryptography to the NIST post-quantum standards, with the background theory.

Researched and written from the books and standards listed below. All book material is paraphrased and cited by page. No passages are copied.

## When to load this book

- You must find where a system uses RSA, Diffie-Hellman, ECDH, ECDSA or EdDSA, and decide what to replace.
- You must add post-quantum key exchange to TLS, SSH or an application protocol.
- You must choose between ML-KEM, ML-DSA, SLH-DSA, LMS and XMSS, or choose a parameter set.
- You must plan certificate, token, code-signing or stored-data migration.
- You must explain to a person why quantum computers break public-key cryptography and what replaces it.
- You review a design, a pull request or a vendor answer that claims to be "quantum-safe".

Three questions this book answers better than model memory: the exact byte sizes and requirements of the final NIST standards, the 2026 deadlines and deployment status, and which statements in well-known cryptography books are now out of date (page 20).

## What this book is

Part I gives the background and theory in plain words. Part II gives the standards, sizes and deadlines. Part III is the migration procedure. Theory pages and procedure pages are separate, so you can load only the one you need. Page 2 routes a task to its pages.

This book is general guidance. It is not legal advice. Deadlines on page 10 are United States federal rules and G7 guidance. Other countries set their own dates, so check the rules that apply to your organisation.

## Word list

| Term | Meaning |
|---|---|
| PQC | Post-quantum cryptography: algorithms that run on normal computers and resist attack by quantum computers. |
| CRQC | Cryptanalytically relevant quantum computer: a quantum computer large enough to break deployed public-key cryptography. None is public as of this edition. |
| HNDL | Harvest now, decrypt later: record encrypted traffic today, decrypt it when a CRQC exists. |
| KEM | Key-encapsulation mechanism: one side makes a key pair, the other side sends back a ciphertext, both get the same secret. |
| ML-KEM | The NIST lattice KEM (FIPS 203). Earlier name: Kyber. |
| ML-DSA | The NIST lattice signature (FIPS 204). Earlier name: Dilithium. |
| SLH-DSA | The NIST stateless hash-based signature (FIPS 205). Earlier name: SPHINCS+. |
| LMS, XMSS | Stateful hash-based signatures (NIST SP 800-208). |
| Classical | The algorithms in use before PQC: RSA, DH, ECDH, ECDSA, EdDSA. |
| Hybrid | In this book: a classical algorithm and a PQC algorithm used together, so that an attacker must break both. Older books use "hybrid" for public-key plus symmetric encryption (page 20). |
| Key share | The public value a TLS client or server sends for key exchange. |

## Citation keys

Citations look like (W p.332). For the five books, the number is the page position in the digital copy that was read, counted from the first page of the file. It is not the number printed on the page. Convert with this table.

| Key | Source | Edition and date | Printed page number, or where to find the document |
|---|---|---|---|
| W | David Wong, *Real-World Cryptography* | Manning, 2021 | Cited number minus 29 |
| A | Jean-Philippe Aumasson, *Serious Cryptography* | No Starch, first edition, 2018 | No fixed offset. Find the passage by chapter: see below |
| B | Bernstein, Buchmann, Dahmen (eds.), *Post-Quantum Cryptography* | Springer, 2009 | Cited number minus 7 (introduction to hash chapter), minus 6 (code chapter), minus 5 (lattice chapter), minus 4 (multivariate chapter) |
| F | Ferguson, Schneier, Kohno, *Cryptography Engineering* | Wiley, 2010 | Cited number minus 32 |
| R | Ivan Ristic, *Bulletproof TLS and PKI* | Feisty Duck, second edition, build of 2024-05-31 | Cited number minus 22 |
| IR | NIST IR 8547, *Transition to Post-Quantum Cryptography Standards* | October 2026 | doi.org/10.6028/NIST.IR.8547 |
| F203 | FIPS 203, ML-KEM | August 2024 | csrc.nist.gov/pubs/fips/203/final |
| F204 | FIPS 204, ML-DSA | August 2024 | csrc.nist.gov/pubs/fips/204/final |
| F205 | FIPS 205, SLH-DSA | August 2024 | csrc.nist.gov/pubs/fips/205/final |
| SP208 | NIST SP 800-208, stateful hash-based signatures | October 2020 | doi.org/10.6028/NIST.SP.800-208 |
| SP227 | NIST SP 800-227, recommendations for KEMs | September 2025 | doi.org/10.6028/NIST.SP.800-227 |
| G7 | G7 Cyber Expert Group, PQC roadmap for the financial sector | January 2026 | home.treasury.gov/system/files/136/G7-CEG-Quantum-Roadmap.pdf |
| JS | Joint statements of 2026-12-02 (industry, and ONCD, NSA, CISA) | December 2026 | See page 21 |
| WEB | A fact from web search results of 2026-12-03, or from general knowledge, that was not read in a primary document for this book | | Verify before you rely on it. See page 21 |
| TW, WS | Two web-security books, used for three facts | | See page 21 |

Chapters of *Serious Cryptography* by cited page range: Randomness 61 to 77. Cryptographic Security 79 to 98. Hard Problems 249 to 270. RSA 273 to 297. Diffie-Hellman 300 to 320. Elliptic Curves 322 to 345. TLS 346 to 366. Quantum and Post-Quantum 367 to 393.

**How much to trust each kind of claim.** A claim with IR, F203, F204, F205, SP208, SP227 or G7 was read in the document itself. A claim with a book key is the book's statement, and all five books are older than the final standards, so each page says where a book is out of date. A claim marked WEB came from search results or general knowledge and can be wrong or stale: confirm it in the vendor or standards document before you change a production system. Page 21 lists every such claim with its basis.

## Page index

| Page | Title | Kind |
|---|---|---|
| 1 | Start here | Router |
| 2 | Decision matrix | Router |
| 3 | What public-key cryptography rests on | Theory |
| 4 | How quantum computers break it: Shor and Grover | Theory |
| 5 | Security levels and NIST categories | Theory |
| 6 | Lattice cryptography: how ML-KEM and ML-DSA work | Theory |
| 7 | Hash-based signatures: how SLH-DSA, LMS and XMSS work | Theory |
| 8 | Code-based and multivariate schemes, and why to hedge | Theory |
| 9 | Algorithm reference: parameter sets and sizes | Reference |
| 10 | Deadlines and policy | Reference |
| 11 | Migration strategy and order of work | Procedure |
| 12 | Cryptographic inventory | Procedure |
| 13 | Hybrid schemes and safe algorithm agility | Procedure |
| 14 | TLS key exchange migration | Procedure |
| 15 | Handshake size and performance budget | Procedure |
| 16 | Certificates, PKI and signature migration | Procedure |
| 17 | Application cryptography: envelopes, tokens, SSH, code signing, stored data | Procedure |
| 18 | Keys, randomness, hardware and stateful signing | Procedure |
| 19 | Implementation safety, testing and rollout | Procedure |
| 20 | Corrections ledger and red flags | Reference |
| 21 | Sources | Reference |
