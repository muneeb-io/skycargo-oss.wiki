# Architecture

## High-level

Single Next.js application, modular by domain. Each cargo domain (AWB, Flight Movement, ULD, DG, Customs, Crew/Duty) lives in its own module folder with its own API routes, components and types.

## Layers

1. **UI layer** — `src/app` (App Router pages) and `src/components/cargo/*` domain components
2. **API layer** — `src/app/api/<domain>/route.ts` server handlers
3. **Data layer** — Prisma schema (`prisma/schema.prisma`, 57 models) over SQLite (`prisma/data`)
4. **Tooling** — `scripts/` (AWB print sample generator, batch validation, fleet plates), `tests/` (unit + integration)

## Key conventions

- TEXT primary keys for portability across SQLite -> Postgres migrations
- Hydration-safe mount sync pattern for client components
- Duty-code catalog stored as 3 ordered shard files, read in order by the seed
- AWB check-digit: serial mod 7 (IATA standard)

## Data flow

Page -> domain component -> API route -> Prisma query -> SQLite
