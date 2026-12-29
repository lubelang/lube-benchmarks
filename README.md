# Lube Benchmarks (`lubelang/lube-benchmarks`)

**Official public benchmark suites, harnesses, source programs, and reproducible raw results for the [Lube Programming Language](https://lubelang.org) and the [Lube Native Desktop Suite](https://lubecode.org).**

Every benchmark suite in this repository verifies **output parity** across compared implementations and measures wall clock time, user+system CPU time, peak resident memory (`RSS`), and compiled binary / bundle footprint.

---

## Repository Suites

| Suite | Directory | Compared Targets | Workloads & Metrics |
|---|---|---|---|
| **1. Heavy Large-Application Suite vs. Rust** | [`large_app/`](./large_app) | **Lube 0.1.1** (`--build --native --fast` & Pure Bytecode VM) vs. **Rust 1.99** (`rustc -C opt-level=3 -C target-cpu=native` & Cargo `lto = "fat"`, `codegen-units = 1`) | 5 multi-subsystem large-app workloads (`01` 4M-order 5-layer OrderBook & Risk, `02` 315K-node ECS + Cyclic Graph + SSA/AST IR Passes in Safe Arena & OOP, `03` 250K-key Pure-VM OLTP DB + `p99` tail latency, `04` 8-core `sync.SharedBuf` vs `Arc<RwLock>` & `AtomicI64`, `05` 6-package app vs 6-crate Cargo Fat-LTO) — [`REPORT.md`](./large_app/REPORT.md) & [`results.json`](./large_app/results.json) |
| **2. Lube vs. Blood vs. Kova** | [`vs_blood_kova/`](./vs_blood_kova) | **Lube 0.1.1** (`interp`, `--build`, `--native`, `--native --fast`) vs. **Blood 0.0.23** (`--dev`, `--release` LLVM) vs. **Kova 0.2.0** (`dev`, `--release`) | Cold dev compile, cold & warm release compile, startup (`hello`), and 8 runtime workloads (`fib`, `loop`, `sieve`, `matmul`, `nbody`, `sort`, `maps`, `strings`) — [`REPORT.md`](./vs_blood_kova/REPORT.md) & [`results.json`](./vs_blood_kova/results.json) |
| **3. Lube vs. Rust (`-O3`)** | [`vs_rust/`](./vs_rust) | **Lube** (`interp`, `--native`, `--native --fast`) vs. **Rust** (`rustc -C opt-level=3`) | 10 matched `.lube` / `.rs` programs (`fib`, `hello`, `loop`, `maps`, `methods`, `nbody`, `sieve`, `sort`, `strings`, `trees`) — CPU time, peak RSS, and instruction/cycle comparison |
| **4. Lube vs. Python & ML Stack** | [`vs_python/`](./vs_python) | **Lube** + built-in C99 plugins vs. **CPython**, **NumPy**, **`numpy.linalg`**, **PyTorch**, **scikit-learn**, and **`llama-cpp-python`** | 10 domain suites (`core`, `numbers`, `money`, `array`, `linalg`, `nn`, `learn`, `llm`, `isolates`) with deterministic checksum verification |
| **5. VM & Isolate Micro-Benchmarks** | [`micro/`](./micro) | **Lube VM** single-threaded (`map`) vs. multi-core zero-shared-heap isolates (`parallel_map`) | Dispatch, locals, method calls, lists, strings, and parallel scaling |
| **6. Native Desktop Suite vs. Electron & Rust** | [`desktop_suite/`](./desktop_suite) | **Lube Code (`lcode`)**, **Lube Git (`lgit`)**, **Lube Post (`lpost`)** vs. **VS Code**, **RSCode**, **Zed**, **SideX**, **Lapce**, **GitHub Desktop**, **Postman**, **Insomnia**, **Bruno** | Installed `.app` disk size, cold CLI latency, cold GUI time-to-interactive, and full process-tree RSS — [`REPORT.md`](./desktop_suite/REPORT.md) & [`latest_results.json`](./desktop_suite/lube-code/latest_results.json) |

---

## Headline Summary (Apple Silicon `arm64`, macOS)

### A. Heavy Large-Application Scaling: Copy-on-Write Lube vs. Rust (`rustc -O3` & Cargo `lto = "fat"`) ([`large_app/REPORT.md`](./large_app/REPORT.md))

| Workload (7 Trials on Apple M5) | Clean Build (Lube / Rust) | Best Wall (Lube / Rust) | CPU Cycles (Lube / Rust) | Peak RSS (Lube / Rust) | Parity |
|---|---:|---:|---:|---:|:---:|
| **01 OrderBook & Risk** (`4,000,000` orders, 5 nested borrow/`&` layers + 10 CoW audits) | 584 / 289 ms | **12.7** / 13.5 ms (**Lube 1.06×**) | **51.9M** / 55.5M (**-6.5%**) | 2.9 / 1.7 MB | `same` |
| **02a ECS + Graph + AST (Safe Arena)** (16K ECS + 131K cyclic graph + 131K SSA IR, `[0]*N` pools) | 256 / 128 ms | **68.2** / 79.9 ms (**Lube 1.17×**) | **295.6M** / 341.9M (**-13.5%**, **-9.2% instrs**) | **7.2** / 11.1 MB (**-35%**) | `same` |
| **02b ECS + Graph + AST (315K OOP)** (`315,392` dynamic VM `class` instances mutated via `&`) | 253 / 128 ms | 107.8 / 79.9 ms (`1.35×`) | 466.5M / 341.9M | 79.5 / 11.1 MB | `same` |
| **03 OLTP DB & Tail Latency** (`250,000` string keys, `800,000` ops, **100% Pure VM** vs `rustc -O3` `HashMap`) | 365 / 212 ms | 144.3 / 110.3 ms (`1.31×`, `p99 = 45.2 µs`) | 628.3M / 480.3M (**-1.4% fewer instrs**: `2.46B` vs `2.50B`) | 23.3 / 23.2 MB (`1.00×`) | `same` |
| **04a 8-Core vs `Arc<RwLock>`** (8 threads, `400K` contended R/W + `32M` events, `0` `unsafe`) | 328 / 187 ms | **15.9** / 35.4 ms (**Lube 2.23×**) | **346.3M** / 678.5M (**-49.0%**) | 9.3 / 2.3 MB | `same` |
| **04b 8-Core vs `AtomicI64`** (Same 8-thread workload vs lock-free Safe Rust `Arc<Vec<AtomicI64>>`) | 328 / 187 ms | 15.9 / 15.4 ms (`1.03×` virtual tie) | 346.3M / 339.4M (`1.02×`) | 9.3 / 2.2 MB | `same` |
| **05a 6-Pkg vs Cargo `--release`** (**6 packages/crates**, `>24.5M` cross-package calls & stencil borrows) | **248** / 305 ms (**1.23×**) | **58.6** / 125.8 ms (**Lube 2.14×**) | **247.6M** / 549.2M (**-54.9%**) | 3.4 / 1.7 MB | `same` |
| **05b 6-Pkg vs Cargo Fat-LTO** (`lto = "fat"`, `codegen-units = 1`, `-C target-cpu=native`) | **248** / 1,413 ms (**5.71×**) | **58.6** / 125.9 ms (**Lube 2.15×**) | **247.6M** / 553.5M (**-55.3%**) | 3.4 / 1.6 MB | `same` |

- **Lube wins 4 of 5 large-application workloads outright (`01`, `02a`, `04a`, `05`)**, virtually ties raw lock-free `AtomicI64` across 8 independent VM isolates (`04b`), and even in **100% pure interpreted bytecode (`03`)** retires **1.4% fewer CPU instructions than `rustc -O3` `std::collections::HashMap`** (`2.46B` vs `2.50B`, `p99 = 45.21 µs`, `p99/p50 = 1.41×`, zero CoW deep clones).

### B. Lube `0.1.1` vs. Blood `0.0.23` (LLVM) vs. Kova `0.2.0` ([`vs_blood_kova/REPORT.md`](./vs_blood_kova/REPORT.md))

| Metric (Geometric Mean) | Lube (Interp) | Lube `--native` (Checked) | Lube `--native --fast` | Blood `--release` (LLVM) | Kova `--release` |
|---|---:|---:|---:|---:|---:|
| **Cold Dev Compile (9 benches)** | **0 ms** (direct run) | *2.21 ms (`--build`)* | *2.21 ms (`--build`)* | 476.8 ms (`--dev`) | 5.79 ms (`dev`) |
| **Cold Release Compile (9 benches)** | — | 67.3 ms | 67.9 ms (**48.8 KB** `hello`) | 522.4 ms (291 MB RSS) | **6.97 ms** (16.8 MB RSS) |
| **Warm Startup (`hello`, 15 runs)** | **1.63 ms** (1.06 CPU) | 1.99 ms (1.20 CPU) | **1.51 ms** (1.38 MB RSS) | 2.01 ms (1.25 CPU) | 2.02 ms (1.22 CPU) |
| **8 Runtime Workloads (Geo. Wall)** | 127.32 ms | **10.96 ms** | **10.85 ms** (**9.93 ms CPU**) | 14.68 ms (13.51 ms CPU) | 15.97 ms (15.12 ms CPU) |

- **8-for-8 sweep against Kova `0.2.0` (`1.47×` faster wall / `1.52×` faster CPU)** and **`1.35×` faster geometric mean than Blood's LLVM `--release` backend**, with byte-for-byte identical stdout (`same`) across all 9 programs and all 5 execution modes.
- **Uncompiled Lube Interpreter (`0 ms` build)** runs faster than compiled `Kova --release` on `sort(1M)` (`24.28 ms` vs `26.80 ms`), `maps(500k)` (`32.16 ms` vs `35.91 ms`), and `strings(300k)` (`10.51 ms` vs both Blood LLVM `11.32 ms` and Kova `12.15 ms`).

### C. Lube `--native --fast` vs. Rust (`rustc -C opt-level=3`) ([`vs_rust/`](./vs_rust))

- Beats `rustc -C opt-level=3` across **10 / 10** benchmarks (`0.6×–0.8×` geometric mean CPU time — `maps` `0.3×` / `3.2×` faster at `30.3 MB` vs `75.5 MB` Rust RSS; `trees` `0.4×` / `2.24×` faster; `loop`, `sieve` & `strings` `0.6×–0.7×`) while using less peak RSS on **8 / 10** workloads.

### D. Lube + C99 Native Desktop Suite vs. Electron & Rust Apps ([`desktop_suite/REPORT.md`](./desktop_suite/REPORT.md))

| Application | Core Stack | Installed `.app` Size | Standalone Binary | Cold CLI Startup | Active Process-Tree RSS |
|---|---|---:|---:|---:|---:|
| **[Lube Code (`lcode`)](https://github.com/lubelang/lube-code)** | Lube + C99 + `WKWebView` | **3.44 MB** *(417× smaller)* | **783 KB** | **4.12 ms** *(5.4× faster than `rscode`)* | **176.6 MB** (57 VS Code exts, 0 MB Node at boot) |
| *VS Code (Stock)* | *Electron (Chromium + Node)* | *1,433.7 MB* | *—* | *244.9 – 460.4 ms* | *2,295.3 MB (60 procs)* |
| *RSCode v1.151* | *Rust + GPUI + Bun* | *387.0 MB* | *~24 MB* | *12.4 – 25.4 ms* | *~150 – 220 MiB* |
| **[Lube Git (`lgit`)](https://github.com/lubelang/lube-git)** | Lube + C99 + `WKWebView` | **3.90 MB** *(290× smaller)* | **568 KB** | **~4.3 ms** | **~92 MB** |
| *GitHub Desktop v4* | *Electron* | *~1,130.0 MB* | *—* | *~350+ ms* | *~650+ MB* |
| **[Lube Post (`lpost`)](https://github.com/lubelang/lube-post)** | Lube + C99 + `libcurl` + `JSC` | **4.20 MB** *(110× smaller)* | **648 KB** | **~4.5 ms** *(16-req suite in 87 ms)* | **94.8 MB** |
| *Postman Desktop* | *Electron* | *~465.0 MB* | *—* | *~400+ ms* | *~790+ MB* |

---

## Reproducing Locally

```sh
# 1. Heavy 5-workload Large-Application Suite vs. rustc -O3 & Cargo Fat-LTO
python3 large_app/run.py --runs 7

# 2. Lube vs. Blood vs. Kova (9 workloads: compile, startup & runtime)
python3 vs_blood_kova/run.py

# 3. Lube vs. Rust (-C opt-level=3)
python3 vs_rust/run.py --native --fast

# 4. Lube vs. Python / NumPy / PyTorch / scikit-learn
python3 vs_python/run.py

# 5. Lube Code IDE startup, disk & full process-tree memory harness
python3 desktop_suite/lube-code/run_benchmark.py
```

## Links

- **Lube Language & Live Benchmarks**: https://lubelang.org
- **Lube Code, Lube Git & Lube Post Benchmarks**: https://lubecode.org/benchmarks
- **Lube Compiler & Runtime Source**: https://github.com/lubelang/lube
- **Standalone Blood/Kova Benchmark Repo**: https://github.com/lubelang/lube-vs-blood-kova

## License

MIT
