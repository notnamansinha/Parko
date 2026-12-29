# Audit: instruction coverage and research width (critic pass 1)

Date: 2026-11-28. Role: instruction and width critic (hyperresearch method: split the query into atomic items, build a coverage matrix, find every uncovered or thin item).
Inputs read in full: `query.md`, `CONTEXT.md`, `pending.md`, all six notes in `research_notes/UC basement smart parking plan/`, the first-draft report `reports/UC basement smart parking plan.md`, and the colleague's PDF (text plus all four embedded images, extracted and zoomed).

**Abbreviations**
- Notes: **CC** = campus_context.md · **OD** = occupancy_detection_tech.md · **AN** = anpr_vehicle_identity.md · **VP** = vendor_pricing_india.md · **PA** = prior_art_open_source.md · **BA** = backend_architecture.md
- Report sections:
  - R§0: lead paragraph
  - R§1: "Bays decide 'free'; ramps count the bikes"
  - R§1.1: "Ramp counting needs its own cameras…"
  - R§2: "Zero error is unattainable…"
  - R§2.1: "A bay turns free only with two witnesses…"
  - R§2.2: "Verification turns the promise…"
  - R§3: "Choose the detector…" (R§3.1: "Accuracy, not licence…"; R§3.2: "Video decoding…")
  - R§4: "A flat-priced core…"
  - R§4.1: "The gate board must go blank…"
  - R§5: "Five-year cost…" (R§5.1: "Privacy and law…")
  - R§6: "The colleague's proposal is the right spine…"
  - R§7: "Extending beyond UC…" (R§7.1: "Phased plan…")
  - R§8: "Decision checklist"
  - R§9: "Data still to collect on site"
- Depth: none / thin / adequate / strong. "Thin" also covers anything answered only by an assumption or an estimate.
- Evidence: peer-reviewed / official / vendor claim / listing / forum / estimate-only.

---

## 0. New evidence found during this audit (quick checks; next wave should verify)

These quick checks change several matrix verdicts, so they come first.

