# Norito source verification

The library implements the uncompressed binary codec and checksummed text literals. See the codec example in the Makoto checkout (`examples/norito/README.md`) for wire coverage, the Rust comparison and the known difference in accepted checksum spellings.

A protocol with an explicit archive limit can use `frame::inspect_header_bounded` to validate its typed header and `frame::extend_crc_range` to check the CRC across consecutive buffers. The default frame reader still enforces its 64 MiB payload ceiling.

Writers take borrowed byte ranges, so a caller never copies a value into an intermediate buffer before encoding it. `payload::write_field_range`, `write_bytes_range` and `write_string_range` and the matching `encoder::*_range` functions write `src[start..end)` exactly as the whole-slice writers write a slice holding those bytes. `write_string_range` validates UTF-8; `text::write_range` and `encoder::write_text_range` require the caller to have validated the range. `frame::inspect_header_at` and `frame::open_frame_at` read a frame embedded at `[at, end)` of a larger buffer and return the absolute payload start.

## Scope

The strict source release covers **2,804 obligations** from the library, both source dependencies, tests and examples. It requires a Lean proof for every obligation. These counts were taken before the borrowed-range writers and embedded frame readers were added. Those functions, the rewritten `text` module and their examples, and the frame header reader that now compares whole words (`frame::header_at`, with `read_word`, `inspect_header_bounded` and `inspect_header_at` delegating to it), do not have current Lean proofs, so the strict release fails until they are proved and the counts are regenerated. The independent verifier regenerates the goals, checks the bundled proof terms and reproduces the canonical Core artifact. This is the source-level S0 verification stage.

| Source modules | Obligations | What to inspect |
| --- | ---: | --- |
| [payload](src/payload.spec.mkt) | 791 | Field boundaries, representations and encoding rules |
| [collections](src/collections.spec.mkt) | 43 | Sequence and map traversal |
| [encoder](src/encoder.spec.mkt) | 153 | Writer state, field nesting and sealing |
| [frame](src/frame.spec.mkt) | 491 | Header bytes, padding, CRC64-XZ, successful writes and failure preservation |
| [literal](src/literal.spec.mkt) | 264 | Formatting and parsing, body offsets and CRC-16 |
| [text](src/text.spec.mkt) | 77 | Writes of a validated borrowed UTF-8 range |
| [sha256](src/sha256.spec.mkt) | 25 | Domain-separated root type identity |
| [sha2 and sha512](https://github.com/soramitsu/makoto-sha2) | 655 | Hash state, bounded prefix updates, blocks, padding and digest output |
| [simdutf8](https://github.com/soramitsu/makoto-simdutf8/tree/09845600b07faa44e04d6ef9d793fef046bf02f1/src) | 305 | Word-based UTF-8 acceptance predicate |

The statements in the source contracts define functional correctness. In particular, SHA and UTF-8 checks refer to the included algorithm models. Rust interoperability is tested separately. The source model bounds byte slices at 64 MiB and other slices at 65,535 elements. The package disallows unproved assumptions and requires verified dependencies.

## Reproduce

Run from the Makoto repository root with the three packages checked out as siblings under `libraries/` and Lean 4.30.0 installed. The release proof uses SHA2 revision `cd075577ea22a764a9f4b30b2224db24146948c1` and simdutf8 revision `09845600b07faa44e04d6ef9d793fef046bf02f1`.

```sh
cargo build --release --locked -p kamotsu
k=target/release/kamotsu
p=libraries/norito
"$k" --package "$p" build --release --lean-proofs
"$k" --package "$p" verify "$p/target/release/norito.ofuda" "$p/target/release/norito"
```

Use `build --release --locked --lean-proofs` to require the existing package lock to match. On a heavily shared host, `SANIWA_PRODUCER_SECONDS=1200` gives each proof search more wall time. A timeout leaves the obligation open. The independent verifier regenerates the goals and checks the bundled proof terms without search or cached verdicts.

The source artifact is canonical Makoto Core. The corresponding native code generation proofs and their coverage are maintained in the Makoto checkout (`formal/native/README.md`). Native tests and Rust comparisons are documented in `examples/norito/benchmark/typed.md` in that checkout.

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `norito`. From the directory containing the `norito`, `sha2` and `simdutf8` checkouts, run these commands with the matching Kamotsu toolchain on your path.

```sh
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
