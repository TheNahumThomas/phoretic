### Intro

Developers use `phoretic.toml` files to declare application components written in any supported language in a single declarative manifest.

The `pho` CLI tool then compiles each component to the WASM Component Model, manages their lifecycle, and provides a unified interface through which components call each other in-process with no network overhead, boilerplate, or complex Foreign Function Interfaces
