# Day 07: Enums, `Option<T>`, `Result<T, E>` & Pattern Matching

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Eliminate `null` pointer crashes and uncaught exceptions forever using Rust's algebraic `enum`s, `Option<T>`, `Result<T, E>`, and exhaustive `match`.

---

## Concept 1: Algebraic Enums & Exhaustive `match`

### 1. What It Is (Plain English + Analogy)
Unlike C/Java enums (just named integers), a Rust **`enum`** can attach **different data** to each variant! And `match` is **exhaustive**—the compiler refuses to build if you forget to handle even one variant.

**Analogy:** A Java enum is a **checkbox list** (`PAID`, `FAILED`). A Rust enum is a **smart shipping manifest** where `Paid { tx_id: String, cents: u64 }` carries payment details, while `Failed { reason: String }` carries an error reason—making it impossible to access `tx_id` on a `Failed` order!

### 2. Why It Is Required (What Breaks Without It)
- **Illegal state combinations:** In flat structs (`status: String, error_msg: Option<String>, tx_id: Option<String>`), developers accidentally create `status="PAID"` with `tx_id=None`! Rust enums make illegal states **unrepresentable**.

---

## Concept 2: `Option<T>` (No `null`) & `Result<T, E>` (No Exceptions)

### 1. What It Is (Plain English + Analogy)
Rust has **NO `null` / `None` pointer** and **NO try/catch exceptions**:
- **`Option<T>`** (`Some(T)` | `None`): Value may be absent. You *must* handle `None` before touching `T`.
- **`Result<T, E>`** (`Ok(T)` | `Err(E)`): Operation may fail. You *must* handle `Err` (or propagate it with `?`).

**Analogy:** In Java/Python, `null` is a **hidden landmine** disguised as a `User` object—you don't know it's empty until `NullPointerException` blows up in production. `Option<User>` is a **labeled box** that forces you to check inside (`match` / `if let`) before using it.

### 2. Why It Is Required (What Breaks Without It)
- **Tony Hoare's "Billion-Dollar Mistake":** Null pointer dereferences crash production systems daily.
- **`.unwrap()` in production:** Calling `.unwrap()` on `None` or `Err` **panics and crashes the thread/server**! Never use `.unwrap()` on external input.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (`.unwrap()` panic bomb on user input):**
```rust
fn parse_port_bad(raw: &str) -> u16 {
    raw.parse::<u16>().unwrap() // PANICS and crashes service if raw == "abc"!
}
```

**✅ GOOD (Algebraic `enum` + `Option` + `Result` + `?` + exhaustive `match`):**
```rust
#[derive(Debug)]
enum Command {
    Quit,
    Echo(String),
    Resize { width: u32, height: u32 },
}

fn execute(cmd: Command) {
    match cmd {
        Command::Quit => println!("Shutting down"),
        Command::Echo(msg) => println!("Echo: {msg}"),
        Command::Resize { width, height } => println!("Resized to {width}x{height}"),
    }
}

fn parse_positive_port(raw: &str) -> Result<u16, String> {
    let port: u16 = raw
        .trim()
        .parse()
        .map_err(|_| format!("invalid port number: {raw:?}"))?; // `?` returns Err early!

    if port == 0 {
        return Err("port must be >= 1".to_string());
    }
    Ok(port)
}

fn main() {
    execute(Command::Resize { width: 1920, height: 1080 });

    match parse_positive_port("8080") {
        Ok(p) => println!("Port OK: {p}"),
        Err(e) => eprintln!("Config error: {e}"),
    }

    // Concise `if let` when you only care about one variant
    let maybe_token: Option<&str> = Some("tok_123");
    if let Some(tok) = maybe_token {
        println!("Using token: {tok}");
    }
}
```

### 4. Production Best Practices
- **Ban `.unwrap()` in production code** (`clippy::unwrap_used`). Use `?`, `match`, `unwrap_or_default()`, or `ok_or(...)`.
- Reserve `.expect("clear invariant reason")` only for provably impossible cases (e.g., hardcoded valid regexes) or startup/tests.
- Model state machines (`Pending -> Processing -> Completed | Failed`) as `enum`s so invalid transitions are caught by the compiler.

---

## Daily Practice Exercise (15 Minutes)

1. Define an `enum PaymentState { Pending, Authorized { tx_id: String }, Failed { reason: String } }` and write a `describe(state: &PaymentState)` function using exhaustive `match`.
2. Write `fn divide(a: f64, b: f64) -> Result<f64, &'static str>` returning `Err("division by zero")` when `b == 0.0`, and handle both `Ok` and `Err` cleanly in `main()`.
