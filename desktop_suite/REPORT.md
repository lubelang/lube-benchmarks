# Native Lube + Pure C99 Desktop Suite Benchmarks

Reproducible Apple Silicon (`arm64`, macOS) footprint, startup, and full process-tree memory (`RSS`) measurements comparing applications built with **Lube + zero-dependency C99 + OS `WKWebView`** against equivalent **Electron** and **Rust** desktop applications.

## 1. Code Editors & IDEs (`Lube Code` vs. Electron & Rust IDEs)

Harness: [`lube-code/run_benchmark.py`](./lube-code/run_benchmark.py) · Raw Data: [`lube-code/latest_results.json`](./lube-code/latest_results.json)

| Editor | Stack | Installed Disk Size | CLI Startup (`--version` / `--list-extensions`) | Cold GUI Time-to-Edit | Full Process-Tree RSS |
|---|---|---:|---:|---:|---:|
| **Lube Code (`lcode`)** | Lube 0.1.1 + C99 + `WKWebView` | **2.54 MB** signed `.app` (`1.92 MB` core, `939 KB` bin) | **4.21 ms** / **4.90 ms** (57 exts, `22.4 MB`) | **151.9 ms** window / **332.4 ms** edit | **176.56 MB** (4 procs, Node-free boot) |
| **RSCode v1.151** | Rust + GPUI + Bun | 387.0 MB (`152×` larger) | 12.42 ms / 25.40 ms (`5.2×` slower, `35.3 MB`) | ~1,900 ms | ~150 – 220 MiB |
| **SideX** | Rust (Tauri v2) + Code-OSS | ~31.0 MB (`12.2×` larger) | — | ~200 – 500 ms | ~50 – 90 MB idle (~250+ MB w/ Node) |
| **Lapce** | Rust + Floem (`wgpu`) | ~35.0 MB (`13.8×` larger) | — | < 500 ms | ~50 – 150 MB (WASI only, no VS Code webviews) |
| **Zed** | Rust + GPUI | ~75.0 MB (`29.5×` larger) | — | ~400 – 1,000 ms | ~150 – 300 MB (WASM only, no VS Code webviews) |
| **VS Code (Stock)** | Electron (Chromium + Node) | 1,433.7 MB (`564×` larger) | 106 – 460.4 ms (`50×+` slower) | 2,000 – 12,000 ms | 2,295.31 MB (60 procs, `13×` more RAM) |

---

## 2. API Clients & Runners (`Lube Post` vs. Electron API Clients)

Repository: https://github.com/lubelang/lube-post · Showcase: https://lubecode.org/lube-post

| API Client | Stack | Signed `.app` Size | Standalone Binary / `.dmg` | Headless Suite Run (16 Reqs + 20 Chai Tests) | Desktop Process RSS |
|---|---|---:|---:|---:|---:|
| **Lube Post (`lpost`)** | Lube 0.1.1 + C99 (`libcurl` + `JavaScriptCore` + `WKWebView`) | **3.06 MB** *(152× smaller)* | **665 KB** (`16 KB` `__DATA`) | **87 ms** (`41 ms` for 1 iter / 8 reqs · `5.60 ms` CLI) | **94.8 MB** |
| **Bruno** | Electron | ~195.0 MB | — | ~1,450 ms (Node CLI) | ~340 MB |
| **Insomnia** | Electron | ~380.0 MB | — | ~2,200 ms | ~520 MB |
| **Postman** | Electron | ~465.0 MB | — | ~3,400 ms (Newman / Postman CLI) | ~790+ MB |

---

## 3. Git Clients, Programmer Editors & Office Suites (`lgit`, `ltext`, `loffice`)

| Application | Stack | Signed `.app` Size | Standalone Binary | Cold CLI Startup | Highlights |
|---|---|---:|---:|---:|---|
| **Lube Git (`lgit`)** | Lube 0.1.1 + C99 + `WKWebView` | **2.93 MB** *(386× < GH Desktop)* | **584 KB** (`16 KB` `__DATA`) | **3.70 ms** | 100% GitHub Desktop v4.0.1 + 382 Octicons (`~92 MB` GUI RSS vs `~650+ MB` Electron) |
| **Lube Text (`ltext`)** | Lube 0.1.1 + C99 `dlopen()` + `JSC` | **3.19 MB** | **519 KB** (`16 KB` `__DATA`) | **3.69 ms** | 100% Notepad++ parity · `7.87 ms` 100K-line read @ 60 FPS · `29 µs` C99 Base64 plugin |
| **Lube Office (`loffice`)** | Lube 0.1.1 + C99 PKZIP/XML + `JSC` | **3.34 MB** *(>1,000× smaller)* | **829 KB** (`16 KB` `__DATA`) | **4.28 ms** | ECMA-376 Word `.docx`, Excel `.xlsx` (300+ fns), PowerPoint `.pptx`, OneNote & Outlook |
