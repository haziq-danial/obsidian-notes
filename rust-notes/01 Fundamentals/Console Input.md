---
tags: [rust, fundamentals, io, input]
---

# Console Input

> [!summary] Summary
> Rust reads user input from the terminal through **`std::io::stdin()`**. Because input arrives as raw text, you almost always need to trim whitespace and parse the string into the type you actually want — a two-step process that pairs naturally with Rust's [[Option and Result|Result]] error handling.

## 1. The basic pattern

```rust
use std::io;

fn main() {
    let mut input = String::new();

    println!("Enter your name:");
    io::stdin()
        .read_line(&mut input)
        .expect("Failed to read line");

    println!("Hello, {}!", input.trim());
}
```

Key points:
- `String::new()` — input must be a **mutable** `String` buffer that `read_line` appends into.
- `io::stdin().read_line(&mut input)` — reads until the user presses **Enter**, including the trailing `\n`.
- `.expect("…")` — panics with a message if the read fails (see [[The Question Mark Operator]] for the graceful alternative).
- `.trim()` — strips the leading/trailing whitespace and newline character `\n` left by Enter.

> [!note] Why `&mut input`?
> `read_line` takes a *mutable reference* to your buffer so it can append the new text into it without taking ownership. This is the [[References and Borrowing|borrowing]] system in action — the function borrows the `String` temporarily, writes into it, then gives it back.

## 2. Parsing input to another type

Raw input is always a `String`. Use `.parse()` to convert it, which returns a `Result`:

```rust
use std::io;

fn main() {
    let mut input = String::new();

    println!("Enter a number:");
    io::stdin()
        .read_line(&mut input)
        .expect("Failed to read line");

    let number: i32 = input
        .trim()
        .parse()
        .expect("Please enter a valid number");

    println!("Double: {}", number * 2);
}
```

> [!important] Always trim before parsing
> `"42\n".parse::<i32>()` will **fail** because the newline is not a digit. Call `.trim()` first every time.

## 3. Handling bad input gracefully with `match`

Instead of panicking with `.expect()`, use a `match` on the `Result`:

```rust
use std::io;

fn main() {
    loop {
        let mut input = String::new();
        println!("Enter a number:");

        io::stdin()
            .read_line(&mut input)
            .expect("Failed to read line");

        let number: i32 = match input.trim().parse() {
            Ok(n)  => n,
            Err(_) => {
                println!("Not a valid number, try again.");
                continue;
            }
        };

        println!("You entered: {}", number);
        break;
    }
}
```

This is the standard pattern from **Chapter 2 of The Rust Book** (the guessing game).

## 4. Reading multiple values

Read a line and split it into parts:

```rust
use std::io;

fn main() {
    let mut input = String::new();
    println!("Enter two numbers separated by a space:");
    io::stdin().read_line(&mut input).expect("Failed to read");

    let nums: Vec<i32> = input
        .trim()
        .split_whitespace()
        .map(|s| s.parse().expect("Not a number"))
        .collect();

    println!("Sum: {}", nums[0] + nums[1]);
}
```

## 5. Quick reference

| Task | Code |
|---|---|
| Read a line | `io::stdin().read_line(&mut buf)` |
| Strip newline | `.trim()` |
| Parse to `i32` | `.parse::<i32>()` or `let n: i32 = s.parse()` |
| Handle parse error | `match s.parse() { Ok(n) => …, Err(_) => … }` |
| Split on whitespace | `.split_whitespace()` |

## 6. Where to learn more

| Resource | Section |
|---|---|
| **The Rust Book** | [Chapter 2 — Guessing Game](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html) |
| **std docs** | [`std::io::Stdin`](https://doc.rust-lang.org/std/io/struct.Stdin.html) |

## See also
- [[Variables and Mutability]] — why `mut` is needed for the input buffer
- [[References and Borrowing]] — why `read_line` takes `&mut input`
- [[Option and Result]] — `Result` returned by `read_line` and `parse`
- [[The Question Mark Operator]] — `?` as an alternative to `.expect()`
- [[Data Types]] — the numeric types you can parse into

#rust #fundamentals #io #input
