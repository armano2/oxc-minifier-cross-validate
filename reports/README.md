# oxc_minifier cross validation

Fixtures run: 6996

## Summary

| family | smaller | not-idempotent | panic | larger | whitespace | differs | parse-error | config-error | pass | total |
|---|---|---|---|---|---|---|---|---|---|---|
| pass-1 | 2 | 0 | 0 | 9 | 1 | 3 | 0 | 0 | 5 | 20 |
| swc | 157 | 3 | 0 | 363 | 5 | 57 | 2 | 0 | 144 | 731 |
| terser | 455 | 29 | 0 | 923 | 9 | 101 | 9 | 0 | 608 | 2134 |
| uglify | 1164 | 2 | 0 | 1667 | 20 | 229 | 24 | 0 | 1005 | 4111 |
| **all** | 1778 | 34 | 0 | 2962 | 35 | 390 | 35 | 0 | 1762 | 6996 |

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
| pass-1 | smaller | 2 | [pass-1/smaller.md](pass-1/smaller.md) |
| pass-1 | larger | 9 | [pass-1/larger.md](pass-1/larger.md) |
| pass-1 | whitespace | 1 | [pass-1/whitespace.md](pass-1/whitespace.md) |
| pass-1 | differs | 3 | [pass-1/differs.md](pass-1/differs.md) |
| swc | smaller | 157 | [swc/smaller.md](swc/smaller.md) |
| swc | not-idempotent | 3 | [swc/not-idempotent.md](swc/not-idempotent.md) |
| swc | larger | 363 | [swc/larger.md](swc/larger.md) |
| swc | whitespace | 5 | [swc/whitespace.md](swc/whitespace.md) |
| swc | differs | 57 | [swc/differs.md](swc/differs.md) |
| swc | parse-error | 2 | [swc/parse-error.md](swc/parse-error.md) |
| terser | smaller | 455 | [terser/smaller.md](terser/smaller.md) |
| terser | not-idempotent | 28 | [terser/not-idempotent.md](terser/not-idempotent.md) |
| terser | larger | 923 | [terser/larger.md](terser/larger.md) |
| terser | whitespace | 9 | [terser/whitespace.md](terser/whitespace.md) |
| terser | differs | 101 | [terser/differs.md](terser/differs.md) |
| terser | parse-error | 9 | [terser/parse-error.md](terser/parse-error.md) |
| uglify | smaller | 1164 | [uglify/smaller.md](uglify/smaller.md) |
| uglify | not-idempotent | 2 | [uglify/not-idempotent.md](uglify/not-idempotent.md) |
| uglify | larger | 1667 | [uglify/larger.md](uglify/larger.md) |
| uglify | whitespace | 20 | [uglify/whitespace.md](uglify/whitespace.md) |
| uglify | differs | 229 | [uglify/differs.md](uglify/differs.md) |
| uglify | parse-error | 24 | [uglify/parse-error.md](uglify/parse-error.md) |
