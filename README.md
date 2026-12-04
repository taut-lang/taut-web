# taut-web

Formally verified web service contracts, rate limiters, SQLite schema migrations, and pure-Taut Redis RESP2/RESP3 codec.

[![Taut Package CI](https://github.com/taut-lang/taut-web/actions/workflows/ci.yml/badge.svg)](https://github.com/taut-lang/taut-web/actions/workflows/ci.yml)

> **Source of truth**: Exported and SHA-256 lockfile-verified from [`taut-lang/taut`](https://github.com/taut-lang/taut) (`packages/taut-web/`) via `taut pkg export-repo`.

## Highlights

- Verified HTTP/service contracts, token-bucket rate limiter, and SQL-injection safety (`service.taut`)
- Idempotent transactional schema migration runner bridging `@derive(SqlDdl)` + SQLite (`migrations.taut`)
- Zero-dependency pure-Taut Redis RESP2/RESP3 wire codec (`redis.taut`) with Perceus RC (`live=0`)

## Usage

Add `taut_web` to your project's `taut.toml`:

```toml
[dependencies.taut_web]
git = "https://github.com/taut-lang/taut-web.git"
```

Then sync and verify lockfile integrity:

```bash
taut pkg sync
taut pkg verify .
```

## Verify & Test Locally

Install Taut (macOS / Linux via Homebrew):

```bash
brew install taut-lang/tap/taut
```

Run package integrity verification and formal tests:

```bash
taut pkg verify .
taut test .
```

## License

MIT — see [LICENSE](LICENSE).
