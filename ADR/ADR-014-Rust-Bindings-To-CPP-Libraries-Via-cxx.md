# Architectural Decision Record 014: Rust bindings to C++ libraries bind the C++ API through cxx

## Status

**Proposed** | <s>Accepted</s> | <s>Deprecated</s> | <s>Superseded by [ADR-XXX]</s>

## Last Updated

2026-12-14

## Context

ECMWF's data libraries are C++ on top of eckit: metkit, FDB, GribJump and
MIR. ecCodes is C. Rust callers need safe bindings, published on crates.io
with each library release.

The bindings have to handle the following:

- Errors are exceptions. There is a hierarchy of classes under
  `eckit::Exception` and the class identifies the failure as much as
  `what()` does.
- C++ objects manage resources through RAII. Handles, iterators and requests
  have destructors that release files, locks and memory.
- The libraries only build as shared objects. A Rust binary links them
  dynamically and needs them at runtime.
- FDB and GribJump also have C APIs, `fdb_c.h` and `gribjump_c.h`. They
  cover a subset of the C++ API, pass objects as opaque pointers with
  paired create and delete functions and report errors through one
  process-wide string, `g_current_error_str` in `fdb_c.cc` and
  `LAST_ERROR_STR` in `gribjump_c.cc`, which concurrent calls overwrite.

The brief specified bindings to the C++ API. The same preference is behind
[ADR-003](./ADR-003-PyBind11-For-CPP-Bindings.md), which took the Python
bindings off a C layer.

### Options Considered

#### C API and bindgen

Run [bindgen](https://rust-lang.github.io/rust-bindgen/) over the existing C
API of each library and write a C API for the libraries that have none.
bindgen generates the declarations from the C header, but extending the
coverage requires changes to the C API first. The Rust crate has to
reconstruct typed errors and ownership from pointers and a global error
string.

#### autocxx

Generate a cxx bridge from the C++ headers with
[autocxx](https://github.com/google/autocxx). autocxx generates the bridge,
but it does not support C++ exceptions, so every call that can throw still
needs a C++ shim. Google archived the project in 2026.

#### cxx with hand-written wrapper classes

Wrap each C++ class in a small C++ class inside the `-sys` crate and declare
the wrapper in a [cxx](https://cxx.rs) bridge. cxx catches exceptions at
the boundary, expresses C++ ownership as `UniquePtr`, `Pin<&mut>` and
references and checks the bridge against the headers at build time. We
maintain the wrappers by hand.

### Analysis

| Criterion                      | C API and bindgen            | autocxx                      | cxx with wrappers           |
| ------------------------------ | ---------------------------- | ---------------------------- | --------------------------- |
| C++ exceptions                 | Lost; global error string    | Not supported                | Caught per call, typed      |
| Ownership and lifetimes        | Opaque pointers, manual free | Mirrors C++ raw signatures   | `UniquePtr`, `Pin`, borrows |
| Coverage of the C++ API        | Subset, needs C changes      | Whatever the header declares | Full, by wrapper            |
| Thread safety of error reports | Global string in the C APIs  | Not applicable               | Per call                    |
| Code written per library       | C API where missing          | Generator configuration      | Wrapper class per class     |
| Build requirements             | C compiler, libclang         | C++ compiler, libclang       | C++ compiler                |
| Maintenance status             | Mature                       | Archived upstream            | Active                      |

cxx was chosen for its exception handling and ownership support. Most
operations in these libraries can throw and callers need the exception
class to distinguish failures. autocxx cannot handle the exceptions. The C
APIs require typed errors and ownership to be reconstructed in Rust and put
back the layer that ADR-003 identified as the source of maintenance cost
and poor interfaces.

The wrappers are maintained by hand, and
[bindman](https://github.com/ecmwf/bindman), written at ECMWF for this,
detects missing methods: it parses the wrapped headers at build time and
fails the build when a public method is not bound. It also generates the
exception handler and the error enum from the library's exception headers.

The bindings for eckit, metkit, FDB, GribJump and MIR were built this way
and published on crates.io in 2026. ecCodes, a C library, was bound with
bindgen over its public header.

## Decision

Rust bindings to an ECMWF C++ library bind the C++ API through cxx, with a
C++ wrapper class per bound class. Exceptions become typed Rust errors at
the boundary and the bridge's coverage of the wrapped classes is checked at
build time.

A library whose native API is C, which today means ecCodes, is bound with
bindgen over its public header.

The C APIs of FDB and GribJump are not used by the Rust crates. No C API is
written for the purpose of a Rust binding.

The conventions that follow are in
[Languages/Rust](../Languages/Rust/README.md).

### Related Decisions

- [ADR-003 PyBind11 for C++ bindings](./ADR-003-PyBind11-For-CPP-Bindings.md):
  the same step, from an intermediate C layer to binding C++ directly, for
  Python.
- [ADR-008 Stack Dependencies](./ADR-008-Stack-Dependencies.md): from-source
  builds for third-party C++ dependencies. ECMWF's own libraries are outside
  its scope; the crates' default `vendored` build applies the same
  from-source approach to them.

## Consequences

Positive:

- Rust callers can match errors by exception class. The Rust types enforce
  ownership and expose the documented thread-safety guarantees.
- A new or renamed public method on a wrapped C++ class breaks the crate's
  build until the wrapper is updated.
- Adding bindings requires no changes to the native API.

Negative:

- Each bound class needs a C++ wrapper written by hand. Reviewers need to
  understand both C++ and Rust.
- Building a crate requires a C++17 compiler, CMake and git. A vendored
  build compiles the library and its ECMWF dependencies, which takes
  minutes.
- Values and strings coming out of C++ are copied into Rust-owned storage.
  Copying large arrays adds overhead; the crates document where it happens.
- cxx and bindman are build dependencies of every `-sys` crate bound this
  way. ECMWF maintains bindman and tracks upstream cxx releases.

## References

- [cxx](https://cxx.rs), safe interop between Rust and C++
- [bindgen](https://rust-lang.github.io/rust-bindgen/)
- [autocxx](https://github.com/google/autocxx)
- [bindman](https://github.com/ecmwf/bindman), C++ API coverage checking and
  build helpers for cxx bridges
- The crates: [eckit](https://github.com/ecmwf/eckit/tree/develop/rust),
  [ecCodes](https://github.com/ecmwf/eccodes/tree/develop/rust),
  [metkit](https://github.com/ecmwf/metkit/tree/develop/rust),
  [FDB](https://github.com/ecmwf/fdb/tree/develop/rust),
  [GribJump](https://github.com/ecmwf/gribjump/tree/develop/rust),
  [MIR](https://github.com/ecmwf/mir/tree/develop/rust)
- [Languages/Rust](../Languages/Rust/README.md), the conventions the crates
  share

## Authors

- Vlad Pankratov (Oxidian)
