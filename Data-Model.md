# Data Model

Schema: `prisma/schema.prisma` — **57 models**, TEXT primary keys.

Core entity groups:

- **Reference data**: City, Airport, Carrier, AircraftType, AircraftProfile, DutyCode (3 shard files)
- **Shipments**: Shipment, Booking, AWB, AWBItem, AWBPrintSample
- **Flights**: Flight, FlightLeg, FlightMovement, MVT message records, DelayCode
- **ULD**: ULD, ULDBuildUp, ULDBreakDown
- **Dangerous goods**: DGDeclaration, NOTOC entries
- **Ops**: notifications, alerts, user preferences

Demo data uses the fictional carrier SKYCARGO (DEMO), unassigned AWB prefix 555, and XX- demo tails.
