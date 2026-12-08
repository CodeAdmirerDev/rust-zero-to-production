# Day 02: Variables, Immutability, Shadowing & Core Types

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Understand why Rust variables are immutable by default, how shadowing safely transforms values, and how Rust prevents silent integer overflow and precision bugs.

---

## Concept 1: Immutable by Default (`let` vs `let mut` vs `const`) & Shadowing

### 1. What It Is (Plain English + Analogy)
In most languages, variables can be changed anywhere unless you mark them `final` or `const`. Rust flips this:
- **`let x = 5;`**: **Immutable** by default—cannot be reassigned.
- **`let mut x = 5;`**: Explicitly **mutable**—signals to every reader that `x` will change.
- **Shadowing (`let x = x + 1;`)**: Declares a *new* variable with the same name, even changing its type (e.g., `String` → `usize`), while keeping the result immutable!

**Analogy:** `let` is writing in **ink** (safe, permanent). `let mut` is writing in **pencil** (only used when you explicitly plan to erase and rewrite). Shadowing is putting a **new sticky note** on top of an old one with the parsed value.

### 2. Why It Is Required (What Breaks Without It)
- **Accidental state mutation:** In large functions, someone mutates `total` or `user_id` 40 lines down, breaking assumptions silently.
- **Safe type conversions:** Without shadowing, you invent ugly names like `port_str`, `port_num`, `port_final`.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Marking everything `mut` unnecessarily + ugly variable suffixes):**
```rust
fn main() {
    let mut port_str = "8080";
    let mut port_num: u16 = port_str.parse().unwrap(); // Doesn't need `mut`!
    port_num = 9090; // Accidental mutation allowed!
    println!("{port_num}");
}
```

**✅ GOOD (Immutable by default + clean shadowing):**
```rust
const MAX_PORT: u16 = 65_535; // Compile-time constant, always needs explicit type

fn main() {
    let port = "8080"; // &str
    let port: u16 = port.trim().parse().expect("valid port"); // Shadowed as immutable u16!

    assert!(port <= MAX_PORT);
    println!("Listening on port {port}");
}
```

### 4. Production Best Practices
- Only add `mut` when you genuinely mutate a binding; `rustc` and `clippy` warn you about unused `mut`.
- Prefer `const` for compile-time constants (`SCREAMING_SNAKE_CASE`) and shadowing when parsing/normalizing input variables.

---

## Concept 2: Scalar & Compound Types (`i32`/`u64`/`usize`, `checked_*` Math, Tuples & Arrays)

### 1. What It Is (Plain English + Analogy)
Rust is **statically typed** with explicit bit-widths:
- Signed integers: `i8`, `i16`, `i32` (default), `i64`, `i128`, `isize`
- Unsigned integers: `u8`, `u16`, `u32`, `u64`, `u128`, `usize` (pointer-sized, used for indexing!)
- Floats: `f32`, `f64` (default)
- Compound types: **Tuples** `(i32, &str)` (fixed length, mixed types) and **Arrays** `[i32; 4]` (fixed length, same type, stack-allocated).

**Analogy:** Integers in Python grow infinitely; integers in Rust are **fixed-size shipping containers** (`u8` holds `0..=255`). If you try to cram `256` into a `u8`, **debug builds panic** and **release builds wrap around to `0`** unless you use explicit `checked_add()` / `saturating_add()`!

### 2. Why It Is Required (What Breaks Without It)
- **Silent integer overflow:** In release builds (`--release`), `255u8 + 1` wraps to `0`—causing classic financial/security underflow bugs!
- **Float money bugs:** Just like Python, `0.1_f64 + 0.2_f64 != 0.3_f64`. Use integer cents (`i64`/`u64`) or `rust_decimal` for money!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Unchecked arithmetic on user-controlled sizes):**
```rust
fn calc_total_bad(price_cents: u32, qty: u32) -> u32 {
    price_cents * qty // Wraps silently in --release if it overflows u32!
}
```

**✅ GOOD (`checked_mul` / `saturating_add` + clean tuple destructuring):**
```rust
fn calc_total_safe(price_cents: u64, qty: u64) -> Option<u64> {
    price_cents.checked_mul(qty) // Returns None on overflow instead of wrapping!
}

fn main() {
    let record: (&str, u64, u64) = ("Keyboard", 4_999, 2);
    let (item, price, qty) = record; // Tuple destructuring

    match calc_total_safe(price, qty) {
        Some(total) => println!("{item}: {total} cents"),
        None => println!("Overflow calculating {item}"),
    }

    let status_codes: [u16; 3] = [200, 201, 204];
    println!("First code: {}", status_codes[0]);
}
```

### 4. Production Best Practices
- Use **`checked_*`** (`checked_add`, `checked_mul`) for untrusted/financial math, and **`saturating_*`** for metrics/clamping.
- Store money in **integer minor units** (`i64` / `u64` cents) or `rust_decimal::Decimal`—never `f64`.

---

## Daily Practice Exercise (15 Minutes)

1. Write a program that shadows a `&str` `"  42  "` into a `u32`, then computes `checked_mul(100)` and prints the result.
2. Demonstrate `250u8.saturating_add(20)` vs `250u8.checked_add(20)` and print both outputs.
