# GaliPark 🅿️

**Making Nagpur's hidden side-lane parking visible, trusted and used.**

## The problem
On Nagpur's busy main streets (Sitabuldi,Dharampeth, Sadar), vehicles park along the kerb and choke traffic, while legal parking space in nearby side lanes sits empty. Drivers don't know it exists, can't tell if it's free, and don't trust it.

## Our solution  
GaliPark works in three layers:
1. **Ground layer:** surveyed, legally cleared side lanes with clear signboards and QR codes, plus "Parking behind" guide boards on the main street.
2. **Information layer:** availability through WhatsApp, QR scan, missed call and Google Maps, in Marathi, Hindi and English. No app download needed.
3. **Trust layer:** local lane stewards who confirm each lane is free and safe, backed by NMC and traffic police. Stale updates show as "Not confirmed" instead of a false green.

## Demo
This repo contains a clickable prototype (`index.html`) with:
- **Driver chat:** a WhatsApp-style bot that finds nearby lanes (English / मराठी)
- **Steward screen:** update a lane to Free, Filling or Full, and the driver chat changes instantly
- **City dashboard:** kerb-parking count, search time and side-lane use

All data in the demo is simulated.

**Live demo:** <add your link here>

## Rollout plan
- **Phase 0:** survey lanes and take baseline measurements
- **Phase 1:** low-tech pilot (10-15 lanes, signage, stewards, WhatsApp bot)
- **Phase 2:** expand to 2-3 markets and add sensors only on the busiest lanes
- **Phase 3:** city scale with NMC integration

## How we measure success
- Fewer vehicles parked on the main-street kerb at peak
- Shorter time to find parking
- Higher side-lane use
- User trust score and status accuracy

## Run locally
Open `index.html` in any browser. No installation needed.

## Tech
Plain HTML, CSS and JavaScript (single file). Planned backend: Supabase or Firebase, WhatsApp Business API, a missed-call/IVR service.

## Team
<add your team name and members>
