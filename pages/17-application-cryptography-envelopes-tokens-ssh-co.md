# 17. Application Cryptography: Envelopes, Tokens, SSH, Code Signing, Stored Data

> Load this page when: the cryptography you must migrate is in application code and not in TLS: encryption to a public key, signed tokens, SSH, signed releases, or data already stored.
> Kind: procedure. Last checked 2026-12-03. Standards status carries the WEB mark.

## Quick reference

| Feature | Today | Exposed to recording? | Target | Urgency |
|---|---|---|---|---|
| Encrypt to a public key (sealed box, envelope encryption, encrypted backup) | RSA-OAEP, RSA PKCS#1 v1.5, ECIES | Yes, if the ciphertext leaves your control | Hybrid or ML-KEM based scheme plus the same symmetric cipher | First wave |
| Wrapped data keys in storage | RSA or ECDH key wrap | Yes, if stored copies can leak | Re-wrap under a post-quantum or symmetric key | First wave for long-lived data |
| SSH key exchange | ECDH | Yes | Hybrid ML-KEM key exchange | First wave |
| SSH host and user keys | RSA, ECDSA, Ed25519 | No | Wait for post-quantum signatures in your SSH software | Track |
| Token signing (JWT and similar) | RS256, ES256, EdDSA | No | ML-DSA when your libraries and all verifiers support it | Second wave. Short-lived tokens are low risk |
| Code, package and firmware signing | RSA, ECDSA | No, but verifier keys live long | ML-DSA, SLH-DSA, or LMS or XMSS in hardware | Plan first, change when tools allow |

## Encryption to a public key

Elliptic curves and RSA cannot encrypt long messages directly. Real systems all use one pattern: establish a short symmetric key with the public-key step, then encrypt the data with a symmetric cipher (W p.142-145, A p.339-340).

- **RSA:** encrypt a random key with RSA, derive the data key from it (F p.238-240).
- **ECIES:** make a one-time key pair, run ECDH with the recipient's public key, derive the data key, send the one-time public key with the ciphertext (W p.155-156, A p.339-340).

Both are KEM-shaped already. The migration replaces only the key-establishment half and keeps the symmetric cipher (page 3). RSA key transport maps directly to ML-KEM encapsulation. ECIES-style code has the same seam (W p.141-142, 155-156).

These features are fully exposed to recording when the ciphertext is stored or sent somewhere an attacker can copy it. A backup encrypted to an RSA key today is readable by whoever holds a copy when a quantum computer exists.

How to change it:

1. Use a published scheme that defines the hybrid of a classical and an ML-KEM key establishment, from a maintained library. Do not join the two yourself (rule 13.2).
2. Keep the key-derivation step, with a context label that names the algorithm combination (W p.156, 194-195).
3. Add a version and algorithm identifier to the stored ciphertext format, inside the authenticated data (rule 13.6).
4. ECIES variants differ between standards and rarely interoperate (W p.155-156). Expect the same of early post-quantum variants: both sides must use the same scheme and version.

While you are in this code, flag RSA PKCS#1 v1.5 encryption. It is a classical weakness with a long attack history, apart from the quantum risk (W p.150-153).

## Data that is already stored

Replacing a key does not protect what the old key already encrypted (F p.330-331). Three cases:

1. **Recorded network traffic.** Nothing can be done. This is the reason for the order on page 11.
2. **Stored data under a symmetric key that an RSA or ECDH key wraps.** The data encryption is sound. The wrapped key is the weak point. Re-wrap the data key under the new scheme, then destroy the old wrapped copies wherever you control them. If old wrapped copies may exist outside your control, rotate the data key and re-encrypt the data.
3. **Old backups and archives.** Each one is a frozen copy of case 2. List them with their retention dates. Decide for each: re-encrypt, shorten the retention, or accept and record the risk.

The clean way to make data unreadable is to destroy its key, since no storage medium offers a guaranteed wipe (F p.343-345). Retire a classical private key only after everything that still needs it has been re-wrapped or re-encrypted (rule 18.4).

## Token signing

A signed token is checked at the moment of use, so it is not exposed to recording (page 4). The risk begins when an attacker with a quantum computer can forge a token for a key that verifiers still accept. A token with a life of minutes or hours, under a signing key that rotates, is among the last items to move.

What decides the timing is size and reach:

- An ML-DSA-44 signature is 2,420 bytes, and base64 encoding makes it about 3.2 KB in a token (arithmetic from page 9). An ES256 signature is 64 bytes. Tokens travel in HTTP headers and cookies, which have size limits. Measure against your proxies, gateways and browsers before you choose.
- Every verifier must support the new algorithm before the issuer switches. That includes third parties that verify your tokens.

Status: the use of ML-DSA in JSON and CBOR signing is standardised in RFC 9964, with the algorithm names ML-DSA-44, ML-DSA-65 and ML-DSA-87 and a new key type named AKP. Composite classical-plus-post-quantum signatures for JSON are still a draft (WEB).

Three rules of token handling that the migration makes more important:

- The verifier fixes the accepted algorithm in its own configuration. It never takes the algorithm from the token's header. During a migration two algorithms are valid at once, which is exactly the condition that algorithm-confusion attacks need. The rule is stated in a web security reference: never trust the algorithm header of a token, and enforce the expected algorithm in server configuration (WS p.5). The five cryptography books do not cover it (W has only the related key-substitution attack, p.178-179).
- The key identifier in the token selects a key. The verifier's key set states which algorithm that key is for.
- Publish the new verification key in the key set before the first token is signed with it, and keep the old key published until the last token signed with it has expired. This is the distribute-before-use and passive-use pattern of any key (F p.329-330).

