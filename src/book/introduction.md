# Rust via Desugarings

This book aims to be an **accessible**, **executable** and **complete** specification of the [Rust
language](https://rust-lang.org).

It proposes to explain the meaning of a piece of Rust code by successively desugaring it
into a simpler subset of Rust.
At the end of this process we reach a subset simple enough that it can be described
formally.

To get started, see [the guide](./guide.md).

## Context and Goals

The official definition of "what Rust is" is the [Rust
Reference][Reference].
It is written in natural language, which means it cannot be automatically checked for correctness,
and has to trade off precision against legibility.

As Rust is gaining popularity and being relied on for foundational software around the world,
this approach is starting to show its limits.
We propose that an ideal specification for Rust would be:
- Understandable by non-experts;
- Executable, so we can unambiguously evaluate it;
- Easy to evolve, so it can be at the heart of language evolution.

The current Reference succeeds at the first point only.
Following [MiniRust], we propose that the right medium to achieve this is [literate
code](https://en.wikipedia.org/wiki/Literate_programming).
This book is our attempt to build a specification that succeeds at these three criteria.


## Status and Roadmap

This book is being developed as part of the [End-to-End Executable
Specification](https://goals.rust-lang.org/2026/executable-spec.html) project goal.

It is currently in early draft form:
most of the contents is
an outline of the desugaring of function bodies, and is written in natural language.
We have started experimenting with writing passes as literate Rust,
but this is early stages.

The next milestones will be to complete the outline to support all basic items like traits
and types,
then to get some non-trivial programs supported end-to-end, with e.g.
a bit of type inference going on.

After that, we envision the following rough stages:
- Stage 1 has all the passes laid out in natural language in a way that covers all the stable
  language features;
- Stage 2 has each pass implemented in literate Rust and able to work for the easy 80% of cases;
- Stage 3 has each pass fuzzed against rustc and handles tricky edge cases;
- Stage 4 has each pass validated by the owning team (t-lang, t-types, t-opsem, etc) as matching the
  guarantees they want to give about this part of the language.

<!-- ## Caveats -->

<!-- In order for each step to produce valid and understandable Rust code, I took the liberty to assume -->
<!-- the existence of a whole bunch of language features that don't exist in real Rust. -->
<!-- See the [Extra Language Features](language-features.md) chapter for details. -->

<!-- While I do my best to be precise and correct, this is just a fun project I'm doing with my current -->
<!-- knowledge of Rust. This book will contain mistakes, imprecisions and omissions; feel free to [open an -->
<!-- issue](https://github.com/Nadrieril/rust-via-desugarings/issues) or PR if you notice any! -->

<!-- Sections that are part of this experiment are indicated by a ▶️ symbol. -->

## Relationship with Other Specification Efforts

- [MiniRust] is the main inspiration for this work. We are squarely based on it: we use it as the
  semantics of our final language.
- [a-mir-formality](https://github.com/rust-lang/a-mir-formality) focuses on specifying the type and
  trait system; to a large extent it is complementary to this book: we won't specify the how of
  type/trait/borrow inference, only criteria for what counts as valid inference. Hence the two may
  work well together; we'll work to integrate them in some way.

## LLM Disclaimer and Policy

The repo contains two kinds of contents: "content" and "tooling and infrastructure".

We use LLMs heavily for the tooling (`./tools`) and specific parts of the book logic such as
pretty-printing and the MiniRust lowering (for now). These parts are explicitly identified as such.
These are only lightly reviewed, the goal is to be able to make progress on the meat of the book.

Outside of these explicitly identified sections,
the contents of the book itself are carefully human-crafted.
LLMs assistance is permitted, but with care.
This is a book made to be read by humans, with emphasis on
clear mental models; it is also a social object, meant
to coordinate understanding.
For these reasons, careful human authorship is demanded.

This policy may evolve as needed, in service of the book.

[MiniRust]: https://github.com/minirust/minirust
[Reference]: https://doc.rust-lang.org/reference/introduction.html
