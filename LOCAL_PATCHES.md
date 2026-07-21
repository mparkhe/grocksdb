# This fork: linxGnu/grocksdb v1.10.8 + RocksDB 11.x compatibility

Upstream grocksdb targets RocksDB 10.x. This fork carries exactly **two
patches** (the two commits on the `rocksdb-11-compat` branch after the
`v1.10.8` tag) so the binding compiles against RocksDB 11.x — tested with
brew's librocksdb 11.1.2 on macOS. Both sites are marked inline with
`NOTE(local patch)`.

1. **`grocksdb.c`** — `rocksdb_slicetransform_create` dropped its deprecated
   `in_range` callback parameter in v11 (6 args → 5); the glue call passes 5.
2. **`options.go`** — the wrappers for
   `skip_checking_sst_file_sizes_on_db_open` (removed from the v11 C API) are
   commented out.

Used by the `rocksdb-redis-perf` benchmark project via a `go.mod` replace
directive pinned to the `v1.10.9-rocksdb11.1.2` tag. Retire this fork once
upstream ships RocksDB 11 support.

License: MIT, unchanged from upstream (see LICENSE).
