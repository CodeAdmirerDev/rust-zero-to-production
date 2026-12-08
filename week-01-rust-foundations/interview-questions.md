# Week 1 Top 10 Interview Questions (FAANG/MAANG & Top Indian MNCs)

> **Target Companies:** Google, Amazon, Meta, Microsoft, Cloudflare, Discord, TCS, Infosys, Wipro, Accenture, Deloitte.  
> **How to Practice:** Explain the *why* (what memory bug or runtime cost Rust prevents) in 60–90 seconds before reading the Senior/Architect answer.

---

### 1. What are Rust's 3 Rules of Ownership, and what memory bugs do they prevent at compile time?
*(Asked at: Amazon, Google, Cloudflare, TCS, Infosys)*

- **Beginner Answer:** (1) Every value has one owner, (2) only one owner at a time, (3) when the owner leaves scope, the value is dropped.
- **Senior / Architect Depth:** Ownership implements deterministic **RAII** (Resource Acquisition Is Initialization) checked statically at compile time. Because only one variable owns a heap allocation and `drop()` runs once at scope exit, Rust eliminates **double-free**, **use-after-free**, and **dangling pointers** with zero garbage collector and zero runtime overhead.

---

### 2. Explain the difference between `Move`, `Copy`, and `Clone` in Rust.
*(Asked at: Microsoft, Meta, Wipro, Accenture)*

- **Beginner Answer:** `Copy` (like `i32`, `bool`) makes an automatic cheap bitwise copy on assignment; `Move` (like `String`, `Vec`) transfers ownership and invalidates the old variable; `Clone` is an explicit `.clone()` deep copy.
- **Senior / Architect Depth:** Types that own heap resources or implement `Drop` **cannot** implement `Copy` (since bitwise copying a heap pointer would cause a double-free). Making `.clone()` explicit makes heap allocations visible in code reviews—unlike C++ copy constructors, which silently allocate behind your back.

---

### 3. What is the "Aliasing XOR Mutability" rule in Rust Borrowing? Why does it prevent data races?
*(Asked at: Google, Discord, Amazon, Deloitte)*

- **Beginner Answer:** You can have either multiple immutable references (`&T`) OR one mutable reference (`&mut T`), never both at the same time.
- **Senior / Architect Depth:** A **data race** requires 3 conditions: (1) two+ pointers to the same memory, (2) at least one is writing, (3) unsynchronized access. Rust's borrow checker statically forbids (1) + (2) simultaneously—preventing both **single-threaded iterator invalidation** (reallocating a `Vec` while holding `&vec[0]`) and **multi-threaded data races** at compile time.

---

### 4. What is the difference between `String` and `&str`? Why should function parameters prefer `&str`?
*(Asked at: Amazon, TCS, Infosys, Accenture)*

- **Beginner Answer:** `String` is an owned, growable heap-allocated UTF-8 string; `&str` is a borrowed immutable string slice (`ptr + len`).
- **Senior / Architect Depth:** Accepting `&str` (instead of `&String`) leverages **Deref Coercion** (`&String` automatically coerces to `&str`) AND avoids forcing callers with string literals (`"hello"`, `&'static str`) or substrings to allocate on the heap. Same rule applies to `&[T]` vs `&Vec<T>`.

---

### 5. Why doesn't Rust allow indexing a `String` by integer (`s[0]`)?
*(Asked at: Meta, Bloomberg, Wipro)*

- **Beginner Answer:** Because Rust strings are UTF-8 encoded, where one character can take 1 to 4 bytes, so `s[0]` is ambiguous and could split a multi-byte character.
- **Senior / Architect Depth:** In UTF-8, byte indexing is `O(1)` while Unicode scalar indexing (`nth()` char) is `O(N)`. Refusing `s[0]` prevents silent Unicode corruption and forces developers to choose intentionally between `.bytes()` (`O(1)` raw bytes) and `.chars()` (Unicode scalar values).

---

### 6. How do `Option<T>` and `Result<T, E>` replace `null` and Exceptions? Why is `.unwrap()` discouraged in production?
*(Asked at: Google, Microsoft, Deloitte, Infosys)*

- **Beginner Answer:** `Option<T>` (`Some`/`None`) forces handling missing values; `Result<T, E>` (`Ok`/`Err`) forces handling errors explicitly. `.unwrap()` panics and crashes on `None`/`Err`.
- **Senior / Architect Depth:** Making absence and failure part of the **type signature** eliminates hidden `NullPointerException`s and invisible exception control flow. In production services, `.unwrap()` on untrusted input is a **Denial-of-Service (DoS) panic vector**; instead propagate errors cleanly with `?` (`clippy::unwrap_used`).

---

### 7. What are Non-Lexical Lifetimes (NLL)?
*(Asked at: Senior Rust rounds at Cloudflare, Amazon)*

- **Beginner Answer:** NLL means a borrow ends at the **last line where the reference is actually used**, rather than waiting until the closing `}` of the block.
- **Senior / Architect Depth:** Before NLL (Rust 2018), borrows lasted until the end of the lexical `{ ... }` scope, forcing awkward artificial blocks just to mutate a `Vec` after reading from it. NLL tracks control-flow liveness so `let r = &v[0]; println!("{r}"); v.push(1);` compiles cleanly because `r` is never used after `println!`.

---

### 8. What happens on Integer Overflow in Rust `debug` vs `release` builds, and how do you handle it safely?
*(Asked at: Fintech/Crypto Rust rounds, Amazon, TCS Digital)*

- **Beginner Answer:** Debug builds panic on overflow; `--release` builds wrap around using two's complement.
- **Senior / Architect Depth:** Relying on default `+`/`*` in `--release` for financial or buffer-size math causes silent wrap-around bugs. Rust forces explicit intent via **`checked_add()`** (returns `Option`), **`saturating_add()`** (clamps at `MAX`), **`overflowing_add()`** (returns `(val, bool)`), or **`wrapping_add()`** (explicit wrap).

---

### 9. Why does Rust have both Expressions and Statements, and what does a trailing semicolon `;` do?
*(Asked at: Infosys, Wipro, Entry-to-Mid Rust rounds)*

- **Beginner Answer:** Expressions evaluate to a value; adding `;` turns an expression into a statement that returns `()` (unit).
- **Senior / Architect Depth:** Expression-oriented syntax (`let x = if cond { 1 } else { 2 };`, `loop { break val; }`) eliminates uninitialized mutable variables (`let x;`) and reduces state bugs, while `()` (zero-sized type, 0 bytes at runtime) acts as a type-safe void.

---

### 10. How does Rust achieve "Zero-Cost Abstractions" without a Garbage Collector?
*(Asked at: Google, Meta, Systems Engineering rounds)*

- **Beginner Answer:** High-level features (iterators, `Option`, generics, ownership) compile down to the same fast machine code as hand-written C, with no GC pauses.
- **Senior / Architect Depth:** (1) Ownership + `Drop` frees memory deterministically at compile-time-inserted drop points (zero GC overhead), (2) `Option<&T>` uses **null-pointer optimization** (0 extra bytes over `&T`!), and (3) generics/iterators monomorphize and inline via LLVM, matching raw C loops in assembly output.
