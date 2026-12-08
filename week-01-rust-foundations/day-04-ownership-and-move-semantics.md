# Day 04: Ownership, Stack vs Heap, Move Semantics & `Copy` vs `Clone`

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Master Rust's core superpower—Ownership—so you understand *why* values move, when `Drop` frees memory deterministically, and `Copy` vs `Clone`.

---

## Concept 1: The 3 Rules of Ownership (Stack vs Heap & RAII `Drop`)

### 1. What It Is (Plain English + Analogy)
Every value in Rust obeys **3 strict rules**, checked at compile time:
1. Each value has **one single owner** (a variable).
2. There can only be **one owner at a time**.
3. When the owner goes out of scope `}`, Rust automatically calls `drop()` and **frees the memory immediately** (deterministic RAII—no GC needed!).

- **Stack:** Fixed-size, super-fast LIFO memory (`i32`, `bool`, `[u8; 4]`).
- **Heap:** Dynamically sized memory (`String`, `Vec<T>`), managed via a pointer/length/capacity on the stack pointing to a heap buffer.

**Analogy:** Think of a **physical house key** (`String` on the heap). Only **one person** owns the key at a time. When you hand the key to a friend (**Move**), you no longer have it—so you can't accidentally unlock the house after the city demolishes it (**use-after-free**), and two people can't demolish it twice (**double-free**)!

### 2. Why It Is Required (What Breaks Without It)
In C/C++, two pointers pointing to the same heap buffer can cause:
- **Double-free** (security vulnerability / crash).
- **Use-after-free** (reading freed memory—#1 source of browser/OS CVEs).
Rust's ownership rules eliminate **both** at compile time with **zero runtime cost**.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Trying to use a `String` after Ownership moved):**
```rust
fn main() {
    let s1 = String::from("prod-token");
    let s2 = s1; // Ownership MOVES from s1 to s2!

    // Compile Error: borrow of moved value: `s1`!
    // println!("s1 = {s1}");
    println!("s2 = {s2}");
}
```

**✅ GOOD (Understanding Move vs `Copy` vs explicit `Clone`):**
```rust
fn consume_message(msg: String) {
    println!("Consumed: {msg}");
} // `msg` is dropped & heap memory freed right here!

fn main() {
    // 1. Stack-only types implement `Copy` (cheap bitwise copy)
    let x = 42;
    let y = x; // Copied, NOT moved! Both x and y remain valid.
    println!("Copy types: x={x}, y={y}");

    // 2. Heap types (`String`, `Vec`) MOVE by default
    let msg = String::from("hello");
    let msg_backup = msg.clone(); // Explicit deep heap copy when truly needed
    consume_message(msg);         // `msg` moved into function and dropped
    println!("Backup still alive: {msg_backup}");
}
```

**Visual Ownership Table:**

| Type | Memory Location | Assignment `b = a` | `a` usable after? |
| :--- | :--- | :--- | :--- |
| `i32`, `bool`, `f64`, `char` | Stack | **Copy** (bitwise) | ✅ Yes |
| `String`, `Vec<T>`, `Box<T>` | Stack header + Heap buffer | **Move** (ownership transfer) | ❌ No (compile error!) |
| `a.clone()` | New Heap allocation | **Deep Clone** | ✅ Yes (costs allocation) |

### 4. Production Best Practices
- **Don't spam `.clone()`** just to silence the compiler—first ask: *"Can this function just **borrow** `&str` or `&T` instead of taking ownership?"* (Covered on Day 05!).
- Remember that `drop()` runs deterministically in reverse order at `}`—this also automatically closes files, sockets, and releases `Mutex` locks!

---

## Daily Practice Exercise (15 Minutes)

1. Write a function `take_ownership(s: String)` and call it with a `String`. Try printing the `String` afterward to observe the exact compiler error (`E0382`).
2. Fix it two ways: (a) using `.clone()`, and (b) returning ownership `(String, usize)` from the function.
3. Verify that `i32` and `(i32, bool)` are `Copy` and don't move on assignment.
