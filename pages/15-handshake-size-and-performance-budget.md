# 15. Handshake Size and Performance Budget

> Load this page when: you must predict or diagnose the latency cost of post-quantum key exchange or post-quantum certificates, or decide which parameter set fits a size limit.
> Kind: procedure with reference numbers. Last checked 2026-12-03. Classical numbers come from R. Post-quantum sizes come from the standards (page 9). The totals are arithmetic.

## Quick reference: the limits

| Limit | Value | What happens when you pass it | Source |
|---|---|---|---|
| Data in one packet | About 1,350 bytes with a 1,500-byte MTU | The message is split over packets | R p.360-362, 364-365 |
| TCP initial window | 10 segments, about 15 KB, on stacks since 2013. Older stacks: 2 to 4 segments | The sender waits one round trip before it sends the rest | R p.345, 350, 364 |
| QUIC before the client address is validated | 3 times the bytes received. A client sends at least 1,200 bytes, so about 3,600 bytes | One more round trip | R p.350 |
| TLS record | 16,384 bytes | The message spans records | R p.51, 360-362 |
| TLS 1.3 handshake signature field | Up to 65,535 bytes | Hard limit of the format | R p.58-61 |

The cost of post-quantum cryptography in TLS is bytes and round trips. It is not processor time.

## Why latency, not CPU

One round trip is the unit. TCP needs one round trip, and a full TLS 1.3 handshake adds one. A first HTTP response therefore needs three round trips with TCP and TLS 1.3, and two with QUIC. With a 30 ms round trip, a TLS 1.3 request takes about 90 ms (R p.342-343, 350-352).

Measurements published by large sites put TLS at under 1 percent of processor load, and found that added latency costs revenue and traffic. The conclusion in the source is that handshake latency is the main cost of TLS (R p.341, 414).

Lattice algorithms use only small-number arithmetic and are fast (B p.152, 155). So measure the migration in round trips at distant clients.

## What the key exchange adds

| Message | Classical (X25519) | Hybrid (X25519MLKEM768) | Added |
|---|---|---|---|
| Client key share | 32 | 1,216 | 1,184 |
| Server key share | 32 | 1,120 | 1,088 |

Sizes from page 9. Two effects follow:

- The ClientHello passes one packet. It is sent as two. This is normal and costs no round trip, but it is the case that breaks some network devices (page 14, step 7).
- The server's first flight grows by about 1.1 KB. For a normal chain this stays far inside the TCP initial window.

A wrong guess of group costs a full round trip through HelloRetryRequest (page 14). That is the only large latency risk of the key-exchange change, and configuration avoids it.

## What post-quantum signatures add

A server's first flight carries the certificate chain and one handshake signature. Each certificate holds a public key and the issuer's signature. Certificates logged for transparency also carry signed proofs, two or more (R p.125, 133-138).

Per item, from page 9:

| Item | ECDSA P-256 | ML-DSA-44 | ML-DSA-65 |
|---|---|---|---|
| One signature | 64 | 2,420 | 3,309 |
| One public key | About 65 | 1,312 | 1,952 |

A worked budget for a chain of leaf plus one intermediate, all ML-DSA-44, with two transparency proofs signed with ML-DSA-44:

| Part | Count | Bytes |
|---|---|---|
| Leaf public key | 1 | 1,312 |
| Signature on the leaf | 1 | 2,420 |
| Intermediate public key | 1 | 1,312 |
| Signature on the intermediate | 1 | 2,420 |
| Transparency proofs | 2 | 4,840 |
| Handshake signature | 1 | 2,420 |
| Server hybrid key share | 1 | 1,120 |
| Total of these parts | | 15,844 |

Names, extensions and framing add more. The total is already over the 15 KB TCP initial window, and more than four times the QUIC limit. The same chain with ECDSA is about 3 KB: one source measured 3,624 bytes read for an RSA-2048 TLS 1.2 handshake (R p.470-472) and says a well-tuned QUIC server flight is about 3,000 bytes (R p.350).

