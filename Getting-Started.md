# Getting Started

## Prerequisites

- **Bun** >= 1.x (https://bun.sh)
- Git
- (Optional) Node.js 20+ if you prefer npm/npx for Prisma commands

## Install

```bash
git clone https://github.com/muneeb-io/skycargo-oss.git
cd skycargo-oss
bun install
```

## Database

The project uses SQLite via Prisma — no external database server needed.

```bash
bunx prisma generate
bunx prisma db push
```

## Seed demo data

```bash
bun run seed
```

This loads demo cities, airports, a fictional carrier ("SKYCARGO (DEMO)", AWB prefix 555), duty-code catalog shards, ULDs and sample shipments.

## Run

```bash
bun run dev
```

Open http://localhost:3000 — the operations dashboard is the landing module.

## Verify the toolchain

```bash
bun run lint          # ESLint
bash tests/run.sh all # full test suite (651 tests)
```
