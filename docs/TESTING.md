# Testing and validation

## Coverage

Enabled host tests directly call all four public APIs. tests/test_audit.c executes 100,000 deterministic differential cases per API and targeted boundaries, invalid inputs, timer wrap-around, rounding ties, and output-preservation checks. Reference arithmetic is implemented independently using fixed-width limb arithmetic or modulo operations as appropriate. Test checks use explicit conditions and remain active in Release.

With tests, examples, and the optional C++ header test enabled, CTest registers ten entries: four API test programs, four independent public-header compile checks, one C++98 header/link test when a C++ compiler is available, and one quick-start example.

## Local host results

| Toolchain | Debug | Release |
|---|---:|---:|
| GCC 16.1.0 | 10/10 PASS | 10/10 PASS |
| MSVC 19.42.34444 | 10/10 PASS | 10/10 PASS |
| Visual Studio ClangCL 19.1.5 | 10/10 PASS | 10/10 PASS |

Additional local checks passed for an installed find_package C consumer and an add_subdirectory C consumer.

AddressSanitizer and UndefinedBehaviorSanitizer: NOT RUN in the recorded local matrix. Current-source ESP32-S3 API validation: HW NOT VERIFIED. The historical device run exercised representative checks for all four functions, but it does not validate the current namespaced source revision or the host differential corpus.

## Limits

The 100,000-case differential suites are deterministic samples, not exhaustive enumeration. Hardware timing and memory bounds cannot be inferred from host test results. See PERFORMANCE.md for recorded hardware and benchmark scope.