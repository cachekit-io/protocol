### SDK feature matrix — cachekit-core's one-pass envelope read released in 0.7.5

- [`sdk-feature-matrix.md`](sdk-feature-matrix.md), **Wire format (ByteStorage)**, Rust: the one-pass envelope read
  ([cachekit-core#150](https://github.com/cachekit-io/cachekit-core/pull/150)) ships in crates.io `cachekit-core`
  0.7.5, the first release after 0.7.4; the cell no longer calls it unreleased. Verified in the published 0.7.5
  `.crate`: `src/byte_storage.rs` decodes through `decode_one_pass`, falling back to the pre-scan and typed decode,
  and carries `one_pass_decode_matches_full_decode`.
