# Day 05: Borrowing, References (`&T`, `&mut T`), Slices & NLL

> **Week 1 — Foundations** | **Level:** Beginner to Senior Architect  
> **Goal:** Share data without moving or cloning it using references, master the **Aliasing XOR Mutability** rule, and write flexible APIs using slices (`&[T]`, `&str`).

---

## Concept 1: Borrowing & The "Aliasing XOR Mutability" Rule

### 1. What It Is (Plain English + Analogy)
**Borrowing** lets a function read or modify data *without taking ownership*:
- **`&T` (Shared / Immutable Reference):** Many readers allowed simultaneously.
- **`&mut T` (Exclusive / Mutable Reference):** Only **ONE** writer allowed—and **zero** readers at the same time!

**The Golden Borrow Checker Rule (Aliasing XOR Mutability):**
At any point in time, you can have **EITHER**:
- **Any number** of immutable references (`&T`), **OR**
- **Exactly one** mutable reference (`&mut T`), never both!

**Analogy:** Think of a **Google Doc**:
- **Shared (`&T`):** 50 people can have **View-Only** links open at the same time safely.
- **Exclusive (`&mut T`):** Only **one** editor can rewrite a paragraph while locked—otherwise two editors overwrite each other (**data race**) or a reader sees half-deleted text (**iterator invalidation**)!

### 2. Why It Is Required (What Breaks Without It)
- **Iterator invalidation (C++/Java `ConcurrentModificationException`):** Modifying a `Vec` (pushing elements, which may reallocate the heap buffer!) while holding a reference to an element inside it would leave a **dangling pointer** in C++. Rust rejects this at compile time!
- **Data races:** Two threads writing to the same memory without synchronization is impossible in safe Rust because `&mut T` guarantees exclusive access.

### 3. Runnable Example (`❌ BAD` vs `✅ GOOD`)

**❌ BAD (Holding `&T` while taking `&mut T`, or dangling reference):**
```rust
fn main() {
    let mut scores = vec![10, 20, 30];
    let first = &scores[0]; // Shared borrow starts

    // Compile Error: cannot borrow `scores` as mutable because it is also borrowed as immutable!
    // scores.push(40); // Might reallocate `scores` on the heap, invalidating `first`!

    println!("First: {first}"); // `first` last used here
}
```

**✅ GOOD (Non-Lexical Lifetimes (NLL) + clean borrowing):**
```rust
fn append_bonus(scores: &mut Vec<i32>, bonus: i32) {
    scores.push(bonus);
}

fn sum_scores(scores: &[i32]) -> i32 {
    scores.iter().sum()
}

fn main() {
    let mut scores = vec![10, 20, 30];

    let first = &scores[0];
    println!("First score: {first}"); // `first` borrow ENDS right here (NLL)!

    // Now safe to take `&mut scores` because no `&scores` is still in use:
    append_bonus(&mut scores, 40);
    println!("Total: {}", sum_scores(&scores)); // &[i32] slice works on Vec OR arrays!
}
```

---

## Concept 2: Slices (`&[T]` and `&str`)

### 1. What It Is (Plain English + Analogy)
A **slice** is a fat pointer (`pointer + length`) borrowing a contiguous view into a `Vec`, array, or `String` **without copying any bytes**.

**Analogy:** A slice is a **magnifying glass** held over pages 3–5 of a book. You don't tear out or photocopy the pages; you just point at `(start_page, count)`.

### 2. Why It Is Required (What Breaks Without It)
Functions taking `&Vec<i32>` only accept `Vec<i32>`, forcing callers with `[i32; 4]` arrays or sub-ranges to allocate a brand-new `Vec`! Functions taking **`&[i32]`** accept `Vec`, arrays, and sub-slices seamlessly with zero allocation.

### 3. Production Best Practices
- **Parameter Rule:** Always accept **`&[T]`** instead of `&Vec<T>`, and **`&str`** instead of `&String` (`clippy::ptr_arg` enforces this!).
- **Safe slicing:** Prefer `.get(start..end)` over `&s[start..end]` when indices come from untrusted input, because out-of-bounds or mid-UTF-8-char slicing panics!

---

## Daily Practice Exercise (15 Minutes)

1. Write `fn first_word(s: &str) -> &str` that returns the first space-delimited word as a slice without allocating a `String`.
2. Write `fn normalize_all(values: &mut [i32])` that clamps negative numbers in-place to `0`.
3. Test `normalize_all` on both a `Vec<i32>` and a fixed `[i32; 4]` array!
