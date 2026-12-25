# Prometheus

**The Torrent network where every user computer is a node.**

Prometheus is an open-source, local-first AI workspace that turns each user's
computer into a peer in a distributed Torrent/Swarm network. Nodes are bound
together like a blockchain through a cryptographic identity: a **Private Key**
and a **Public Key** owned by the user.

> Private keys never leave the user's computer. Public keys and their SHA-256
> fingerprint identify a node across the network.

## Vision

- **Every computer is a hub.** Each user's PC is an active node, not a client
  of a central server.
- **Torrent/Swarm distribution.** Cache and content are shared peer-to-peer
  between nodes, with local cache always working offline.
- **Blockchain-style trust binding.** Identity is rooted in a key pair
  (PKCS#8 PEM private key, SPKI PEM public key) with a SHA-256 fingerprint.
- **Local-first and private by design.** AI agents, files, and credentials stay
  on the user's machine; sharing is explicit and verifiable.
- **Extensible.** A Rust core with clear modules, documented APIs, and a plugin
  model so the project can keep growing safely.

## Current capabilities

- Multi-agent local workspace with real file edits, shell tools, and task runs.
- **Live Workspace**: real-time preview of agents writing HTML, CSS, and JS,
  with multi-page preview tabs and one shared cursor.
- **Founder Identity**: login with two keys (Private Key + Public Key) and
  SHA-256 fingerprint verification.
- **Torrent/Swarm cache**: peer-to-peer cache sharing between Prometheus nodes.
- **Rust core**: Rust modules and binaries for the engine, swarm, and safety
  checks (`prometheus-core`, `prometheus-swarm`, and friends).
- Multilingual website and API Platform (13 languages).

## Repository status

This repository is the open-source home of Prometheus. It is being filled in
**audited batches**: documentation, architecture, and security policy first,
then source modules as they are cleaned of local secrets, hard-coded paths,
and private data. Nothing sensitive is ever committed to git history.

- [Architecture](docs/ARCHITECTURE.md)
- [Roadmap](ROADMAP.md)
- [Security Policy](SECURITY.md)
- [Contributing](CONTRIBUTING.md)

## Security

- Private keys are generated and kept locally; they are never stored on or sent
  to a server.
- Public keys are shared for verification; fingerprints use SHA-256.
- Secrets belong in environment variables or a local vault, never in commits.
- Please report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
