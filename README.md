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

<!-- blood-libs:install:start -->
```sh
blood pkg add github:Blood-Libs/promql@v0.1.0
```
<!-- blood-libs:install:end -->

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

## Credits & License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md) for upstream credits (`GreptimeTeam/promql-parser` v0.11.2 and `prometheus/prometheus`).
