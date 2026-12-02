# Changelog

## 0.2.0 - unreleased

- Added the Chronovex public symbol namespace and descriptive header basenames.
- Retained source-level compatibility headers and aliases for v0.1 consumers. Consumers must rebuild because the archive exports namespaced linker symbols.
- Added the `Chronovex::Chronovex` CMake target, install/export package configuration, and C++ header smoke coverage.
- Tests and examples are opt-in and disabled by default for dependency consumers.

## 0.1.0

Initial standalone release preparation.
