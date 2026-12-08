# Rust 30-Day Mastery: Basic to Expert (2026 Production Stack)

> **From Zero to Principal Rust Systems & Backend Engineer in 30 Days.**  
> Written so a **complete beginner** can understand every concept from scratch using plain English and everyday analogies, while equipping **senior engineers & architects (10+ years IT experience)** with memory-safety internals, zero-cost abstractions, and 2026-era production Rust tooling.

---

## Why This Repository Exists

Rust has a reputation for a steep learning curve—mostly because tutorials throw borrow-checker errors at you without explaining *why* Rust's rules exist or *what memory bugs* they prevent in C/C++/Java/Go.

**Every single concept** in this 30-day curriculum follows a strict 4-part learning framework:
1. **What it is** — Plain-English explanation + a memorable real-world analogy.
2. **Why it is required** — What breaks (segfaults, data races, memory leaks, panics) without it.
3. **Runnable Example** — Side-by-side **❌ BAD vs ✅ GOOD** code with visual Input/Output or Memory tables.
4. **Production Best Practices + Daily Exercise** — Senior-level guardrails and a hands-on drill.

---

## The 2026 Rust Stack Covered

| Layer | Modern 2026 Tooling | Legacy / Replaced Approach |
| :--- | :--- | :--- |
| **Toolchain & Edition** | **Rust 2024 Edition** (`rustup`, `cargo`, `rustc`) | Manual `Makefile` / CMake |
| **Linter & Formatter** | **`clippy`** (`-D warnings`) + **`rustfmt`** | Manual style reviews |
| **Error Handling** | **`thiserror` v2** (libraries) + **`anyhow`** (apps) | Raw `.unwrap()` / string errors |
| **Serialization** | **`serde`** + `serde_json` | Manual string parsing |
| **Async Runtime** | **`tokio`** (multi-threaded work-stealing runtime) | Raw OS threads for 10k+ I/O |
| **Web & HTTP** | **`axum`** + **`tower`** + **`reqwest`** | Blocking HTTP servers |
| **Database** | **`sqlx`** (compile-time checked async SQL) | Unchecked raw SQL strings |
| **Observability** | **`tracing`** + `tracing-subscriber` (JSON spans) | `println!` debugging |
| **Supply Chain & CI** | **`cargo-audit`**, **`cargo-deny`**, **`cargo-chef`** (Docker) | Unaudited crates / slow builds |

---

## 30-Day Study Plan Roadmap

### Week 1: Rust Foundations & Ownership (`Basic`) — ✅ Ready
> Build unshakeable mental models of Stack vs Heap, Ownership, Borrowing, Structs, Enums, and why the borrow checker is your friend.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 01** | [Rust 2026 Ecosystem, `cargo`, `clippy` & Compilation](week-01-rust-foundations/day-01-setup-cargo-and-compilation.md) | `rustup`, `cargo`, `clippy`, zero-cost native binaries | ✅ Ready |
| **Day 02** | [Variables, Mutability, Shadowing & Core Types](week-01-rust-foundations/day-02-variables-mutability-and-types.md) | `let` vs `let mut`, shadowing, integers, overflow, tuples/arrays | ✅ Ready |
| **Day 03** | [Functions, Expressions vs Statements & Control Flow](week-01-rust-foundations/day-03-functions-expressions-and-control-flow.md) | Expression-oriented Rust, `if` expressions, `loop`/`while`/`for` | ✅ Ready |
| **Day 04** | [Ownership, Stack vs Heap, Move, `Copy` & `Clone`](week-01-rust-foundations/day-04-ownership-and-move-semantics.md) | 3 ownership rules, move semantics, RAII `Drop` | ✅ Ready |
| **Day 05** | [Borrowing, References, Slices & NLL](week-01-rust-foundations/day-05-borrowing-references-and-slices.md) | `&T` vs `&mut T`, aliasing XOR mutability, slices (`&[T]`) | ✅ Ready |
| **Day 06** | [Structs, Methods (`impl`) & `String` vs `&str`](week-01-rust-foundations/day-06-structs-methods-and-strings.md) | Structs, `impl` blocks, UTF-8 `String` vs `&str` | ✅ Ready |
| **Day 07** | [Enums, `Option<T>`, `Result<T, E>` & Pattern Matching](week-01-rust-foundations/day-07-enums-option-result-and-matching.md) | Algebraic data types, eliminating `null`, `match` & `if let` | ✅ Ready |
| **Labs** | [Week 1 Practice Labs (Easy → Medium → Difficult)](week-01-rust-foundations/practice-labs.md) | Log normalizer, safe ledger, CLI CSV-to-JSON validator | ✅ Ready |
| **Interview** | [Week 1 Top 10 Interview Questions](week-01-rust-foundations/interview-questions.md) | FAANG/MAANG & TCS, Infosys, Wipro, Accenture, Deloitte | ✅ Ready |

