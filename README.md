# kite-mcp-watchlist

[![Go Reference](https://pkg.go.dev/badge/github.com/algo2go/kite-mcp-watchlist.svg)](https://pkg.go.dev/github.com/algo2go/kite-mcp-watchlist)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Per-user watchlist CRUD with SQLite backend for the algo2go
ecosystem. Pure leaf — zero internal kc/* deps, zero algo2go
transitive deps. Stdlib + `google/uuid` + `modernc.org/sqlite`
(pure-Go, no CGO) only.

Used by [`Sundeepg98/kite-mcp-server`](https://github.com/Sundeepg98/kite-mcp-server)
for the watchlist MCP toolset (add/remove/list watchlist symbols
per user, with cross-device sync via the SQLite store).

## Why a separate module?

Per-user watchlist CRUD is a foundational primitive any algo2go
project (broker dashboards, monitoring, future trading bots) may
need independent of `kite-mcp-server`. Hosting as a module:

- Centralizes the watchlist storage contract across consumers
- Lets the SQLite schema + migrations version independently
- Pure leaf — zero deps on other algo2go modules; install cost
  is just the module + sqlite driver

## Stability promise

**v0.x — unstable.** Type signatures may evolve. Pin `v0.1.0`
deliberately.

## Install

```bash
go get github.com/algo2go/kite-mcp-watchlist@v0.1.0
```

## Public API

- `Store` — per-user watchlist CRUD (`Add`, `Remove`, `List`,
  `Clear`, `Count`)
- `DB` — schema + migrations + queries
- `NewStore(db *DB) *Store` — constructor
- `Item` — watchlist entry with uuid primary key

## Dependencies

- `github.com/google/uuid` — primary keys
- `github.com/stretchr/testify` — assertions
- `modernc.org/sqlite` — pure-Go SQLite driver

No internal kc/* or algo2go transitive deps.

## Reference consumer

[`Sundeepg98/kite-mcp-server`](https://github.com/Sundeepg98/kite-mcp-server)
— consumed by:
- `kc/store_registry.go`, `kc/manager_struct.go`, `kc/manager_init.go` — service wiring
- `kc/usecases/watchlist_usecases.go` — watchlist use cases
- `kc/telegram/bot.go`, `kc/telegram/commands_test.go` — Telegram integration
- `mcp/watchlist_tools.go` — MCP tools (add_to_watchlist, list_watchlist, etc.)

## License

MIT — see [LICENSE](LICENSE).

## Authors

Original design: [Sundeepg98](https://github.com/Sundeepg98) (Zerodha
Tech). Multi-module promotion (2026-05-10): algo2go contributors.
