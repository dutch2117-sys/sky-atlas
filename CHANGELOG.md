# Changelog

## 0.3.1 — current playtest
- Replaced the generic map polygon with simplified geographic coastlines, country boundaries, Great Lakes and selected Midwest state lines. Shared projection for airport pins and land; all 30 airport coordinates tested inside drawn land.
- Continental major-airport filtering, selectable regional views and persistent zoom preference; regional airport selector and optional competitor layer.
- Moving player and competitor markers use simulated flight time and great-circle interpolation; tap for flight details and ETA. Route lines refresh with competitor growth.
- Export/import versioned JSON save files; validation and replacement confirmation; import available from the welcome screen and Company.
- Custom SVG and 180×180 PNG icon, manifest and network-first service worker for offline access after successful online load.
- JavaScript syntax, simulated marker movement, map filtering, land checks, save round-trip validation and first-run import UI checked. Live iPhone/browser rendering, actual file picker/export, installed icon and offline behavior still require device testing. Map is schematic; no arbitrary pinch zoom or pan yet.

## 0.3
- Five simulated competing airlines with differentiated aircraft and business strategies.
- Shared direct passenger/cargo demand, simulated departures and arrivals, operating expenses and revenue, budget-funded expansion.
- Industry rankings, revenue market share, route competitor information and industry news.
- Existing saves migrate automatically; ranking statistics start at migration. Fixed new-flight duration to use aircraft speed instead of range.
- Syntax, mock-browser three-game-day simulation and asset-preserving save migration tested. Live iPhone/browser gameplay, balance and long offline performance not yet verified. AI uses direct round-trip routes, no acquisitions or AI transfers yet. Automated player departures receive priority at simultaneous dispatches.

## 0.2.1
- Bidirectional demand and immediate demand for new operational airports.
- Directional and round-trip profit estimates, automated empty returns when justified, dispatch availability refresh.
- Demand estimates and balancing provisional; live gameplay testing incomplete.

## 0.2
- Destination-specific passenger and cargo demand, transfers, expiration and delivery revenue.
- Countdown formatting, route profit estimates, and real-time 500-mile aircraft benchmark.

## 0.1
- Initial playable standalone prototype: world, fleet, routes, market, company, local saves and basic flight automation.
