# 20. Corrections Ledger and Red Flags

> Load this page when: you read one of the five source books or an older article on this topic, you review a "quantum-safe" claim, or you must know what is still open in this book.
> Kind: reference. Last checked 2026-12-03. Each correction names the claim, where it is, and what holds now.

## Red flag table

| I see | Level | Why | Page |
|---|---|---|---|
| "We moved to elliptic curves" or "we raised RSA to 4096" as the quantum answer | CRITICAL | Shor breaks every size and every curve | 3, 4 |
| "AES-256, so we are quantum-safe" | CRITICAL | The key came from a classical key exchange | 4 |
| Kyber, Dilithium or SPHINCS+ named in production code or a vendor answer | HIGH | Pre-standard, not compatible with the FIPS versions | 6 |
| SIKE, Rainbow, GeMSS or another scheme outside the NIST standards | CRITICAL | Broken or unreviewed | 8 |
| A hand-written combiner, XOR of two secrets, or use of one secret of two | CRITICAL | The combiner is the security | 13 |
| A dual signature that passes when one part verifies | CRITICAL | As weak as the weaker part | 13 |
| A client that retries without the post-quantum group after a failure | CRITICAL | An attacker can force the classical path | 13 |
| A token verifier that reads the algorithm from the token | CRITICAL | Algorithm confusion | 17 |
| An LMS or XMSS key in a file, a virtual machine or more than one server | CRITICAL | Leaf reuse allows forgery | 7, 18 |
| A key or a seed generated in an image build | CRITICAL | Every copy shares it | 18 |
| RSA key exchange in a TLS 1.2 suite | CRITICAL | No forward secrecy, even classically | 12 |
| RSA or DH below 2,048 bits | CRITICAL | Weak today | 5, 12 |
| Hybrid enabled at the CDN only | HIGH | Origin and internal links are separate | 14 |
| A plan with signatures first and key exchange later | HIGH | Wrong order for recorded-traffic risk | 11 |
| "Quantum key distribution" proposed for an application | MEDIUM | Not a software migration path | 4 |
| A size of a key or signature quoted from a book | MEDIUM | Books give round figures for candidates | 9 |
| A deadline with no source or date | MEDIUM | Dates changed several times | 10 |

## Corrections to the source books

All five books are older than the final standards. Use them for mechanisms, history and engineering discipline. Use the standards for names, sizes, dates and status.

### Wong, *Real-World Cryptography* (2021)

| Claim in the book | Where | What holds now |
|---|---|---|
| It is too early to know what is safe. Wait for the end of the NIST process | W p.348 | The standards were published in August 2024, and NIST says to use them now (IR section 1) |
| The algorithms are Kyber, Dilithium and SPHINCS+, "still in flux" | W p.344, 347 | Final names: ML-KEM, ML-DSA, SLH-DSA. Not byte-compatible with the round-3 versions (F203 Appendix C, F204 Appendix D) |
| Sizes: Kyber about 1 KB, Dilithium about 3 KB, SPHINCS+ at least 8 KB | W p.340, 345, 347 | Use the exact tables on page 9 |
| The hybrid experiment paired a classical exchange with SIKE and others | W p.348-349 | SIKE was later broken. The deployed hybrid is X25519 with ML-KEM-768 (WEB) |
| One expert put a 1-in-7 chance on RSA-2048 being broken by 2026 | W p.347 | It did not happen. Plan to the policy dates on page 10 |
| Move SHA-3-256 to SHA-3-512 and AES-128 to AES-256 | W p.333, 349 | More than NIST requires. AES-128 and SHA-256 remain acceptable (IR section 4.1.3). AES-256 is still the conservative choice for long-lived data |
| The text of p.332 reads "N operations" for Grover | W p.332 | A square root was lost in the digital copy that was read. The figure 2^64 on p.333 is right |
| The TLS 1.3 group and signature lists | W p.212 | They have no post-quantum entries. See page 14 |

### Aumasson, *Serious Cryptography* (first edition, 2018)

