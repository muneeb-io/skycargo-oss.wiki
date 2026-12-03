# Features

Feature list per module (see the README for the full detail and screenshots):

## Booking & Reservation
- Agent ad-hoc + template bookings, airline staff booking on behalf
- Live quotes (M/N/Q rating engine), capacity & embargo checks, allotments
- Confirmation emails, booking lifecycle management

## AWB & Documentation
- 11-digit AWB with IATA check digit (serial mod 7), AWB stock control
- Full IATA Resolution 600a element set (boxes 1A-30), e-AWB (FWB) emission
- CCA correction advice, House AWB / FHL consolidation, AWB print form

## Terminal Ops (Export)
- FOH -> RCS acceptance flow, ULD build-up with compatibility & weight limits
- Load planning, DGR acceptance validation

## Flight & Load Control
- SSIM ingestion (SSM/ASM), flight materialization, cargo manifest
- NOTOC generator for dangerous goods, weight & balance summary

## Import & Delivery
- Arrival flow (ARR/RCF/NFD), delivery orders (partial release supported)
- Discrepancy handling (MISSING/FOUND/DAMAGE/OVER/SHORT/OFFLOAD), claims

## Pricing & Revenue
- Rating engine: M / N / Q weight breaks with rating-up logic, volumetric weight
- Contract rates per agent, valuation charge, CASS-style billing fields

## Cargo Connections
- Transit cargo on 2-leg routings surfaced on the Flight Movement board
- Connections block: next flight out of the landing station + layover hours

## Admin & Messaging
- RBAC roles + fine-grained duty-code layer (Cargospot-style)
- C-IMP message switchboard (FSU/FWB/FHL/FFR/FMA), SSIM inbound, email outbox
