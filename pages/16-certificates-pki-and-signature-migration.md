# 16. Certificates, PKI and Signature Migration

> Load this page when: you plan the move of certificates, a private certificate authority, trust stores or pinned keys to post-quantum signatures, or you must explain why this part is slower than key exchange.
> Kind: procedure. Last checked 2026-12-03. The status of public certificate authorities and browser rules carries the WEB mark and changes fast: recheck before you act.

## Quick reference

| Layer | Who controls the change | State in late 2026 | What you can do now |
|---|---|---|---|
| Handshake key exchange | You | Ready | Page 14 |
| Leaf certificate key, private PKI | You | Possible where your clients and tools support ML-DSA | Pilot it |
| Leaf certificate key, public web | Certificate authorities and browser rules | Not yet permitted (WEB) | Prepare: automation, chain, pins |
| Intermediate and root keys, public web | Authorities and root programmes | No post-quantum root in the major stores was reported as of mid-2026 (WEB) | Track |
| Client pins and bundled trust stores | You, through client releases | Depends on your release cycle | Find them now |

## Why this part is slow

A certificate binds a public key to a name with the signature of an authority. The client walks a chain from the leaf to a root that is built into its trust store (A p.349-352). Every certificate in the chain has two algorithm fields: the subject's public key, and the issuer's signature (R p.121-123). A full post-quantum handshake therefore needs the change in many places at once, and several are not yours.

- **A new root takes many years to reach clients.** Old, widely installed roots are close to irreplaceable, and many trust stores are never updated. A new authority starts by having an established root sign its root (R p.126-128).
- **Each root programme decides for itself.** Apple, Microsoft, Mozilla and Chrome each run their own programme, and most applications use the store of the operating system (R p.128-129). Check client operating-system versions, not only browser versions.
- **Public authorities can issue only what the industry rules permit.** The rules allowed only RSA and ECDSA keys when the source was written (R p.121-123). As of late 2026 the rules still do not permit ML-DSA in publicly trusted web certificates, and the ballots are in draft (WEB).
- **Clients build chains differently,** and old validators reject what they do not understand (R p.123-128).
- **Size.** Page 15 shows that a plain ML-DSA chain passes the limits of one network flight. Browser vendors are working on a different certificate design to address this (WEB: Merkle Tree Certificates).

The good news is in page 4: signatures cannot be attacked from recordings. A classical certificate on a hybrid key exchange is an acceptable state for a period. The deadline for it is the signature date on page 10.

## Prepare now

These steps need no post-quantum certificate. They decide how fast you can move when one is available.

**Automate issuance and renewal.** Certificate life has fallen from five years to 398 days (R p.130-132), and the schedule continues down to 47 days by 2029 (WEB). Short life forces automation, and it lets the whole ecosystem change without a long tail (R p.130-132). With automation, the key type is a configuration value and a leaf migration is one renewal cycle (R p.145-146, 403). The engineering literature says the same about revocation: short-lived certificates that are re-issued automatically are the mechanism that works (F p.321-324).

**Generate a new key at every renewal.** This is standard practice (R p.399-400), and it proves the rotation path.

**Fix the chain.** Serve leaf plus one intermediate, in order, without the root (R p.402, 356-357).

**Find every pin.** A pin restricts a client to a specific key or certificate, usually by a hash of the public key. The source's verdict is that for most, the disadvantages are greater than the advantages, and browsers removed their pinning feature (R p.382-383, 388, 390). A pin to an RSA or ECDSA key breaks at the moment the server presents a different key. A pinned client may need a new release first. Search mobile apps, SDKs, CLIs and service clients. If a pin must stay, it needs at least two pinned keys, a primary and a backup, and a rotation plan before any key change (WS p.12).

**Know your authorities.** Any trusted authority can issue for any name unless a DNS record limits it (R p.147, 402-403). If the migration moves you to a different authority, change that record first, or issuance fails.

**Trim trust stores you control.** A typical store trusts well over a hundred roots (F p.353). Every classical root that a client still trusts is a path around your new chain.

## Serving two algorithms from one endpoint

A TLS 1.3 server uses one certificate for a connection (R p.60). It chooses that certificate from what the client says it accepts in the signature_algorithms extension (R p.54, 61).

The existing pattern is dual certificates: an RSA and an ECDSA certificate on the same site, with the server picking by client. The source recommends it and says the only cost is more maintenance (R p.398-399). The same mechanism serves a classical certificate to old clients and a post-quantum certificate to new ones. Take the server directives from current server documentation: the source does not give them (R p.398-399, 481).

Two rules for this bridge:

- A client that does not list the new signature scheme must get the classical certificate.
- The classical certificate keeps the endpoint open to a future forgery for clients that accept it. The bridge needs an end date (rule 13.9).

For authorities, the source suggests certificates from two issuers with overlapping lives, so that a backup is ready (R p.401). Use the same idea during the change: keep a valid classical chain ready, so the way back is a configuration switch.

