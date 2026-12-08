# Contributing to Chronovex

Thank you for helping improve Chronovex. Contributions should preserve the library's documented API, C99 compatibility, deterministic behavior, and caller-owned memory model.

## Before proposing a change

- Keep changes focused on a documented defect, test gap, build issue, or documentation correction.
- Do not change public signatures or numerical semantics without a clearly documented compatibility reason.
- Add or update a direct test for every behavior change. Tests must remain effective in Release builds.
- Keep production code portable C99 and free of mandatory operating-system, heap, or external-library dependencies.

## Build and test

```sh
cmake -S . -B build -DCHRONOVEX_BUILD_TESTS=ON
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
```

For a single-configuration generator, configure a separate Release directory with `-DCMAKE_BUILD_TYPE=Release`, then build and run CTest there. Keep compiler warnings enabled; project strict-warning options are on by default.

## Pull requests

Describe the affected public operations, the contract being preserved or corrected, the tests run, and any toolchain or platform limitation. Do not include generated build products or unrelated formatting changes.

## License

By submitting a contribution, you agree that it may be distributed under the Apache License, Version 2.0, consistent with the repository's `LICENSE` file.
