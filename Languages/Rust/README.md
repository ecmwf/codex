# Rust bindings to ECMWF libraries

ECMWF publishes Rust crates for eckit, ecCodes, metkit, FDB, GribJump and
MIR. The crates live in the `rust/` directory of each library's repository,
carry the library's version and are published on crates.io with each
release. Use the conventions on this page when adding or reviewing a
binding. The decision to bind the C++ API directly rather than through a C
layer is recorded in
[ADR-014](../../ADR/ADR-014-Rust-Bindings-To-CPP-Libraries-Via-cxx.md).

[eckit-sys](https://github.com/ecmwf/eckit/tree/develop/rust/crates/eckit-sys)
and [eckit](https://github.com/ecmwf/eckit/tree/develop/rust/crates/eckit)
are the smallest complete example of everything below.

## Two crates per library

Each library has a pair of crates. MIR has only the `-sys` crate so far.

- `<lib>-sys` builds or finds the native library and exposes the bridge to
  it: the wrapper classes and their methods for a C++ library, the `unsafe`
  C functions for a C library.
- `<lib>` is the crate applications use. Ownership, lifetimes and `Result`
  replace the native handles, status codes and exceptions. Applications do
  not depend on the `-sys` crate.

| Library  | Crates                            | Native API | Binding method                     |
| -------- | --------------------------------- | ---------- | ---------------------------------- |
| eckit    | `eckit-sys`, `eckit`              | C++        | cxx bridge                         |
| ecCodes  | `eccodes-sys`, `eccodes`          | C          | bindgen on `eccodes.h`             |
| metkit   | `metkit-sys`, `metkit`            | C++        | cxx bridge                         |
| FDB      | `ecmwf-fdb-sys`, `ecmwf-fdb`      | C++        | cxx bridge                         |
| GribJump | `gribjump-sys`, `gribjump`        | C++        | cxx bridge                         |
| MIR      | `ecmwf-mir-sys`                   | C++        | cxx bridge                         |

This is the Cargo convention for `-sys` crates, see the
[Cargo book](https://doc.rust-lang.org/cargo/reference/build-scripts.html#-sys-packages).
The crates are licensed Apache-2.0 like the libraries, use edition 2024 and
require Rust 1.90 or later.

## Binding the native API

Use [cxx](https://cxx.rs) for a C++ API and
[bindgen](https://rust-lang.github.io/rust-bindgen/) for a C API. ecCodes is
the only C library in the set, so `eccodes-sys` is the only bindgen crate.

### cxx for C++ libraries

A cxx bridge is an `unsafe extern "C++"` block listing the C++ types and
functions Rust may call. cxx checks the list against the headers at build
time and generates the glue on both sides. The bridge supports a fixed set
of types: integers, `bool`, `rust::Str` and `rust::String`, `rust::Slice`
and `rust::Vec`, `std::unique_ptr` and opaque C++ classes behind references
or `UniquePtr`. It cannot express overloads, default arguments or
templates.

Each bound C++ class therefore has a wrapper class in the `cpp/` directory
of the `-sys` crate: `MarsRequestWrapper` holds a
`metkit::mars::MarsRequest`, `FdbHandle` holds an `fdb5::FDB`. The wrapper
handles overloads, default arguments and type conversions and exposes plain
methods with cxx types in their signatures. The bridge declares the wrapper,
not the library class.

Wrappers can miss changes to the C++ API. The bridge module carries a
`#[track_cpp_api]` attribute from
[bindman](https://github.com/ecmwf/bindman) naming the header and class it
wraps. The build script parses that header and fails the build when a
public method has no counterpart in the bridge.

### bindgen for C libraries

For a C library the public header is the contract. `eccodes-sys` runs
bindgen over `eccodes.h` with an allowlist of functions, types and
constants, so the generated bindings contain only the declarations the safe
crate needs. The allowlist is in effect the list of functions the safe crate
wraps.

### The C APIs of FDB and GribJump

FDB and GribJump also have C APIs, `fdb_c.h` and `gribjump_c.h`. The Rust
crates do not use them. No C API is
written for the purpose of a Rust binding. The reasons are in
[ADR-014](../../ADR/ADR-014-Rust-Bindings-To-CPP-Libraries-Via-cxx.md).

## Exceptions become Results

No C++ exception crosses into Rust and no Rust panic crosses into C++. Every
bridge function that can throw is declared `-> Result<T>`; cxx wraps the
call in a handler at the boundary and returns a caught exception as `Err`.
Rust code called from C++, such as a `Write` handed to a data handle, runs
under `catch_unwind`.

cxx's default handler catches `std::exception` and keeps `what()`. Rust
callers also need the exception class to tell failures apart, so the crates
replace the handler with one that `bindman-build` generates at build time
from the exception headers. Every class under `eckit::Exception` in the
library's headers and in its dependencies' headers gets a `catch` clause,
most derived first. The clause reports the exception as
`namespace::Class: what()`. The generated file, `metkit_exceptions.h` for
metkit, is included by the bridge.

The same generator writes the `-sys` crate's `Error` enum: one variant per
exception class, `Other` for anything else, plus a `try_from_cxx` that turns
the `namespace::Class: ` prefix back into a variant. Since a crate's handler
also has clauses for its dependencies' classes, an `eckit::CantOpenFile`
thrown inside an FDB call arrives in Rust as that variant.

The safe crate's `Error` is a `thiserror` enum with the library's own
exception classes as variants and the dependency's error nested as one more
variant, `Eckit(eckit::Error)` in metkit, FDB and GribJump. Conversion tries
the crate's own namespace, then the dependency's, then stores an unmatched
message in `Other`:

```rust
match fdb::Fdb::open(Some(&config), None) {
    Ok(fdb) => println!("{}", fdb.name()),
    Err(fdb::Error::SchemaError(msg)) => eprintln!("bad schema: {msg}"),
    Err(fdb::Error::Eckit(eckit::Error::CantOpenFile(msg))) => eprintln!("cannot open: {msg}"),
    Err(other) => return Err(other),
}
```

C has no exceptions. ecCodes returns a status code per call, so the
`eccodes` crate has a `Code` enum with a variant for each `CODES_*` error
code it knows and `Unknown(i32)` for the rest. The C API gives no context,
so the crate adds the key or file the call was about and renders the error
as `eccodes::NotFound: Key/value not found (key "shortName")`, the same
`namespace::Class: message` shape as the C++ crates. Error handling matches
on the code; the added context never changes it.

For new bindings:

- Declare a bridge function `-> Result<T>` if the C++ function can throw.
  An exception from a function declared without `Result` terminates the
  process.
- Do not catch exceptions in wrapper classes. The generated handler is the
  one place where exceptions are classified.
- Render every error as `namespace::Class: message`.

## Memory across the boundary

C++ objects are opaque to Rust and are accessed through `UniquePtr` or
references. Whatever the bridge creates is returned as `UniquePtr<T>`;
dropping it runs the C++ destructor. Mutating methods take `Pin<&mut T>` and
reading methods take `&T`, so the borrow checker enforces C++ `const`.

When passing data across the bridge:

- Rust data going into C++ is borrowed for the call: `&[u8]` for the bytes
  of a message to archive, `&str` for a key. C++ does not keep the pointer.
  If it needs the data after the call, the wrapper copies it into a
  `std::vector` or `std::string`.
- C++ data coming out is copied. A `rust::Vec` owns Rust-allocated storage
  and cannot take over a `std::vector` buffer, so values, strings and keys
  are copied on the way out. The crates document where that happens.
- An object that reads from another object is tied to it. GribJump's
  extraction iterator keeps a reference to the handle it came from, so the
  handle outlives the iterator. The ecCodes key iterator borrows the
  message, `Keys<'m>`, so the message cannot be dropped while the iterator
  exists. FDB's iterators own their state on the C++ side and have no
  lifetime parameter.

For a C library the handle is a raw pointer. It is stored in a `NonNull`
field of a struct whose `Drop` calls the matching delete function,
`codes_handle_delete` for a message. Nothing else in the crate touches it.

The native library's thread-safety guarantees determine the `Send` and
`Sync` implementations:

- `fdb5::FDB` documents its methods as thread-safe, so `Fdb` is
  `Send + Sync` with a mutex around the handle and is shared as `Arc<Fdb>`.
- `gribjump::GribJump` gives no guarantee. The object may move between
  threads but must not be used from two at once, so a `GribJump` handle owns
  one C++ object behind `Arc<Mutex<..>>`; clones share it and their calls
  take turns.
- An ecCodes message is `Send` because the C library lets a handle move
  between threads. It is not `Sync` because a handle caches decoded
  accessors and mutates them on read. The `Send` depends on the library
  locking its global context, so the `vendored` build switches
  `ENABLE_ECCODES_THREADS` on and a `system` build has to link a library
  built that way.

Every `unsafe impl Send` or `unsafe impl Sync` has a comment naming the C++
guarantee it relies on.

`eckit::init()` sets up eckit's `Main` and routes `eckit::Log` output into
the Rust `log` crate. It can be called any number of times and the
application chooses the logging backend.

## Build setup

Each `-sys` crate's build script uses
[bindman-utils](https://github.com/ecmwf/bindman) and has two mutually
exclusive features:

- `vendored`, the default. The build script clones the library at the
  release tag matching the crate version, builds it with ecbuild as part of
  `cargo build` and installs it under the crate's `OUT_DIR`. If the crate
  comes from a checkout of the library's repository, as a path or git
  dependency, the checkout's sources are built instead. The first build
  needs network access, CMake, git and a C++17 compiler, plus libclang for a
  bindgen crate.
- `system` links an installed library. The build script runs
  `find_package(<package> <floor> REQUIRED)` from a generated CMake project,
  so the installation is found through `CMAKE_PREFIX_PATH` or the
  `<package>_DIR` variable, spelled as the CMake package name (`fdb5_DIR`
  for FDB). Each crate states the oldest release it accepts.

The other Cargo features are the library's CMake options: `aec` is
`-DENABLE_AEC=ON`, `grib` is `-DENABLE_GRIB=ON`. The defaults follow the
CMake defaults wherever the option needs no extra library.

Crates in the same dependency graph share their native dependencies. A
`-sys` crate declares a `links` key and publishes its install root, include
directory and bridge directory as Cargo metadata. A dependent crate reads
them from `DEP_<LIB>_SYS_*`, passes the root to CMake as a prefix path,
includes the bridge headers and reads the exception headers for its own
handler. One eckit build serves metkit, FDB and GribJump.

Linking is dynamic, because the libraries only build as shared objects. The
build scripts emit an rpath for each dependency's library directory into
binaries in the target directory and set `@rpath` install names on macOS. A
release binary installed with `cargo install` gets a copy of the libraries
in a `lib/<app>` directory next to it and an rpath relative to itself.

On docs.rs the native build is skipped. The build script generates only
what rustdoc needs.

The crate version is the library version. A vendored `eckit 2.5.1` builds
eckit 2.5.1; a system build accepts any release from the crate's floor
upwards. Crates are published from the library repository with the
library's release, under the [Versioning](../Versioning.md) policy. The
exact commands for both modes are on the Rust pages of each library's
documentation and in the crate READMEs.

## Checklist for a new binding

- Two crates, `<lib>-sys` and `<lib>`, under `rust/crates/` in the library
  repository.
- C++ bound through cxx, one wrapper class per bound class,
  `#[track_cpp_api]` on the bridge. C bound through bindgen with an
  allowlist.
- Every bridge function that can throw returns `Result<T>`; the exception
  handler is generated from the library's exception headers; the safe
  crate's `Error` nests the dependency's `Error`.
- C++ objects behind `UniquePtr`, mutated through `Pin<&mut>`; input
  borrowed, output copied; each `Send` and `Sync` justified from the
  library's documentation.
- `vendored` and `system` features, CMake options as Cargo features, `links`
  metadata for dependents, crate version equal to the library version.
- Examples under `rust/crates/<lib>/examples` compiled in CI, plus a Rust
  chapter in the library's Sphinx documentation.
