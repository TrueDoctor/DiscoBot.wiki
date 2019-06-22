Der Frontend ist in Javascript und Rust(WebAssembly) geschrieben.
Es wird ohne [emscripten](https://en.wikipedia.org/wiki/Emscripten) kompiliert, sondern stattdessen mit [wasm-bindgen](https://github.com/rustwasm/wasm-bindgen).

### Entwicklungsort

master-branch:
https://github.com/TrueDoctor/DiscoBot/tree/master/webhogg/wasm

wasm-branch:
https://github.com/TrueDoctor/DiscoBot/tree/wasm/webhogg/wasm

### Support
Aktuell wird leider *nicht* Firefox (selbst nicht die nightly versionen) unterstützt, weil dieser keine ausreichend ausgeprägte Unterstützung für die OffscreenCanvas-Technologie bietet.
Getestet wird auf der neuesten Version von Chromium (state 22.06.2019: 74.0.3729) und Chrome Beta.

### See Also
* offizielles wasm-bindgen tutorial: https://rustwasm.github.io/docs/wasm-bindgen/
