# crc32c-cli

[![Rust](https://github.com/SF-Zhou/crc32c-cli/actions/workflows/rust.yml/badge.svg)](https://github.com/SF-Zhou/crc32c-cli/actions/workflows/rust.yml)
[![crates.io](https://img.shields.io/crates/v/crc32c-cli.svg)](https://crates.io/crates/crc32c-cli)

A simple CLI wrapper for the [crc32c](https://crates.io/crates/crc32c) crate.

## Usage

```bash
# 1. install.
cargo install crc32c-cli

# 2. run.
crc32c /path/to/file
#> 00000000 /path/to/file

# 3. use multiple threads.
crc32c --threads 32 /path/to/file
#> 00000000 /path/to/file
```
