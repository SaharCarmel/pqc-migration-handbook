# 12. Cryptographic Inventory

> Load this page when: you must find every use of public-key cryptography in a codebase, a configuration or a running system, and record it in a form that a migration plan can use.
> Kind: procedure. Last checked 2026-12-03. Command output formats differ between tool versions: check them on your system.

## Quick reference: what to look for

| Where | What you find | Mark as |
|---|---|---|
| TLS endpoints: web servers, load balancers, CDN, API gateways, service mesh | Protocol versions, key-exchange groups, certificate key type, certificate signature | Key establishment and signature, recorded separately |
| Certificates and private CAs | Subject key algorithm, issuer signature algorithm, expiry, every link of the chain | Signature |
| SSH | Host keys, user keys, key-exchange settings | Both |
| Tokens: JWT, SAML, OAuth, signed cookies, webhooks | Signing algorithm, key set, token life | Signature |
| "Encrypt to a public key": sealed boxes, envelope encryption, encrypted backups, secrets tools | RSA-OAEP, RSA PKCS#1 v1.5, ECIES | Key establishment, exposed to recording |
| Code, package, container and firmware signing, update channels | Signing key type, where the verifier's key lives | Signature, long life |
| Key stores: files, HSM, cloud KMS | Key types supported, export rules, firmware version | Blocker check |
| Client side: mobile apps, SDKs, CLIs, agents | Pinned keys or certificates, bundled trust stores, minimum TLS version | Blocker check |
| Third parties: identity, payments, email, cloud, CDN | What they negotiate with you and what they store for you | Vendor row |
| Inspection devices: TLS-inspecting proxies, WAF, DPI | They end TLS themselves | Hidden endpoint |

## The inventory record

One row for each use of a cryptographic primitive (A p.98). Record these fields:

| Field | Content |
|---|---|
| System and owner | Where it is and who can change it |
| Purpose | Key establishment, signature, encryption to a public key, data encryption, hash, key derivation |
| Algorithm and real parameter | For example "RSA, 2,048-bit modulus", "ECDH, X25519", "ECDSA, P-256" |
| Hard problem | Factoring, discrete logarithm, elliptic-curve discrete logarithm, none |
| Classical level | From page 5 |
| Quantum status | "Broken (Shor)", "Check size", "Post-quantum", "Hybrid" |
| What the key came from | For each symmetric key: the key-establishment method behind it (rule 4.2) |
| Data and secrecy years | What it protects and for how long |
| Open to recording? | Yes for public networks and data that leaves your control |
| Key location and life | File, HSM, KMS. Creation and expiry dates |
| Library and version | The code that does the work |
| Who else must change | Clients, peers, vendors, a certificate authority |
| Target and wave | From the plan on page 11 |

State each finding as a specific attack on a specific asset, not as "uses RSA". Specific statements get action, and vague warnings get "we will fix it" (F p.41-42).

## Classification

| Found | Quantum status | Extra finding |
|---|---|---|
| RSA at any size (encryption, key transport, signature) | Broken (Shor) | Below 2,048 bits: broken today. Fix now (A p.264, F p.220-222) |
| RSA PKCS#1 v1.5 padding, raw RSA or home-made padding | Broken (Shor) | Classical weakness too (W p.150-153, F p.237-238) |
| DH, DHE, any finite-field group | Broken (Shor) | Custom groups or groups below 2,048 bits: fix now (A p.319-320) |
| ECDH, ECDHE, X25519, X448, ECIES | Broken (Shor) | None if the curve is a standard one |
| ECDSA, Ed25519, Ed448, DSA | Broken (Shor) | None |
| TLS 1.2 suite with RSA key exchange (no "DHE" or "ECDHE" in the name) | Broken (Shor) | No forward secrecy: every recorded session falls to one key (R p.90-92) |
| AES-128, 128-bit MAC keys | Check size | Acceptable. Use 256-bit for data with 10 or more secrecy years (page 5) |
| AES-256, ChaCha20, SHA-256 and longer, HMAC, HKDF | No change | None |
| 3DES, SHA-1, MD5, RC4 | Retired | Classical defect. Remove |
| ML-KEM, ML-DSA, SLH-DSA, LMS, XMSS | Post-quantum | Check that it is the final standard, not a round-3 version (rule 6.4) |
| "Kyber", "Dilithium", "SPHINCS+", "SIKE", "Rainbow", "NewHope", "NTRU" | Suspect | Pre-standard, or broken (page 8) |

All curve names mean the same thing for this table: secp256r1, prime256v1 and P-256 are one curve. Also expect secp384r1, secp521r1, secp256k1, brainpool names, X25519, Ed25519, X448 and Ed448 (A p.340-343).

## How to search

**Key and certificate files.** Search the repository, images and configuration for these markers (A p.95-96):

