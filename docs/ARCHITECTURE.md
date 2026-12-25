# Prometheus Architecture

## Overview

Prometheus is a local-first desktop workspace and a peer in a Torrent/Swarm
network. Each computer runs its own node; nodes are linked by cryptographic
identity instead of a central account server.

```
User computer (node)
+---------------------------------------------+
|  Web UI (Live Workspace, API Platform)      |
|  Local server / agent runtime               |
|  Rust core: identity, swarm, safety checks  |
|  Local cache  <-->  Torrent/Swarm peers     |
+---------------------------------------------+
               |  Public Key + SHA-256 fingerprint
               v
        Other user computers (nodes)
```

## Components

### Identity (Private Key + Public Key)

- Private key: PKCS#8 PEM, generated and kept locally. Never uploaded or logged.
- Public key: SPKI PEM, shared to identify and verify a node.
- Fingerprint: SHA-256 of the public key.
- Key pair must match before identity login succeeds.

### Torrent/Swarm layer

- Local cache always works offline.
- When enabled, nodes push/pull cached content with other Prometheus nodes.
- Peers are identified by public key; data is exchanged peer-to-peer.

### Agent runtime and Live Workspace

- Multiple local agents with explicit task scopes and real file tools.
- Live Workspace streams real edits into a live preview, with tabs for pages
  such as the landing site and API Platform login.
- Long-term direction: Rust engines for core logic and verification.

### API Platform

- Local-first accounts with keys, usage overview, and API docs.
- The same account token works for the API Platform and the desktop terminal.

## Design principles

1. **Local first** â€” the user's computer is the source of truth.
2. **Private by default** â€” keys and data never leave the machine uninvited.
3. **Verifiable peers** â€” identity is cryptographic, not a username alone.
4. **Small, testable modules** â€” safe to extend without breaking the whole.
5. **Open source** â€” MIT licensed, built in the open.
