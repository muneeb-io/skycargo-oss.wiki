# SkyCargo OSS

**SkyCargo OSS** is a modular, end-to-end **Air Cargo Management System** built for freighter and belly-cargo operations. It covers the complete cargo lifecycle — from booking and AWB issuance to flight movement, ULD control, dangerous goods, customs documentation and operational dashboards.

It is written as a set of **independent, composable modules**, so you can adopt the whole system or just the modules you need.

---

## Highlights

| Area | What it does |
|---|---|
| **AWB** | Air Waybill creation, numbering with IATA check-digit rule (serial mod 7), AWB print sample generation |
| **Flight Movement** | MVT (movement) messages, flight legs, delay codes, NOTOC for dangerous goods |
| **ULD Control** | ULD inventory, build-up and breakdown tracking |
| **Dangerous Goods** | DGR declarations, NOTOC generation, acceptance checks |
| **Duty & Crew Ops** | Duty-code catalog, rostering groundwork, crew scheduling references |
| **Customs** | Declaration workflows (AES for EU, ACE for US as roadmap examples) |
| **Ops Dashboard** | Real-time operational overview of flights, shipments and alerts |

## Tech Stack

- **Next.js 16** (App Router, Turbopack) + **TypeScript**
- **Prisma ORM** with a SQLite database (57 models, TEXT primary keys)
- **Tailwind CSS** + shadcn/ui-style components
- **Bun** for install/scripts; **bash test runner** with 651 passing tests
- **GitHub Actions CI**: lint + full test suite on every push

## Quick Start

```bash
bun install
bunx prisma generate
bunx prisma db push
bun run dev
```

Then open http://localhost:3000

## Documentation Pages

- [[Getting Started]] — installation, environment, first run, seeded demo data
- [[Architecture]] — module layout, folder structure, data flow
- [[Features]] — full feature list per module
- [[Data Model]] — Prisma schema overview and key entities
- [[Testing and CI]] — test runner, CI pipeline, how to add tests
- [[Screenshots]] — UI gallery
- [[Roadmap]] — planned modules and enhancements

## Status

Actively developed. All demo data uses fictional carriers, XX- demo aircraft registrations and unassigned AWB prefix 555 — no real airline identity.

## License

See the repository for licensing details.
