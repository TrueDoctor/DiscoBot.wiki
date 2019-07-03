#### **Diese Seite soll NICHT „Jan's Blog“ werden! Mitmachen tut nicht weh!**
<hr />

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

### Installation
Ihr wollt Ratatosk bei euch lokal bauen und hosten? Kein Problem! (\*hüstel\*) \
Es werden nur folgende Dinge benötigt:
- Rust
- Cargo (normalerweise beim Rust-Paket dabei)
- Ein anständiges Betriebssystem, das `bash` unterstützt (im besten Falle [Arch Linux](https://wiki.archlinux.org/index.php/Arch_Linux))
- `wasm-bindgen`, ein Tool zum generieren von Bindings für WebAssembly
- das binaryen-Paket (`binaryen-git` im AUR) für wasm-opt
- ein webserver (python geht natürlich auch)
- der Einfachheit halber auch rustup

Ihr clonet euch das Projekt mit `git clone https://github.com/TrueDoctor/DiscoBot`.
Nun geht ihr auf den gewünschten Branch. Im Pfad `webhogg/wasm` liegt das webhogg Frontend.
Dort muss nur einmal die Datei `build` ausgeführt werden (`./build` oder `bash build`).
Fertig! Jetzt muss nur noch ein Server gehostet werden.
Am einfachsten geht das über das Python-Modul `http.server`, also ruft ihr `python3 -m http.server <port>` laufen
und könnt jetzt in eurem Chromium unter `http://localhost:<port>` euer Werk bestaunen.

Prost!

#### Was, wenn ich einen Buildfehler habe?
Tja Pech gehabt.<br>
Naja ihr habt immernoch die möglichkeit Jan zu PMmen, aber das ist nicht nötig, wenn ihr folgenden Fehler habt:
```
it looks like the Rust project used to create this wasm file was linked against
a different version of wasm-bindgen than this binary:

  rust wasm file: w.x.yz
     this binary: a.b.cd (blablabla)
```
wichtig ist, dass die von euch installierte Version von `wasm-bindgen` die gleiche ist, wie die, die in `Cargo.toml` steht.
Das heißt, ihr habt zwei Möglichkeiten: ihr schreibt in die `Cargo.toml` eure Version von `wasm-bindgen -V` oder ihr up-/downdatet eurer wasm-bindgen auf die Version im `Cargo.toml`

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
Eine nichtzufriedenstellende vorrübergehende Lösung ist, im wasm code alle Vorkommen von "env" mit "wbg" auszutauschen.
Kompilert wird das ganze vereinfacht mit:
```bash
cargo build --target wasm32-unknown-unknown
wasm-bindgen --remove-producers-section --remove-name-section
# wichtig ist hier das --enable-threads
wasm-opt --memory-packing --remove-memory --remove-unused-brs --enable-threads -Oz
# ersetze alle Vorkommen von "env" mit "wbg"
python replace-wbg.py
```
wobei der Linker (wahrscheinlich `wasm-ld`, konnte ich aber nicht näher identifizieren) mit folgenden Argumenten ausgeführt wird (als Hilfe kann man einfach `wasm-ld --help` eingeben):
```bash
wasm-ld --no-entry
        --allow-undefined
        --strip-all
        --export-dynamic
        --import-memory  # WICHTIG
        --shared-memory  # WICHTIG
        --max-memory=1073741824  # (2^30) WICHTIG
        --threads  # NICHT wichtig. Der Linker läuft nur multi-threaded
```
Die Linkerargumente werden unter `.cargo/config` spezifiziert.
Entscheidend ist, dass man nicht code-kiddy-mäßig einfach irgendwelche Internetforen rezitiert (\*hust\* https://github.com/K0IN/WebassemblySimpleMultithreading/blob/master/compile.bat) und `--import-table` als Argument mitangibt, ohne zu wissen, was das eigentlich ist ([WebAssembly.Table](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly/Table)).

Und YAAAY 🎉 wir haben einen `RuntimeError`:

```
Uncaught (in promise) RuntimeError: unreachable
    at wasm-function[67]:445
    at wasm-function[28]:15
    at Function.__exports.start_graphics (http://localhost:8080/bin/webhogg-wasm.js:28:21)
    at http://localhost:8080/pkg/worker.js:11:26
(anonymous) @ wasm-0004bcba-67:195
(anonymous) @ wasm-0004bcba-28:8
__exports.start_graphics @ webhogg-wasm.js:28
(anonymous) @ worker.js:11
Promise.then (async)
onmessage @ worker.js:8
```
Das ist insofern „besser“, als dass kein Compiler Fehler mehr erscheint…

Jetzt gilt es, den Fehler einzugrenzen.
Nach vielem herumprobieren merkt man, dass Aufrufe nach Javascript, wie z.B. `console.log` und `static`-Variablen
ein buggy Verhalten haben. Das macht es natürlich schwer zu debuggen.
Aber es gibt immernoch die möglichkeit, dass exportierte Funktionen Werte zurückgeben.
Also lasse ich die in der Schleife laufenden Funktionen `loop_graphics` und `loop_logic` einen Werte zurückgeben, um so eine Interaktion zwischen Nutzerebene und wasm herzustellen.
Hier ein Beispiel, um zu demonstrieren, dass shared memory tatsächlich funktioniert:
```rust
#[wasm_bindgen]
pub fn loop_logic(val: usize) -> u32 {
    unsafe {
        let b: Box<u32> = Box::from_raw(64000 as *mut u32);
        let b = Box::leak(b);
        *b
    }
}
#[wasm_bindgen]
pub fn loop_graphics(val: usize) -> u32 {
    unsafe {
        let b: Box<u32> = Box::from_raw(64000 as *mut u32);
        let b = Box::leak(b);
        *b += 1;
        *b
    }
}
```
und in der Ausgabe sieht man, dass logic den Wert tatsächlich auslesen kann:
```
worker.js:25 logic counter:  0
worker.js:18 graphics counter:  1
worker.js:25 logic counter:  1
worker.js:18 graphics counter:  2
worker.js:25 logic counter:  2
worker.js:18 graphics counter:  3
worker.js:25 logic counter:  3
worker.js:18 graphics counter:  4
worker.js:25 logic counter:  4
```
<hr />

### See Also
* offizielles wasm-bindgen tutorial: https://rustwasm.github.io/docs/wasm-bindgen/
