# fs_at

2022-08-05, <https://github.com/rbtcollins/fs_at> `21a7b61c9dbdfdf890fc7d556e04d9150fc3aaf9` using cargo-mutants 0.2.10-pre.

It worked first try, and it finds some gaps, but they're all in Windows implementations, when I'm testing on Linux.

<https://gist.github.com/7ec27bceea3fd27cf729310e195ff9b8>

This was basically a success showing the crate's well-tested, at least on Linux.

Detecting to skip the Windows modules automatically would have been ideal, although that's complicated a bit by the fact that it uses `cfg_if` not simple `cfg` attrs. (See <https://github.com/rbtcollins/fs_at/pull/8>.)

Just adding `#[mutants::skip]` into the Windows modules would make it succeed on Linux but then mutation testing would not be useful on Windows.

Conclusions:

* Add an `--exclude` file option which could be used to skip whichever modules don't apply on the platform running the test. <https://github.com/sourcefrog/cargo-mutants/issues/58>
* Auto-interpretation of `cfg` would be good though might also be complicated.  <https://github.com/sourcefrog/cargo-mutants/issues/50>

# time

2022-08-05, <https://github.com/time-rs/time> using cargo-mutants 0.2.10-pre.

This failed tests in the clean tree, and when I investigated I saw that it also fails in a clean checkout. It turns out (<https://github.com/time-rs/time/issues/497>) that the tests fail unless you use `cargo test --all-features`.

I tried `cargo mutants -- --all-features`, but it still failed, because the extra arguments to `cargo mutants` are passed only to `cargo test`, and this needs to go to `cargo build --tests` as well, or the build fails.

It seems a bit unfriendly to new contributors that `cargo test` won't pass by default, but it's not unreasonable.

In any case there's a general issue about supporting crates with features: people might want to test mutations with non-default features on.

Conclusions:

* An option to pass arguments to `cargo build` as well as `cargo test` <https://github.com/sourcefrog/cargo-mutants/issues/59>.
* Perhaps specific handlin of `--all-features` etc <https://github.com/sourcefrog/cargo-mutants/issues/60>.

# imbl

2022-08-05, <https://github.com/jneem/imbl>  using cargo-mutants 0.2.10-pre.
Testing `v2.0.0-1-g8756e76`, 8756e765d8f76688da333b751db14287ae862c20.

I was going to test <<https://github.com/bodil/im-rs> but it seems that has been abandoned and forked as `imbl`, so I'll do `imbl` instead.

Seems like it should be hermetic, and it has no workspace, so 🤞.

It finds 830 mutants and on my laptop is predicting it'll take three hours to try them all. But it does seem to be proceeding and finding some gaps. Some look like they might be real test coverage gaps.

Partial output: <https://gist.github.com/sourcefrog/5475f9695e4a42e97c19551d1d79f42b>

```
; nice cargo mutants -d ~/src/imbl
Freshen source tree ... ok in 14.316s
Copy source and build products to scratch directory ... 559 MB in 0.489s
Unmutated baseline ... ok in 15.745s
Auto-set test timeout to 78.5s
Found 836 mutants to test
src/vector/mod.rs:1904: replace <impl Sum for Vector<A>>::sum -> Self with Default::default() ... NOT CAUGHT in 22.992s
src/hash/set.rs:939: replace <impl From for HashSet<A, S>>::from -> Self with Default::default() ... NOT CAUGHT in 17.512s
src/ord/set.rs:113: replace <impl BTreeValue for Value<A>>::ptr_eq -> bool with true ... NOT CAUGHT in 17.951s
src/ord/map.rs:1220: replace OrdMap<K, V>::symmetric_difference_with -> Self with Default::default() ... NOT CAUGHT in 18.657s
src/hash/map.rs:1834: replace <impl Iterator for IterMut<'a, K, V>>::next -> Option<Self::Item> with Default::default() ... NOT CAUGHT in 18.366s
src/ord/set.rs:272: replace OrdSet<A>::ptr_eq -> bool with false ... NOT CAUGHT in 21.529s
src/ord/set.rs:487: replace OrdSet<A>::insert -> Option<A> with Default::default() ... TIMEOUT in 84.335s
src/tests/mod.rs:5: replace code_fmt -> String with "".into() ... NOT CAUGHT in 20.769s
src/hash/set.rs:796: replace <impl Debug for HashSet<A, S>>::fmt -> Result<(), Error> with Ok(Default::default()) ... NOT CAUGHT in 17.620s
interrupted
Error: interrupted

Freshen source tree ... ok in 0.033s
Copy source and build products to scratch directory ... 559 MB in 0.448s
Unmutated baseline ... ok in 15.631s
Auto-set test timeout to 77.9s
Found 836 mutants to test
src/hash/map.rs:116: replace <impl HashValue for (K, V)>::ptr_eq -> bool with true ... NOT CAUGHT in 18.191s
src/hash/set.rs:919: replace <impl From for HashSet<OA, SB>>::from -> Self with Default::default() ... NOT CAUGHT in 18.720s
src/vector/mod.rs:1941: replace <impl Extend for Vector<A>>::extend with () ... NOT CAUGHT in 20.633s
src/hash/set.rs:534: replace HashSet<A, S>::unions -> Self with Default::default() ... NOT CAUGHT in 20.982s
src/ord/set.rs:1145: replace <impl From for OrdSet<A>>::from -> Self with Default::default() ... NOT CAUGHT in 19.004s
src/vector/mod.rs:706: replace Vector<A>::dot -> std::io::Result<()> with Ok(Default::default()) ... NOT CAUGHT in 21.798s
src/hash/map.rs:221: replace HashMap<K, V, S>::ptr_eq -> bool with true ... NOT CAUGHT in 21.155s
src/hash/map.rs:2036: replace <impl From for HashMap<K, V, S>>::from -> Self with Default::default() ... NOT CAUGHT in 18.540s
src/ord/set.rs:152: replace <impl BTreeValue for Value<A>>::search_value -> Result<usize, usize> with Ok(Default::default()) ... NOT CAUGHT in 21.170s
src/nodes/rrb.rs:405: replace Node<A>::size -> usize with Default::default() ... NOT CAUGHT in 19.158s
src/vector/mod.rs:1842: replace <impl PartialEq for Vector<A>>::eq::cmp_chunk -> bool with false ... NOT CAUGHT in 20.426s
src/ord/map.rs:1815: replace <impl Extend for OrdMap<K, V>>::extend with () ... NOT CAUGHT in 21.744s
src/vector/rayon.rs:74: replace <impl IndexedParallelIterator for ParIter<'a, A>>::len -> usize with Default::default() ... NOT CAUGHT in 20.734s
src/ord/set.rs:972: replace <impl Iterator for Iter<'a, A>>::size_hint -> (usize, Option<usize>) with Default::default() ... NOT CAUGHT in 17.709s
src/ord/map.rs:1481: replace OrdMap<K, V>::without_max -> (Option<V>, Self) with Default::default() ... NOT CAUGHT in 22.209s
src/ser.rs:49: replace <impl Visitor for SeqVisitor<'de, S, A>>::expecting -> fmt::Result with Ok(Default::default()) ... NOT CAUGHT in 20.054s
interrupted
Error: interrupted
```

Conclusions:

* Let it finish running (on a bigger machine)
* Look in detail at some more of the missed mutations and see if they really seem to be coverage gaps. Report here and maybe offer the report to the maintainers.
* The experiments often end up using only a single core, so this is another case where running multiple mutants in parallel would be useful <https://github.com/sourcefrog/cargo-mutants/issues/39>.

# apollo-rs

2022-08-06 <https://github.com/apollographql/apollo-rs>

The repo is a workspace with no root package, and cargo-mutants doesn't support that yet.

Conclusions:

* Test all packages within a workspace <https://github.com/sourcefrog/cargo-mutants/issues/45>.

# tar-rs

<https://github.com/alexcrichton/tar-rs>

2022-08-06, cargo-mutants v0.2.10-pre, `tar-rs 0.4.14-146-gf4f439c`

A nice fast test suite that takes about 2s on my laptop. Seems like it should be hermetic and well tested. Finds 281 mutants.

```
Freshen source tree ... ok in 2.877s
Copy source and build products to scratch directory ... 83 MB in 0.099s
Unmutated baseline ... ok in 2.024s
Auto-set test timeout to 20.0s
Found 281 mutants to test
281 mutants tested in 9:26: 234 caught, 47 unviable
```

Conclusions:

* Everything was caught! An outstanding result.
* We could perhaps test this from CI on either cargo-mutants or tar-rs.
