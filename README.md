# minikv

A small Redis-like key-value store in C++17, built from scratch one version at a time.

Status: v0.1 in progress (in-memory store with a command line).

| Version | Adds |
|---|---|
| v0.1 | In-memory store: SET, GET, DEL, EXISTS, DBSIZE |
| v1.0 | Write-ahead log, crash recovery, compaction |
| v2 | TCP server speaking the Redis protocol |
| v3 | Multi-threading, LRU eviction, TTL |
| v4 | LSM-tree storage engine |

Design notes: [docs/design.md](docs/design.md)