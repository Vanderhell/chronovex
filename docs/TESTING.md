# Testing

## Build and run

The library test suite is registered with CTest. A strict Release build can be configured and run with:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCHRONOVEX_BUILD_TESTS=ON -DCHRONOVEX_STRICT_WARNINGS=ON
cmake --build build --config Release --parallel
ctest --test-dir build --config Release --output-on-failure
```

Use a separate build directory for Debug builds. With a single-configuration generator, set CMAKE_BUILD_TYPE to Debug or Release at configure time. With a multi-configuration generator, select the configuration with --config for build and -C for CTest.

Test cases are maintained in the tests directory. Optional extended or compiler-specific test targets are controlled by the CMake options documented in the root CMakeLists.txt.

## Direct-call coverage and sanitizer validation ? 2026-12-08

- Direct API call scan: 4/4 public callable functions are called from test source compiled into a CTest-registered executable. This records direct call coverage; it is not branch or exhaustive correctness coverage.
- Sanitizers: MSYS2 Clang 22.1.7, Debug, `-fsanitize=address,undefined` ? configure, build and all registered CTest tests passed.
- Host matrix: GCC 16.1.0 and Clang 22.1.8 (Windows GNU target), Debug and Release; MSVC 19.42.34444.0, Debug and Release ? configure, build and CTest passed.

## ESP32-S3 validation (2026-12-08)

The current ESP-IDF validation firmware reported `CHRONOVEX_ALL4_PASS` (4/4 public functions) on ESP32-S3 revision v0.2 at 240 MHz, using ESP-IDF 5.5.1, Xtensa GCC 14.2.0 and `-O3`.

The benchmark used 31 paired samples of 1,000 calls and subtracted a matched no-op batch (15 cycles/call). Reported adjusted medians were 206, below timer resolution (0 after subtraction/clamping), 14 and 13 cycles for API indexes 1–4 respectively. Treat the second value as below measurement resolution, not a zero-cost function. The firmware reported a 3,584-byte main-task stack and 1,964 free bytes at the observed watermark; this is a single-run observation, not a maximum stack bound. Isolated flash and static RAM contributions were not measured.
