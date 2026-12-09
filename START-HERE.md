# Start Here: How to Move a Startup to Post-Quantum Cryptography

This page is a short procedure for a small team. It has eight steps. Do them in this order. The order follows the risk: the urgent work is first.

We used this procedure to migrate [Trove](https://heytrove.ai), a product with a command-line tool, a web application, a background worker and one database. The work took six calendar days and approximately 15 hours of AI agent work. The handbook in this repository gives the theory and the rules for each step.

## Before you start

- You do not need a cryptographer for steps 1 to 5. Most of the work is upgrades, configuration, tests and key handling.
- Do not write cryptographic code. Use the libraries and the runtimes that already have the standard algorithms.
- Do not refuse classical clients on the first day. Offer the new key exchange and keep the old one as a fallback.

## The eight steps

### 1. Understand the two threats

- **Recorded traffic.** An attacker can record encrypted traffic today and decrypt it when a quantum computer is available. Thus encryption is urgent now.
- **Forged signatures.** A forged signature needs a quantum computer that exists. Thus signatures can come second.

Read: [page 4](pages/04-how-quantum-computers-break-it-shor-and-grover.md), [page 11](pages/11-migration-strategy-and-order-of-work.md).

### 2. Make an inventory

Make a list of each place where you use public-key cryptography:

- Connections into your product and out of it
- The link to your database
- Backups and archives
- Stored secrets and tokens
- Signatures on releases and on code
- SSH and deploy keys
- The cryptography that your vendors do for you

Give each item a rank. The rank is the time that the data must stay secret.

Read: [page 12](pages/12-cryptographic-inventory.md).

### 3. Change the traffic in transit first

Turn on hybrid key exchange in your clients and in your servers. Hybrid means a classical algorithm and a post-quantum algorithm together. If one of them fails, the other still protects the connection.

For most teams this step is an upgrade of a TLS library or of a runtime, and a change of configuration.

Read: [page 13](pages/13-hybrid-schemes-and-safe-algorithm-agility.md), [page 14](pages/14-tls-key-exchange-migration.md), [page 15](pages/15-handshake-size-and-performance-budget.md).

### 4. Prove it on the product that you ship

- Test the released binaries and the live site. Do not test only the build.
- Use a probe that accepts only the hybrid key exchange. A client that connects to it uses the new exchange.
- Compare the test environment with production before you trust a test. In our work, one property was different between the two, and it was the property under test.

Read: [page 19](pages/19-implementation-safety-testing-and-rollout.md).

### 5. Change the keys of long-lived data

Backups and archives are the data that an attacker keeps for years.

1. Add the new decryption key to each system that restores data.
2. Replace all the encryption keys in one change.
3. Make a backup.
4. Restore that backup. Only a restore proves the keys.

Keep the old decryption key until the last old backup expires.

Read: [page 17](pages/17-application-cryptography-envelopes-tokens-ssh-co.md).

### 6. Sign each release two times

- Add a post-quantum signature to the classical signature. A client accepts the release only if the two signatures are correct.
- At first, a client checks the signature only when one is present. Old clients continue to update.
- Before publication, let the release pipeline check the new signature with the key that the client contains. Then a wrong key stops the release and does not reach users.
- Make the signature mandatory later, after the old clients are updated.

Read: [page 16](pages/16-certificates-pki-and-signature-migration.md), [page 17](pages/17-application-cryptography-envelopes-tokens-ssh-co.md).

### 7. Do the key sessions correctly

- The owner makes the keys on the owner's own machine.
- The private keys go into a password manager. They do not go through a chat, a ticket or an AI agent.
- Do one command at a time. Do a check after each step.
- Write the undo procedure before you start.
- Delete the key files from the disk after a restore or a signed release proves them.

Read: [page 18](pages/18-keys-randomness-hardware-and-stateful-signing.md).

### 8. Record what stays open

Some parts cannot change yet. Examples: a managed service that does not support the new algorithms, old clients in the field, a sign-in provider.

- Write each open item with the condition that removes the block.
- Write a short cryptography standard for your team, so that new code does not bring back the old algorithms.
- Set a date for the next review.

Read: [page 10](pages/10-deadlines-and-policy.md), [page 20](pages/20-corrections-ledger-and-red-flags.md).

## A checklist

- [ ] The team knows the two threats and the order of work.
- [ ] The inventory is complete and each item has a rank.
- [ ] Clients and servers offer hybrid key exchange.
- [ ] A probe proves hybrid key exchange on the released product.
- [ ] Backups use post-quantum keys, and a restore passed.
- [ ] Releases have two signatures, and a changed release is refused.
- [ ] Private keys are only in the password manager and in the secret store of the pipeline.
- [ ] The open items and the cryptography standard are written.

## Do this work with an AI agent

An AI agent can do most of steps 2 to 6 if it has this handbook. See [Give this handbook to your AI agent with Trove](README.md#give-this-handbook-to-your-ai-agent-with-trove).
