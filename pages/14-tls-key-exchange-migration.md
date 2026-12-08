# 14. TLS Key Exchange Migration

> Load this page when: you must add post-quantum key exchange to a web server, a load balancer, a CDN, a service-to-service link or a TLS client, or you must test what an endpoint negotiates.
> Kind: procedure. Last checked 2026-12-03. Software versions and directive names on this page carry the WEB mark: confirm them in the documentation of the version you run. For size and latency go to page 15. For certificates go to page 16.

## Quick reference

| Step | Action | Check |
|---|---|---|
| 1 | Make TLS 1.3 available on both ends | A forced TLS 1.3 handshake succeeds |
| 2 | Upgrade the TLS library to a version with ML-KEM hybrid groups | The library lists X25519MLKEM768 |
| 3 | Put the hybrid group first in the server's group list, with X25519 after it | The server picks the hybrid when a client offers both |
| 4 | Make clients you control send a hybrid key share, not only list the group | No extra round trip on the first handshake |
| 5 | Clear old session tickets. Check resumption mode and 0-RTT | Resumed sessions do a fresh key exchange |
| 6 | Test the path: middleboxes, proxies, old clients | Measured failure rate from real clients |
| 7 | Set and enforce the minimum for sensitive services | A classical-only handshake to those services fails |

No certificate change is needed for any step on this page.

## Where the key exchange sits in TLS

A TLS connection has a handshake, which is a key exchange that produces symmetric keys, and then record protection, which only uses those keys (W p.210-211). The post-quantum change touches the handshake only. The HTTP layer above does not change.

In TLS 1.3 the client speaks first. Its first message, the ClientHello, carries:

- **supported_groups:** the list of key-exchange groups the client can use.
- **key_share:** the actual public values for one or two of those groups, sent before the client knows what the server supports (R p.52-54).

The server picks one group, answers with its own key share in the ServerHello, and both sides derive keys. If none of the client's shares suits the server, the server sends a HelloRetryRequest, and the client starts again with a share for the group the server wants (R p.58-59). That costs one extra round trip (W p.213).

A hybrid group is one more entry in these two lists. The combined secret enters the key schedule at the one place where the key-exchange output is used. Nothing else in the key schedule changes, and every key depends on the whole handshake record (R p.66-69). So the application above the TLS library needs no change.

The certificate and the handshake signature are separate messages after the ServerHello (R p.58-61). Key exchange and authentication are independent, and that is why the key exchange can become hybrid with no change to the PKI (A p.355-357).

The cipher-suite name in TLS 1.3 does not mention the key exchange or the signature. Do not look for post-quantum settings in the suite list. The settings are the group list and the certificate (R p.71-72).

## Step 1: TLS 1.3 first

The standard hybrid groups are defined for TLS 1.3 only (WEB: RFC 10024). TLS 1.2 uses the same extension for curves, but its stacks do not carry the hybrid groups, so do not plan post-quantum key exchange for TLS 1.2 (R p.95, 108).

TLS 1.3 also removed RSA key exchange, so every TLS 1.3 connection has forward secrecy, and it removed the old weak options (R p.76, A p.359). Public sites should offer TLS 1.3 and TLS 1.2. Older versions are not needed for modern clients (R p.403-405). United States federal agencies must support TLS 1.3 by 2030-01-02 (page 10).

While you are here, bring TLS 1.2 to its clean classical state: only suites with ECDHE in the name, X25519 or P-256 for the curve, and no RSA key exchange (R p.403-405). Finite-field DH at 2,048 bits is the weakest group in TLS 1.3. Remove it if no client needs it (A p.358-359).

A forced fall to TLS 1.2 is also a fall to classical key exchange. TLS 1.3 has a built-in signal against version downgrade: a server that is made to negotiate an older version puts a fixed marker in the last 8 bytes of its random value, and a TLS 1.3 client must abort when it sees it (R p.57, 266). Keep this intact, and make TLS 1.3 the minimum wherever your clients allow.