This arithmetic is why the certificate side of the migration is slower than the key-exchange side, and why the industry is working on new certificate designs (page 16). As of late 2026, transparency logs still sign with P-256, so a real chain today would mix algorithms (WEB).

## How to recover bytes

Do these before any post-quantum certificate arrives. They also help today.

- **Send two certificates, not three.** Leaf plus one intermediate is the best case. Never send the root. Each extra certificate adds 1 to 2 KB today (R p.356-357).
- **Shorten the certificate.** Hundreds of names on one certificate make it large (R p.356-357).
- **Use resumption.** A resumed session skips the certificate and the handshake signature (R p.62-63). Reported resumption rates are 40 to 50 percent (R p.359, 414). With post-quantum signatures, resumption saves bytes as well as processor time.
- **Use certificate compression where the stack has it.** It shrinks names and extensions. It does not shrink keys and signatures, which are random bytes (R p.357).
- **Check the initial window on your servers and load balancers.** An old or lowered setting makes every large flight slow (R p.345, 364).
- **For QUIC,** plan on address validation tokens and resumption, because the 3,600-byte limit is the first wall you meet (R p.350).

## Choosing a parameter set under a size limit

| Situation | Choice | Reason |
|---|---|---|
| Key exchange, general | ML-KEM-768 hybrid | The default (page 5). Its size effect is small |
| Leaf certificates and handshake signatures | ML-DSA-44 where policy allows category 2 | 2,420-byte signatures against 3,309 |
| Root and intermediate keys | A higher set, or SLH-DSA for a root | Signed rarely. A root's public key is not sent in the handshake |
| Tokens in HTTP headers | See page 17 | Header limits decide |
| A size limit you cannot move | Keep the classical algorithm for now and record a date | Signatures are not exposed to recording (page 4) |

## How to measure

1. Record "handshake bytes read" from `openssl s_client` before and after a change (R p.470-472).
2. Measure handshake time at the 50th and 95th percentile from clients that are far away, not from the server's own network (R p.341, 414 for why latency is the measure).
3. Run the library's speed test for signing and verification on your own hardware, and compare with your classical baseline (R p.354-356 gives classical numbers and the method).
4. Turn on browser error reporting, so that handshake failures from real clients reach you. Server logs never record a handshake that a network device dropped (R p.416-417).

## Rules

RULE 15.1 (HIGH): Before a change that enlarges the handshake, add up the server's first flight and compare it with two numbers: 15 KB for TCP and 3,600 bytes for QUIC. WHY: a flight that passes the limit waits one full round trip (R p.345, 350). APPLY: use the worked budget on this page with your real chain.

RULE 15.2 (HIGH): Set the acceptance test for a post-quantum change on handshake latency at the 50th and 95th percentile from distant clients, with a stated limit, not on server processor load. WHY: latency is the main cost of TLS, and the processor cost of the new algorithms is small (R p.341, 414). APPLY: decide the limit before the rollout.

RULE 15.3 (MEDIUM): Reduce the served chain to leaf plus one intermediate, with no root and no unused certificates, before you add larger signatures. WHY: each certificate in the chain will carry a public key and a signature of 1.3 to 3.3 KB each (R p.356-357, page 9). APPLY: check the chain as served with `openssl s_client -showcerts`, from outside.

RULE 15.4 (MEDIUM): Measure the session resumption rate and tune it before a post-quantum certificate rollout. WHY: a resumed session skips the certificate chain and the handshake signature (R p.62-63, 359). APPLY: aim for the reported 40 to 50 percent or better.

RULE 15.5 (MEDIUM): Do not choose a smaller parameter set to pass a size limit without a recorded decision that names the limit and the category given up. WHY: lattice security estimates come from the best known attacks, and the margin is the protection against a better one (B p.160-161, 181-183). APPLY: first try to recover bytes with the list on this page.

Keys: B = Bernstein and others, *Post-Quantum Cryptography*. R = Ristic, *Bulletproof TLS and PKI*. WEB = web-checked, see page 21.
