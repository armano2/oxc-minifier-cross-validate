# oxc_minifier cross validation

Fixtures run: 6996

## Summary

| family | smaller | not-idempotent | panic | larger | whitespace | differs | parse-error | config-error | pass | total |
|---|---|---|---|---|---|---|---|---|---|---|
| pass-1 | 2 | 0 | 0 | 11 | 1 | 2 | 0 | 0 | 4 | 20 |
| swc | 139 | 4 | 0 | 383 | 5 | 55 | 2 | 0 | 143 | 731 |
| terser | 430 | 28 | 0 | 957 | 8 | 104 | 9 | 0 | 598 | 2134 |
| uglify | 1111 | 6 | 1 | 1715 | 19 | 236 | 25 | 0 | 998 | 4111 |
| **all** | 1682 | 38 | 1 | 3066 | 33 | 397 | 36 | 0 | 1743 | 6996 |

## Families

| family | fixtures | reports | details |
|---|---:|---:|---|
| pass-1 | 20 | 4 | [pass-1/](pass-1/README.md) |
| swc | 731 | 6 | [swc/](swc/README.md) |
| terser | 2134 | 6 | [terser/](terser/README.md) |
| uglify | 4111 | 7 | [uglify/](uglify/README.md) |

## Reports

| family | kind | fixtures | file |
|---|---|---:|---|
| pass-1 | smaller | 2 | [pass-1/smaller.md](pass-1/smaller.md) |
| pass-1 | larger | 11 | [pass-1/larger.md](pass-1/larger.md) |
| pass-1 | whitespace | 1 | [pass-1/whitespace.md](pass-1/whitespace.md) |
| pass-1 | differs | 2 | [pass-1/differs.md](pass-1/differs.md) |
| swc | smaller | 139 | [swc/smaller.md](swc/smaller.md) |
| swc | not-idempotent | 4 | [swc/not-idempotent.md](swc/not-idempotent.md) |
| swc | larger | 383 | [swc/larger.md](swc/larger.md) |
| swc | whitespace | 5 | [swc/whitespace.md](swc/whitespace.md) |
| swc | differs | 55 | [swc/differs.md](swc/differs.md) |
| swc | parse-error | 2 | [swc/parse-error.md](swc/parse-error.md) |
| terser | smaller | 430 | [terser/smaller.md](terser/smaller.md) |
| terser | not-idempotent | 27 | [terser/not-idempotent.md](terser/not-idempotent.md) |
| terser | larger | 957 | [terser/larger.md](terser/larger.md) |
| terser | whitespace | 8 | [terser/whitespace.md](terser/whitespace.md) |
| terser | differs | 104 | [terser/differs.md](terser/differs.md) |
| terser | parse-error | 9 | [terser/parse-error.md](terser/parse-error.md) |
| uglify | smaller | 1111 | [uglify/smaller.md](uglify/smaller.md) |
| uglify | not-idempotent | 6 | [uglify/not-idempotent.md](uglify/not-idempotent.md) |
| uglify | panic | 1 | [uglify/panic.md](uglify/panic.md) |
| uglify | larger | 1715 | [uglify/larger.md](uglify/larger.md) |
| uglify | whitespace | 19 | [uglify/whitespace.md](uglify/whitespace.md) |
| uglify | differs | 236 | [uglify/differs.md](uglify/differs.md) |
| uglify | parse-error | 25 | [uglify/parse-error.md](uglify/parse-error.md) |
