# Contributing to Prometheus

Thanks for helping build the Torrent network where every user computer is a
node. Contributions of code, documentation, tests, and design are welcome.

## Ground rules

1. **Never commit secrets.** No private keys, tokens, `.env` files, local
   databases, or personal data. See [SECURITY.md](SECURITY.md).
2. **Keep it safe and working.** Small, focused changes with tests beat large
   rewrites. Do not break existing behavior without discussion.
3. **Rust first.** New engines, APIs, and core features belong in Rust
   (`Cargo.toml` + `.rs`) and must pass `cargo check` / `cargo test`.
4. **One purpose per pull request.** Explain what changed and why.
5. **Be respectful.** See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Workflow

1. Fork the repository and create a topic branch.
2. Make your change with tests or a clear manual verification note.
3. Run the checks relevant to your change (Rust: `cargo check`, `cargo test`;
   web: syntax and link checks).
4. Open a pull request describing the problem, the fix, and how you tested it.

## Commit messages

Use short imperative subjects, for example:

- `feat(swarm): add peer handshake with public key verification`
- `fix(identity): reject mismatched private/public key pair`
- `docs: describe torrent cache protocol`

## Ideas and bugs

Open a GitHub issue with a clear title, expected behavior, actual behavior, and
environment details. For security issues, follow [SECURITY.md](SECURITY.md)
instead of opening a public issue.

By contributing, you agree that your contributions are licensed under the MIT
License in [LICENSE](LICENSE).
