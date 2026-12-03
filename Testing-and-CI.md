# Testing and CI

## Test runner

```bash
bash tests/run.sh all
```

- 651 tests, 0 failures (current baseline)
- Unit tests: `tests/unit/*.test.ts` (AWB print form, MVT, NOTOC, AWB numbering…)
- Python-side checks: `aircargo/tests/unit/`

## CI

GitHub Actions (`.github/workflows/ci.yml`):

1. `bun install`
2. `prisma generate` + `prisma db push`
3. `bun run lint`
4. `bash tests/run.sh all`

Every push runs the full suite; the badge in the README reflects the latest run on `main`.
