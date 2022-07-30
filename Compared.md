# Mutations vs Fuzz testing

Fuzz testing primarily detects cases where bad input could crash your program or cause a security problem. Mutation testing primarily detects code that's not well tested; finding missing tests might indirectly help find bugs.

Fuzz testing randomly varies the _input_ to the program and sees if the program will crash. Mutation testing deterministically varies the _program_ (in ways that will probably still compile) and sees if your tests detect the change.

When cargo-mutants makes pseudo-random edits to a copy of your program, such as deleting the body of a function, those edits are probably incorrect. If no test notices the bug, that might indicate a gap in test coverage.
(Or, it might be that the edit is semantically harmless, or it changes something that is very hard to test hermetically, such as making something slower…)

Fuzz testing is generally used to tell you that your program will crash/hang/spin on bad input (i.e. there are bugs in your code, if you can’t trust the input).

Fuzz testing (e.g. with [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) for Rust) requires that you have an interface to “run the code on this blob of bytes”, e.g. “parse this blob of bytes as an MP3 file”. Mutation testing doesn’t make any assumptions about the structure and doesn’t need you to write a harness: you can just run it on any existing crate with hermetic tests.

Fuzz testing is necessarily sampling-based because there are astronomically many possible input files once you get beyond a couple of bytes of input: `256 << n_bytes`. Mutation testing can in principle test every mutation it can generate. (Although for large crates that might be a large number, it’s still probably only in the thousands-millions, not astronomical.)

# cargo-mutants vs Mutagen

There's an existing Rust mutation testing tool called
[Mutagen](https://github.com/llogiq/mutagen).

Some differences are:

- Mutagen requires changes to the source tree, and for functions to be mutated
  to be marked with an attribute. cargo-mutants can work with any unmodified
  tree.

- Mutagen needs a nightly compiler. cargo-mutants can be built with any recent
  stable (or nightly) compiler and can be used with very old compilers.

- Mutagen builds the tree only once; cargo-mutants does an incremental build for
  each mutation.

  On the up side building for each mutation gives cargo-mutants the freedom to
  try mutations it's not sure will compile.

  Typically the incremental builds are relatively cheap compared to the time to
  run the tests.

Please let me know anything else that should be added or corrected.