## SSH

SSH has the same two parts as TLS: a key exchange, and signatures by host and user keys.

- **Key exchange.** OpenSSH added the hybrid method mlkem768x25519-sha256 in version 9.9 and made it the default in version 10.0 (April 2025). Version 10.1 warns when a connection uses a key exchange that is not post-quantum (WEB). The migration is an upgrade of client and server, followed by a check that no configuration pins an older key-exchange list.
- **Signatures.** As of the last check, OpenSSH had not shipped post-quantum signature algorithms for host or user keys (WEB). These keys are not exposed to recording. Track the software, and keep host-key rotation working.

Search SSH client and server configuration for explicit algorithm lists. An explicit list written years ago can exclude the new default without any message.

## Code, package and firmware signing

Signing of releases is "sign once, verify many times" (A p.335, 338-339). Three properties set the plan:

- **The verifier's key lives long.** If the device or the installer that checks the signature cannot be updated, the algorithm is fixed for the life of the product. Devices that will be in use when a quantum computer exists need quantum-resistant verification from the start (IR section 3.1.1).
- **Signing is rare and can be slow.** Large signatures and slow signing are acceptable here. This is where SLH-DSA fits, and where stateful LMS or XMSS in a hardware module fit (IR section 2.1.1, page 7).
- **The signing key is a high-value target.** Keep it in hardware (page 18).

For software you update often, the practical path is: keep the classical signature, add a post-quantum signature beside it when your signing tools and the verifiers support one, require both (rule 13.3), and later drop the classical one. The update channel itself must carry the new verification key to clients before it is needed.

## Custom and fixed protocols

Some protocols have no negotiation: the designer fixed the algorithms. They are simple and hard to upgrade (W p.226-229). Such a protocol needs an explicit version field and a planned second version to carry a KEM. A design written in Diffie-Hellman terms cannot take a KEM as a one-for-one substitute, because the message flow changes (page 3). This is a protocol change and needs expert review (rule 13.8). Never add a KEM to a home-made handshake by hand: one reviewed custom protocol failed because the server's signature did not cover the one-time key (W p.218).

## Size limits to check in application code

Before any application-level change, check each place that stores or carries a key, a ciphertext or a signature against page 9:

- Database columns and index key lengths.
- Fixed-size buffers and struct fields.
- HTTP header and cookie limits at every proxy.
- Message-queue and event size limits.
- URL length, where a signature is in a query string.
- QR codes and other printed or scanned forms.
- UDP payloads and other single-packet protocols.

One book lists the same places for hash-based signatures (W p.340). Support the largest parameter set you may ever use, not the first one (rule 9.2). The lesson in the engineering literature is that a system that can take a larger size in the field keeps running, and one that cannot is rebuilt after it has lost its security (F p.222, 235, 266).

## Rules

RULE 17.1 (CRITICAL): Treat every feature that encrypts to an RSA or elliptic-curve public key, where the ciphertext is stored for a year or more or leaves your control, as first-wave work. WHY: such ciphertext can be copied now and read later, and replacing the key later does not protect it (A p.391, F p.330-331). APPLY: move it to a hybrid or ML-KEM based scheme, then deal with the stored copies.

RULE 17.2 (HIGH): After you change a wrapping key to a post-quantum scheme, re-wrap or rotate every data key that the old key protected, and list every backup that still holds an old wrapped key. WHY: data encrypted under a compromised key stays compromised (F p.330-331). APPLY: the migration of a store is complete when no retained copy depends on the classical key.

RULE 17.3 (CRITICAL): A token verifier takes the accepted algorithm from its own configuration, tied to the key, and never from the token. WHY: during a migration more than one algorithm is valid, and a verifier that trusts the token's own claim can be steered to the weaker one (WS p.5). APPLY: test with a token whose header names a different algorithm than the key's. It must be rejected.

RULE 17.4 (MEDIUM): Before you switch token signing, measure the full token against the header and cookie limits of every hop, with a signature of 2,420 bytes and of 3,309 bytes. WHY: a post-quantum signature is 38 to 52 times the size of an elliptic-curve one (page 9). APPLY: if the token does not fit, shorten the claims, or keep the classical algorithm with a recorded date.

RULE 17.5 (HIGH): Upgrade SSH clients and servers to a version whose default key exchange is hybrid, and remove explicit key-exchange lists that exclude it. WHY: SSH key exchange is exposed to recording like any other (A p.391), and the hybrid is the default in current software (WEB). APPLY: read the negotiated key exchange from a verbose client connection.

RULE 17.6 (HIGH): For any product whose signature-verification key cannot be changed after shipping, and that will be in use after 2035, build post-quantum verification in before it ships. WHY: NIST names this case, and the algorithm is fixed for the product's life (IR section 3.1.1). APPLY: prefer a hash-based scheme for this root of trust (page 7).

RULE 17.7 (HIGH): Do not write parsing, encoding or arithmetic for post-quantum keys, ciphertexts or signatures in application code. Wrap all use behind one internal module with three operations: encrypt to a recipient, sign, verify. WHY: 83 percent of cryptographic bugs in one study were misuse of libraries by applications (W p.378-379). APPLY: callers of the module never see a KEM ciphertext, a nonce or a combiner.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. WS = *Web Application Security for AI Agents*. IR = NIST IR 8547. WEB = web-checked, see page 21.
