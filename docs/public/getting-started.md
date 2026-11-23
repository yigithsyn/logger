# Build and install

Requirements: CMake 3.10 or a C compiler compatible with C90 and `make`,
depending on the build method.

## CMake

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build -C Debug --output-on-failure
```

For a single-configuration generator, use `-DCMAKE_BUILD_TYPE=Release` and
the matching test directory:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

Build and tests include the `logger` library, `logger` CLI, and library tests.
CTest is included by the project and test targets are registered when
`BUILD_TESTING` is enabled.

## Makefile

```sh
make
make test
```

The Makefile produces `build/liblogger.a`, `build/logger`, and
`build/test_logger`. It builds C sources with C90-compatible flags.

## Installation

```sh
cmake --install build --prefix <install-directory>
```

Without an explicit prefix, the default is
`%LOCALAPPDATA%\Programs\logger` on Windows and `$HOME/.local` on Unix.
Override the prefix with `-DCMAKE_INSTALL_PREFIX=<directory>` when configuring,
or with `--prefix` during installation.

Installation includes:

- the static or platform-selected CMake library target;
- the public `logger.h` header;
- the `logger` command-line executable;
- the CMake export named `logger_targets`.
