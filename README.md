# The `.bge` File Format

**An open container format for encrypted files.**

A `.bge` file is a complete, portable cryptographic object — it carries its own
encrypted key, an encrypted description of itself, and its contents as a
sequence of independently sealed chunks. There are no servers, no accounts, and
no proprietary dependencies.

This repository is the canonical home of the format: the specification, test
vectors, and version history. It is published so that `.bge` files outlive any
single program.

---

## What's here

| Path | Contents |
|------|----------|
| [`FILE_FORMAT_V3.md`](FILE_FORMAT_V3.md) | The complete v3 specification — byte-level layout, algorithms, encryption/decryption flows. |
| [`test-vectors/`](test-vectors/) | Sample `.bge` files with known keys and expected plaintext, for verifying an implementation. |
| [`CHANGELOG.md`](CHANGELOG.md) | Revision history of this specification. |
| [`LICENSE`](LICENSE) | CC BY 4.0 — the spec is free to share, adapt, and implement, with attribution. |

## At a glance

| | |
|---|---|
| Extension | `.bge` |
| UTI | `com.dotbge.encrypted` |
| Magic number | `BGE3` (`0x42 0x47 0x45 0x33`) |
| Payload encryption | AES-256-GCM, chunked (4 MiB default) |
| Identity mode | RSA-4096, OAEP-SHA256 |
| Password mode | PBKDF2-HMAC-SHA512 (NFC → UTF-8) |
| Current version | 3.0 |

## Try it in 10 seconds

Inspect and decrypt a test vector right from your terminal using the open-source
[`bge` CLI](https://github.com/dotbge/bge-cli) (macOS & Linux):

```bash
# Install on macOS via Homebrew (static Linux tarballs on GitHub Releases)
brew install --cask dotbge/tap/bge

# Inspect header metadata without a key
bge inspect test-vectors/rsa-identity-basic/expected.bge

# Decrypt the RSA test vector to stdout and compare byte-for-byte
bge decrypt test-vectors/rsa-identity-basic/expected.bge \
  -k test-vectors/rsa-identity-basic/bge-test-vector_DO-NOT-USE_private.pem -o -
```

See [`test-vectors/README.md`](test-vectors/README.md) for all reader and writer
conformance vectors, or [dotbge.app/cli](https://dotbge.app/cli) for full CLI recipes.

## Implementing `.bge`

The format is open. Anyone may build a reader or writer, in any language, for
any purpose including commercial use — with no licensing fee and no need to ask
permission. The specification and test vectors are everything you need.

If you ship an implementation, open an issue and we will list it.

## Reference applications

The official **DotBGE** apps and CLI implement the `.bge` v3 format across desktop,
mobile, and terminal — `.bge` files and `.bgekey` identity cards round-trip across
every platform:

| Platform | Implementation | Download & docs |
|----------|----------------|-----------------|
| **macOS** (13.0+, Apple Silicon & Intel) | Native Mac app (Finder Quick Actions, RAM-only preview, Vault) | [Mac App Store](https://apps.apple.com/app/id6767758765) · [dotbge.app/macos](https://dotbge.app/macos) |
| **iOS & iPadOS** (17.6+) | Native iPhone & iPad app (Apple Universal Purchase with macOS) | [App Store](https://apps.apple.com/app/id6767758765) · [dotbge.app](https://dotbge.app) |
| **Android** (8.0+) | Native Android app (in-memory preview, Keystore/StrongBox, Vault) | [Google Play](https://play.google.com/store/apps/details?id=com.dotbge.android) · [dotbge.app](https://dotbge.app) |
| **macOS & Linux (CLI)** | `bge` command-line tool & AI agent skill | [`dotbge/bge-cli`](https://github.com/dotbge/bge-cli) · [dotbge.app/cli](https://dotbge.app/cli) |

The GUI apps are a separate, independently licensed product — see **[dotbge.app](https://dotbge.app)**.

## License

The specification and test vectors are licensed **CC BY 4.0** — free to share,
adapt, and implement, with attribution. See [`LICENSE`](LICENSE) for the full
terms.

---

Maintained by [dotbge](https://dotbge.com) · Official apps at [dotbge.app](https://dotbge.app).
