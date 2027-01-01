# promql

A pure Blood (`v0.0.26`) Prometheus PromQL 2.x/3.x parser, typed AST, semantic
validator, canonical formatter, multi-line prettifier, and in-memory instant
evaluator.

- **Pure & sandbox-safe:** `caps: []`, `0 unsafe`, zero FFI, `wasm32-unknown-unknown` ready.
- **Fast byte-level lexer:** 256-byte ASCII classification LUT, zero-copy token spans, allocation-free case-insensitive keyword dispatch.
- **Complete PromQL 2.x/3.x grammar:** Pratt precedence climbing (`^` right-associative, unary `+`/`-` below `^`), compound durations, numeric underscores/hex/octal/`Inf`/`NaN`, `@` modifiers, `offset`, subqueries `[range:step]`, `on`/`ignoring`/`group_left`/`group_right`/`bool`/`fill*`, OR label matchers, and Prometheus 3.x UTF-8 quoted identifiers.
- **Full semantic validator:** type checking (`Vector`, `Matrix`, `Scalar`, `String`), all 14 aggregators, 92 built-in Prometheus functions + custom function support, regex validation via official Blood `regex`, `MAX_DEPTH = 128` recursion guard.
- **Formatter & Prettifier:** canonical single-line `format(expr)` and multi-line indented `prettify(expr)` with full parse roundtrip fidelity.
- **In-memory instant evaluator:** `InMemoryStore` + `eval_instant` for selectors, regex matchers, binary vector matching, all 14 aggregations, `rate` (with counter resets), `increase`, `delta`, `*_over_time`, `histogram_quantile`, `label_join`, `label_replace`, subqueries, and math functions.

## Installation

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/promql/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/promql/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/promql@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/promql/](https://blood-libs.github.io/promql/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.695 ms | 2.657 ms | **Blood 3.82× faster** |
| WASM32 `Oz` gz | 215.6 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 981.9 KiB / 2812 KiB | 2225.1 KiB / 4716 KiB | -56% ELF |
| LLVM Tests | 35/35 passed (5.13s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Or in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "promql"
            source: .Git {
                url: "https://github.com/Blood-Libs/promql.git"
                tag: "v0.1.0"
            }
        }
    ]
}
```

## Quick Start

### Parse, Validate, Format, and Prettify

```blood
let ast: promql.Expr = promql.parse(
    "histogram_quantile(0.95, sum by (job, le) (rate(http_request_duration_seconds_bucket{code=~\"2..\"}[5m])))"
)?

assert ast.value_type() == .Vector

let compact: str = promql.format(ast)
let pretty: str = promql.prettify_with_width(ast, 60u64)
```

### Custom Extension Functions (e.g. Thanos `xrate`)

```blood
let custom: Vec<promql.FunctionSpec> = [
    promql.FunctionSpec.new("xrate", [.Matrix], 0i32, .Vector, true),
]
let ast: promql.Expr = promql.parse_with_functions(
    "sum by (instance) (xrate(http_requests_total[5m]))",
    custom.view_of(),
)?
```

### In-Memory Instant Evaluation

```blood
let store: promql.InMemoryStore = promql.InMemoryStore.new()
store.add_metric("http_requests_total", [("job", "api"), ("instance", "a")], [
    (60_000i64, 100.0),
    (120_000i64, 160.0),
    (180_000i64, 220.0),
    (240_000i64, 280.0),
    (300_000i64, 340.0),
])

