# Week 1 Practice Labs: Rust Foundations & Ownership (Easy → Medium → Difficult)

> **Instructions:** Create a Cargo project (`cargo new week1_labs && cd week1_labs`). Solve all three labs and verify `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` pass before moving to Week 2.

---

## Lab 1 (Easy): Log Line Normalizer & Level Classifier

### Real-World Scenario
You receive raw log lines with messy whitespace and lowercase levels (`"  warn | disk 80%  "`, `"error | db timeout"`, `"   "`). Write a Rust function that:
1. Skips empty/whitespace-only lines.
2. Parses the level into an `enum LogLevel { Info, Warn, Error, Unknown }` using `match`.
3. Formats normalized output as `"[WARN] disk 80%"` without panicking on malformed lines (no `.unwrap()`!).

### Step-by-Step Tips to Solve
1. Define `#[derive(Debug, PartialEq, Eq)] enum LogLevel { Info, Warn, Error, Unknown }`.
2. Write `fn normalize_line(raw: &str) -> Option<String>`.
3. Trim `raw`; if empty, return `None`.
4. Use `raw.split_once('|')`—which safely returns `Option<(&str, &str)>`!
5. Match `level.trim().to_ascii_uppercase().as_str()` to `"INFO" | "WARN" | "ERROR"`.

### Definition of Done
- [ ] Zero `.unwrap()` or `.expect()` in production functions.
- [ ] Accepts `&str` (not `&String`).
- [ ] Empty or malformed lines without `'|'` return `None` cleanly.
- [ ] `cargo clippy -- -D warnings` passes with 0 warnings.

---

## Lab 2 (Medium): Safe Bank Ledger with Checked Math & `Result`

### Real-World Scenario
Build a `LedgerAccount` struct storing `owner: String` and `balance_cents: u64` (private fields!) with:
1. `new(owner: &str, initial_cents: u64) -> Result<Self, LedgerError>`
2. `deposit(&mut self, cents: u64) -> Result<u64, LedgerError>` using `checked_add` (returns `Overflow` error if `u64` overflows!).
3. `withdraw(&mut self, cents: u64) -> Result<u64, LedgerError>` returning `InsufficientFunds` if `cents > balance_cents`.
4. A custom `#[derive(Debug, PartialEq, Eq)] enum LedgerError { EmptyOwner, ZeroAmount, InsufficientFunds, Overflow }`.

### Step-by-Step Tips to Solve
1. Keep `owner` and `balance_cents` private so external code cannot bypass `deposit`/`withdraw`.
2. In `deposit`, use `self.balance_cents.checked_add(cents).ok_or(LedgerError::Overflow)?`.
3. In `withdraw`, use `self.balance_cents.checked_sub(cents).ok_or(LedgerError::InsufficientFunds)?`.
4. Write `#[test]` unit tests covering valid deposit/withdraw, `InsufficientFunds`, `ZeroAmount`, and `Overflow` (`u64::MAX`).

### Definition of Done
- [ ] Integer overflow is impossible (uses `checked_add` / `checked_sub`).
- [ ] All error cases return `Err(LedgerError::...)` without panicking.
- [ ] `cargo test` passes all unit tests.

---

## Lab 3 (Difficult): Zero-Copy Slice CSV Line Validator & State Machine

### Real-World Scenario
You are building a high-speed parser for `order_id,sku,qty,price_cents` lines without allocating unnecessary `String`s during validation:
1. Define `#[derive(Debug, PartialEq, Eq)] struct ValidOrder<'a> { order_id: &'a str, sku: &'a str, qty: u32, price_cents: u64 }` (borrowing slices directly from the input line!).
2. Or, if you prefer owned data first, use `String` fields and return `Result<Order, ParseError>` with exact line-level error variants:
   `enum ParseError { WrongColumnCount { found: usize }, EmptyField(&'static str), InvalidNumber(&'static str), Overflow }`.
3. Process a multi-line `&str` input, collect valid orders into `Vec<Order>` and rejected `(line_number, ParseError)` pairs into `Vec<(usize, ParseError)>`, and print a summary report.

*(Tip: Try the owned `String` version first; if you want a bonus challenge, try borrowing `&'a str` slices!)*

### Step-by-Step Tips to Solve
1. Iterate lines with `input.lines().enumerate()`.
2. Skip blank lines (`if line.trim().is_empty() { continue; }`).
3. Split by `','` into a `Vec<&str>`: if `cols.len() != 4`, return `Err(ParseError::WrongColumnCount { found: cols.len() })`.
4. Validate `qty > 0` and `price_cents > 0`, and compute `qty as u64` `.checked_mul(price_cents)` to ensure total order value doesn't overflow.

### Definition of Done
- [ ] Handles malformed column counts, non-numeric quantities, zero values, and `u64` overflow cleanly.
- [ ] Uses `match` and `?` operator cleanly (zero `.unwrap()`).
- [ ] `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test` all pass.
