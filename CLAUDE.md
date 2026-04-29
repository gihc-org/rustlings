# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is a local Rustlings workspace — a collection of small Rust exercises meant to be solved one at a time. Each exercise contains a compiler or logic error that must be fixed.

## Commands

Run the interactive Rustlings watcher (shows current exercise, recompiles on save):
```
rustlings
```

Compile and run a single exercise directly:
```
cargo run --bin <exercise_name>
# e.g. cargo run --bin primitive_types3
```

Check a single exercise with Clippy (same as what rust-analyzer uses):
```
cargo clippy --profile test --bin <exercise_name>
```

## Structure

- `exercises/` — exercises to solve, organized by topic (`00_intro` through `23_conversions` plus `quizzes/`)
- `solutions/` — reference solutions (same filenames, `_sol` suffix in Cargo.toml)
- `.rustlings-state.txt` — tracks which exercises are done; **do not edit manually**
- `Cargo.toml` — every exercise and solution is registered as a separate `[[bin]]` entry

## Exercise pattern

Each exercise file contains:
- A `// TODO:` comment indicating what needs to be fixed or implemented
- Either a compile error or a failing assertion/panic

The fix is always confined to the single exercise file. Do not modify files in `solutions/`.

## Lint rules (enforced in Cargo.toml)

- `unsafe_code` — forbidden
- `todo!()` macro — forbidden (exercises must not leave `todo!()` calls)
- `empty_loop` / `infinite_loop` — forbidden
- `dead_code` — allowed (unavoidable in some exercises)

## Raw string literals i Rust

En raw string starter med `r#"` og slutter med `"#`. Alt imellem fortolkes bogstaveligt — ingen escape-sekvenser:

```rust
let s = r#"Han sagde "hej" og \ det var det"#;
```

Antallet af `#` kan øges hvis strengen selv indeholder `"#`:

```rust
let s = r##"dette indeholder "# men det er ok"##;
```

Nyttigt ved JSON, regex eller Windows-stier hvor mange backslashes/anførselstegn ellers skulle escapes.

## Arrays i Rust

Et array har fast størrelse og alle elementer skal have samme type:

```rust
let a = [1, 2, 3];          // array med 3 elementer
let b = [0; 100];           // 100 nuller (repeat-syntaks)
let c: [i32; 5] = [1,2,3,4,5]; // med eksplicit type
```

Repeat-syntaksen `[værdi; antal]` er nyttig når man skal oprette et stort array hurtigt.

## Exercise order (from .rustlings-state.txt)

The watcher tracks progress sequentially. The current exercise is the first unchecked entry in `.rustlings-state.txt`. Completed exercises appear above it in that file.
