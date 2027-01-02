### SDK feature matrix — Rust opt-in write-behind

- [`sdk-feature-matrix.md`](sdk-feature-matrix.md), **Write-behind on a miss**: the Rust cell records the opt-in
  `#[cachekit(..., write_behind = true)]`, unreleased
  ([cachekit-rs#247](https://github.com/cachekit-io/cachekit-rs/pull/247)). It is off by default and set by no preset.
  A miss that holds the distributed lock goes behind too, and keeps the lock until its write settles; the Python and
  TypeScript SDKs keep that write on the caller's path. No wire change.
