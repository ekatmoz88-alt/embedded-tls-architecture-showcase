# Embedded TLS Architecture Showcase – WolfSSL

## Overview
**WolfSSL** is a lightweight, portable SSL/TLS library written in C, designed for embedded and resource‑constrained environments. This showcase presents the architectural view of the WolfSSL codebase that lives under `/luxoft/wolfssl`, illustrating how the library is split into modular components, how CMake configures builds for different embedded targets, and what typical use‑cases arise in firmware development.

## Solved Problems
- **Secure communications** in constrained devices (MCUs, IoT sensors, automotive gateways) where RAM/ROM are limited.
- **Configurable cryptography** – enable only the needed subsets (e.g., `wolfcrypt` for asymmetric ops, `WOLFSSL_LEAN` for minimal foot print).
- **Custom I/O integration** – plug‑in device‑specific read/write callbacks so the library can operate without an OS socket layer.
- **Build‑profile flexibility** – CMake options to enable/disable fast math, threading, stunnel, MD4, PSC, and example code, producing either a full‑featured library or a minimal “crypt‑only” configuration.

## Technology Stack
- **Language:** C (C89/C99 compatible, works with C++ compilers)
- **Build System:** CMake 3.13+ (the root `CMakeLists.txt` shown below)
- **Key Sub‑projects:**
  - `wolfcrypt` – low‑level cryptographic primitives (hash, cipher, RSA/ECC, DH, DSA, PKCS#7, PKCS#12, fast math).
  - `ssl/tls` – higher‑level TLS/DTLS protocol engine, record layer, handshake, certificate verification.
  - `io` – abstraction layer (`WOLFSSL_IA_PUBLIC_IO` / custom I/O callbacks) that lets the application provide read/write functions.
  - `examples` – minimal echo server/client, benchmark, and test harnesses.
- **Platforms:** Generic POSIX, Zephyr, ESP‑IDF, Linux kernel module (`linuxkm`), Windows, various MCU toolchains (IAR, Keil, GCC).
- **Static analysis:** `clang‑tidy` and `cppcheck` are recommended for embedded builds.

## CMake Module Structure (root `CMakeLists.txt`)
The root CMake file defines a large set of compile‑time options that map directly to WolfSSL’s preprocessor macros. The most relevant options for an embedded showcase are:

| CMake option | Effect | Typical embedded setting |
|--------------|--------|------------------------|
| `WOLFSSL_CRYPT_TESTS` | Build wolfCrypt test/benchmark | `OFF` for production |
| `WOLFSSL_FAST_MATH` | Enable fast math (x86_64/aarch64) | `ON` on cores with hardware support, `OFF` otherwise |
| `WOLFSSL_LEAN` | Minimal configuration (disable many features) | `ON` for ultra‑small foot print |
| `WOLFSSL_ASYNC_THREADS` | Enable async crypto threading | `OFF` on single‑core MCUs |
| `WOLFSSL_STUNNEL` | Stunnel support | `OFF` |
| `WOLFSSL_EXAMPLES` | Build example binaries | `OFF` for production firmware |
| `WOLFSSL_LINUXKM` | Build Linux kernel module | `OFF` for user‑space embedded |
| `WOLFSSL_PWDBASED` | Password‑based encryption | `OFF` unless needed |

The CMake file also **automatically adds** `-DNO_PSK` when none of the PSK options are selected, and it configures `FASTMATH_DEFAULT` based on the host CPU architecture.

## Directory Layout (relevant part)
```
embedded-tls-architecture-showcase/
├─ README.md                # this file
├─ docs/
│   ├─ architecture-c4.md   # C4 context & container diagrams (Mermaid)
│   └─ tls-handshake-and-io.md  # I/O callbacks, cert handling, sequence diagrams
└─ .github/
   └─ workflows/
       └─ ci.yml              # GitHub Actions CI (Mermaid validation, no secrets)
```

## Build Instructions (generic)
```bash
# From the root of the showcase (or wolfssl source)
mkdir build && cd build
cmake .. \
   -DWOLFSSL_LEAN=ON \
   -DWOLFSSL_FAST_MATH=ON \
   -DWOLFSSL_EXAMPLES=OFF \
   -DWOLFSSL_ASYNC_THREADS=OFF \
   -DWOLFSSL_STUNNEL=OFF \
   -DWOLFSSL_LINUX_KM=OFF
make -j$(nproc)
# The built library is `libwolfssl.a` (static) or `libwolfssl.so` (shared)
# Include headers from `include/wolfssl/`
```
For a minimal “crypt‑only” configuration you can also pass `-DWOLFSSL_CRYPT_ONLY=ON` which disables the SSL/TLS engine and keeps only `wolfcrypt`.
```

---
*This showcase does **not** contain the hidden `.git` folder or any company‑specific identifiers. All code snippets and descriptions are derived from the public WolfSSL source tree.*