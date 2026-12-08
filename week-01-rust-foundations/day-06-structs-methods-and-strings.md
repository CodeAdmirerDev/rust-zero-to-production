# Day 06: Structs, Methods (`impl`) & `String` vs `&str`

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Model domain entities with `struct` and `impl` blocks, and master Rust's two string types (`String` vs `&str`) without fighting the compiler.

---

## Concept 1: Structs, Constructors (`new`) & `impl` Methods

### 1. What It Is (Plain English + Analogy)
A **`struct`** groups named fields together (like a class's data), and an **`impl`** block attaches methods and associated functions (`Self::new(...)`) to it.
Notice Rust separates data (`struct`) from behavior (`impl`) and **has no inheritance**—favoring composition and traits instead.

Methods take one of three `self` receivers:
- `&self`: Read-only borrow (most common).
- `&mut self`: Mutates the struct.
- `self`: Consumes/moves the struct (great for builders or state transitions!).

**Analogy:** A `struct` is a **blueprint of a bank vault** (data fields). An `impl` block is the **instruction manual** (methods) attached to it. `&self` looks through the glass, `&mut self` updates the ledger, and `self` melts the vault down after one final use.

### 2. Why It Is Required (What Breaks Without It)
- **Public field invariant leaks:** Making `balance: i64` `pub` lets any caller set `account.balance = -500` directly. Keeping fields private and exposing `new()` + methods enforces invariants at compile/construction time.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (All fields `pub`, no invariants, taking `String` when `&str` suffices):**
```rust
pub struct UserBad {
    pub email: String, // Anyone can set `email = ""`!
}
```

**✅ GOOD (Encapsulated fields + `#[derive(Debug)]` + `Self::new` + `&self`/`&mut self`):**
```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ApiKey {
    prefix: String,
    active: bool,
}

impl ApiKey {
    /// Associated constructor function (no `self` parameter)
    pub fn new(prefix: &str) -> Result<Self, &'static str> {
        let cleaned = prefix.trim();
        if cleaned.is_empty() {
            return Err("prefix cannot be empty");
        }
        Ok(Self {
            prefix: cleaned.to_string(),
            active: true,
        })
    }

    /// Read-only method (`&self`)
    pub fn is_active(&self) -> bool {
        self.active
    }

    /// Mutating method (`&mut self`)
    pub fn revoke(&mut self) {
        self.active = false;
    }
}

fn main() {
    let mut key = ApiKey::new("pk_live").expect("valid prefix");
    println!("Created: {key:?} | active={}", key.is_active());
    key.revoke();
    println!("After revoke: active={}", key.is_active());
}
```

---

## Concept 2: `String` vs `&str` (UTF-8 String Mastery)

### 1. What It Is (Plain English + Analogy)
- **`String`**: Owned, heap-allocated, growable UTF-8 text buffer (`ptr + len + cap`).
- **`&str`**: Borrowed immutable view (slice) into UTF-8 bytes (`ptr + len`), e.g., string literals `"hello"` (`&'static str`) or a slice of a `String`.

**Analogy:** `String` is **owning a notebook** (you can write more pages in it and must throw it away when done). `&str` is **reading someone else's notebook** over their shoulder.

### 2. Why It Is Required (What Breaks Without It)
- **UTF-8 indexing panic:** In Python/C, `s[0]` returns a character/byte. In Rust, `s[0]` is a **compile error**! Why? Because UTF-8 characters (`"é"`, `"🚀"`) take 1 to 4 bytes—byte-indexing could slice a character in half and corrupt text! Use `.chars()` or `.bytes()` explicitly.

### 3. Visual Comparison Table

| Type | Ownership | Mutable? | Where it lives | When to use |
| :--- | :--- | :--- | :--- | :--- |
| `String` | Owned | Yes (if `mut`) | Heap | Struct fields, building/returning new text |
| `&str` | Borrowed | No | Stack view -> Heap/Binary | Function parameters (`fn greet(name: &str)`) |

### 4. Production Best Practices
- Accept **`&str`** in function parameters (a `&String` automatically deref-coerces to `&str`!).
- Store **`String`** in `struct` fields when the struct needs to own its data (avoiding lifetime complexity in Week 1).
- Always derive `#[derive(Debug)]` on structs so they print cleanly in logs and tests.

---

## Daily Practice Exercise (15 Minutes)

1. Create a `ServerConfig` struct with private `host: String` and `port: u16` fields, a `new(host: &str, port: u16) -> Result<Self, &'static str>` constructor, and a `address(&self) -> String` method returning `format!("{}:{}", self.host, self.port)`.
2. Derive `Debug, Clone, PartialEq, Eq` and test it in `main()`.
