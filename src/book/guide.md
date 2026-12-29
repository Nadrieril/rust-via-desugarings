# How To Read This Book

The book is divided into three phases:
- [The Language](./language/overview.md.rs)
- [Desugaring Steps](./pipeline/overview.md.rs)
- [The Final Language](./pipeline/final-language.md)


**[The Language](./language/overview.md.rs)** describes the grammar of Rust,
i.e. how to read a piece of Rust text into a structured representation.
It also defines the structs/enums we use throughout to represent a parsed piece of Rust code.


**[Desugaring Steps](./pipeline/overview.md.rs)** describes a series of transformation we apply to the
input Rust code. Each step takes Rust code as input and emits Rust code as output; each step
replaces the use of some language feature by code that doesn't use that feature, e.g. after [Loop
Desugaring](./pipeline/loop-desugaring.md), any `for` or `while` loops have been turned into
`loop` loops.

These steps are mostly written in natural language, but will slowly transition to being implemented
in literate Rust. Passes that are implemented have interactive code examples into which you can write
your own code to see how the pass affects it. They are identified with the ugly ▶️ symbol.


**[The Final Language](./pipeline/final-language.md)** describes the language we obtain at the end of
this process. This is both a subset and a superset of Rust, because we take the liberty of adding
some language features in order to make the translation feasible
(see [Extra Language Features](language-features.md) for details).
It is still rather minimal and very explicit.
That language is specified by giving it a (type)checker and an interpreter, which together
capture which programs are valid and what they do.
