# 19. Implementation Safety, Testing and Rollout

> Load this page when: you choose a library, write tests for a post-quantum change, plan a rollout, or question a vendor.
> Kind: procedure. Last checked 2026-12-03 against FIPS 203, FIPS 204 and SP 800-227.

## Quick reference: release gate

A post-quantum change is ready to release when every line is true.

| # | Check |
|---|---|
| 1 | The library states conformance to FIPS 203, 204 or 205 by name. No "Kyber", "Dilithium" or "SPHINCS+" code path is in use |
| 2 | Official known-answer tests for the algorithm pass in CI |
| 3 | Interoperability with a second, independent implementation is tested |
| 4 | Negative tests pass: a changed ciphertext, a changed signature, a wrong-length input, an unknown algorithm identifier, a removed second signature |
| 5 | Failure responses do not differ by cause in content or in time |
| 6 | The negotiated algorithm is read from outside, not from configuration |
| 7 | Handshake size and latency are measured against the limits on page 15 |
| 8 | The rollout is staged, has a measured failure rate, and has a switch to turn it off |
| 9 | Each classical fallback has an owner and a removal date |

## Choosing a library

**Do not implement the algorithms.** Even lifelong experts ship broken systems, and an implementation made to learn must not go to production (W p.382). Correct software does what is specified. Secure software must also never do what an attacker wants, and that cannot be shown by tests (F p.152). The standards themselves carry requirements that are easy to miss: checked inputs, destroyed intermediates, no floating-point arithmetic, exact sampling (F203 section 3.3, F204 section 3.6).

**Prefer the platform or a mainstream library.** The more abstract the interface, the safer: a managed key service, the standard library, or a library that hides nonces and forces verification (W p.378-379). Ask the community or an expert when no good library exists (W p.377-378).

**Require the final standard.** SP 800-227 says a KEM implementation must comply with the specific NIST standard for that KEM, for example FIPS 203 for ML-KEM (SP227 requirement RS1). Reject a library that offers only the round-3 schemes (rule 6.4).

**Prefer memory-safe code.** The engineering literature advises against languages that allow buffer overflows for cryptographic code (F p.163). Post-quantum keys, ciphertexts and signatures are larger and vary in length, which raises the risk in parsers and fixed buffers.

**Ask about side channels.** Timing, power and fault attacks leak keys. The design rule is that the sequence of operations may depend only on data the attacker already has (F p.164-165, 282-284). Lattice and code-based algorithms use heavy arithmetic that makes timing leaks more likely (A p.392). Ask the library for its constant-time claim, and check again after a compiler or platform change.

**Check for validation where rules require it.** If you must use validated cryptographic modules, confirm that the post-quantum algorithms are available in the validated mode of your library. As of late 2026 the hybrid TLS group is reported as not available in the OpenSSL FIPS provider (WEB).

## Tests

Passing tests proves that the code is correct for those inputs. It does not prove that the system is secure (F p.45, 152). Keep both ideas.

**Known-answer tests.** Good standards ship test vectors, and vague standards without them cause most real vulnerabilities (W p.374-375). Run the official vectors for FIPS 203, 204 and 205 in CI and at service start (F p.163-164). SP 800-227 notes that the validation programme performs random input-output tests on KEM implementations (SP227, notes to RS1 and RS2).

**Public test suites.** Run the available community test vectors against your library. One such suite has found subtle bugs in common algorithm implementations (W p.377-378).

**Second implementation.** Implementations differ from the text of a standard, and only interoperability testing finds it (F p.349-352). Test your client against a different server implementation, and the reverse.

**Negative tests.** These find the dangerous bugs:

- A changed KEM ciphertext must lead to a later protocol failure, with no distinct error (rule 6.2).
- A dual signature with one bad part must fail. A dual signature with one part removed must fail (rule 13.3).
- An unknown or mismatched algorithm identifier must be rejected. Fail closed, and keep such checks active in production builds (F p.162-163, 281).
- A token whose header names another algorithm must be rejected (rule 17.3).
- Inputs of wrong length must be rejected before any computation. FIPS 204 requires public-key and signature length checks (F204 section 3.6.2). FIPS 203 requires input checks before encapsulation and decapsulation (F203 sections 7.2 and 7.3).

**State machine.** A handshake that gains messages or retries needs its state machine checked again: accept only the message the state expects, and give an identical resend the identical reply (F p.253-256).

**Errors.** A failed check may be an attack. The safest response is no detail to the peer and a local log entry. Timing leaks too: one PIN check that stopped at the first wrong digit cut the search from 10,000 tries to 40 (F p.253-254). Make failure responses uniform in content and time. Do not create separate "post-quantum part failed" and "classical part failed" responses.

**Fuzzing.** New code paths need the same fuzzing and review as any TLS code. One famous bug leaked private keys from server memory with no flaw in the algorithms (A p.363-366).

## Rollout

The precedents on page 14 say that a new handshake will fail somewhere for reasons that are not yours. Plan for it.

