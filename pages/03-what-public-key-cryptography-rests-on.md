# 3. What Public-Key Cryptography Rests On

> Load this page when: you must explain why RSA, Diffie-Hellman and elliptic curves are all at risk together, or you need the difference between a key exchange, a KEM and a signature.
> Kind: theory. Last checked 2026-12-03. The mathematics here does not go out of date.

## Quick reference

| Scheme | What it does | Hard problem it rests on | Typical sizes |
|---|---|---|---|
| RSA | Encrypts a short key, signs | Factoring N = p × q | 2,048 to 4,096-bit modulus. Signature is as long as the modulus |
| Diffie-Hellman (DH, DHE) | Key exchange | Discrete logarithm modulo a prime | 2,048-bit prime and up |
| ECDH, X25519 | Key exchange | Discrete logarithm on an elliptic curve | 32-byte public value for X25519 |
| ECDSA, EdDSA | Signs | Discrete logarithm on an elliptic curve | 64-byte signature, 32-byte public key for Ed25519 |
| AES, ChaCha20 | Encrypts data with a shared key | No number-theory problem. Trusted after long public attack | 128 or 256-bit key |
| SHA-2, SHA-3, HMAC, HKDF | Hash, authenticate, derive keys | Same as above | 256 to 512-bit output |

The first four rows fall to one quantum algorithm (page 4). The last two rows do not.

## Hard problems

A problem is "hard" when the best known method needs so many steps that it does not finish in any useful time. Steps are counted as a function of the input size. A method that grows like a fixed power of the size (polynomial time) is treated as practical. A method that grows faster than every power, for example 2^n trials to search all n-bit keys, is treated as impractical (A p.250-255).

Hardness belongs to the problem and its best algorithm, not to the hardware. All classical computer designs are equivalent in this sense. The one known exception is the quantum computer (A p.249-250).

Nobody has proved that factoring or the discrete logarithm are hard. The confidence comes from decades of failed public attacks (A p.265-266, B p.22-25). This matters for the new algorithms too: "quantum-safe" means that no efficient attack is known. It is not a proof.

A public key always publishes one instance of a hard problem. The scheme is as safe as that problem (A p.89-90).

## RSA and factoring

Take two large secret primes p and q and publish N = p × q with a public exponent e, usually 65,537. To encrypt a number x, compute x^e mod N. Anyone can do this. To reverse it you need a secret exponent d, and d is easy to compute only if you know p and q. So the person who can factor N holds the private key (A p.273-276, W p.146-150).

An RSA "key size" is the bit length of N. Raw RSA is never used directly, because it is deterministic and can be manipulated. Real systems add padding: OAEP for encryption and PSS for signatures. The older PKCS#1 v1.5 padding is still common and has a long history of attacks (W p.150-153, 168-172, A p.279-286).

In practice RSA encryption is used for one thing: to move a short random key to the other side. That key then encrypts the data with AES. With a 2,048-bit modulus and SHA-256, OAEP leaves at most 190 bytes for the payload (A p.279-286). Remember this pattern. It is the same shape as a KEM.

## Diffie-Hellman and the discrete logarithm

Work with the numbers 1 to p-1 for a prime p, and multiply modulo p. Pick a base g. A small example with p = 5: the powers of 2 are 2, 4, 3, 1, which covers every number in the set, so 2 is a generator (W p.120-124).

Computing g^x mod p is fast. Going back from g^x to x is the discrete logarithm problem. With g = 3 and p = 5, the number 2 has discrete logarithm 3, because 3^3 = 27 = 2 mod 5. This is trivial for p = 5 and believed infeasible when p has about 2,048 bits (W p.124-126).

The exchange: Alice picks a secret a and sends A = g^a. Bob picks a secret b and sends B = g^b. Alice computes B^a. Bob computes A^b. Both get g^(ab). A listener sees only A and B and cannot compute g^(ab) (W p.125-127, A p.300-304).

Two properties to remember:

1. The exchange is symmetric. Each side sends one public value, and neither must see the other's value first.
2. The exchange has no authentication. An attacker in the middle can run one exchange with each side and read everything. Real protocols sign the exchange with a long-term key (A p.310-315, W p.117-119).