| # | Finding | Source | Consequence |
|---|---|---|---|
| N1 | **B-1 bay counts can be read from the colleague's own floor plan.** The plan's scale bar is consistent with the published 96 × 36 m footprint (plan width ≈ 97 m at 13.8 px/m), so the scale is trustworthy. Counting drawn bays gives **cars ≈ 49**: C0 = 5, C1 = 16, C2 = 14, C3 = 14 (±2). Drawn **2W places ≈ 125** (±15): W1 ≈ 16, W2 ≈ 33, W3 ≈ 15, W4 ≈ 24, W5 ≈ 37. | PDF Fig. 4.2 (embedded image 4, 1470 × 850 px), zoomed crops | Capacity was never extracted before this audit. The report and VP §9 still use **assumed 120 car + 400 2W**. |
| N2 | **The B-2 floor plan is public.** ArchDaily gallery image 36 "Basement 2 floor plan" ([image](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg)). Drawn **cars ≈ 47**: three islands of 14 / 16 / 14 plus 3 near the north wall. Drawn **2W ≈ 130–150**. The east end holds the **STP plant room**, pump rooms (LVL −7000), fire tanks, RO plant, and UF/gardening tanks. B-1 also has a published plan ([image 35](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg)). | [ArchDaily project page](https://www.archdaily.com/1001655/ahmedabad-university-centre-stephane-paumier-architects) | pending.md B ("B-2 floor plan … PDF only shows B-1") and R§9 treat this plan as missing, but it is closable at the desk. The STP is confirmed in B-2 (CC Q2 was unsure). |
| N3 | **Ceiling height can be scale-read from the cross-section.** Basement floor-to-floor is ≈ 3.5 m (B-1) and ≈ 3.7 m (B-2). These are approximate (±0.2 m) and are not clear height under beams. The section also labels a **"Security Centre"** on UC's first floor, plus cafeteria, food street, function room, faculty club, career cell and a rooftop sports area. | [ArchDaily cross-section 1](https://images.adsttc.com/media/images/6474/8992/3d39/be5c/ba41/28d6/large_jpg/08-cross-section-1-10.jpg) | The height makes ceiling ultrasonic (2–4 m) feasible but limits top-down ramp-camera height. The Security Centre is the likely DVR room and edge-box location. UC's functions drive event and visitor peaks. |
| N4 | **UC totals per the drawings are ≈ 96 car bays and ≈ 255–290 2W places.** CC Q2's estimate of "700–950 bikes per level" is **about 5× too high**. VP §9's 400 2W is high and its 120 cars is about 25% high. Re-running VP §9 V1 with 96 bays drops the mid 5-year vendor TCO from ₹14.63 lakh to about **₹12.7 lakh**. | Derived from N1 and N2 | The report's cost headline and its 2W display-margin reasoning rest on unverified quantities. **As-built counts must still be checked on site**, because painted reality may differ from the architect's drawing. |
| N5 | **The plan shows the circulation layout.** Traffic runs in a one-way loop around three island blocks. The G↔B-1 ramp (north-east) and the B-1↔B-2 ramp (north-west) are each drawn with **two opposed lanes**. On B-2, 2W rows flank the ramp landing. A chiller plant room (198 m²) sits in B-1 next to C3. | PDF Fig. 4.2; ArchDaily B-2 | This gives concrete ramp count-point and camera-placement inputs that no note uses. |
| N6 | **The colleague's "what the camera sees" image looks like an eye-level photo, not a CCTV frame**: there is no on-screen timestamp and it is taken at low height. It **shows a legible number plate**. Its mock "B1-C2" shows 10 bays, but the plan has 14. | PDF p.2 image | The image does not establish real CCTV geometry. It must be redacted before anything is open-sourced. The mock's bay count is illustrative only. |
| N7 | **A Reddit search was retried and found nothing on AU parking.** It did surface **CEPT University student studio portfolios on Ahmedabad parking** (e.g., [portfolio.cept.ac.in](https://portfolio.cept.ac.in/fp/strategic-plan-for-urban-transport-system-ut4000-spring-2024/parking-nobody-owns-the-space-but-everybody-uses-spring-2024-put23094)). | WebSearch | This is a local research channel no note has used. |

---

## A. Atomic items

### From the messages

| # | Exact phrase (verbatim from query.md) | Atomic requirement |
|---|---|---|
| 1 | "our university has 4 parking places as of now" | Inventory and characterise all 4 sites (type, capacity, users, access points) |
| 2 | "one is BK building inside HL" | Identify and locate the BK/HL site and its parking; establish its ownership and permission chain |
| 3 | "GICT building it has 2 one for staff and one for students in one place" | Map GICT's **two** areas and which group (staff or students) parks where |
| 4 | "for staff its 2 wheeler and 4 wheeelrr speread out" | Detection and counting for **scattered, unmarked** mixed 2W/4W parking |
| 5 | "then its SAS but its closed as of now for kids" | SAS status, reason for closure, reopening, and whether it is in scope |
| 6 | "theres UC with 2 basement levels" / "We need to start with the UC parking 2 floowrs" | UC two levels as Phase 1; a phased plan |
| 7 | "(students only have 2 wheeler parking) only 4 wheeler are for prof in UC 2 floows and GICT" | User-class × vehicle-class rules → app audience, display segmentation, handling of misparked classes |
| 8 | "alot of parking is in openground, scrattered if you see the GICT photos or satellite maps etc etc" | Imagery and online analysis of open-ground sites |
| 9 | "i will obv attach pictures and videos later on, keep it into a pending.md file" | Keep pending.md complete and current |
| 10 | "track every vechile (its number plate)" (+ Msg 3) | Track every vehicle **anonymously** |
| 11 | "in ech floor how many car" | Per-floor counts per class |
| 12 | "which car" | Identity is replaced by anonymity; state clearly what is lost |
| 13 | "at what time" | Timestamps for entry/exit and for bay occupied/free; history and analytics |
| 14 | "car and bike both even if i say just car" | 2W gets parity in **every** requirement (location, latency, precision) |
| 15 | "every floor has limited car and 2 wheeler parking" | Actual per-floor, per-class capacity numbers |
| 16 | "we mae a webapp" | Web app: features, UI/UX, roles |
| 17 | "have a board that updates on the gate showing live parking avaiable" | Gate board: hardware, placement, content, engineering |
| 18 | "IT HAS TO BE VERY VERY PRECI[SE]" + "CANT APPROX ERRORS" | Precision / no approximation |
| 19 | "THE MOMET THE CAR OR BIKE LEAVES PARKING ENSURING THROUGHLY, THEN ONLY WILL IT SHOW" | Confirmed-departure rule before showing "free" |
| 20 | "THE EXACT LOCATION OF AVAIABL STOP IN WEBAPP" | Exact free-slot location (cars **and** bikes) |
| 21 | "IN THE SCREEN/COUNTER OUTSIDE THE GATE IT WILL UPDATE" | Board stays consistent with the app and updates live |
| 22 | "VERY LEAST LATENCY" | Minimise latency; quantify it |
| 23 | "IVE ATACHED DOC MADE BY A COLLEUGE, IT HAS FLOOR MAPPING" | Use the floor mapping: zones, bays, ramps, capacities |
| 24 | "YOLO VIA CAMERAS OR HAVE SENSORS OR SOMETHNG ELSE OR BOTH YOLO + SENSOR" | Full option space for detection, including "something else" and hybrids |
| 25 | "COST EFFECTIVE IN THE LONGER RUN ENSURING ITS CHEAPER THAN WHAT THE VENDOR CAN PROVIDE" | Long-run TCO compared with vendors |
| 26 | "EFFIENCIET" | Efficiency: energy, compute utilisation, ops effort |
| 27 | "EASILY SCALABLE" | Scalability of hardware and sites |
| 28 | "THE ARCHITECTURE WE DECIDE NEEDS TO BE OPTIMISED THROUGHLY" | Compare architecture alternatives end to end (edge and backend) |
| 29 | "THE UNIVERSITY HAS IDK HOW MANY STUDETS PLU FACULTUY" | Headcount research |
| 30 | "SO THE WEBAPP HAS TO BE SCALABLE" | Web load and scalability |
| 31 | "EVERY OPTION OF CHOOSING WHICH SERVICE FIREBASE OR WHATEVER ETC NEEDS TO BE THROUGHLY THOUGHT" | Every service choice compared fairly: backend, realtime, DB, hosting, auth, frontend, maps, monitoring, CI/CD, edge fleet |
| 32 | "SO UNDERSTAND IT" | Problem understanding: users, journeys, the guard process, peaks |
| 33 | "DO DEEP RESEARCH ABOUT THE UNIVERSITY" | University deep dive: campus, governance, IT, calendar, buildings, policies |
| 34 | "PROCEED WITH DOCUMNTATION OF PLANNING SO I CAN GO THROUGH WHAT OPTIONS SEEM BEST" | Options-first planning document with comparable options |
| 35 | "DO DEEP RESEARCH ONLINE, WEBURF … AND OTHER AREAS" | Broad web research across source types |
| 36 | "REDDIT" | Practitioner evidence from Reddit |
| 37 | "GITHUB" | GitHub prior art |
| 38 | "OTHER AREAS IF SOMEONE HAS MADE A PROJECT" | Other deployments and builds (papers, maker sites, video, college projects) |
| 39 | "CHECK VENDOR PRICE" | Vendor pricing |
| 40 | "KEEP IN MIND OF OTHER PARKINGS TOO … SO IT SHOULNT JUST BE LIMITED" | Multi-site architecture and data model from day 1 |
| 41 | "OBV THERE CAN BE FEW CHANGES MADE BUT KEEP THE BIG PICTURE IN MIND" | Per-site adaptation plans (GICT ×2, BK/HL, SAS) plus campus-wide features |
| 42 | "MAKE A CONTEXT.MD SO YOU NEVER FORGET THE CRUX AND MAIN POINTS EVER" | CONTEXT.md is accurate and current |
| 43 | "FINE NO NUMBER PLATE WILL BE READ THEN" | Propagate the no-plate decision to **every** file |
| 44 | "it is totally fine if the project is to be open sourced btw" | Licence freedom plus open-source implications (hygiene, governance, IP) |
| 45 | "along with all ways you could research" | Breadth of research channels (see C) |
| 46 | "use this skill and do it throughly rigorously" / "isnt done throughly via all the parameters i gave you" | Hyperresearch rigour: coverage of every parameter, evidence grading, critics |

### From the colleague's PDF (the plan must respond to these)

| # | PDF phrase | What the plan must answer |
|---|---|---|
| P1 | "the guard checks, and either lets the vehicle in or turns it back" / "Nothing about the basement's state exists before the trip" | Problem framing: pre-trip information (so off-campus access is needed), the guard workflow, turn-back data |
| P2 | "Bay-first, not entry-counting" | Endorse or refute |
| P3 | "Two levels of honesty" (lists three: exact slots / section counts / not monitored) | Display semantics |
| P4 | "Drivers see counts first and the slot map second. Counts spread arrivals; a slot map points everyone at the same last space." | UX herding argument. It **conflicts** with the lead's "exact location" |
| P5 | Permissions table (inventory, RTSP/ONVIF, IP-restricted credentials, always-on PC) | Permissions plan |
| P6 | "Always-on PC … (lent by IT — no purchase)"; "8 GB RAM … 10–20 streams at 1–2 fps" | Compute claim and the zero-purchase stance |
| P7 | "one free switch port and a power point at the DVR room. No cabling through the basement." | Installation constraint |
| P8 | Fig. 4.2: zones C0–C3, W1–W5 (B-1) / W1–W6 (B-2), green ramp lines "to B2", "to Ground"; B-2 drawing absent; live-output mock | Use the zones, extract counts, and get the B-2 plan |
| P9 | Hardware tier table ("All of C", tiers missing), ₹12–64k cameras, LED ~₹8k / screen ~₹15k, HDMI stick ₹1.5k | Complete the tiers and verify the costs |
| P10 | Stack: YOLOX (Apache-2.0), FastAPI, PostgreSQL 16, React + TypeScript PWA, SSE | Keep or change each layer, with reasons |
| P11 | "Three steps" (two listed); "When the model is unsure — glare, a van hiding the bay behind it, a bike across two stalls — it reports occupied" | Complete the accuracy process; handle straddling and occlusion |
| P12 | "Guard's phone — corrections, override"; "Display (optional) — Panel at the ramp"; "board at the ramp showing each level's total and which sections have space" | Guard UI. Board placement (ramp) vs the lead's "gate" |
| P13 | "A web link at a University address" | Subdomain and hosting policy |
| P14 | Market table: video guidance "Typically below sensor cost per bay"; WPS/Amano/Skidata/Designa "Project price plus 10–15% annual maintenance"; "Sensor systems price per bay… Video systems price per zone" | Verify or refute these claims |
| P15 | "What the camera sees — the live stream of an actual UC car row" | Representativeness of the CCTV view; privacy (a legible plate in the image) |

---

## B. Coverage matrix

| # | Where covered (note § / report §) | Depth | Evidence | Specific gap |
|---|---|---|---|---|
| 1 | CC Q1–Q2; R§7 | thin | official (OSM) + own imagery reading | Locations are strong, but no site has capacity, gates/entries, surface, power/network or users. Only UC capacity is now derivable (N1/N2). |
| 2 | CC Q1 "HL and BK"; R§7 (2 sentences) | thin | listing (Collegedunia) + OSM | Building unconfirmed. No parking observed (canopy). AES vs AU permission chain not researched. No network path across the public road. |
| 3 | CC Q2 (imagery areas A west, B south); R§7 | thin | estimate-only (own imagery reading) | Which area is staff and which is students is never established. The report treats GICT as one site. |
| 4 | OD §7; R§7 | thin | peer-reviewed (PKLot etc., **marked** lots only) | No evidence on **unmarked** lot occupancy (virtual bays, free-space segmentation). No pole-height vs canopy analysis. No cost. |
| 5 | CC Q2 (≈850 m² lot); R§7 (1 sentence) | thin | estimate-only | Why closed, when it reopens, and which lot (south or north apron) are all unknown. SAS drawings (RMA/Buildofy) were not checked for a basement. |
| 6 | All notes; R§7.1 | adequate | estimate-only (timeline) | Phases are not tied to the AU academic calendar (semester start, exams, vacations, when a "quiet" baseline is possible). |
| 7 | CC Q2/Q4/Q5; BA Q9; R§4 ("Access should be simple") | thin | official (search extracts) | Should the app segment views (faculty 4W vs student 2W)? Nothing on handling **2W parked in car bays** or cars in 2W areas, visitor/event 4W, reserved or VIP bays, or **accessible bays** (Harmonised Guidelines / NBC). |
| 8 | CC Q2 (Esri 17 Dec 2025, OSM) | adequate | official imagery + own reading | Single date. No Google Earth history (occupancy across dates), no Street View/Mapillary, no Google Maps user photos. |
| 9 | pending.md | adequate | — | Stale ANPR wording (rows A2 "each one needs ANPR if we track plates", A5 "ANPR camera placement", A7 "can plates be read"). Lists the B-2 plan as missing although it is public (N2). |
| 10 | AN Q1–Q2; R§1, R§1.1 | adequate | peer-reviewed (HETRA, open road) + consultant (Walker) | Fine for counts. No ramp- or basement-specific measurement exists. |
| 11 | AN Q1; PA Q7; R§1.1 | adequate | peer-reviewed + consultant + forum | Ramp geometry was assumed, yet plan and section data (N3, N5) were available and unused. |
| 12 | AN Q5; R§1.1 last paragraph | adequate | — | The report does not list for the lead which user-facing features die without identity (find-my-vehicle, per-vehicle dwell, permit enforcement, overstay alerts). |
| 13 | AN Q2; BA Q8; R§1.1, R§4 | adequate | design | No history/analytics spec (peak curves, dwell distributions, turn-over), no retention policy for aggregates, no analytics view in the app. |
| 14 | OD §4; PA Q4; R§1 ¶4 | thin | none measured (no parked-2W dataset) | 2W is treated as second-class. No alternatives researched for exact 2W location: row free-length segmentation, overhead fisheye, ToF/LiDAR row sensing, rack sensors. No LumiGuide price. |
| 15 | VP §9 (assumed 120/400); CC Q2 (700–950/level); R§5, R§9 ("UC capacity is unknown") | **none → now partly closed by N1/N2** | estimate-only until N1/N2 | Never extracted from the PDF or ArchDaily. As-built count still needed on site. |
| 16 | BA Q9, Q11; R§4 (1 paragraph) | thin | official docs (WebKit, MDN) | **No UI/UX at all**: screens, slot-map rendering (SVG floor plan), campus overview, wayfinding to the bay, guard/admin/config UI, accessibility, languages (Gujarati/Hindi/English), herding (P4), offline view. |
| 17 | VP §6; PA Q5; R§4.1 | thin | listing + forum | No sizing (character height vs reading distance and speed), brightness (nits) for direct sun, pitch, single-colour vs RGB, controller choice (ESP32 vs Huidu/Novastar-class cards common in India), power/network path to the gate, 45 °C enclosure, content layout, placement (gate vs ramp, P12). |
| 18 | OD §1; AN Q2; PA Q3/Q7; R§2 | strong (reasoning) / thin (data) | peer-reviewed + consultant | No false-free rate measured anywhere. No indoor basement CCTV study. The acceptance target "≤1/1000" is invented and has no sample-size maths (≈3,000 audited free events with zero errors are needed for 95% confidence; rule of three). |
| 19 | OD §2; PA Q1/Q2; R§2.1 | adequate | patent + forum + vendor | The confirmation window N is an estimate. **Straddling vehicles** ("a bike across two stalls", P11) and people/trolleys in bays are not modelled in the state machine. |
| 20 | R§1, R§2 | adequate (cars) / thin (2W) | — | No **costed** option for 2W exact location (marked bays + N overhead cameras = ₹?). No UI showing the location. |
| 21 | BA Q8 (site-local MQTT); R§4.1 | adequate | design + forum | No consistency rule between board and app (same seq, same snapshot). ESP32 Wi-Fi/MQTT update latency is unmeasured. |
| 22 | OD §2; BA Q8; R§2.1 table | thin | estimate-only (one measured inference p50) | DVR RTSP latency is unmeasured and no community measurements were gathered. No latency-vs-cost options table (e.g., all-ultrasonic car bays at 4–8 s vs cameras at 6–15 s, with ₹). No stream-tuning research (GOP, sub-stream, ONVIF snapshot). |
| 23 | R§6 table, R§9 | thin | — | Zones are named, but bays, rows, ramps, circulation and scale were never extracted (now N1, N5). |
| 24 | OD §1–7; AN Q3; R§1 table A–E | strong (cameras, ultrasonic, geomagnetic) / thin ("something else") | peer-reviewed + vendor | Missing options: cheap DIY camera-per-few-bays (ESP32-CAM / ₹2–3k IP cams), per-bay ToF/LiDAR, 60 GHz radar per bay, depth/stereo cameras, thermal. No 2W-row sensing options. |
| 25 | VP §1–9; R§5 | thin | listing / vendor blog / 2018 bidder proposal / assumed quantities | No written quotes. DIY labour and maintainer cost not costed. 5-year horizon only ("longer run"). No replacement cycles (Jetson, cameras, LED). No electricity for edge and boards. No sensitivity to bay count (N4). |
| 26 | OD §6 (Pi 4 power); R§3.2 | thin | measured (one paper) | No per-site energy budget. No ops-hours estimate. No utilisation comparison between edge and central compute. |
| 27 | OD §6 ("1 box per 15–30 cameras"); R§7 | thin | estimate-only | No per-site BOM for GICT, SAS or BK. No research on fleet management (OTA, config-as-code, remote health). |
| 28 | BA Q8; R§4 | adequate (backend) / thin (edge topology) | design | **Central campus inference server vs per-site edge boxes was never compared**, although all sites are within 500 m on one LAN. No campus network or VLAN research. No architecture diagram. |
| 29 | CC Q3; BA Q0 | strong | official (NIRF 2026) | Non-teaching staff and permit counts unknown (on-site). |
| 30 | BA Q0–Q7 | adequate | official pricing docs + assumptions | No load test. No FastAPI SSE benchmark. The concurrency model (A5) is an assumption. |
| 31 | BA Q1–Q7, Q10; R§4 | adequate (realtime and hosting) / none (rest) | official pricing pages | Not evaluated: PocketBase, Appwrite, Convex, Hasura, Fly.io (Mumbai), Render/Railway, Vercel/Netlify, Azure (AU has an Entra tenant). Also missing: frontend framework, floor-plan map library, monitoring, CI/CD, edge OTA, managed MQTT, DNS/subdomain. Firebase was not treated fairly (see E3). |
| 32 | R§0, R§6 | adequate | — | No personas or user journeys (student rider, faculty driver, guard, admin, visitor/event). No demand or turn-back data (P1). |
| 33 | CC Q1–Q7 | adequate (geography, headcount, climate, rules) / thin (institution) | official + search extracts | Missing: academic calendar and timetable (peak arrival), **UC's functions** (Security Centre, function room, cafeteria → events; N3), governance and approvers (Campus Operations, Estate, Registrar), IT infrastructure, CCTV vendor/tenders, annual report (403, no Wayback), AU CV/IoT faculty as mentors, prior AU student projects, visitor/event parking. The report has **no university section**. |
| 34 | R§8, R§1 table, R§4 table | adequate | — | Several decisions lack side-by-side option tables with costs: 2W precision, gate board, edge hardware, per-site options, frontend/UI. No risk register. No sensitivity ("what changes if bays = 96"). |
| 35 | All notes | adequate | mixed | See C. Standards, Shodhganga, YouTube, Wayback, Street View, ArchDaily drawings and CPWD rates were all unused. |
| 36 | PA Q2 Gaps ("No Reddit threads were retrieved") | none | — | Attempted and failed. The report does not tell the lead. Other access routes were not tried (old.reddit search, alternative engines). |
| 37 | PA Q1, Q5–Q7 | strong | official (GitHub API: stars, licences, issues) | — |
| 38 | PA Q3; OD | adequate | peer-reviewed + newsletter | No build found that ran longer than 6 months. YouTube, Hackaday and Instructables builds not mined. CEPT studio reports (N7) and Indian college project reports barely used. |
| 39 | VP §1–8 | adequate breadth / thin quality | listing / vendor blog | No quotes. No INR price for Hikvision guidance cameras. Missing: LumiGuide, Parquery per-space rate, WPS/Amano/Skidata/Designa (P14), GeM BOQ. |
| 40 | BA Q8.6; R§7 | adequate | design | No schema (site → level → zone → bay with class capacities). No per-site network or power plan. |
| 41 | R§7 | thin | official (OSM, IMD) + estimate | GICT's two areas are not separated. BK/HL and SAS get ≤2 sentences each. No per-site option table, cost or exit gate. No campus-wide features (cross-site redirect "UC full → GICT has space", campus overview board). |
| 42 | CONTEXT.md | adequate (exists) / stale | — | §1 still says "per-vehicle tracking (number plate)". The §4 table row "2W precision" says "Likely needs plate-at-ramp counting". Header says "Last updated 2026-11-27" but the file has 11-28 entries. No report outcomes are folded in. |
| 43 | AN, VP, PA, BA rescoped; report is clean | adequate | — | Leftovers: CONTEXT §1/§4. pending A2/A5/A7. **CC Q4 inference** ("seed for a plate whitelist used for ANPR matching") and **CC Q7 inference** ("digitise the permit into a plate whitelist and add ANPR", "strengthens the case for plate-level tracking"). OD §3 inference ("the Hikvision in-bay ANPR cameras do") and OD §5 Takeaway ("avoid any open-sourcing obligation"), which Msg 4 superseded. |
| 44 | CONTEXT decision log; R§3.1 | adequate (licence) / thin (hygiene) | official (Ultralytics licence) | No publication hygiene: the colleague's PDF image shows a legible plate (N6), and training frames must stay private. No AU IPR policy check (desk-searchable). No repo governance or maintainer model. |
| 45 | — | thin | — | See C. About 14 channel classes unused. |
| 46 | This pipeline | thin in draft | — | The report has no methodology or limitations section and no per-claim evidence grades. The notes carry those grades, but they were dropped in the write-up. |
| P1 | R§9 (peak hours, turn-backs) | thin | — | "Before a driver leaves home" implies **off-campus access**. That weakens the campus-only hosting option (R§4 Option A), and the report does not say so. No turn-back or queue data. |
| P2 | R§1, R§6 | strong | consultant (Walker) + patent | — |
| P3 | R§6 (+ "degraded") | adequate | — | Not reflected in a UI spec. |
| P4 | — | **none** | — | Not engaged. Lead and colleague conflict (exact slot vs counts first). No research on guidance herding or "last space" behaviour. |
| P5 | R§6 (extend) | adequate | — | — |
| P6 | OD §6; R§3.2, R§6 | adequate (claim) / thin (cost stance) | measured vendor benchmarks | The report replaces "lent by IT — no purchase" with a Jetson purchase but has no row for "IT PC + OpenVINO, ₹0". No N100 mini-PC INR price. |
| P7 | R§6 ("budget for power and Ethernet") | thin | peer-reviewed (UNSW lesson) | Every report addition needs basement cabling or PoE (ramp cameras, IR beams, ultrasonic, gap cameras), against the colleague's "no cabling". No installation feasibility or INR labour rates (CPWD DSR). |
| P8 | R§6, R§9 | thin → partly closed by N1/N2/N5 | — | Mock B1-C2 = 10 bays vs plan = 14 is unremarked. |
| P9 | pending D; R§6 | adequate | — | Missing tiers flagged, not reconstructed. |
| P10 | R§6 table; BA | strong | official docs | — |
| P11 | R§2.2 (third step proposed) | adequate | consultant + peer-reviewed | Straddling and mis-parked vehicles not handled (see item 19). |
| P12 | BA Q9; R§4, R§4.1 | adequate (override) / thin (placement) | — | Board at the ramp (PDF) vs at the gate (lead) is never reconciled. No guard-screen UI. |
| P13 | pending B (subdomain); BA | adequate | — | AU IT DNS/subdomain policy unknown (on-site/IT). |
| P14 | VP §1–4 | thin | vendor blog / listing | Not checked against the colleague: VP's Houston blog has camera guidance **dearer** per slot (₹6–12k) than sensors (₹2.5–6k), which contradicts the PDF's "typically below sensor cost per bay". "10–15% annual maintenance" is unsourced (VP: "8–15% lore"). WPS/Amano/Skidata/Designa not researched. |
| P15 | — | **none** | — | Representativeness (eye-level photo vs CCTV) and plate redaction are not mentioned. |

**Tally (65 items):**

| Rating | Items |
|---|---|
| Strong | 5: 29, 37, P2, P10, and 18 on reasoning |
| Adequate | ~26 |
| Thin | ~29 |
| None | 4: 36, P4, P15, and 15 (15 was "none" in the draft and is now partly closed) |

---

## C. Research-channel audit

| Channel | Status | Where / note |
|---|---|---|
| arXiv / ar5iv | **Used** (heavily) | OD, AN, PA |
| PMC / PubMed | **Used** | OD (PMC12656557), AN |
| IEEE (via author PDFs, par.nsf.gov) | **Used indirectly** | UNSW, SJSU. No IEEE Xplore search. |
| MDPI (*Sensors*, *Applied Sciences*: many smart-parking and 2W papers) | **Not used** | |
| OpenAlex / Semantic Scholar systematic search | **Not used** | No logged query strings or hit counts, so no systematic literature coverage. |
| Springer / Nature | **Attempted, failed** | Sci Rep 2026 paywalled (PA Q3) |
| ResearchGate | **Used (abstracts only)** | PA Q3 |
| Shodhganga (Indian theses) | **Not used** | Indian 2W parking/counting theses likely exist. |
| Google Patents / USPTO | **Used** | AN Q2, OD |
| Indian Patent Office (InPASS) / Espacenet | **Not used** | |
| NBC 2016 (Part 3 parking/basement, Part 4 fire) | **Not used** | Bay and 2W dimensions; basement clear height |
| IRC:SP:12 (parking guidelines) | **Not used** | 2W/4W bay sizes, ECS |
| Gujarat CGDCR 2017 (parking for educational buildings) | **Not used** | Required ECS per m² → cross-check against N1/N2 |
| BIS (IS for LED displays, CCTV) | **Not used** | |
| Harmonised Guidelines 2021 / RPwD Act (accessible parking) | **Not used** | |
| IRC:67 / MUTCD letter-height legibility | **Not used** | Gate-board sizing |
| DPDP Act / Rules, Gujarat Public Safety Act | **Used** | AN Q4 (official PDF 403, gazette via dpdpa.com) |
| IMD climate | **Used** | CC Q6 |
| GeM | **Attempted, failed** (marketplace page used, no BOQ) | VP §5 |
| CPPP (eprocure.gov.in), nProcure Gujarat | **Not used** | Award values for parking guidance and CCTV |
| Smart City tenders (SSCDL, NDMC, NIUA SmartNet) | **Used** | VP §5 |
| AU's own tenders page | **Not used** | CCTV vendor, DVR make |
| CPWD DSR (schedule of rates: electrical, cabling) | **Not used** | Indian installation labour rates (P7, item 25) |
| IndiaMART / TradeIndia | **Used** (heavily) | VP, AN |
| Amazon.in / Robu / Robocraze / Probots | **Partly used** | OD, AN |
| OLX (used GPU PCs, Ahmedabad) | **Not used** | OD §6 gap |
| Reddit | **Attempted, failed** (twice, incl. this audit) | PA Q2 |
| Hacker News | **Attempted, nothing found** | PA Q2 |
| IPCamTalk / HA Community / NVIDIA / Arduino forums | **Used** | PA |
| Stack Overflow | **Not used** | |
| YouTube (build videos, vendor demos, AU campus/UC walkthroughs) | **Not used** | Campus videos may show basement cameras and ramps. |
| Hackster | **Used (1 project)** | PA Q5 |
| Hackaday / Instructables | **Not used** | |
| Kaggle datasets | **Not used** | |
| Roboflow Universe / Hugging Face datasets | **Used** | OD §4, PA Q4 |
| GitHub repos + issues (API-verified) | **Used** (strong) | PA |
| Vendor datasheets: Hikvision DVR, Gavazzi, Hikvision guidance | **Used** | PA Q2, OD §3 |
| CP Plus DVR manuals (RTSP limits, sub-stream) | **Attempted, failed** (community listings only) | PA Q2 gap |
| Jetson datasheet (NVDEC decode capacity) | **Not used** | Writer's memory flagged in OD §6 |
| LED controller cards (Huidu / Novastar / Linsn) | **Not used** | |
| LinkedIn / startup / integrator case studies (Park+, Get My Parking, Indian campuses) | **Not used** | |
| Esri satellite imagery | **Used** | CC Q2 |
| OpenStreetMap API | **Used** | CC Q1–Q2 |
| Google Earth historical imagery | **Not used** | |
| Street View / Mapillary / KartaView | **Not used** | |
| Google Maps reviews and user photos | **Attempted, nothing found** | CC Q2 |
| Colleague's floor plan: bay extraction | **Not used until this audit** (N1, N5) | |
| ArchDaily drawings (B-1/B-2 plans, sections) | **Not used until this audit** (N2, N3) | ArchDaily *text* was used in CC. |
| RMA / Buildofy SAS drawings | **Not used** | |
| News (DeshGujarat, Ahmedabad Mirror, Tribune, etc.) | **Used** | CC, VP |
| AU website | **Used, often 403** | CC |
| Wayback Machine (to get past AU 403s) | **Not used** | Annual report, NAAC SSR, factsheet, getting-around page |
| AU academic calendar / timetable | **Not used** | |
| AU job postings (IT stack, security agency) | **Not used** | |
| AU IPR policy | **Not used** | |
| NIRF 2026 | **Used** | CC Q3 |
| DNS / Entra recon | **Used** | CC Q5, BA Q9 |
| Cloud pricing pages | **Used** | BA |
| Pricing calculators (GCP/AWS Mumbai) | **Not used** | Mumbai prices assumed (BA Q1/Q3 gaps) |
| CEPT studio portfolios (Ahmedabad parking surveys) | **Not used** (surfaced in N7) | |
| Own experiments (benchmark, load test, model run on sample frame) | **None run** | |

---

## D. Top width gaps (ranked by decision impact)

**Closability:** DESK = can be closed by research now · SITE = only on-site or by IT/admin → goes to pending.md · MIXED = partly each.

| Rank | Gap | Why it matters to a decision | How to close (queries, URLs, source types) | Closability |
|---|---|---|---|---|
| 1 | **True UC capacity per level and class** (now ≈ 49 + 47 cars and ≈ 255–290 2W from drawings) | Drives vendor TCO (N4), the 2W display margin, camera count, and whether 2W rows or car zones dominate | (a) Re-count B-1 and B-2 from ArchDaily images 35/36 at full resolution and cross-check the colleague's plan. (b) CGDCR 2017 / NBC 2016 bay dimensions to sanity-check. (c) Walk count of as-built painted bays and actual 2W use (do bikes occupy car bays?). | MIXED. Drawing count is DESK. **As-built count is SITE** (already in pending B). |
| 2 | **Options for exact 2W location** (the lead's "car or bike" exact spot) | Decides whether Estate must mark 2W bays, and whether the report's "per-bike location not achievable" stands | "motorcycle parking space occupancy detection top view"; "free space segmentation parking row"; "two-wheeler parking slot detection YOLO India"; LumiGuide price per place / tender; MDPI *Sensors* "bicycle parking occupancy sensor"; OpenAlex search with logged hit counts; Roboflow/Kaggle "scooter parking" datasets | DESK (then pilot) |
| 3 | **Web app UI/UX + herding** (P4 vs the lead) | The lead's main deliverable has no design. The counts-first vs exact-slot conflict must be decided | "parking guidance information herding drivers behaviour study"; "variable message sign parking availability driver response"; SFpark / ParkMobile / Park+ UI teardown; "indoor floor plan map SVG Leaflet CRS.Simple"; MapLibre indoor; WCAG 2.2 mobile; Gujarati localisation practice; prototype with the `wireframer` skill | DESK |
| 4 | **Gate-board engineering** | Wrong size, brightness or controller means an unreadable or dead board | IRC:67 / MUTCD letter height per viewing distance; "outdoor LED display nits sunlight readability"; "P10 single colour vs RGB outdoor India price"; Huidu HD-W / Novastar Taurus controller API (MQTT/HTTP); "LED display enclosure 45°C derating"; IndiaMART outdoor P10 board with controller. **Placement, sun and power: SITE.** | MIXED |
| 5 | **Fair Firebase / BaaS evaluation, including PocketBase and Appwrite** | The lead explicitly named Firebase. The report's cost table favours E1/E2 at expected load while recommending C | GCP pricing calculator for Firestore asia-south1; Firebase "cap costs" budget-to-Pub/Sub kill-switch doc; Firebase Auth `hd` restriction; FCM web push; PocketBase realtime (SSE) docs and benchmarks; Appwrite Realtime pricing; Convex pricing; Fly.io bom region | DESK |
| 6 | **Central campus inference vs per-site edge boxes** | Changes hardware spend, efficiency (item 26), scalability (item 27), and the HL-across-road link | "DeepStream multi-stream RTX 3060 benchmark"; "RTSP sub-stream bitrate H.264 D1"; "Frigate many cameras one server GPU"; campus LAN/VLAN capacity (**SITE: IT**); IT's "lent PC" spec | MIXED |
| 7 | **DVR RTSP latency and stream limits** (Hikvision Turbo HD / CP Plus) | Sets the latency floor; tells whether main streams can be pulled without breaking Hik-Connect | IPCamTalk "RTSP latency DVR seconds"; Frigate GitHub discussions "Hikvision DVR latency"; CP Plus CP-UVR manual PDF "sub stream" "max connection"; ONVIF snapshot URI latency. **The measurement itself is SITE** (pending B2). | MIXED |
| 8 | **Vendor numbers beyond listings**: quotes, awarded rates, P14 claims | The "cheaper than vendor" verdict rests on a blog and listings | GeM bidplus "parking guidance system" BOQ; CPPP award notices "parking guidance"; nProcure Gujarat "parking management"; Hikvision DS-TCP340/440 India dealer price; WPS/Amano/Skidata/Designa India projects and AMC %; Parquery tender documents (EU tenders list per-space fees). **Written quotes are user action** (pending B2). | MIXED |
| 9 | **Long-run TCO completeness** | "Longer run" was asked for; only 5 years modelled, with no labour | 10-year model; CPWD DSR electrical/cabling rates; Jetson Orin product lifecycle (NVIDIA lifecycle page); LED panel lifetime datasheets; technician/RA salary in Ahmedabad (Naukri/Glassdoor); electricity tariff (Torrent Power commercial/educational tariff 2026) | DESK |
| 10 | **Basement installation feasibility** (P7 "no cabling") | Every hybrid addition needs PoE or power in the basement | CPWD DSR Cat6/conduit rates; IndiaMART PoE switch prices; "PoE extender basement parking"; wireless camera backhaul options; fire-code limits on cabling in basements (NBC Part 4). **Conduit and power availability: SITE.** | MIXED |
| 11 | **University deep dive (institutional)** | Approvals, peaks and hosting depend on AU governance, IT and calendar | Wayback snapshots of the 403 pages (annual report 2024-25, NAAC SSR/AQAR, factsheet Dec 2025, getting-around); "Ahmedabad University academic calendar 2026-27"; AU careers page (IT, security roles); AU tenders page; AU IPR policy; AU SEAS CV/IoT faculty pages; ArchDaily section labels (Security Centre, function room) | DESK (then confirm with IT/admin) |
| 12 | **Per-site plans: GICT ×2, SAS, BK/HL** | Big picture (Msg 2). GICT staff-vs-student area mapping is unknown | Google Earth historical imagery (≥5 dates, weekday mornings); Street View/Mapillary around University Road and the H.L. campus; RMA/Buildofy SAS drawings (basement?); AES/H.L. campus site plan; solar/4G pole-camera kit India price; CGDCR open-parking norms. **Which area is staff/students, plus the BK pin: SITE.** | MIXED |
| 13 | **Acceptance statistics** (≤1/1000 false-free) | Without sample-size maths the gate is unverifiable or under-resourced | Rule of three / Clopper–Pearson (≈3,000 audited free events with zero errors for 95% upper bound ≤0.1%); Walker procedure; stratified sampling by hour and lighting | DESK |
| 14 | **Edge cases in the state machine**: straddling, 2W in car bays, people/trolleys, cars in aisles | P11 names them; the report's four-state machine ignores them | "vehicle occupying two parking spaces detection"; "motorcycle parked in car space detection"; "parking occupancy partial occlusion pedestrian false positive" | DESK |
| 15 | **Standards for bay dimensions and accessible parking** | Validate counts, size 2W bay marking (gap 2), meet the accessible-parking duty | NBC 2016 Part 3 parking; IRC:SP:12-2015; CGDCR 2017 Gujarat parking table (educational); Harmonised Guidelines 2021 accessible parking ratio | DESK |
| 16 | **Practitioner channels**: Reddit, YouTube, Hackaday, Kaggle, CEPT portfolios | Explicitly requested (Reddit); real-world failure stories | old.reddit.com search "parking occupancy camera"; r/computervision, r/homeassistant, r/selfhosted, r/ahmedabad via alternative engines; YouTube "parking occupancy YOLO deployment months", "ESP32 P10 parking counter", "Ahmedabad University University Centre tour"; Hackaday.io "parking sensor"; Kaggle "parking lot" datasets; portfolio.cept.ac.in parking studios | DESK |
| 17 | **Edge fleet operations**: OTA, monitoring, config-as-code | Graduation risk and multi-site scaling depend on it | balena vs Mender vs Docker + Watchtower on Jetson; Prometheus node exporter Jetson; Uptime Kuma; GitHub Actions ARM builds | DESK |
| 18 | **Open-source hygiene and IP** | The colleague's image has a legible plate; AGPL obligations; university IP | AU IPR policy; "AGPL fine-tuned weights obligation"; redaction tooling (plate/face blur) for docs and datasets | DESK + admin (pending C) |
| 19 | **Demand: peak hours, turn-backs, overnight occupancy, non-teaching staff** | Sizes everything; decides nightly reset | One-day manual count; guard interview; CEPT studio surveys near Navrangpura (desk proxy) | **SITE** (already in pending B2/C) |

**pending.md updates this audit implies** (for the coordinator):
- Mark the B-2 plan as "public drawing found (ArchDaily img 36); as-built confirmation pending".
- Remove the ANPR wording in rows A2, A5 and A7.
- Add: "confirm the UC Security Centre is the DVR room", "board placement: gate vs ramp", "which GICT area is staff vs students".
- Add: "AU IPR policy check", "redact plate in colleague's PDF image before publishing".

---

## E. Instruction mismatches in the first-draft report

| # | Report heading(s) | User instruction | Mismatch |
|---|---|---|---|
| E1 | Title "UC basement smart parking plan"; H1 "Confirm bays, count ramps, never guess free"; "Extending beyond UC starts with paint, not cameras"; "Phased plan with hard exit gates" (one "Campus extension" row) | Msg 2: "KEEP IN MIND OF OTHER PARKINGS … KEEP THE BIG PICTURE IN MIND" | Multi-site is 2 paragraphs at the end. GICT's **two** areas are not distinguished. SAS gets 1 sentence and BK/HL 2. No per-site options, costs, hardware, network or exit gates. No campus-wide features (cross-site redirect, campus overview). |
| E2 | (no section) | Msg 1: "DO DEEP RESEARCH ABOUT THE UNIVERSITY" | There is no university section. Facts are scattered (headcount in "A flat-priced core…", distances in "Extending beyond UC…"). Permit and helmet rules, identity, climate, governance and calendar are missing or buried, and CC's findings are under-used. |
| E3 | "A flat-priced core with a site-local loop beats per-message clouds" (the **Firebase** paragraph and option table) | Msg 1: "EVERY OPTION OF CHOOSING WHICH SERVICE FIREBASE OR WHATEVER ETC NEEDS TO BE THROUGHLY THOUGHT" | The Firebase paragraph lists negatives only. The report's own table shows E1/E2 (₹0–698/month expected) **cheaper than the recommended C** (₹800–4,956), and this is not reconciled. Firebase strengths go uncredited: Hosting + Auth (Google, matches Workspace) + FCM + offline persistence + zero ops. BA's mitigations (one doc per site, billing kill-switch) are omitted. Option A's ₹300–600 leaves out ops labour while managed options include it implicitly, so the comparison is asymmetric. PocketBase and Appwrite are absent. Frontend, map, monitoring and CI choices are absent. |
| E4 | "A flat-priced core…" (1 paragraph on access and PWA); no UI section | Msg 1: "we mae a webapp … SHOW THE EXACT LOCATION OF AVAIABL STOP IN WEBAPP" | **No UI/UX**: no screens, slot map, wayfinding, campus overview, guard/admin/config UI, accessibility or languages. The colleague's "counts first, slot map second" (P4) conflicts with the lead's exact-location demand and is never raised. |
| E5 | "The gate board must go blank, never stale" | Msg 1: "have a board that updates on the gate … SCREEN/COUNTER OUTSIDE THE GATE" | The fail-safe logic is good, but there is no engineering: legible size at speed, nits, pitch, colour, controller, network path from the basement edge to the gate, enclosure at 45 °C, content layout. PDF "panel at the ramp" vs the lead's "gate" is not reconciled. |
| E6 | "Five-year cost…"; "Data still to collect on site" ("UC capacity is unknown"; B-2 plan requested) | Msg 1: "IVE ATACHED DOC … IT HAS FLOOR MAPPING" | The report uses **assumed 120 car / 400 2W** while the attached plan (B-1 ≈ 49 cars, N1) and a public B-2 plan (N2) were available. Its "hundreds of 2W per level" estimate contradicts the drawings (≈ 125–150). |
| E7 | "Five-year cost: ₹1.4–5 lakh to build versus ₹9–21 lakh to buy" | Msg 1: "CHEAPER THAN WHAT THE VENDOR CAN PROVIDE" "IN THE LONGER RUN" | The horizon is 5 years only. DIY labour and maintainer cost are named but not costed. There is no sensitivity to bay count, which lowers vendor mid TCO by ≈ ₹2 lakh (N4). Vendor inputs are blog and listing grade, yet the headline is stated more firmly than the evidence supports. |
| E8 | "Bays decide 'free'…" option table A–E; "Two-wheelers are where the requirement has to bend" | Msg 1: "YOLO … OR SENSORS OR SOMETHNG ELSE OR BOTH" and "car and bike both" | "Something else" is missing (DIY camera-per-few-bays, ToF/LiDAR, radar, depth). The report concludes per-bike location is infeasible without costing the marked-bays + overhead-camera alternative for the lead. Decision checklist row 2 has no ₹. |
| E9 | "Video decoding, not inference, sizes the edge box"; "A flat-priced core…" | Msg 1: "THE ARCHITECTURE … OPTIMISED THROUGHLY", "EFFIENCIET", "EASILY SCALABLE" | Per-site Jetson is asserted, not compared with central campus inference or IT's free PC. This overrides the colleague's "lent by IT — no purchase" without a cost/benefit row. Efficiency (W, ops hours) is not quantified. There is no architecture diagram. |
| E10 | Latency table in "A bay turns free only with two witnesses…" | Msg 1: "VERY LEAST LATENCY" | The 6–15 s figure is an estimate. There is no options table trading ₹ for seconds (e.g., all-ultrasonic car bays at 4–8 s). The DVR-latency research gap is not disclosed as decision-critical. |
| E11 | "Verification turns the promise into measured numbers" | Msg 1: "CANT APPROX ERRORS" | The "≤1 wrong free per 1,000" gate has no sample-size basis. It needs ≈ 3,000 audited free events with zero errors to claim at 95%. Straddling and mis-parked vehicles (P11) are absent from the state machine. |
| E12 | (no methodology/limitations section) | Msg 1: "REDDIT, GITHUB, OTHER AREAS"; Msg 5: "all ways you could research … throughly rigorously" | The Reddit failure is not disclosed. Channels used and unused are not listed. Per-claim evidence grades from the notes are dropped. No coverage statement. |
| E13 | "The colleague's proposal is the right spine with the wrong state logic" | Msg 1: "IVE ATACHED DOC MADE BY A COLLEUGE" | The response is strong overall but misses: P4 counts-first UX; P7 "no cabling" vs the report's added cabled devices; P6 zero-purchase; P14 market claims (the PDF's "video below sensor cost per bay" contradicts VP's own per-slot data); P15 photo representativeness and plate; the mock's bay count. |
| E14 | "Accuracy, not licence, now decides the model" | Msg 4: open-source OK | Licence is covered, but publication hygiene, AU IPR and repo governance are not. The colleague's PDF (likely to be shared or published) contains a legible plate. |
| E15 | "Decision checklist for the project lead" | Msg 1: "DOCUMNTATION OF PLANNING SO I CAN GO THROUGH WHAT OPTIONS SEEM BEST" | Most rows give one recommendation without per-option cost, latency or precision columns. The lead cannot compare. No risk register. |
| E16 | Outside the report: CONTEXT.md §1 and §4; pending.md A; CC Q4/Q7 inferences; OD §3/§5 | Msg 3: "NO NUMBER PLATE WILL BE READ"; Msg 2: "CONTEXT.MD SO YOU NEVER FORGET THE CRUX" | The no-plate decision is not fully propagated. The "never forget" file still says "per-vehicle tracking (number plate)". |

---

## Re-check against query.md

All of Messages 1–5 and the effective-requirements block were decomposed into items 1–46. The PDF was decomposed into P1–P15. Every item has a matrix row. Section C lists the "all ways you could research" channels. Section D gives each gap a desk-or-site route.