```
BEGIN RSA PRIVATE KEY      BEGIN EC PRIVATE KEY      BEGIN PRIVATE KEY
BEGIN CERTIFICATE          BEGIN OPENSSH PRIVATE KEY
ssh-rsa                    ecdsa-sha2-               ssh-ed25519
```

A private key in a repository or an image is its own finding, at severity CRITICAL (A p.95-96).

**Algorithm names in code and configuration.** Search for: RSA, OAEP, PKCS1, PSS, ECDH, ECDSA, Ed25519, X25519, secp, prime256, P-256, P-384, DiffieHellman, dhparam, RS256, RS384, RS512, ES256, ES384, PS256, EdDSA, and the key-generation calls of your language's cryptography library. Parse TLS 1.2 suite names: the name states the key exchange, the authentication, the cipher and the hash, for example TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 (R p.104-106). In TLS 1.3 the suite name does not state the key exchange or the signature: look at the group list and the certificate instead (R p.71-72).

**Weak randomness near keys.** Search for non-cryptographic random calls near key, nonce or token generation: rand, random, Math.random, mt_rand, and seeds made from the time (A p.74-77, F p.169-172).

**A certificate.** Read the two algorithms separately, for every certificate in the chain (A p.349-352):

```
openssl x509 -in cert.pem -text -noout
```

Record "Public Key Algorithm" with its size, and "Signature Algorithm".

**A live TLS endpoint.** (R p.470-472, 477-481)

```
openssl s_client -connect host:443 -showcerts
```

Record the protocol, the cipher, the key-exchange group, the peer signature type, the full chain as served, and the number of handshake bytes read. Older OpenSSL prints the group on a "Server Temp Key" line. OpenSSL 3 prints a "Negotiated TLS1.3 group" line (WEB).

Probe for key exchange without forward secrecy. A handshake failure is the good result (R p.477-479):

```
openssl s_client -connect host:443 -no_tls1_3 -cipher kRSA
```

Test one group at a time. No "Server Temp Key" line means the group is not supported (R p.480-481):

```
echo | openssl s_client -connect host:443 -curves X25519 2>/dev/null | grep "Server Temp Key"
```

Page 14 gives the same test for a hybrid group.

**A quick floor.** OpenSSL security levels set a minimum classical strength: level 2 is 112 bits and level 3 is 128 bits, and level 3 rejects RSA-2048 (R p.443-444). Raising the level in a test environment shows which peers still depend on weak keys. It is a classical floor only. It says nothing about quantum safety.

## Things that hide

- **Several PKIs.** Expect more than one: public web certificates, internal mutual TLS, code signing, device identity. Each migrates on its own timeline (F p.308, 315-317).
- **Mutual TLS.** A client certificate chain is a second signature migration with its own issuing tools (A p.361-362).
- **Session tickets.** In TLS 1.2 a ticket key that is reused for a long time can decrypt past sessions, like RSA key exchange. Record its size and how often it changes (R p.112, 407-408).
- **Inspection proxies.** A proxy that ends TLS makes its own onward connection. The connection is as quantum-safe as the weaker of the two legs (R p.47, 261).
- **Keys shared between services or purposes.** A key used in two systems, or for both signing and encryption, is a finding (F p.233, 320).
- **Keys made in an image.** A key generated in a base image, a container build or a snapshot is shared by every copy (A p.75-76, F p.173, 189-190).
- **Logs, crash dumps and debug endpoints** that can hold key material (F p.159-160).
- **Pinned keys in clients you have shipped.** They break when the server key changes (R p.382-383, 388, 390). Page 16.

## Rules

RULE 12.1 (CRITICAL): The inventory is complete only when every row has an owner and the "who else must change" field is filled. WHY: one remaining classical path defeats the migrated ones (F p.37-39). APPLY: an empty field means the row is not understood yet.

RULE 12.2 (HIGH): Record the certificate key algorithm and the certificate signature algorithm as two items, for every certificate in every chain. WHY: they change at different times and by different parties: your key is yours, the signature is the authority's (A p.349-352, R p.121-123). APPLY: a chain of three certificates gives up to six items.

RULE 12.3 (HIGH): Read real parameters from keys, certificates and live handshakes. Do not fill the inventory from documentation, comments or configuration intent. WHY: an application with no setting for a value uses the library default, without a message (R p.444-446). Configuration also drifts through upgrades and mistakes (R p.416-417). APPLY: for each endpoint, attach the command output.

RULE 12.4 (HIGH): Include every vendor and every device that ends TLS for you as a row. WHY: organisations depend on third-party products for cryptography, and the G7 roadmap names vendor dependency as a main planning risk (G7 p.2). APPLY: page 19 gives the questions to ask.

RULE 12.5 (MEDIUM): Run the inventory again on a schedule, at least once a year and after each large upgrade. WHY: systems keep changing after the security design (F p.49-50). APPLY: keep the search commands in a script, so the result can be compared with the last run.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. G7 = G7 Cyber Expert Group roadmap. WEB = web-checked, see page 21.