## Step 2: the library

Most of a key-exchange migration is a dependency upgrade (R p.365 for the general point that an up-to-date stack is the remedy). Status as of late 2026, all WEB:

| Software | Status |
|---|---|
| OpenSSL 3.5 and later | ML-KEM and the hybrid groups are in the default provider. The default group list prefers hybrid groups, and the default key shares are X25519MLKEM768 and X25519 |
| OpenSSL 3.5 and 3.6, patch level | A flaw tracked as CVE-2026-2673 can make a TLS 1.3 server fail to pick its preferred group when the group configuration uses the DEFAULT keyword. Reported fixed in 3.5.6 and 3.6.2 |
| OpenSSL in FIPS mode | The hybrid group is reported as not available in the FIPS provider |
| Browsers, large CDNs | Hybrid key exchange is deployed |
| Other runtimes (Go, Java, Node.js, .NET, Rust TLS libraries) | Check the release notes of your exact version. This book did not verify them |

If you run behind a CDN or a managed load balancer, the edge may already negotiate hybrid with browsers. That covers only the leg from the client to the edge. Check the leg from the edge to your origin, and every internal service-to-service link, as separate rows in the inventory.

## Step 3: server configuration

OpenSSL treats groups as a setting of their own, separate from the TLS 1.2 cipher string and from the TLS 1.3 suite list (R p.444-446). An application that exposes no group setting inherits the library default (R p.444-446).

Three routes, from most direct to least:

1. **The server's own directive** for groups or curves. Take the directive name from the current documentation of your server (WEB: nginx uses `ssl_ecdh_curve`).
2. **The server's pass-through to OpenSSL.** Apache passes OpenSSL configuration commands with `SSLOpenSSLConfCmd` (R p.446-448). The value is a group list such as `Groups X25519MLKEM768:X25519` (WEB for the group syntax).
3. **The system OpenSSL configuration file.** OpenSSL reads the file named by OPENSSL_CONF, or openssl.cnf in the directory that `openssl version -d` prints. The system default section can set values for applications that have no setting of their own (R p.446-448). Add a line `Groups = X25519MLKEM768:X25519` there (WEB for the line).

Order matters. The server sees the client's whole offer and is best placed to choose, so server preference should be enforced (R p.405, 478). Put the hybrid group first and X25519 second.

## Step 4: clients you control

A client can list a group in supported_groups without sending a share for it. Then every first handshake with a hybrid-preferring server pays a HelloRetryRequest (R p.54). Configure service clients, SDKs and CLIs to send the hybrid share. Do not add a retry that removes the hybrid group after a failure (rule 13.4).

## Step 5: resumption and early data

TLS 1.3 resumes sessions with a pre-shared key that the server issued in a ticket, with a life of at most seven days. Two modes exist. In psk_dhe_ke the resumed session runs a fresh key exchange and keeps forward secrecy. In psk_ke it does not (R p.62-63, 73, 76).

- A resumed session inherits from the handshake that issued its ticket. After you enable the hybrid group, clear the ticket store or rotate the ticket keys, so that no session continues from a classical-only handshake.
- Require the psk_dhe_ke mode, so the resumed key exchange is hybrid too.
- Early data (0-RTT) is encrypted under a key that comes only from the pre-shared key, with no fresh key exchange, and it can be replayed. Keep it off for data with long secrecy needs (R p.72-75, W p.223).

In TLS 1.2, a long-lived ticket key decrypts past sessions. Rotate it on a schedule such as daily (R p.112, 407-408).

## Step 6: test what is negotiated

Run these from outside the system, with OpenSSL 3.5 or later on the test machine (WEB for the group names and the `-groups` option, which is the current name of the older `-curves` option in R p.480-481).

Prove support by offering only the hybrid group:

