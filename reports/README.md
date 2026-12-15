# oxc_minifier cross validation

Fixtures run: 6996

## Summary

| family | smaller | not-idempotent | panic | larger | whitespace | differs | parse-error | config-error | pass | total |
|---|---|---|---|---|---|---|---|---|---|---|
| pass-1 | 3 | 0 | 0 | 8 | 1 | 3 | 0 | 0 | 5 | 20 |
| swc | 164 | 3 | 0 | 348 | 5 | 57 | 2 | 0 | 152 | 731 |
| terser | 516 | 27 | 0 | 858 | 9 | 100 | 9 | 0 | 615 | 2134 |
| uglify | 1331 | 2 | 0 | 1518 | 16 | 232 | 24 | 0 | 988 | 4111 |
| **all** | 2014 | 32 | 0 | 2732 | 31 | 392 | 35 | 0 | 1760 | 6996 |

## Families

| family | fixtures | reports | details |
|---|---:|---:|---|
| pass-1 | 20 | 4 | [pass-1/](pass-1/README.md) |
| swc | 731 | 6 | [swc/](swc/README.md) |
| terser | 2134 | 6 | [terser/](terser/README.md) |
| uglify | 4111 | 6 | [uglify/](uglify/README.md) |

## Reports

| family | kind | fixtures | file |
|---|---|---:|---|
| pass-1 | smaller | 3 | [pass-1/smaller.md](pass-1/smaller.md) |
| pass-1 | larger | 8 | [pass-1/larger.md](pass-1/larger.md) |
| pass-1 | whitespace | 1 | [pass-1/whitespace.md](pass-1/whitespace.md) |
| pass-1 | differs | 3 | [pass-1/differs.md](pass-1/differs.md) |
| swc | smaller | 164 | [swc/smaller.md](swc/smaller.md) |
| swc | not-idempotent | 3 | [swc/not-idempotent.md](swc/not-idempotent.md) |
| swc | larger | 348 | [swc/larger.md](swc/larger.md) |
| swc | whitespace | 5 | [swc/whitespace.md](swc/whitespace.md) |
| swc | differs | 57 | [swc/differs.md](swc/differs.md) |
| swc | parse-error | 2 | [swc/parse-error.md](swc/parse-error.md) |
| terser | smaller | 516 | [terser/smaller.md](terser/smaller.md) |
| terser | not-idempotent | 26 | [terser/not-idempotent.md](terser/not-idempotent.md) |
| terser | larger | 858 | [terser/larger.md](terser/larger.md) |
| terser | whitespace | 9 | [terser/whitespace.md](terser/whitespace.md) |
| terser | differs | 100 | [terser/differs.md](terser/differs.md) |
| terser | parse-error | 9 | [terser/parse-error.md](terser/parse-error.md) |
| uglify | smaller | 1331 | [uglify/smaller.md](uglify/smaller.md) |
| uglify | not-idempotent | 2 | [uglify/not-idempotent.md](uglify/not-idempotent.md) |
| uglify | larger | 1518 | [uglify/larger.md](uglify/larger.md) |
| uglify | whitespace | 16 | [uglify/whitespace.md](uglify/whitespace.md) |
| uglify | differs | 232 | [uglify/differs.md](uglify/differs.md) |
| uglify | parse-error | 24 | [uglify/parse-error.md](uglify/parse-error.md) |
