---
tags: [rust, fundamentals, io, file]
---

# File I/O

> [!summary] Summary
> Rust handles file I/O through `std::fs` for simple one-shot operations and `std::io` traits (`Read`, `Write`, `BufRead`) for streaming or buffered work. All file operations return a `Result`, making errors explicit and impossible to silently ignore — the same error-handling story as the rest of Rust.

## 1. Reading a whole file at once

The simplest path: `fs::read_to_string` reads an entire file into a `String` in one call.

```rust
use std::fs;

fn main() {
    let contents = fs::read_to_string("hello.txt")
        .expect("Could not read file");

    println!("{}", contents);
}
```

Use `fs::read` instead when you need raw bytes (`Vec<u8>`) rather than UTF-8 text:

```rust
let bytes: Vec<u8> = fs::read("data.bin").expect("Could not read file");
```

> [!note] When to use one-shot reads
> `read_to_string` and `read` load the entire file into memory. That's fine for small config files, templates, or data files. For large files (logs, CSVs, multi-GB datasets), use a buffered reader (§3) to process the file line-by-line without loading it all at once.

## 2. Writing a whole file at once

`fs::write` creates or **overwrites** a file with a byte slice or string in one call:

```rust
use std::fs;

fn main() {
    fs::write("output.txt", "Hello, file!\n")
        .expect("Could not write file");
}
```

> [!warning] `fs::write` always overwrites
> If the file already exists, its contents are replaced entirely. To append to an existing file, open it with `OpenOptions` (§5).

## 3. Buffered reading — `BufReader`

For large files, wrap a `File` in a `BufReader` and iterate line-by-line. This reads one chunk at a time from the OS rather than loading everything into memory:

```rust
use std::fs::File;
use std::io::{self, BufRead, BufReader};

fn main() -> io::Result<()> {
    let file = File::open("hello.txt")?;
    let reader = BufReader::new(file);

    for line in reader.lines() {
        let line = line?;         // each line() returns a Result<String>
        println!("{}", line);
    }

    Ok(())
}
```

Key points:
- `File::open` returns `Result<File>` — the `?` operator propagates errors up (see [[The Question Mark Operator]]).
- `BufReader::new(file)` wraps the file with an internal buffer; OS reads happen in larger chunks, not byte-by-byte.
- `reader.lines()` is an iterator of `Result<String>` — the inner `?` unwraps each line or propagates an error.
- Returning `io::Result<()>` from `main` lets `?` work at the top level.

## 4. Buffered writing — `BufWriter`

Similarly, wrap a `File` in a `BufWriter` to batch small writes into fewer, larger OS calls:

```rust
use std::fs::File;
use std::io::{self, BufWriter, Write};

fn main() -> io::Result<()> {
    let file = File::create("output.txt")?;   // creates or truncates
    let mut writer = BufWriter::new(file);

    writeln!(writer, "Line one")?;
    writeln!(writer, "Line two")?;

    writer.flush()?;   // ensure buffered bytes are written to disk
    Ok(())
}
```

> [!important] Always flush a `BufWriter`
> `BufWriter` holds data in memory until its buffer is full or it is explicitly flushed. If you drop a `BufWriter` without flushing and a flush fails, **the error is silently swallowed**. Call `.flush()?` before the writer is dropped to guarantee all bytes reach the file.

## 5. Fine-grained control — `OpenOptions`

`OpenOptions` lets you choose exactly how to open a file: read, write, append, create, truncate, or any combination:

```rust
use std::fs::OpenOptions;
use std::io::Write;

fn main() {
    let mut file = OpenOptions::new()
        .append(true)       // don't truncate — start writing at the end
        .create(true)       // create the file if it doesn't exist
        .open("log.txt")
        .expect("Could not open file");

    writeln!(file, "New log entry").expect("Write failed");
}
```

| Method | Effect |
|---|---|
| `.read(true)` | Open for reading |
| `.write(true)` | Open for writing (truncates by default) |
| `.append(true)` | Write at end of file; implies `.write(true)` |
| `.create(true)` | Create the file if it does not exist |
| `.create_new(true)` | Create the file; **fail** if it already exists |
| `.truncate(true)` | Truncate to zero length on open |

## 6. The `Read` and `Write` traits

`File`, `BufReader`, `BufWriter`, `Vec<u8>`, and even `&[u8]` all implement the same `std::io::Read` / `std::io::Write` traits. Functions that accept `impl Read` or `impl Write` work with any of them — a key pattern for testability:

```rust
use std::io::{self, Read, Write};

fn copy_content(mut source: impl Read, mut dest: impl Write) -> io::Result<()> {
    let mut buf = String::new();
    source.read_to_string(&mut buf)?;
    dest.write_all(buf.as_bytes())?;
    Ok(())
}

// Works with files:
// copy_content(File::open("a.txt")?, File::create("b.txt")?)?;

// Also works with in-memory buffers — no disk needed in tests:
// copy_content("hello".as_bytes(), &mut Vec::new())?;
```

> [!tip] Prefer `impl Read` / `impl Write` in function signatures
> Accepting a trait object instead of a concrete `File` makes your function testable with in-memory `&[u8]` / `Vec<u8>` buffers — no temporary files required in your test suite.

## 7. `stdout` and `stderr`

`println!` / `print!` write to stdout; `eprintln!` / `eprint!` write to stderr. For high-throughput output, lock stdout explicitly to avoid per-call locking overhead:

```rust
use std::io::{self, Write};

fn main() {
    let stdout = io::stdout();
    let mut handle = stdout.lock();   // holds the lock for the whole block

    for i in 0..1000 {
        writeln!(handle, "{}", i).unwrap();
    }
}
```

## 8. Quick reference

| Task | Code |
|---|---|
| Read whole file to `String` | `fs::read_to_string("f.txt")?` |
| Read whole file to bytes | `fs::read("f.bin")?` |
| Write / overwrite file | `fs::write("f.txt", data)?` |
| Buffered line-by-line read | `BufReader::new(File::open("f.txt")?).lines()` |
| Buffered write | `BufWriter::new(File::create("f.txt")?)`  + `writeln!` + `.flush()?` |
| Append to existing file | `OpenOptions::new().append(true).create(true).open("f.txt")?` |
| Write to stderr | `eprintln!("error: {}", msg)` |

## 9. Where to learn more

| Resource | Section |
|---|---|
| **The Rust Book** | [Chapter 12 — An I/O Project](https://doc.rust-lang.org/book/ch12-00-an-io-project.html) |
| **std docs** | [`std::fs`](https://doc.rust-lang.org/std/fs/index.html) · [`std::io`](https://doc.rust-lang.org/std/io/index.html) |

## See also
- [[Console Input]] — reading from the terminal with `std::io::stdin()`
- [[The Question Mark Operator]] — `?` for propagating `io::Result` errors
- [[Option and Result]] — understanding `Result<T, E>` returned by all file operations
- [[Traits]] — how `Read` and `Write` work as abstractions
- [[Error Handling]] — patterns for handling `io::Error`

#rust #fundamentals #io #file
