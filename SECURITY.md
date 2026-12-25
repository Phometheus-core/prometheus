# Security Policy

## Our security model

Prometheus is built on a simple rule: **keys and user data stay on the user's
computer.**

- Private keys (PKCS#8 PEM) are never uploaded, logged, or stored on a server.
- Public keys (SPKI PEM) and their SHA-256 fingerprints identify a node.
- Network peers verify each other's identity before sharing Torrent/Swarm data.
- Secrets are stored locally (environment variables or a local vault), never in
  git commits.

## Reporting a vulnerability

Please do **not** open a public issue for security problems.

- Contact the maintainers privately through GitHub Security Advisories
  ("Report a vulnerability" in the Security tab of this repository).
- Include a clear description, steps to reproduce, and the affected version or
  commit.
- We aim to acknowledge reports within 72 hours and to publish a fix and
  advisory as soon as practical.

## Scope

In scope: key handling, identity verification, peer/torrent data exchange,
local server API, agent tool sandboxing, and anything that could leak private
keys, tokens, or local files.

Out of scope: issues requiring an already compromised machine or stolen user
credentials.

## Safe contribution rules

- Never commit real keys, tokens, `.env` files, databases, or user data.
- Use placeholder values in examples.
- Run the available checks before opening a pull request.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow.
