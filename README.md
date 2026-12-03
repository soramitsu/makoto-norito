# Norito source verification

The library implements the uncompressed binary codec and checksummed text literals. See the codec example in the Makoto checkout (`examples/norito/README.md`) for wire coverage, the Rust comparison and the known difference in accepted checksum spellings.

## Scope

Kamotsu generates the obligations from the entire library and both local dependencies. The current source generates 2,747 obligations, including tests and examples. The counts describe the requested checks. The release gate and independent replay determine whether they pass.

| Source modules | Obligations | What to inspect |
| --- | ---: | --- |
| [payload](src/payload.spec.mkt) | 791 | Field boundaries, representations and encoding rules |
| [collections](src/collections.spec.mkt) | 43 | Sequence and map traversal |
| [encoder](src/encoder.spec.mkt) | 153 | Writer state, field nesting and sealing |
| [frame](src/frame.spec.mkt) | 451 | Header bytes, padding, CRC64-XZ, successful writes and failure preservation |
| [literal](src/literal.spec.mkt) | 264 | Formatting and parsing, body offsets and CRC-16 |
| [text](src/text.spec.mkt) | 77 | Owned validated bytes, assignment and writes |
| [sha256](src/sha256.spec.mkt) | 25 | Domain-separated root type identity |
| [sha2 and sha512](https://github.com/soramitsu/makoto-sha2/tree/main/src) | 638 | Hash state, blocks, padding and digest output |
| [simdutf8](https://github.com/soramitsu/makoto-simdutf8/tree/main/src) | 305 | Word-based UTF-8 acceptance predicate |

The statements in the source contracts define functional correctness. In particular, SHA and UTF-8 checks refer to the included algorithm models. Rust interoperability is tested separately. Source verification bounds each slice at 65,535 bytes. The package disallows unproved assumptions and requires verified dependencies.

## Reproduce

Run from the Makoto repository root with the pinned Lean toolchain installed.

```sh
cargo build --release --locked -p kamotsu
k=target/release/kamotsu
p=libraries/norito
"$k" --package "$p" prove --report "$p/target/proof-report.json"
"$k" --package "$p" build --release
"$k" --package "$p" verify "$p/target/release/norito.ofuda" "$p/target/release/norito"
```

Use `build --release --locked` to require the existing package lock to match. On a heavily shared host, `SANIWA_PRODUCER_SECONDS=1200` gives each proof search more wall time. A timeout leaves the obligation open. The independent verifier regenerates the goals and checks the bundled proof terms without search or cached verdicts.

The library artifact is canonical Makoto Core. The bootstrap native backend, C compiler and hardware remain trusted. Separate Lean lemmas cover copy and checksum equivalence in the Makoto checkout (`formal/lean/Makoto/NativeLoops.lean`), polynomial folding in the Makoto checkout (`formal/lean/Makoto/Crc64Fold.lean`) and UTF-8 block rules in the Makoto checkout (`formal/lean/Makoto/Utf8.lean`). The native tests and Rust comparisons in the Makoto checkout (`examples/norito/benchmark/typed.md`) exercise that implementation boundary.

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `norito`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-sha2.git sha2
git clone https://github.com/soramitsu/makoto-simdutf8.git simdutf8
git clone https://github.com/soramitsu/makoto-norito.git norito
kamotsu --package norito check
kamotsu --package norito test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
norito = { path = "../norito" }
```

## License

[Apache License 2.0](LICENSE).