```
echo | openssl s_client -connect host:443 -tls1_3 -groups X25519MLKEM768
```

Prove server preference by offering the hybrid last. If the server still picks it, the server enforces its own order (the method is R p.480-481):

```
echo | openssl s_client -connect host:443 -tls1_3 -groups X25519:X25519MLKEM768
```

In the output, read the negotiated group, the protocol and the count of handshake bytes read. Record the byte count before and after the change (R p.470-472). Page 15 uses it.

Also run the classical probes from page 12 again, to confirm that the change did not re-enable anything old.

## Step 7: the path between client and server

New handshakes have failed on network devices before. This is the direct precedent:

- When ClientHello messages grew, a popular load balancer failed on messages between 256 and 511 bytes. The workaround became a standard extension whose only job is padding (R p.71, 260, 349).
- Many products handled split application data and broke on split handshake messages (R p.260).
- Servers refused handshakes that named a version they did not know. One measurement found over 10 percent of servers refusing a new version number (R p.55, 259).
- Firewalls, proxies and antivirus products drop traffic they do not recognise (R p.47, 55, 261).

A hybrid ClientHello carries a key share of 1,216 bytes (page 9). With a 1,500-byte packet, about 1,350 bytes are left for data (R p.360-362, 364-365). So the ClientHello no longer fits in one packet. Devices that assume it does will fail. Hybrid rollouts in 2023 and 2024 met such devices (WEB).

A proxy that inspects TLS ends the connection itself. Its onward connection decides the real protection. Treat each inspection device as an endpoint to migrate (R p.47, 261).

## Rules

RULE 14.1 (HIGH): Enable a hybrid ML-KEM group for key exchange on every TLS 1.3 endpoint that carries data with 10 or more secrecy years, as the first post-quantum change. Default group: X25519MLKEM768. WHY: it closes the recorded-traffic exposure and needs no certificate change (IR sections 1 and 4.1.2, A p.355-357). APPLY: steps 1 to 7 on this page.

RULE 14.2 (HIGH): Do not treat the CDN or the edge as the whole migration. Record and test the origin leg and every internal link separately. WHY: each TLS connection negotiates alone, and a proxy's onward connection decides the real protection (R p.47, 261). APPLY: run the step 6 commands against the origin and against internal service addresses.

RULE 14.3 (HIGH): After you enable a hybrid group, invalidate session tickets issued before the change, and require the resumption mode that runs a fresh key exchange. WHY: a resumed session skips the full handshake and builds on the old one (R p.62-63, 73). APPLY: rotate ticket keys or restart the ticket store as part of the change.

RULE 14.4 (MEDIUM): Keep 0-RTT early data off for any service that carries data with long secrecy needs. WHY: early data has no fresh key exchange and can be replayed (R p.72-75). APPLY: check the server and the CDN setting.

RULE 14.5 (HIGH): Verify the negotiated group from outside after every change and after every library upgrade. Do not trust the configuration file. WHY: a default can change, and a reported flaw made servers miss their preferred group under one configuration keyword (WEB: CVE-2026-2673). APPLY: keep the two step 6 commands in a script that runs in monitoring.

RULE 14.6 (HIGH): Test the hybrid ClientHello through every load balancer, WAF, inspection proxy and firewall on the path before you enable it for clients. WHY: larger and split handshake messages have broken network devices before, and those failures held back earlier TLS upgrades for years (R p.260, 349). APPLY: test from each client network that matters, not only from the server's own network.

RULE 14.7 (MEDIUM): Watch the rate of HelloRetryRequest before and after a change to group lists. WHY: a mismatch between what clients send and what the server prefers adds a round trip to every full handshake, and nobody sees it without a measurement (R p.58-59). APPLY: if the rate is high for clients you control, fix their key shares (step 4).

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. R = Ristic, *Bulletproof TLS and PKI*. IR = NIST IR 8547. WEB = web-checked, see page 21.
