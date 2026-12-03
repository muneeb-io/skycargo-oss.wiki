# Roadmap

Planned and in-progress work:

- **Cargo connection & transfer tracking** — show which shipment connects to which next flight (already surfaced on the Flight Movement board → Connections block; next step: MCT-aware transfer planning across multi-leg routings, auto re-accommodation on offload/delay)
- Customs declarations: production-grade AES (EU) and ACE (US) integrations
- Warehouse / ICHM-mapped handling module
- Report exports (PDF/Excel) for AWB, MVT, NOTOC
- Optional Postgres adapter alongside the SQLite default
- Plugin-style module enable/disable switch per deployment