let val: promql.EvalValue = promql.eval_instant_query(
    "sum by (job) (rate(http_requests_total{job=~\"api|web\"}[4m]))",
    store,
    300_000i64,
)?
// => EvalValue.Vector([InstantSample { labels: [job="api"], value: 1.0, ... }])
```

## Parity Matrix vs `GreptimeTeam/promql-parser` (`v0.11.2`)

| Area | Feature | Status | Notes |
|---|---|---|---|
| **Lexer** | Numbers (int, float, sci, hex, Go octal, underscores, `Inf`/`NaN`) | Full | Case-insensitive `Inf`/`NaN`; underscores validated (`1_000`, `0x1F_FF`) |
| **Lexer** | Strings (`"..."`, `'...'`, `` `...` ``) & escapes (`\x`, `\u`, `\U`, `\OOO`) | Full | Multi-byte UTF-8 sequences via `\x`/`\OOO` validated strictly |
| **Lexer** | Compound durations (`y w d h m s ms`) & float seconds | Full | Strict descending order, no duplicates, overflow-checked `i64` ms |
| **Lexer** | Comments, brace/bracket modes, `or` inside `{...}`, `fill*` lookahead | Full | 256B ASCII LUT, zero-copy `Token { kind, start, end }` |
| **Parser** | Exact PromQL operator precedence & right-assoc `^` | Full | Pratt parser; `-2^2 == -(2^2)`, `2^3^4 == 2^(3^4)`, `MAX_DEPTH = 128` |
| **Parser** | Vector & Matrix selectors, Subqueries `[range:step]` | Full | `@ <ts>`, `@ start()`, `@ end()`, `offset [+-]dur` |
| **Parser** | Binary modifiers (`bool`, `on`, `ignoring`, `group_left/right`, `fill*`) | Full | Duplicate labels in grouping lists rejected |
| **Parser** | All 14 aggregation operators (`sum`..`limit_ratio`) | Full | `by`/`without` before or after args; parameter type-checked |
| **Parser** | Built-in function registry (92 functions) & custom functions | Full | All 91 upstream functions + Prometheus 2.x `holt_winters`; stateless `parse_with_functions` |
| **Parser** | Prometheus 3.x UTF-8 quoted identifiers & OR label matchers | Full | `{"metric.name", "label.key"="v"}`, `{a="1" or b="2"}`, `info()` check |
| **Validator** | Regex compilation & non-empty matcher validation | Full | Official Blood `regex` (`caps: []`) with Go literal `{...}` fallback |
| **AST** | `ValueType`, `Expr.value_type()`, `Eq` (`NaN == NaN`), `walk_expr` | Full | Pure algebraic types (`Box<Expr>`) |
| **Formatter** | Canonical `format(expr)` & multi-line `prettify(expr)` | Full | Exact upstream layout rules, sorted matchers, roundtrip-verified |
| **Evaluator** | In-memory instant query engine (`eval_instant`) | Bonus | Beyond upstream parser: selectors, joins, all 14 aggs, `rate`/resets, `*_over_time`, `histogram_quantile`, `label_replace`, subqueries |
| **Serde** | JSON AST serialization (`feature = "ser"`) | Not included | Planned if needed; AST types derive `Show` and `Eq` |
| **AST** | Dynamic `Extension(Arc<dyn ExtensionExpr>)` node | Not included | Blood models ASTs statically without `dyn` trait objects |

## Known Limitations

- **Evaluator function coverage:** The parser/validator recognizes and type-checks all 92 Prometheus built-in functions, while `eval_instant` implements the core ~45 runtime functions (selectors, joins, all 14 aggregations, `rate`/`irate`/`increase`/`delta`/`idelta`/`deriv`/`predict_linear`/`changes`/`resets`, all standard `*_over_time`, `histogram_quantile`, `label_join`/`label_replace`, math/trig/rounding/clamping, `vector`/`scalar`/`absent`/`sort`/`time`/`timestamp`/`pi`/`min_of`/`max_of`, and subqueries). Remaining functions (calendar/date helpers like `year`/`month`/`hour`, native-histogram functions like `histogram_fraction`/`histogram_avg`, `double_exponential_smoothing`, `mad_over_time`, `integral`, `info`) parse and validate cleanly and return `EvalError.Unsupported` if passed to `eval_instant`.
- **Range query driver:** `eval_instant` evaluates a single timestamp (and internal subqueries); stepping over `[start, end, step]` is left to the caller to drive in a loop.
- **Native histograms:** Classic bucket histograms (`le` label + `histogram_quantile`) are evaluated; native histogram sample payloads are not yet represented in `Sample`.
- **Custom functions:** Provided per call via `parse_with_functions(input, extra)` instead of global mutable state, keeping the library pure (`caps: []`) and safe under concurrency/WASM.

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `ParseError` and `EvalError` types |
| `token.blood` | `TokenKind`, zero-copy `Token`, case-insensitive keyword matcher |
| `util.blood` | Duration/number/string codecs, label checks, PromQL regex compiler |
| `lexer.blood` | 256-byte LUT byte-level PromQL scanner |
| `ast.blood` | Typed PromQL AST, `ValueType`, `Eq`, and `walk_expr` |
| `functions.blood` | 92 Prometheus built-in `FunctionSpec` definitions & lookup |
| `parser.blood` | Pratt parser, modifier parsing, and full semantic validator |
| `format.blood` | Canonical `format` and multi-line `prettify` / `prettify_with_width` |
| `eval.blood` | `InMemoryStore` and `eval_instant` / `eval_instant_query` engine |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `GreptimeTeam/promql-parser` 0.11.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`1692477440145765043`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse and semantically validate 180 production PromQL queries (25 KiB: `histogram_quantile`, `rate`/`irate`/`predict_linear`, subqueries, `@`/`offset`, `on`/`ignoring`/`group_left`, regex matchers), format canonically, and prettify every AST.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.695 ms/call | 2.657 ms/call | **Blood 3.82× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2812 KiB | 4716 KiB | -40% |
| **Native ELF binary** (stripped release) | 981.9 KiB | 2225.1 KiB | -56% |
| **Release build time** (cold) | 10.9s | 17.5s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.527 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 721.5 KiB / **262.7 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 498.1 KiB / **215.6 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=35 executed=35 passed=35 failed=0 skipped=0 refused=0` (5.13s) | — | 0 failed, 0 refused |

> **Honest note:** Hand-written 256B-LUT lexer + Pratt parser beats GreptimeDB's LR `promql-parser` by **3.82× natively** (`0.695 ms` vs `2.657 ms`) with **-56% smaller ELF** and **-40% lower RSS** — and compiles 100% freestanding to `wasm32-unknown-unknown` (`215.6 KiB` `Oz` gz, `0` imports), whereas Rust `promql-parser` fails freestanding WASM with 7 `wasm-bindgen` imports (`chrono`). Also includes an in-memory instant evaluator (`InMemoryStore` + `eval_instant`).
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md) for upstream credits (`GreptimeTeam/promql-parser` v0.11.2 and `prometheus/prometheus`).