## Elliptic curves

An elliptic curve is a set of points (x, y) that satisfy an equation such as y^2 = x^3 + ax + b, with coordinates taken modulo a prime. Two points can be "added" with a geometric rule, and the points then form a group. Adding a base point G to itself k times gives the point kG. Finding k from G and kG is the elliptic-curve discrete logarithm problem (W p.127-131, A p.322-333).

ECDH is Diffie-Hellman in this group. ECDSA and EdDSA are signatures in this group. The best classical attacks on curves are slower than those on plain DH, so a 256-bit curve gives the same 128-bit security as a 2,048 to 3,072-bit DH prime. This is why elliptic-curve keys are so small (W p.131-132, 134-137, A p.333-334).

Small does not mean different. An elliptic-curve scheme is a discrete-logarithm scheme in another group. A change from RSA to elliptic curves is not a post-quantum migration (A p.379-380).

## Signatures

A signature proves who made a message and that it was not changed. Anyone with the public key can check it. The two main uses are to authenticate a key exchange and to build a chain of trust, where an authority signs someone's public key in a certificate (W p.160-162).

Most modern signatures follow one template. The signer commits to a random value, a challenge is computed as a hash of the message and the commitment, and the signer answers with a value that mixes the random value, the challenge and the private key. The verifier checks one equation (W p.163-167). ECDSA and EdDSA follow this template, and so does ML-DSA on page 6.

The random value must never repeat and must not be predictable. With ECDSA, two signatures that use the same random value reveal the private key. This is how the signing key of the PlayStation 3 was recovered in 2010 (A p.343-344, W p.173).

## KEM versus key exchange

A key-encapsulation mechanism has three operations:

- KeyGen makes a public encapsulation key and a private decapsulation key.
- Encaps takes the public key and returns a ciphertext and a shared secret.
- Decaps takes the private key and the ciphertext and returns the same shared secret.

RSA key transport already has this shape: make a random secret, encrypt it to the other side's public key, send the ciphertext (W p.141-145, 154).

The contrast with Diffie-Hellman is the part that changes code. In DH both sides publish a value and both compute the secret. In a KEM only one side has a key pair. The other side must have that public key first, and it sends back a ciphertext. The flow becomes "request with a public key, response with a ciphertext" (W p.141-145, 344).

All post-quantum key establishment that NIST has standardised is KEM-shaped. Protocols that depend on the symmetry of DH, or that combine two long-term DH keys without a message, cannot swap in a KEM one for one (W p.226-229).

## Authentication and confidentiality are separate jobs

A secure connection uses three things: a fresh key exchange for each session, a long-term signature over that exchange, and a certificate chain that vouches for the signing key (W p.137, 161-162, A p.313-315).

When each session uses fresh key-exchange keys and then deletes them, theft of the long-term signing key later does not expose old sessions. This property is forward secrecy (A p.362-363, W p.213-214).

These jobs fail differently under a quantum attack, and page 4 explains why. That difference sets the order of the whole migration (page 11).

## Rules

RULE 3.1: Classify every public-key primitive by the hard problem it rests on. If the problem is factoring or a discrete logarithm in any group, mark the primitive "quantum-broken at every key size". WHY: one algorithm solves both problems for all sizes (A p.377-380, B p.8-10). APPLY: RSA, DH, DHE, DSA, ElGamal, ECDH, ECDHE, ECDSA, EdDSA, X25519, X448, ECIES and MQV all get this mark. Curve quality and key length do not change it.

RULE 3.2: Do not accept "move from RSA to elliptic curves" or "use a larger RSA or curve key" as a response to the quantum threat. WHY: the attack cost grows only as a small power of the key length, and RSA would need keys of about one terabyte to resist (W p.332, B p.9-10). APPLY: reject these items in a plan or a review and point to page 9 for the replacements.

RULE 3.3: Treat a KEM alone as unauthenticated, exactly like plain Diffie-Hellman. WHY: a KEM gives a shared secret and says nothing about who is on the other side (A p.310-313, F p.216-217). APPLY: for each key exchange you migrate, name the signature or certificate that authenticates it.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. B = Bernstein and others, *Post-Quantum Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*.
