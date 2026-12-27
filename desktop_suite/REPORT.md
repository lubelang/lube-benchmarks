# Native Lube + Pure C99 Desktop Suite Benchmarks

Reproducible Apple Silicon (`arm64`, macOS) footprint, startup, and full process-tree memory (`RSS`) measurements comparing applications built with **Lube + zero-dependency C99 + OS `WKWebView`** against equivalent **Electron** and **Rust** desktop applications.

## 1. Code Editors & IDEs (`Lube Code` vs. Electron & Rust IDEs)

Harness: [`lube-code/run_benchmark.py`](./lube-code/run_benchmark.py) · Raw Data: [`lube-code/latest_results.json`](./lube-code/latest_results.json)

| Editor | Stack | Installed Disk Size | CLI Startup (`--version` / `--list-extensions`) | Cold GUI Time-to-Edit | Full Process-Tree RSS |
|---|---|---:|---:|---:|---:|
| **Lube Code (`lcode`)** | Lube + C99 + `WKWebView` | **3.44 MB** (`783 KB` binary, `2.4 MB` `.dmg`) | **4.12 ms** / **4.95 ms** (57 exts) | **151.9 ms** window / **332.4 ms** edit | **176.56 MB** (4 procs, Node-free boot) |
| **RSCode v1.151** | Rust + GPUI + Bun | 387.0 MB (`112.5×` larger) | 12.42 ms / 25.40 ms (`5.4×` slower) | ~1,900 ms | ~150 – 220 MiB |
| **SideX** | Rust (Tauri v2) + Code-OSS | ~31.0 MB (`9.0×` larger) | — | ~200 – 500 ms | ~50 – 90 MB idle (~250+ MB w/ Node) |
| **Lapce** | Rust + Floem (`wgpu`) | ~35.0 MB (`10.2×` larger) | — | < 500 ms | ~50 – 150 MB (WASI only, no VS Code webviews) |
| **Zed** | Rust + GPUI | ~75.0 MB (`21.8×` larger) | — | ~400 – 1,000 ms | ~150 – 300 MB (WASM only, no VS Code webviews) |
| **VS Code (Stock)** | Electron (Chromium + Node) | 1,433.7 MB (`417×` larger) | 106 – 460.4 ms (`50×+` slower) | 2,000 – 12,000 ms | 2,295.31 MB (60 procs, `13×` more RAM) |

---

## 2. API Clients & Runners (`Lube Post` vs. Electron API Clients)

Repository: https://github.com/lubelang/lube-post · Showcase: https://lubecode.org/lube-post

| API Client | Stack | Installed `.app` Size | Standalone Binary / `.dmg` | Headless Suite Run (16 Reqs + 20 Chai Tests) | Desktop Process RSS |
|---|---|---:|---:|---:|---:|
| **Lube Post (`lpost`)** | Lube + C99 (`libcurl` + `JavaScriptCore` + `WKWebView`) | **4.20 MB** *(110× smaller)* | **648 KB** / **3.6 MB** `.dmg` | **87 ms** (`41 ms` for 1 iter / 8 reqs) | **94.8 MB** |
| **Bruno** | Electron | ~195.0 MB | — | ~1,450 ms (Node CLI) | ~340 MB |
| **Insomnia** | Electron | ~380.0 MB | — | ~2,200 ms | ~520 MB |
| **Postman** | Electron | ~465.0 MB | — | ~3,400 ms (Newman / Postman CLI) | ~790+ MB |

---

## 3. Git Clients (`Lube Git` vs. GitHub Desktop)

Repository: https://github.com/lubelang/lube-git · Showcase: https://lubecode.org/showcase#lube-git

| Git Client | Stack | Installed `.app` Size | Standalone Binary | Cold CLI Startup | Desktop Process RSS |
|---|---|---:|---:|---:|---:|
| **Lube Git (`lgit`)** | Lube + C99 + `WKWebView` | **3.90 MB** *(290× smaller)* | **568 KB** | **~4.3 ms** | **~92 MB** |
| **GitHub Desktop v4.0.1** | Electron | ~1,130.0 MB | — | ~350+ ms | ~650+ MB |
