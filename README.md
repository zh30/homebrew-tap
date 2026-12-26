# zh30/homebrew-tap

Personal Homebrew tap for [@zh30](https://github.com/zh30) projects.

## Tap setup

```bash
brew tap zh30/tap https://github.com/zh30/homebrew-tap
```

## Formulae

### amber (Amberjs)

JavaScript/TypeScript runtime built with Rust and V8. Source formula lives in [zh30/amberjs](https://github.com/zh30/amberjs) under `Formula/amber.rb`; this tap carries the installable copy.

```bash
brew install zh30/tap/amber
```

**Platform notes**

- **Linux (aarch64 / x86_64):** supported for v1.18.1 via GitHub release tarballs.
- **macOS:** not supported until [amberjs releases](https://github.com/zh30/amberjs/releases) publish `*-apple-darwin` tarballs and the formula SHA256 values are updated.

### git-ca

```bash
brew install zh30/tap/git-ca
```

See [git-commit-analyzer](https://github.com/zh30/git-commit-analyzer).
