# Languages

Language-specific guidelines and tooling for ECMWF software projects.

## Contents

- [C++](./C++/README.md) — C++ tooling *(work in progress: currently only the `.git-blame-ignore-revs` convention; coding standards and clang-format/clang-tidy configuration are still to be added)*
- [Rust](./Rust/README.md) — Rust bindings to ECMWF libraries: the `-sys`/safe crate split, cxx for C++ and bindgen for C, how C++ exceptions become `Result`s, memory and thread safety across the FFI boundary, and the vendored/system build setup
- [Python Wheels](./Python-Wheels.md) — building and using Python wheels with compiled libraries
- [Versioning](./Versioning.md) — ECMWF's Semantic Versioning policy: tag format (`x.y.z`, no `v` prefix), MAJOR/MINOR/PATCH bump rules, production vs prerelease tags, and single-version guidance for multi-language / multi-package repositories
