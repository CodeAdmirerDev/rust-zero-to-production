# Day 03: Functions, Expressions vs Statements & Control Flow

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Think in Rust's expression-oriented style, understand the semicolon rule (`;` vs no `;`), and use `if`, `loop`, `while`, and `for` cleanly.

---

## Concept 1: Expressions vs Statements (The Semicolon Rule)

### 1. What It Is (Plain English + Analogy)
In Rust, almost everything is an **expression** that evaluates to a value (`5 + 6`, `if ... { ... } else { ... }`, `{ ... }`).
- **No semicolon (`;`):** Returns the value of that expression.
- **With semicolon (`;`):** Turns an expression into a **statement**, discarding the value and returning `()` (the unit type, similar to `void`/`None`).

**Analogy:** Putting a `;` at the end of the last line of a Rust block is like **putting a lid on a coffee cup and throwing the coffee away**—all that comes out is an empty cup `()`.

### 2. Why It Is Required (What Breaks Without It)
New Rust developers frequently get `mismatched types: expected i32, found ()` solely because they accidentally added a `;` on the last line of a function!

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Trailing semicolon turns return value into `()` + C-style `return` noise):**
```rust
// Won't compile: expected `i32`, found `()`!
// fn add_bad(a: i32, b: i32) -> i32 {
//     a + b;
// }
```

**✅ GOOD (Idiomatic implicit tail-expression return):**
```rust
fn add(a: i32, b: i32) -> i32 {
    a + b // No semicolon = returned!
}

fn clamp_port(port: i32) -> i32 {
    if port < 1024 {
        return 1024; // Early return uses `return`
    }
    port // Normal exit uses tail expression
}

fn main() {
    let sum = add(10, 20);
    println!("sum={sum}, port={}", clamp_port(80));
}
```

### 4. Production Best Practices
- Use **`return`** only for **early exits / guard clauses**; use the **tail expression** (no semicolon) at the end of functions (`clippy::needless_return`).

---

## Concept 2: Expression-Based `if`, `loop` with Values, `while`, and `for`

### 1. What It Is (Plain English + Analogy)
- **`if` is an expression:** `let discount = if is_vip { 20 } else { 0 };` (no ternary `?:` needed in Rust!).
- **`loop`:** Infinite loop that can **return a value** via `break value;`.
- **`for x in iter`:** Safe, bounds-check-free iteration over ranges (`0..5`, `0..=5`) or collections.

**Analogy:** `for i in 0..arr.len()` with `arr[i]` is like walking blindfolded and asking "is step `i` still on the bridge?" on every step (bounds checks). `for item in &arr` is walking on a guided rail—guaranteed safe and often faster!

### 2. Why It Is Required (What Breaks Without It)
- Manual index loops (`for i in 0..items.len()`) trigger runtime bounds checks and risk off-by-one panics (`index out of bounds`).
- In Rust, `if` conditions **must** be strictly `bool`—no truthiness (`if count { ... }` is a compile error, preventing C/JS truthiness bugs!).

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Manual indexing + mutable uninitialized variable):**
```rust
fn main() {
    let nums = [10, 20, 30];
    for i in 0..nums.len() { // Manual indexing!
        println!("{}", nums[i]);
    }

    let label; // Unnecessary two-step init
    if nums.len() > 2 {
        label = "large";
    } else {
        label = "small";
    }
    println!("{label}");
}
```

**✅ GOOD (`if` expression + `enumerate()` + `loop` returning value):**
```rust
fn main() {
    let nums = [10, 20, 30];

    // 1. Direct iteration with enumerate()
    for (idx, val) in nums.iter().enumerate() {
        println!("#{idx}: {val}");
    }

    // 2. `if` as an expression
    let label = if nums.len() > 2 { "large" } else { "small" };
    println!("Size: {label}");

    // 3. `loop` returning a retry result
    let mut attempts = 0;
    let connected_attempt = loop {
        attempts += 1;
        if attempts == 3 {
            break attempts; // Returns `3` from `loop`!
        }
    };
    println!("Connected on attempt {connected_attempt}");
}
```

### 4. Production Best Practices
- Prefer `for item in items.iter()` (or `&items`) over `for i in 0..items.len()`.
- Use `..=` for inclusive ranges (`1..=10`) and `..` for exclusive (`0..10`).

---

## Daily Practice Exercise (15 Minutes)

1. Write a function `classify_temp(c: i32) -> &'static str` using an `if / else if / else` expression (no `return` keyword).
2. Use a `loop` with `break value;` to find the first power of `2` greater than `1000`.