---

### Week 2: Intermediate Rust, Traits, Error Handling & Testing (`Intermediate`) — ⏳ Planned
> Master collections, modules, idiomatic error handling, generics, traits, lifetimes, and testing.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 08** | [Collections: `Vec`, `HashMap`, `HashSet` & Entry API](week-02-intermediate-rust-and-traits/day-08-collections-and-entry-api.md) | Ownership in collections, `entry().or_insert()`, capacity | ⏳ Planned |
| **Day 09** | [Modules, Crates, Workspaces & Visibility](week-02-intermediate-rust-and-traits/day-09-modules-crates-and-workspaces.md) | `mod`, `pub(crate)`, Cargo workspaces | ⏳ Planned |
| **Day 10** | [Production Error Handling: `?`, `thiserror` & `anyhow`](week-02-intermediate-rust-and-traits/day-10-error-handling-thiserror-anyhow.md) | Library vs app errors, zero-panic production rules | ⏳ Planned |
| **Day 11** | [Generics & Zero-Cost Monomorphization](week-02-intermediate-rust-and-traits/day-11-generics-and-monomorphization.md) | Static dispatch, binary size trade-offs | ⏳ Planned |
| **Day 12** | [Traits, Trait Bounds & Dynamic Dispatch (`dyn Trait`)](week-02-intermediate-rust-and-traits/day-12-traits-and-dynamic-dispatch.md) | Static vs `dyn Trait`, orphan rule, standard traits | ⏳ Planned |
| **Day 13** | [Lifetimes (`'a`), Elision Rules & `'static`](week-02-intermediate-rust-and-traits/day-13-lifetimes-and-elision.md) | Dangling reference prevention, struct lifetimes | ⏳ Planned |
| **Day 14** | [Testing: Unit, Integration, Doc Tests & Trait Fakes](week-02-intermediate-rust-and-traits/day-14-testing-and-tdd.md) | `#[cfg(test)]`, `tests/`, trait-based mocking | ⏳ Planned |
| **Labs** | [Week 2 Practice Labs (Easy → Medium → Difficult)](week-02-intermediate-rust-and-traits/practice-labs.md) | Word counter, `thiserror` parser, generic retryable client | ⏳ Planned |
| **Interview** | [Week 2 Top 10 Interview Questions](week-02-intermediate-rust-and-traits/interview-questions.md) | Traits, Lifetimes, `thiserror`/`anyhow`, Monomorphization | ⏳ Planned |

---

### Week 3: Advanced Rust, Smart Pointers & Async Concurrency (`Advanced`) — ⏳ Planned
> Unlock closures, smart pointers, fearless multi-threading, Tokio async internals, and `unsafe` boundaries.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 15** | [Closures (`Fn`, `FnMut`, `FnOnce`) & Iterators](week-03-advanced-rust-and-concurrency/day-15-closures-and-iterators.md) | Zero-cost iterator chains, `collect`, `move` closures | ⏳ Planned |
| **Day 16** | [Smart Pointers: `Box`, `Rc`, `Arc`, `RefCell` & `Cow`](week-03-advanced-rust-and-concurrency/day-16-smart-pointers-and-interior-mutability.md) | Heap allocation, shared ownership, interior mutability | ⏳ Planned |
| **Day 17** | [Fearless Concurrency: Threads, `Send`/`Sync`, `Mutex` & Channels](week-03-advanced-rust-and-concurrency/day-17-fearless-concurrency-threads-sync.md) | Data-race freedom at compile time, `mpsc` channels | ⏳ Planned |
| **Day 18** | [Async Rust & Tokio Runtime Internals](week-03-advanced-rust-and-concurrency/day-18-async-rust-and-tokio.md) | `Future` polling, `tokio::spawn`, avoiding blocking | ⏳ Planned |
| **Day 19** | [Async Patterns: `JoinSet`, `Semaphore` & Graceful Shutdown](week-03-advanced-rust-and-concurrency/day-19-async-patterns-and-backpressure.md) | Bounded concurrency, `tokio::select!`, `CancellationToken` | ⏳ Planned |
| **Day 20** | [Macros (`macro_rules!`, Derive) & `serde` Zero-Copy](week-03-advanced-rust-and-concurrency/day-20-macros-and-serde.md) | Declarative macros, `#[derive(Serialize, Deserialize)]` | ⏳ Planned |
| **Day 21** | [`unsafe` Rust, FFI Boundaries & Soundness](week-03-advanced-rust-and-concurrency/day-21-unsafe-and-ffi.md) | Raw pointers, `SAFETY` comments, safe wrappers | ⏳ Planned |
| **Labs** | [Week 3 Practice Labs (Easy → Medium → Difficult)](week-03-advanced-rust-and-concurrency/practice-labs.md) | Iterator pipeline, thread-safe cache, async Tokio scraper | ⏳ Planned |
| **Interview** | [Week 3 Top 10 Interview Questions](week-03-advanced-rust-and-concurrency/interview-questions.md) | `Send`/`Sync`, `Arc<Mutex<T>>`, Tokio blocking, `Pin` | ⏳ Planned |

