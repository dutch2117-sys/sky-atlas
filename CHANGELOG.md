# Changelog

## 0.4.2 — current playtest
- Six station levels determine concurrent player flight slots, per-leg handling and transfer storage. Flights reserve slots at both endpoints for the whole leg; idle automated assignments ordered by least recent departure to reduce starvation. Public waiting demand remains shared, separate from player transfer storage.
- Eight specialized facilities: passenger terminal, cargo warehouse, medical center, cold storage, express center, premium lounge, maintenance hangar, fuel depot. Five levels capped by station level; demand, handling, fuel and service effects implemented. Industrial terminal and weather center deferred.
- Timed routine service and major overhaul every 500 flight hours; automation schedules service, hangar discounts and reduced downtime. Aircraft age/hour limits require retirement on the ground; assignments pause, owned planes scrap at 8% of list price, leased aircraft return normally. Old saves initialize their next overhaul from current hours.
- New Home tab opens by default: trailing revenue/profit per real hour, active flight progress with existing pixel sprites, deliveries, milestones and offline catch-up report after gaps of at least five real minutes. Map remains optional.
- Tested syntax, airport slot contention and fairness, terminal storage, fuel discount, transfer overflow, timed service and overhaul, retirement/index remapping, six-tab mock rendering, operational and locked airports in text view, map view, save migration and zero-aircraft validation. Live device rendering, long offline simulation, balance and full fleet routing optimization remain pending.

## 0.4.1
- New aircraft orders have delivery times; used dealer inventory refreshes every three game days. Used planes have age, prior hours and condition. Leases arrive immediately, with 10% upfront and 1% weekly rent. Overdue lease payments ground future departures until settled; assigned aircraft must be released before sale/return.
- Owned aircraft resale values, prepaid orders, loan and lease balances, estimated company equity; performance-based credit and 30/60/120-day loans with daily payments. Manufacturer loyalty at 30 purchases speeds delivery by 25%. Existing loan and fleet data migrate.
- Optional persistent text-first World view with airport lists, station development, demand and live active-flight countdowns; map remains available, aircraft sprites unchanged. Collection tracks acquired models since migration, including sold/returned models.
- Simulated order arrival, used purchase, sale index remap, lease arrears and settlement, loan repayment, text/map UI, import/migration and delivery refresh tested. Actual live device/browser rendering and balance not verified. Used listings are generated dealer stock, not competitor disposals; exclusive manufacturer models, long-term retirement, and full balance sheet remain future work.

## 0.4
- Responsive layout: phone bottom nav; tablet top nav and two-column map/route views; desktop sidebar, expanded map and multi-column management cards.
- Multi-airport circuits with 3–6 stops, manual flights and level-3 circuit automation; research unlocks level-4 circuit ordering and level-5 smart groups. Smart dispatch uses a current-demand profit-per-hour heuristic with one-leg lookahead, not a global fleet optimizer. Pause and remove assignments; preserve existing round trips and saves.
- Basic loans, game-time interest and repayments, aircraft condition and service, station level upgrades with arrival fee and turnaround benefits, manufacturer purchase-count discounts.
- Syntax, simulated circuit and smart dispatch, aircraft wear, station upgrades, loan repayment, save validation/migration (including an active flight) and five-tab mock rendering tested. Live browser/iPad/iPhone visual testing, full optimization accuracy and balance remain pending. Leasing, used aircraft, specialized facilities, retirement, full fleet optimization and acquisitions/alliances are still future work.

## 0.3.1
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
