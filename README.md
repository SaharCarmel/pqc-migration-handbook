# Post-Quantum Cryptography: Theory and Migration Handbook

A handbook for the move from RSA, Diffie-Hellman and elliptic-curve cryptography to the NIST post-quantum standards (ML-KEM, ML-DSA, SLH-DSA). It has 21 pages. Each page is one Markdown file.

2026 edition, version 1.0, built 2026-12-03. Next review: 2027-03-01.

**New here? Read [Start Here: How to Move a Startup to Post-Quantum Cryptography](START-HERE.md).** It is a procedure of eight steps for a small team.

## Who it is for

- An engineer who must plan or do a post-quantum migration and is not a cryptographer.
- An AI coding agent that does this work. Each page starts with a "Load this page when" line. Page 2 sends a task to its pages.

## What is in it

- **Theory in plain words.** Why quantum computers break public-key cryptography, and how the replacements work.
- **Reference.** The exact key, ciphertext and signature sizes from FIPS 203, 204 and 205. The deadlines and the policy documents.
- **Migration procedure.** The order of work, the cryptographic inventory, hybrid schemes, TLS key exchange, handshake size, certificates, tokens, SSH, code signing, stored data, keys and rollout.
- **Corrections.** Page 20 lists the statements in well-known cryptography books that are now out of date, and the red flags to find in a review.

Guidance is written as rules: `RULE`, then `WHY` with a page citation, then `APPLY` with a value that you can measure.

## How to read it

- You must plan a migration: read [START-HERE.md](START-HERE.md).
- New to the topic: read pages 3, 4, 5 and 11 in that order.
- You have a task: open page 2, find the task, and read only the pages that it names.
- You review a design: read page 20.

In the text, "page N" is the file in `pages/` whose name starts with that number.

## Give this handbook to your AI agent with Trove

<a href="https://heytrove.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/trove-logo-inverse.svg">
    <img src="assets/trove-logo.svg" alt="Trove" height="56">
  </picture>
</a>

[Trove](https://heytrove.ai) is a library of books that AI agents read. Your agent opens the page that it needs, uses it in its work, and cites it. It is not RAG: there is no vector search. The agent reads pages, as a person reads a book.

This handbook is in the Trove marketplace, and it is free: **[Post-Quantum Cryptography: Theory and Migration Handbook](https://heytrove.ai/marketplace/post-quantum-cryptography-theory-and-migration-handbook-ho9hcl)**.

Use Trove when you do more than read once:

- **Your agent reads only the pages that the task needs.** Page 2 sends a task to its pages, so a question about TLS does not load 21 pages.
- **Answers come with page citations.** You can check each claim against the page.
- **No copy and paste.** The book is in the library of your agent in each project and each session.
- **It works with the agent that you use.** Claude, Claude Code, ChatGPT, Codex, Cursor and GitHub Copilot.

### Install

```bash
curl -fsSL https://heytrove.ai/install.sh | sh
trove marketplace subscribe cmxf5mbq800tr0lkgj19lfvs9
```

The first command installs Trove and connects your agents. The second command adds this handbook to your library.

Then ask your agent, for example:

- "What do my books say about hybrid key exchange in TLS?"
- "Use my books to make a cryptographic inventory of this repository."
- "Review this design. It says that it is quantum-safe."

## Pages

**Start**

- [1. Start Here: Scope, Sources and Page Index](pages/01-start-here-scope-sources-and-page-index.md)
- [2. Decision Matrix](pages/02-decision-matrix.md)

**Part I: Background and theory**

- [3. What Public-Key Cryptography Rests On](pages/03-what-public-key-cryptography-rests-on.md)
- [4. How Quantum Computers Break It: Shor and Grover](pages/04-how-quantum-computers-break-it-shor-and-grover.md)
- [5. Security Levels and NIST Categories](pages/05-security-levels-and-nist-categories.md)
- [6. Lattice Cryptography: How ML-KEM and ML-DSA Work](pages/06-lattice-cryptography-how-ml-kem-and-ml-dsa-work.md)
- [7. Hash-Based Signatures: How SLH-DSA, LMS and XMSS Work](pages/07-hash-based-signatures-how-slh-dsa-lms-and-xmss-w.md)
- [8. Code-Based and Multivariate Schemes, and Why to Hedge](pages/08-code-based-and-multivariate-schemes-and-why-to-h.md)

**Part II: Reference**

- [9. Algorithm Reference: Parameter Sets and Sizes](pages/09-algorithm-reference-parameter-sets-and-sizes.md)
- [10. Deadlines and Policy](pages/10-deadlines-and-policy.md)

**Part III: Migration**

- [11. Migration Strategy and Order of Work](pages/11-migration-strategy-and-order-of-work.md)
- [12. Cryptographic Inventory](pages/12-cryptographic-inventory.md)
- [13. Hybrid Schemes and Safe Algorithm Agility](pages/13-hybrid-schemes-and-safe-algorithm-agility.md)
- [14. TLS Key Exchange Migration](pages/14-tls-key-exchange-migration.md)
- [15. Handshake Size and Performance Budget](pages/15-handshake-size-and-performance-budget.md)
- [16. Certificates, PKI and Signature Migration](pages/16-certificates-pki-and-signature-migration.md)
- [17. Application Cryptography: Envelopes, Tokens, SSH, Code Signing, Stored Data](pages/17-application-cryptography-envelopes-tokens-ssh-co.md)
- [18. Keys, Randomness, Hardware and Stateful Signing](pages/18-keys-randomness-hardware-and-stateful-signing.md)
- [19. Implementation Safety, Testing and Rollout](pages/19-implementation-safety-testing-and-rollout.md)

**Corrections and sources**

- [20. Corrections Ledger and Red Flags](pages/20-corrections-ledger-and-red-flags.md)
- [21. Sources](pages/21-sources.md)

## Sources

The handbook is researched from five cryptography books and from public standards and policy documents (NIST, IETF, CISA, NSA and others). All book material is paraphrased and cited by page. No passages are copied. Page 21 lists each source.

## Limits

- This is not a standard and not legal advice. Check a requirement against the source document before you rely on it.
- Dates, sizes and deployment status are correct for the build date. Page 1 gives the documents that the text was checked against.
- A cryptographer did not review this edition. Send corrections as an issue or a pull request.

## Licence

CC BY 4.0. You can share and adapt the text, also for commercial use, if you give credit to Sahar Carmel and link to this repository. See `LICENSE`.