---

### Week 4: Production Engineering, System Design & Capstone (`Expert`) — ⏳ Planned
> Architect, secure, observe, benchmark, containerize, and ship production Rust microservices.

| Day | Topic | Core Focus | Status |
| :--- | :--- | :--- | :--- |
| **Day 22** | [Clean Architecture, Config & Dependency Injection](week-04-production-engineering-and-capstone/day-22-clean-architecture-and-config.md) | Hexagonal ports, `Arc<dyn Trait>`, typed config | ⏳ Planned |
| **Day 23** | [Production Web APIs with Axum & Tower](week-04-production-engineering-and-capstone/day-23-axum-production-apis.md) | Extractors, `State`, Tower middleware, `IntoResponse` | ⏳ Planned |
| **Day 24** | [Async Databases with SQLx & Migrations](week-04-production-engineering-and-capstone/day-24-sqlx-and-migrations.md) | Compile-time checked SQL, connection pools, migrations | ⏳ Planned |
| **Day 25** | [Observability with `tracing` & Metrics](week-04-production-engineering-and-capstone/day-25-tracing-and-observability.md) | `#[instrument]`, JSON spans, OpenTelemetry | ⏳ Planned |
| **Day 26** | [Security, Auth (JWT/HMAC) & Supply Chain Audits](week-04-production-engineering-and-capstone/day-26-security-and-supply-chain.md) | Constant-time HMAC, `cargo-audit`, `cargo-deny` | ⏳ Planned |
| **Day 27** | [Benchmarking (`criterion`), Flamegraphs & `cargo-chef` Docker](week-04-production-engineering-and-capstone/day-27-benchmarking-docker-and-cicd.md) | Multi-stage distroless/slim Docker, GitHub Actions | ⏳ Planned |
| **Day 28** | [Distributed Workers, Idempotency & Backpressure](week-04-production-engineering-and-capstone/day-28-distributed-workers-and-idempotency.md) | Bounded channels, Outbox pattern, DLQ | ⏳ Planned |
| **Day 29** | [**Capstone Project**: High-Throughput Async Webhook & Job Relay](week-04-production-engineering-and-capstone/day-29-capstone-project.md) | Axum + Tokio + SQLx + `tracing` + Docker | ⏳ Planned |
| **Day 30** | [**Final Mock Interview**: Coding, Ownership & System Design](week-04-production-engineering-and-capstone/day-30-final-mock-interview.md) | Full simulated FAANG + Systems Architect round | ⏳ Planned |
| **Labs** | [Week 4 Practice Labs (Easy → Medium → Difficult)](week-04-production-engineering-and-capstone/practice-labs.md) | Axum health/tracing, SQLx repo, secure Docker CI | ⏳ Planned |
| **Interview** | [Week 4 Top 10 Interview Questions](week-04-production-engineering-and-capstone/interview-questions.md) | Axum, SQLx, `tracing`, Zero-Copy, System Design | ⏳ Planned |

---

## Quick Start (2026 Setup)

```bash
# 1. Install Rust via rustup (macOS / Linux)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 1. Windows: Download and run rustup-init.exe from https://rustup.rs

# 2. Verify toolchain (Rust 2024 Edition requires Rust 1.85+)
rustc --version
cargo --version
cargo clippy --version

# 3. Clone this repository
git clone https://github.com/CodeAdmirerDev/rust-zero-to-production.git
cd rust-zero-to-production

# 4. Create a practice sandbox
cargo new sandbox && cd sandbox
cargo run
```
