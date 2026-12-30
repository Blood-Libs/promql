# NOTICE

`promql` (`Blood-Libs/promql`, v0.1.0) is an independent implementation of a
Prometheus PromQL parser, AST, semantic validator, canonical formatter,
multi-line prettifier, and in-memory instant evaluator written in pure Blood.

## Upstream Reference & Attribution

The grammar rules, built-in function registry, semantic validation semantics,
prettifier layout rules, and parser/formatter test suite were studied from and
ported with reference to:

- **Repository:** https://github.com/GreptimeTeam/promql-parser
- **Version / Tag:** `v0.11.2`
- **Commit SHA:** `40862d0f8ae79ba9b02bbabc87fe66f711d2a9f3`
- **Original License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Original Copyright:** Copyright 2023 Greptime Team (The GreptimeDB Project Developers)

Upstream `promql-parser` itself derives its grammar rules (`src/parser/promql.y`)
and string-unquoting behavior from Prometheus:

- **Repository:** https://github.com/prometheus/prometheus
- **Original License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Original Copyright:** Copyright 2019 The Prometheus Authors

## License

This Blood implementation is licensed under the Apache License, Version 2.0.
See [`LICENSE`](LICENSE) for the full license text.
