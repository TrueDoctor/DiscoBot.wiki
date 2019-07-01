Der Frontend ist in Javascript und Rust(WebAssembly) geschrieben.
Es wird ohne [emscripten](https://en.wikipedia.org/wiki/Emscripten) kompiliert, sondern stattdessen über wasm32-unknown-unknown und anschließend mit [wasm-bindgen](https://github.com/rustwasm/wasm-bindgen) bearbeitet.

### Entwicklungsort

master-branch:
https://github.com/TrueDoctor/DiscoBot/tree/master/webhogg/wasm

wasm-branch:
https://github.com/TrueDoctor/DiscoBot/tree/wasm/webhogg/wasm

### Support
Aktuell wird leider *nicht* Firefox (selbst nicht die nightly versionen) unterstützt, weil dieser keine ausreichend ausgeprägte Unterstützung für die OffscreenCanvas-Technologie bietet.
Getestet wird auf der neuesten Version von Chromium (state 22.06.2019: 74.0.3729) und Chrome Beta.

### Aktuelle Themen

#### Implementation von shared memory in threads

Die Idee ist, den [Speicher](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly/Memory) zwischen den beiden in den verschiedenen Workern laufenden Webassembly Instanzen zu teilen:

![](https://cdn.discordapp.com/attachments/591662466933719066/595043448776556545/Diagram.png)

Dies geschieht über die [SharedArrayBuffers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer), an denen wohl unter anderem wegen [spectre](https://meltdownattack.com/) leider wenig gearbeitet wird, weshalb ihre Funktionalität recht schlecht (ganz besonders im Bereich [wasm-threading](https://github.com/WebAssembly/threads/blob/master/proposals/threads/Overview.md)) dokumentiert ist.

Unser bisheriges Vorgehen ist, im main-thread den Speicher zu erstellen:
```javascript
let sharedMemory = new WebAssembly.Memory({
         initial: 1000,  // Speicher ist in 1024-Byte Blöcken angegeben
         maximum: 1000,
         shared: true
});
```
dieser wird dann über `worker.postMessage(sharedMemory);` an die Worker geschickt. Diese übergieben den sharedMemony an die von *wasm-bindgen* generierten init-Funktion. Damit die init-Funktion als zweites Argument den sharedMemory nimmt, muss die wasm binary entsprechend gelinkt werden. Das klappt leider bisher noch nicht so ganz… hierfür ist **help acquired!**

Im Disassembly mit shared memory sind vor allem folgende Zeilen auffällig:
```wat
(import "env" "memory" (memory $0 (shared 17 20)))
(data (i32.const 1048576)
"[…]"
)
```
Irgendweshalb versucht wasm "memory" aus "env", statt wie es sollte aus "wbg" zu laden.

### See Also
* offizielles wasm-bindgen tutorial: https://rustwasm.github.io/docs/wasm-bindgen/
