# 21. Sources

> Load this page when: you must cite a source, open a primary document, or judge how well a claim in this book is supported.
> Kind: reference. Built 2026-12-03.

## How this book was built

1. The five books below were read by one reader each. Each reader recorded findings with page numbers and marked what is out of date. 408 findings were recorded.
2. The NIST and G7 documents were read directly, as PDF files, on 2026-12-03.
3. Facts that no document above covers were checked by web search on the same day and carry the WEB mark.
4. All book material is paraphrased. Short phrases in quotation marks are the only direct quotations.

## Books

Page numbers in citations are page positions in the digital copy that was read. Page 1 gives the conversion to printed page numbers.

| Key | Book | What it was used for | What it lacks |
|---|---|---|---|
| W | David Wong, *Real-World Cryptography*, Manning, 2021 | Mechanisms of key exchange, signatures, KEMs, hash-based and lattice schemes. Practical advice on libraries and protocols | Final standard names and sizes |
| A | Jean-Philippe Aumasson, *Serious Cryptography*, No Starch Press, first edition, 2018 | Hard problems, quantum computing, Shor and Grover, bit security, the four post-quantum families, classical failure modes | Any named NIST algorithm, hybrids, final TLS 1.3 details |
| B | Daniel J. Bernstein, Johannes Buchmann, Erik Dahmen (eds.), *Post-Quantum Cryptography*, Springer, 2009 | Why to act early, hash-based signature mechanics with worked examples, code-based and multivariate history, lattice foundations | Everything after 2008: the standards, stateless hash signatures, classical-plus-post-quantum hybrids |
| F | Niels Ferguson, Bruce Schneier, Tadayoshi Kohno, *Cryptography Engineering*, Wiley, 2010 | Engineering discipline: weakest link, threat models, negotiation safety, key lifecycle, implementation and testing | Any post-quantum content. Elliptic curves |
| R | Ivan Ristic, *Bulletproof TLS and PKI*, Feisty Duck, second edition, build 1121 of 2024-05-31 | TLS 1.3 and 1.2 mechanics, PKI, deployment practice, performance limits, interoperability history, OpenSSL testing | Post-quantum content (four passing mentions). Server configuration chapters |
| TW | Michal Zalewski, *The Tangled Web* | One fact on certificate warnings (page 16) | Not read in full for this book |
| WS | *Web Application Security for AI Agents* | Two rules: token algorithm enforcement and backup pins (pages 16, 17) | Not read in full for this book |

## Standards and official documents (read directly)

| Key | Document | Date | Where |
|---|---|---|---|
| IR | NIST IR 8547, *Transition to Post-Quantum Cryptography Standards* | October 2026 | https://doi.org/10.6028/NIST.IR.8547 |
| F203 | FIPS 203, *Module-Lattice-Based Key-Encapsulation Mechanism Standard* | August 2024 | https://csrc.nist.gov/pubs/fips/203/final |
| F204 | FIPS 204, *Module-Lattice-Based Digital Signature Standard* | August 2024 | https://csrc.nist.gov/pubs/fips/204/final |
| F205 | FIPS 205, *Stateless Hash-Based Digital Signature Standard* | August 2024 | https://csrc.nist.gov/pubs/fips/205/final |
| SP208 | NIST SP 800-208, *Recommendation for Stateful Hash-Based Signature Schemes* | October 2020 | https://doi.org/10.6028/NIST.SP.800-208 |
| SP227 | NIST SP 800-227, *Recommendations for Key-Encapsulation Mechanisms* | September 2025 | https://doi.org/10.6028/NIST.SP.800-227 |
| G7 | G7 Cyber Expert Group, *Advancing a Coordinated Roadmap for the Transition to Post-Quantum Cryptography in the Financial Sector* | January 2026 | https://home.treasury.gov/system/files/136/G7-CEG-Quantum-Roadmap.pdf |
| JS | Industry joint statement on the transition to post-quantum cryptography | 2026-12-02 | https://www.anthropic.com/news/joint-statement-post-quantum-cryptography |
| JS | ONCD, NSA and CISA, *Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities* | 2026-12-02 | https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities |

Sections of each document that this book relies on:

- **IR:** section 1 (urgency, federal dates), 2.1 (algorithm standards), 2.2.3 (hardware), 3 (Mosca's rule, signatures), 3.1 (use cases), 3.2 (hybrids), 4 (timeline), 4.1 (status words), Tables 1 to 8.
- **F203:** section 3.2 (the inner scheme is not for stand-alone use), 3.3 (requirements), 6.3 (implicit rejection), 7.2 and 7.3 (input checks), Table 1 (failure rates), Table 3 (sizes), Appendix C (differences from Kyber).
- **F204:** section 3.3 (construction, rejection sampling), 3.4 (hedged and deterministic signing), 3.6 (requirements), 5.2 (signing, context string), 5.4 (pre-hash form), Table 2 (sizes), Appendix D (differences from Dilithium).
- **F205:** section 8 (the few-time component), 9.2 (hedged and deterministic signing), 10.2 (context string), 11 and Table 2 (parameter sets and sizes).
- **SP208:** section 7 (several modules), 8.1 (conformance: hardware, no export, state update), 9.1 (key reuse).
- **SP227:** requirements RS1 to RS6, section 4.2 (key-pair use), 4.4 (key confirmation), 4.6.2 (approved key combiners).
- **G7:** pages 1 to 5.

Not read for this book, and cited only through IR: Executive Orders 14412 and 14306, OMB Memorandum M-26-15, National Security Memorandum 10, SP 800-56A, 56B and 56C, SP 800-57, SP 800-131A, FIPS 186.

## Claims marked WEB

These came from web search results on 2026-12-03, or from general knowledge that was not re-read in a primary document during this build. Each is a pointer to check, not a verified fact.

| Claim | Basis | Check here |
|---|---|---|
| The TLS 1.3 hybrid groups X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024 are defined in RFC 10024, a Proposed Standard dated August 2026 | Search result that names the RFC | https://rfc-editor.org/info/rfc10024/ |
| OpenSSL 3.5 has ML-KEM in its default provider, prefers hybrid groups by default, and sends X25519MLKEM768 and X25519 key shares by default | Search results that cite the OpenSSL release notes | https://openssl-library.org/news/openssl-3.5-notes |
| CVE-2026-2673: a TLS 1.3 server may not pick its preferred group when the group configuration uses the DEFAULT keyword. Fixed in 3.5.6 and 3.6.2 | Search result summary | The OpenSSL security advisories |
| The hybrid group is not available in the OpenSSL FIPS provider | Search result summary | The OpenSSL documentation for your version |
| OpenSSH added mlkem768x25519-sha256 in 9.9, made it the default in 10.0 (April 2025), warns on non-post-quantum key exchange from 10.1, and has not shipped post-quantum signatures | Search result that cites the OpenSSH project page | https://www.openssh.org/pq.html |
| A standard for hybrid key exchange in SSH was published as RFC 10042 in 2026 | Search result | https://www.rfc-editor.org/rfc/rfc10042.html |
| RFC 9964 defines ML-DSA for JSON and CBOR signing, with the key type AKP. Composite signatures for JSON are a draft | Search results | The RFC Editor record for RFC 9964 |
| RFC 9881 (October 2025) defines ML-DSA in X.509 certificates | Search result | The RFC Editor record for RFC 9881 |
| The CA/Browser Forum has not approved ML-DSA in publicly trusted TLS certificates as of late 2026. Ballots are in draft. Transparency logs still sign with P-256 | Search results, some from vendor blogs with differing dates | The CA/Browser Forum ballot list |
| Browser vendors plan a different certificate design (Merkle Tree Certificates) for post-quantum size. No post-quantum root was in the major stores as of mid-2026 | Search results | Browser vendor announcements |
| Public certificate life: 200 days from March 2026, 100 days from March 2027, 47 days from March 2029 | General knowledge, not checked in this build | The CA/Browser Forum baseline requirements |
| The UK NCSC milestones 2028, 2031 and 2035 | Search result summary | The NCSC guidance |
| SIKE was broken by a classical attack in 2022. Rainbow was broken in 2022. HFEv- based schemes were broken around 2020 to 2021 | General knowledge, not checked in this build | The NIST status reports for the standardisation rounds |
| HQC uses quasi-cyclic codes. Classic McEliece public keys are about 0.26 to 1.3 megabytes | General knowledge, not checked in this build | The algorithm specifications |
| Hybrid rollouts in 2023 and 2024 met network devices that failed on a ClientHello split over two packets | General knowledge, not checked in this build | Browser and CDN engineering reports |
| nginx sets groups with `ssl_ecdh_curve`. OpenSSL prints a "Negotiated TLS1.3 group" line. `-groups` is the current name of `-curves` | General knowledge, not checked in this build | The documentation of your version |
| Some national-security policies require AES-256 | General knowledge, not checked in this build | The policy that binds you |

## Further official resources (not read for this book)

Listed on the CISA post-quantum page, which was read on 2026-12-03:

- CISA, *Post Quantum Questions to Ask Your Vendors*: https://www.cisa.gov/resources-tools/resources/post-quantum-questions-ask-your-vendors
- CISA, *Preparing for the Post-Quantum Era: A Call to Action*: https://www.cisa.gov/resources-tools/resources/preparing-post-quantum-era-call-action
- CISA, *Strategy for Migrating to Automated PQC Discovery and Inventory Tools*: https://www.cisa.gov/resources-tools/resources/strategy-migrating-automated-post-quantum-cryptography-discovery-and-inventory-tools
- CISA post-quantum initiative: https://www.cisa.gov/quantum
- NIST post-quantum project: https://csrc.nist.gov/projects/post-quantum-cryptography
- NIST migration FAQ: https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/FAQ/index.html
- NSA post-quantum resources: https://www.nsa.gov/Cybersecurity/Post-Quantum-Cybersecurity-Resources/

## What would improve this book

- The second edition of *Serious Cryptography* (2024), for current post-quantum and TLS 1.3 chapters.
- A direct read of RFC 10024, RFC 9881 and RFC 9964, to remove the WEB mark from pages 9, 14 and 17.
- A direct read of the CA/Browser Forum baseline requirements.
- Measured speed and size numbers for the post-quantum algorithms on real hardware.
- A source on long-term validity of signatures and archives, which none of the five books covers.

## Rules

RULE 21.1: Cite the primary document for a fact and a book for an explanation. Give the page or the section. WHY: a reader must be able to open the source and find the claim. APPLY: use the key table on page 1 and the id or link on this page.

RULE 21.2: When you remove the WEB mark from a claim, record the document you read and the date on this page. WHY: the next reader must know which claims are now verified. APPLY: move the row to the "read directly" table.