1. **Stage it.** Enable the change for a small share of traffic or a test host name first. Raise the share in steps.
2. **Measure failures from real clients.** Server logs do not record a handshake that a network device dropped. Use browser-side error reporting (R p.416-417).
3. **Have a switch.** A configuration change must turn the feature off. Keep the previous working state ready (R p.401 gives the two-track idea for certificates).
4. **No silent client fallback.** The switch is yours and is logged. It is not an automatic retry in the client (rule 13.4).
5. **Split, do not weaken.** If some clients cannot handle the new handshake, serve them from a separate endpoint. Do not lower the main one. The source gives this advice for old clients and weak settings (R p.408-409).
6. **Accept a long tail, with a limit.** Changes that need server upgrades take many years to spread. A tail of 0.14 percent of servers once stopped browsers from relying on a fix (R p.265). One old client platform slowed a TLS feature for a decade (R p.112). Decide which classical-only tail you will tolerate and for how long. Do not wait for 100 percent.
7. **Monitor for drift.** Configuration changes through upgrades and mistakes. Run the outside checks from page 14 on a schedule (R p.416-417).
8. **Tolerate unknown values.** If you build a client or a server, ignore group and signature identifiers you do not know. Stacks that fail on unknown values are the ones that block the next change (R p.71, 266).

## Questions for a vendor

The G7 roadmap tells organisations to get detailed vendor roadmaps for cryptographic services (G7 p.2). CISA publishes a list of post-quantum questions for vendors (page 21). Ask at least these, and ask for answers in writing:

1. Which connections to your service negotiate post-quantum or hybrid key exchange today? Which algorithm and parameter set? Is it on by default?
2. Do you implement the final FIPS 203, 204 or 205, and from which library and version?
3. What is your date for post-quantum signatures in certificates, tokens and software signing?
4. Where you store our data: which keys wrap it, with which algorithm, and what is your plan for data already stored and for backups?
5. Do any of your devices or agents end our TLS connections? What do they negotiate on the onward leg?
6. Is your post-quantum mode available in your validated configuration, if we need one?
7. Which of your client software pins keys or certificates?
8. What is your date to remove classical-only modes?

Judge the answers with page 8 and page 20. "Quantum-safe" with no named algorithm, "AES-256, so quantum-safe" for a service that uses a classical key exchange, and a named algorithm outside the NIST standards are all red flags.

## Process

A security review states a specific attack on a specific asset, not a general worry (F p.41-42). Write the target behaviour as statements that can be tested before the code changes: algorithms, versions, fallbacks, failure behaviour (F p.149-150). Do not accept temporary low-quality code for the transition, because transition code stays (F p.165).

## Rules

RULE 19.1 (CRITICAL): Never write the arithmetic, the sampling, the encoding or a combiner for a post-quantum algorithm in production code. Select and configure a maintained implementation of the final standard. WHY: the standards carry requirements that tests do not show, and experts get this wrong (F203 section 3.3, W p.382, F p.152). APPLY: in review, any file that implements a primitive is a blocking finding.

RULE 19.2 (HIGH): Run the official known-answer tests for each post-quantum algorithm in CI, and a short known-answer test at service start. WHY: test vectors are how a correct implementation is told from an incorrect or pre-standard one (W p.374-375, F p.163-164). APPLY: the test must fail for a round-3 implementation.

RULE 19.3 (HIGH): Test interoperability against a second, independent implementation before release. WHY: implementations differ from standards, and only interoperability testing finds it (F p.349-352). APPLY: for TLS, test your server with at least two different client libraries.

RULE 19.4 (HIGH): Make every cryptographic failure give the same response and take the same time, whatever the cause, and log the detail locally only. WHY: error content and error timing have both leaked secrets, and the KEM standard hides rejection on purpose (F p.253-254, F203 section 6.3). APPLY: review each new error code and each new log line that a peer can see.

RULE 19.5 (HIGH): Roll out by percentage or by host name, with a measured client failure rate, a stated limit for that rate, and a logged switch to turn the change off. WHY: new and larger handshakes have been rejected by deployed servers and network devices before (R p.55, 259-260). APPLY: do not enable for all traffic in one step.

RULE 19.6 (MEDIUM): Serve clients that cannot handle the new handshake from a separate endpoint with its own removal date. Do not weaken the main endpoint for them. WHY: a setting lowered for one old client is lowered for everyone (R p.94, 408-409). APPLY: decide from measured client data.

RULE 19.7 (MEDIUM): Get written answers to the vendor questions on this page from every third party in the inventory, and record the dates they give. WHY: vendor dependency is a main planning risk, and smaller organisations depend on it most (G7 p.2). APPLY: no answer is itself a finding.

RULE 19.8 (MEDIUM): Keep the classical library patched during the whole hybrid period. WHY: a hybrid keeps every classical implementation risk, and elliptic-curve code has a large attack surface (A p.343). APPLY: the classical half is production code until the day it is removed.

Keys: W = Wong, *Real-World Cryptography*. A = Aumasson, *Serious Cryptography*. F = Ferguson, Schneier, Kohno, *Cryptography Engineering*. R = Ristic, *Bulletproof TLS and PKI*. F203, F204 = FIPS 203 and 204. SP227 = NIST SP 800-227. G7 = G7 Cyber Expert Group roadmap. WEB = web-checked, see page 21.
