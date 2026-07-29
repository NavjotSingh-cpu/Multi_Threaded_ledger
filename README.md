# Multi-Threaded Ledger in Rust

A concurrent ledger implementation written in Rust that demonstrates message-passing architecture, asynchronous transaction validation, durable write-ahead logging (WAL), and TCP-based client/server communication.

This project was built to explore systems programming concepts including concurrency, thread ownership, synchronization, persistence, networking, and cryptographic transaction verification.

---

## Features

- Multi-threaded architecture using message passing
- Custom thread pool for handling client connections
- Dedicated worker pool for parallel signature verification
- Single-owner ledger thread (actor model)
- Write-Ahead Log (WAL) for durability and crash recovery
- Ed25519 digital signature verification
- Binary TCP protocol using length-prefixed framing
- Graceful shutdown with thread joining
- Error propagation through channels
- Concurrent client handling

---

## Architecture

```
                 Clients
                    │
                    ▼
          TCP Listener (Server)
                    │
          Custom Thread Pool
                    │
        Connection Handler Threads
                    │
     ┌──────────────┴──────────────┐
     │                             │
     ▼                             ▼
Worker Pool                 Ledger Thread
(Signature Verification)     (Single Owner)
     │                             │
     └──────────────┬──────────────┘
                    ▼
             Write-Ahead Log
                    │
                  Disk
```

---

## Project Structure

```
src/
├── server.rs          # TCP server
├── client.rs          # Client implementation
├── ledger.rs          # Ledger state machine
├── validator.rs       # Signature verification workers
├── wal.rs             # Write-Ahead Log
├── threadpool.rs      # Custom thread pool
├── crypto.rs          # Key management & signing
└── ...
```

---

## Technologies

- Rust
- Crossbeam Channels
- Ed25519 (ed25519-dalek)
- Bincode
- Serde
- TCP Sockets
- Multi-threading

---

## Learning Objectives

This project explores:

- Ownership across threads
- Lock-free message passing
- Thread pool implementation
- Worker pool architecture
- Actor-style system design
- Durable storage with WAL
- Binary network protocols
- Digital signature verification
- Graceful shutdown
- Error handling in concurrent systems

---

## Current Workflow

1. Client creates a signed transaction.
2. Transaction is sent over TCP.
3. Connection handler forwards it to the verification worker pool.
4. Workers verify the Ed25519 signature.
5. Verified transactions are sent to the ledger thread.
6. Ledger validates state and appends to the WAL.
7. Result is returned to the client.

---

## Example Features

- Create accounts
- Query balances
- Submit signed transfers
- Persistent transaction logging
- Parallel cryptographic verification

---

## Future Improvements

- Async runtime (Tokio)
- Benchmarks
- Load testing
- Snapshotting
- WAL recovery
- Metrics and tracing
- Authentication
- Replication
- Consensus layer
- gRPC / HTTP API

---

## Motivation

This project was built as part of a systems programming learning journey. Rather than relying on frameworks, the focus is on implementing core infrastructure manually to better understand concurrency, networking, persistence, and distributed systems fundamentals.

---

## License

MIT