| Claim in the book | Where | What holds now |
|---|---|---|
| NIST "will" standardise post-quantum algorithms | A p.367, 393 | Done in 2024 |
| No post-quantum algorithm is named, and there are no hybrid schemes | whole book | Use pages 6, 9 and 13. The second edition (2024) covers more |
| Quantum hardware record of 14 qubits | A p.381-383 | History only |
| RSA-2048 gives under 100 bits. 4,096 bits are needed for 128 | A p.83, 263-264, 278 | The author's own estimates. NIST: 2,048 gives 112 bits and 3,072 gives 128 (R p.39-40) |
| The factoring record is 768 bits | A p.264 | The public record is higher now. The conclusion is the same: remove keys below 2,048 bits |
| With a quantum computer, signatures can simply be re-issued | A p.391 | True for live authentication. It understates long-lived signatures and slow PKI change (IR section 3) |
| The TLS 1.3 downgrade marker is in the first 8 bytes of the server random | A p.359-360 | It is in the last 8 bytes (R p.57). The chapter was written from drafts |
| The certificate is shown inside the ServerHello | A p.355-357 | In the final TLS 1.3 these are separate, encrypted messages (R p.58-61) |
| Code-based cryptography also gives signatures | A p.384 | No practical code-based signature is standardised (B p.102, 120) |
| Hash-based signatures: the leading scheme is SPHINCS, with tens of kilobytes | A p.389-390 | Now SLH-DSA: 7,856 to 49,856 bytes (F205 Table 2) |

### Bernstein, Buchmann, Dahmen (eds.), *Post-Quantum Cryptography* (2009)

| Claim in the book | Where | What holds now |
|---|---|---|
| "Hybrid" systems are needed | B p.20 | Here "hybrid" means public-key plus symmetric encryption. The book does not discuss classical plus post-quantum |
| Rainbow and HFEv- are viable. HFEv- has resisted for over ten years | B p.17, 203, 205, 233 | Both families were broken later (WEB). Do not use |
| NTRU is the main lattice example, with 80-bit parameter sets | B p.176 | The standards are ML-KEM and ML-DSA. 80-bit sets are obsolete |
| Lattice encryption with a proof needs megabit keys | B p.184 | Structured lattices brought keys to about 1 KB (F203 Table 3) |
| Lattice signatures are not mature | B p.186 | ML-DSA is a standard (F204) |
| All lattice encryption is only secure against passive attackers | B p.190 | ML-KEM is built to resist chosen ciphertexts (F203 section 3.2) |
| Quantum collision search costs 2^(n/3), so a 256-bit hash gives 84 bits | B p.96-97 | Not practical because of its memory need (A p.381). NIST rates SHA-256 collision search as category 2 (IR Table 1) |
| Quasi-cyclic codes are too recent to trust | B p.138-140 | They are the basis of HQC, which NIST selected. The caution about added structure still applies |
| McEliece sizes of 73 to 234 KB | B p.139 | Below modern security levels. Modern keys are larger |
| Only stateful hash-based signatures are described | B p.42-100 | Stateless SLH-DSA came later (page 7) |
| Nothing on lost, cloned or rolled-back signing state | whole book | Use SP 800-208 (page 18) |

### Ferguson, Schneier, Kohno, *Cryptography Engineering* (2010)