## Rolling a root or a private CA

For a PKI you run, the mechanics are known (F p.328-329):

1. Create the new root key. Root keys stay offline, and only intermediates issue in automated flows (R p.126-128, F p.325).
2. Sign the new root with the old root key as well as with itself, so that clients who trust the old root can accept the new one.
3. Distribute the new root for some months before first use. Lives of the old and new root overlap.
4. Issue new intermediates under the new root. Carry over every restriction on them: name limits, key usage, path length (F p.317-318, 327-328).
5. Move leaf issuance at renewal.
6. Stop issuing from the old root on a set date. Let its certificates expire.

One limit applies to step 2. A post-quantum root that is vouched for only by a classical signature is only as strong as that signature. Also deliver the new root through a trusted update channel.

A root key is the natural place for the most conservative algorithm. Its public key sits in the trust store and is not sent in the handshake, and it signs rarely. SLH-DSA or a category 5 set fits (page 7, page 9).

Expect the classical algorithms to leave public PKI the way distrusted authorities did: no new issuance after a date, with existing certificates left to expire (R p.148). Build your plan around issuance cut-off dates.

## Revocation is not a migration tool

Revocation does not work reliably: lists are large and slow, online checks fail open, and browsers use their own push lists for important cases (R p.132-133, 149). Do not plan to "revoke the classical certificates" as a control. Use short lives and expiry. Treat a classical key as live until its certificate has expired.

## Other facts to plan for

- **Certificate transparency** adds signed proofs to public certificates (R p.133-138). Use the public logs to see which key types your authorities really issue for your names.
- **Validation code is fragile.** One missing check in one library once let any certificate sign for any site (F p.310). Certificate validation has been called the most dangerous code there is (W p.219-222). Validation of new certificate formats is new code: test the negative cases.
- **A strict transport policy turns a certificate error into a hard failure** that browsers remember (R p.370-371, 376-377, 411-412). With such a policy, a chain that a client cannot validate is an outage with no way for the user to continue. Stage a certificate algorithm change on a test host name first.
- **Users click through warnings.** Studies show that more than 50 percent of even the most alarming certificate warnings are clicked through (TW p.88). A migration must not depend on a user's decision at a warning page. Design it so that no client sees an error.

## Rules

RULE 16.1 (HIGH): Automate certificate issuance and renewal for every certificate before you plan its algorithm change, and make the key type a configuration value. WHY: with automation a leaf migration is one renewal cycle, and public certificate life is falling to 47 days (R p.130-132, 145-146, and WEB for the schedule). APPLY: a certificate that a person renews by hand is a HIGH finding.

RULE 16.2 (CRITICAL): Before any change to a server key type or to a chain, find every client that pins a key or a certificate, and ship the new pin first. WHY: a pinned client fails at the moment the server presents a key it does not expect, and a lost pin is far more serious than a lost server key (R p.382-383, 388, 390). APPLY: search the code of every client you have shipped, including old versions still in use.

RULE 16.3 (HIGH): Serve a post-quantum certificate only to clients that list its signature scheme, and keep a classical certificate for the others during the transition. WHY: a TLS 1.3 server presents one certificate, chosen from the client's stated list (R p.54, 60-61). APPLY: test with one client of each kind and read which certificate each received.

RULE 16.4 (HIGH): Roll a trust anchor with overlap: the new root is signed by the old one and by itself, is distributed before first use, and the old root has a set date for last issuance. WHY: this is the tested procedure for root change, and new roots take years to reach every client (F p.328-329, R p.126-128). APPLY: start root planning in the first quarter of the programme (rule 11.4).

RULE 16.5 (MEDIUM): Do not use revocation as the way to retire classical certificates. Use life and expiry. WHY: revocation checks fail open and are not dependable (R p.132-133, 149, F p.321-324). APPLY: the last classical certificate you issue sets the date on which the classical path ends.

RULE 16.6 (HIGH): Test every new chain against each client stack you serve before rollout: the major browsers, the operating-system stores, and the libraries your service clients use. WHY: clients build chains differently, and a chain that validates in one can fail in another (R p.128). APPLY: include a negative test: wrong flag, unknown algorithm, one bad signature.

RULE 16.7 (MEDIUM): When you issue new intermediates, copy every constraint of the ones they replace. WHY: an intermediate with no restrictions is a master key (F p.317-318, 327-328). APPLY: compare the old and new certificate extensions field by field.

RULE 16.8 (MEDIUM): Recheck the state of public post-quantum certificates at each review of this book, and do not promise a date for public post-quantum leaf certificates that you do not control. WHY: issuance depends on industry rules and root programmes (R p.121-123, 128-129, WEB for the 2026 state). APPLY: ask your certificate authority for its written timeline (page 19).

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. TW = Zalewski, *The Tangled Web*. WS = *Web Application Security for AI Agents*. WEB = web-checked, see page 21.
