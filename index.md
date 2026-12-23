# `NO_GRAPHICS`

### Last updated: {{ updated }}

*Heavily inspired by [no-color.org](https://no-color.org) and [force-color.org](https://force-color.org).*

Command-line programs can have complex graphical output beyond pure text by default. While some developers and users obviously prefer this additional visual structure, some users don’t (and some *can't*). Unfortunately, every piece of software can have a different way of customizing its output and some software has no way at all.

Seeing this growing problem, [Miette](https://github.com/zkat/miette) added a ["'narratable' renderer that's optimized for screen readers"](https://toot.cat/@zkat/115584770971710617) that could be enabled with `NO_GRAPHICS=1`. Seeing how useful it could be if more software supported this we would like to propose the following informal standard based upon it:

> Command-line software which provides output with decorations such as visual delimiters, like Box drawing characters, whitespace or other characters to convey visual information in its output, as well as dynamic content like progress bars or other types of animation by default, should check for a `NO_GRAPHICS` environment variable that, when present and not an empty string (regardless of its value), bias the output towards text-only output suitable for Text-To-Speech and Braille display users or to be piped directly to text files.

By adopting this proposed standard, users that prefer to have plain, readable text output, or that rely on assistive technologies, can export `NO_GRAPHICS=1` to their shell’s environment and automatically obtain suitable output by default in all supported software.

If your software produces text without visual semantics by default, you do not need to bother with this.

If your software implements this standard, please add it to this list by [submitting a pull request](https://github.com/Muscraft/no-graphics/).

We hope that by proposing this environment variable we can signal to application developers the (in many cases unaddressed) need for accessible output.


## Example Output

By default, `cargo check` points at each part of a type error with carets,
dashes, and a connecting line:

```text
error[E0308]: mismatched types
 --> src/main.rs:2:21
  |
2 |     let port: u16 = "8080";
  |               ---   ^^^^^^ expected `u16`, found `&str`
  |               |
  |               expected due to this
```

With `NO_GRAPHICS=1`, `cargo +nightly -Zterm-graphics check` gives the line and column of each part instead:

```text
error E0308: mismatched types
 at src/main.rs:2:21: expected `u16`, found `&str`
  on line 2, column 15: expected due to this
```

## Example Implementation

```rust
fn use_graphics() -> bool {
    std::env::var_os("NO_GRAPHICS").is_none_or(|value| value.is_empty())
}
```

## Frequently Asked Questions

1. **Should `NO_GRAPHICS` also disable color, styling, and hyperlinks?**

   No, `NO_GRAPHICS` only pertains to the use of graphical decorations.

2. **How should configuration files and command-line arguments be processed in the presence of `NO_GRAPHICS`?**

   Configuration files and command-line arguments should take precedence over `NO_GRAPHICS`. This makes it so a user can export `NO_GRAPHICS=1` in their shell and all (supporting) software will default to text output, while still allowing a user to have some software use graphics.

3. Why not just use command-line flags on each program?

   Some programs already provide flags to change how they output content in a way that would satisfy the desires of `NO_GRAPHICS` users, like `rustc`'s `--error-format=short`, but there's no standardization between applications, and explicit flags don't compose nicely in situations where you're not executing the underlying application directly, like when wrapped in scripts or piping from one application to another.

## Libraries supporting `NO_GRAPHICS`

| Software | Language | Description | Date / Version Supported |
|:-|:-|:-|:-|
| [miette](https://github.com/zkat/miette) | Rust | Diagnostics for errors | [2022-02-18 / 4.0.1](https://github.com/zkat/miette/commit/9dcce5f1bdd76e7564d604ab8b87bbc7caad310a) |

## Software supporting `NO_GRAPHICS`

| Software | Description | Date / Version Supported |
|:-|:-|:-|
| [Cargo](https://doc.rust-lang.org/cargo/) | Rust package manager, with `-Zterm-graphics` | [2026-11-18 / nightly](https://github.com/rust-lang/cargo/pull/17735) |

## Libraries supporting disabling graphics {#other}

| Software | Method |
|:-|:-|
| [annotate-snippets](https://github.com/rust-lang/annotate-snippets-rs) | `Renderer::no_graphics(true)` ([Docs](https://docs.rs/annotate-snippets/0.12.17/annotate_snippets/renderer/struct.Renderer.html#method.no_graphics)) |

## Software supporting disabling graphics {#other}

| Software | Method |
|:-|:-|
| [rustc](https://doc.rust-lang.org/rustc/) | `rustc +nightly --error-format=human-no-graphics` ([Pull request](https://github.com/rust-lang/rust/pull/165708)) |ly --error-format=human-no-graphics` ([Pull request](https://github.com/rust-lang/rust/pull/165708)) |