| Claim in the book | Where | What holds now |
|---|---|---|
| Public-key size by date: 2,048 bits until about 2022, 4,096 until 2050 | F p.220-222 | No RSA or DH size resists a quantum attacker. Use the NIST equivalences on page 5 for classical strength |
| Growing key sizes each year is enough for public keys | F p.221-222 | Recorded sessions stay breakable. The algorithm family must change |
| Forward secrecy protects recorded traffic | F p.260, 270 | Only against later theft of the long-term key. Not against a quantum attacker (A p.391) |
| AES-192 and AES-256 "are not secure" | F p.92 | A reaction to 2009 research results. AES-256 is the standard conservative choice |
| Use two public exponents, 3 and 5, on one RSA modulus to separate signing and encryption | F p.233 | Do not copy. Use separate keys for each purpose |
| Avoid cipher-suite choice completely | F p.161 | Not possible in TLS, SSH or X.509. The rule becomes: a minimal, authenticated negotiation (page 13) |
| Do not outsource the certificate authority | F p.316 | Does not match public web PKI or managed CA services |
| SSL 3 as the example of a well-designed protocol | F p.352-353 | SSL 3 is long broken. TLS 1.3 is the reference |
| The "passive use" phase of a key lasts days | F p.329-330 | For long retention use the "legacy use" status (IR section 4.1, page 18) |
| Overwrite storage 50 to 100 times to wipe it | F p.345 | Destroy the key that encrypts the data |

### Ristic, *Bulletproof TLS and PKI* (second edition, build of 2024)

| Claim in the book | Where | What holds now |
|---|---|---|
| A table row for "quantum defence" with 15,424-bit RSA and 512-bit curves | R p.39-40 | Wrong as migration guidance. No RSA or curve size resists Shor (page 4) |
| Quantum-resistant key exchange standards are "being developed and tested" | R p.405 | ML-KEM is final, and the hybrid TLS group is standardised (WEB) |
| ECDSA is "the algorithm of the future" | R p.398-399 | ECDSA is deprecated after 2030 and disallowed after 2035 (IR Table 2) |
| The only practical key exchange is ECDHE with X25519 or P-256 | R p.403-405 | Add the hybrid group ahead of them (page 14) |
| Maximum certificate life is 398 days | R p.130-132 | A schedule now reduces it to 47 days by 2029 (WEB) |
| OCSP and stapling as the revocation path | R p.132-133 | Public authorities are moving away from OCSP (WEB). The conclusion stands: do not depend on revocation |
| Certificate compression is used only by one browser family | R p.357 | Now more widely supported (WEB) |
| Wait two weeks before you deploy a new certificate | R p.145-146 | Does not fit certificates with a life of 90 days or less |
| The book has almost no post-quantum content | R p.39, 71, 405, 414 | Four passing mentions. Use it for TLS and PKI mechanics only |

## Open items for the next review

| Item | Why it matters | Where to check |
|---|---|---|
| A final standard for HQC | A second KEM that does not depend on lattices | NIST |
| A final standard for the Falcon-derived signature | Smaller signatures for certificates | NIST |
| ML-DSA in publicly trusted web certificates | Sets when public leaf certificates can move | CA/Browser Forum, root programmes |
| New certificate designs for post-quantum size | May replace plain ML-DSA chains on the web | Browser vendors, IETF |
| Post-quantum signatures in OpenSSH | Host and user keys | OpenSSH release notes |
| Composite signatures for JSON signing | Dual-signature tokens | IETF |
| Post-quantum algorithms in validated module modes | Needed where validated cryptography is required | NIST validation lists, your library |
| The revision of SP 800-131A and SP 800-56C | Detailed transition schedules and combiner rules | NIST (IR sections 3.2.1 and 4.1) |
| Any new statement on AI-assisted cryptanalysis | Could change urgency | CISA |

## Rules

RULE 20.1: When a source book and a standard disagree on a name, a size, a date or a status, use the standard. When they disagree on a mechanism or a principle, prefer the standard and note the book's view. WHY: every book here is older than the final standards. APPLY: cite the standard for the fact and the book for the explanation.

RULE 20.2: Before you repeat a claim from this book that carries the WEB mark, check the named document, and say when you checked. WHY: these claims came from search results on one day. APPLY: page 21 lists them.

RULE 20.3: When you add a correction to this book, keep the old claim in the table and add the dated correction beside it. Do not delete it silently. WHY: a reader who met the old claim elsewhere needs to find it here. APPLY: add a row with the date.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. IR = NIST IR 8547. F203, F204, F205 = FIPS 203, 204, 205. WEB = web-checked, see page 21.
