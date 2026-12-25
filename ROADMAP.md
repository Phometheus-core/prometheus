# Prometheus Roadmap

## North star

A Torrent network where **every user computer is a hub**, bound together like a
blockchain through user-owned **Private Key / Public Key** identities.

## Phase 1 â€” Foundation (now)

- Open-source repository with MIT license, security policy, and contribution
  guides.
- Publish audited source modules in batches (no secrets, paths, or user data).
- Two-key identity: PKCS#8 private key, SPKI public key, SHA-256 fingerprint.
- Local-first workspace with live coding preview and multi-agent runs.

## Phase 2 â€” Torrent/Swarm network

- Peer discovery and handshake verified with node public keys.
- Cache/content exchange between nodes over the Torrent/Swarm protocol.
- Node health, reputation, and offline-first behavior.
- Rust core for identity, swarm transport, and verification.

## Phase 3 â€” Blockchain-style binding

- Signed records that link nodes without a central authority.
- Verifiable history of shared content and peer interactions.
- Cross-node trust rules that remain local-first and privacy preserving.

## Phase 4 â€” Ecosystem

- Plugin and skill API for community extensions.
- API Platform with keys, usage, and docs.
- Multilingual interface and developer documentation.
- Desktop applications for Windows, macOS, and Linux.

Every phase follows one rule: **safe, tested, and backward compatible**.
