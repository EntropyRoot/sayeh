# Browser demo

The demo invokes `sayeh-core` through `sayeh-wasm`. Each operation gets a fresh
Web Worker; the worker is terminated when it returns so Argon2 never blocks the
page's main thread and its WebAssembly memory is not retained between jobs.

## Run the prebuilt demo

Extract the web ZIP from the [latest release](https://github.com/EntropyRoot/sayeh/releases/latest).
In the folder containing `index.html`, run the following command with Python 3.

```console
python -m http.server 8080 --bind 127.0.0.1
```

Open [the demo](http://127.0.0.1:8080/) and stop the server with Ctrl+C when done.
For a smoke test, open [test.html](http://127.0.0.1:8080/test.html) on the same
server. It runs text and file round trips with sample data and checks how the
page handles failed and interrupted opens.

## Build from source

From the repository root, build the package and serve the demo over HTTP.

```console
wasm-pack build sayeh-wasm --target web --release --out-dir ../demo/pkg
python -m http.server 8080 --bind 127.0.0.1 --directory demo
```

The release profile skips wasm-pack's bundled `wasm-opt`: version 0.13.1 ships a
Binaryen validator that rejects the bulk-memory instructions emitted by the
declared Rust 1.97 toolchain. Rust's release profile still applies LTO and one
codegen unit. Re-enable `wasm-opt` after its bundled validator accepts that
target output.

Opening `index.html` directly does not work because browsers restrict module
workers loaded from `file:` URLs.

The test-cover button exists only to exercise round trips. The default encoder
also accepts a short cover with a large payload; it does not grow the cover or
enforce a hidden-to-visible ratio.
