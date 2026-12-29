# Site survey from satellite, street-level imagery and architect drawings: Ahmedabad University parking sites (UC, GICT ×2, SAS, BK/HL)

Compiled 2026-11-28 by a research sub-agent using the built-in browser, plus OSM and Esri API calls. Builds on, and does not repeat, `research_notes/UC basement smart parking plan/campus_context.md`.

**How to read these notes**
- **SAW** marks what I saw in an image, with the source and the capture date.
- **Inference** marks my interpretation.
- Coordinates are WGS84 (decimal degrees). Pixel-to-coordinate conversions carry about ±5–10 m error, plus the imagery's own stated accuracy of 5–8.5 m.
- Counts of two-wheelers (2W) from 0.3–0.5 m satellite imagery are rough, and any 2W under tree canopy is invisible. Treat every 2W number as a lower bound.

**Method limits.** The browser pane was hidden for the whole session. That caused three problems:
- Google Maps satellite tiles rendered only intermittently.
- The 3D Street View viewer and the Mapillary viewer would not render. I used Google's Street View still thumbnails instead, and those show no capture date.
- Google's internal photo-metadata endpoint was blocked by the permission system, so no Street View dates are available.

No sign-in was used anywhere. The Esri cookie banner was answered with "Decline optional cookies".

---

## Q0. Which imagery exists, and which dates show real weekday use?

### Takeaway
Esri Wayback holds several distinct high-resolution captures over the campus. The three most useful for parking use are:
- **2023-02-22 (Wednesday)**, WorldView-3, 0.31 m
- **2025-04-11 (Friday)**, WorldView-2, 0.5 m
- **2025-12-17 (Wednesday)**, WorldView-3, 0.31 m. This is the current World Imagery.

Google's satellite layer is a different, undated Airbus/Maxar mosaic. None of these images can show 2W parked under trees or inside basements.

### Cited Findings
- **Esri Wayback release → capture date** at 23.0375 N, 72.5525 E (queried from each release's metadata service):

| Wayback release | Capture date | Weekday | Sensor | Resolution | Stated accuracy |
|---|---|---|---|---|---|
| 2026-11-18, 2026-09-24, 2026-04-30 | **2025-12-17** | Wed | Vantor WV03 | 0.31 m | 8.47 m |
| 2025-07-31 | **2025-04-11** | Fri | Maxar WV02 | 0.5 m | 8.47 m |
| 2025-02-27 | 2024-05-17 | Fri | Maxar WV03 | 0.31 m | 8.47 m |
| 2023-06-13 | **2023-02-22** | Wed | Maxar WV03 | 0.31 m | 5 m |
| 2022-11-02 | 2022-02-09 | Wed | Maxar WV02 | 0.5 m | 5 m |
| 2022-03-16 | 2021-10-18 | Mon | Maxar WV02 | 0.5 m | 5 m |
| 2021-02-24 | 2020-03-12 | Thu | Maxar GE01 | 0.46 m | 10.16 m |
| 2020-07-01 | 2019-03-22 | Fri | Maxar WV03 | 0.31 m | 4.23 m |
| 2019-12-12 | 2017-09-28 | — | DigitalGlobe WV03 | 0.31 m | 10.16 m |
| 2018-03-14 | 2016-12-15 | — | DigitalGlobe WV02 | 0.5 m | 4.23 m |

  Weekdays were computed by me. Sources: [Wayback config (release IDs)](https://s3-us-west-2.amazonaws.com/config.maptiles.arcgis.com/waybackconfig.json); per-release metadata services, e.g. [2023_r05](https://metadata.maptiles.arcgis.com/arcgis/rest/services/World_Imagery_Metadata_2023_r05/MapServer), [2025_r07](https://metadata.maptiles.arcgis.com/arcgis/rest/services/World_Imagery_Metadata_2025_r07/MapServer), [2026_r11](https://metadata.maptiles.arcgis.com/arcgis/rest/services/World_Imagery_Metadata_2026_r11/MapServer)
- Wayback release IDs used in the app (`active=` parameter): 3692 = 2026-11-18; 63116 = 2026-09-24; 49999 = 2025-07-31; 34007 = 2025-02-27; 25982 = 2023-06-13; 7110 = 2022-11-02; 18289 = 2020-07-01 — [Wayback config](https://s3-us-west-2.amazonaws.com/config.maptiles.arcgis.com/waybackconfig.json)
- **SAW:** the 2019-03-22 capture (release 2020-07-01) shows UC still under construction — [Esri Wayback](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55214%2C23.03800%2C19&mode=explore&active=18289)
- The Google Maps satellite layer is credited "Imagery ©2026 Airbus, Maxar Technologies". The web UI shows no capture date — [Google Maps satellite](https://www.google.com/maps/@23.0381,72.5523,19z/data=!3m1!1e3)
- **Mapillary coverage.** SAW dense coverage along University Road (both carriageways), around the Commerce Six Roads circle, along SV Desai Marg, and inside the neighbouring CEPT campus. SAW no sequences inside the AU compound or the H.L. campus — [Mapillary](https://www.mapillary.com/app/?lat=23.0385&lng=72.5530&z=17)

### Inferences
- Only 2023-02-22, 2025-04-11 and 2025-12-17 are both weekday dates and dates when UC was operating (UC completed Mar 2022).
- 2024-05-17 probably falls in the summer break; 2022-02-09 is from the pandemic/hybrid period.
- Mid-December may be end-semester exams. That is unverified, so the 2025-12-17 counts may understate term-time demand.
- None of these dates is guaranteed to be a peak day. Satellite counts are qualitative, not demand data.

### Gaps
- Acquisition time of day is not shown in the Wayback popup or in the identify fields I read.
- Google Street View capture dates could not be read (metadata endpoint blocked). Street View observations below are undated.
- Mapillary imagery could not be opened in the hidden pane, so its street-level content is unseen.

---

## Q1. UC (University Centre): where vehicles park, entry/exit, ramp, surfaces, mounting and power, gate-board placement

### Takeaway
The architect's published drawings settle the ramp question.
- **UC has one ground-level vehicle portal.** It is a two-lane ramp ("To Ground" / "From Ground"), about 20 m long, in the **north-east bay of the building, opening east**.
- The portal connects by a short curved driveway to the University Road gate at UC's north-east corner, labelled "Gate 12", "Gate 13" or "Gate # 5" on Google Maps.
- **B-2 can only be reached through B-1**, via a second ramp along the north side.
- So UC needs exactly **two counting lines**: Ground↔B-1 and B-1↔B-2.
- Surface aprons around UC were empty of parked vehicles on both dated images.
- The ramp head sits next to a BMS/Security Centre and the Main LT Panel room, which supply ideal power and network.

### Cited Findings
**Architect drawings (Stephane Paumier Architects, published on ArchDaily)**
- **Basement-1 plan**
  - A two-lane ramp labelled "To Ground" (eastbound arrow) and "From Ground" (westbound arrow) runs along the north-east strip of the plan.
  - A second ramp pair, "From B-2" / "To B-2", runs along the north side, west of centre.
  - Car bays sit in central double rows. "2 wheeler parking" rows run along the north and south walls.
  - A Lift Lobby is at north-centre-right. "B1-1 Chiller Plant Room 198 sqm" is at the south-east corner.
  - Source: [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013)
- **Basement-2 plan**
  - There is no ground ramp. The only vehicle connection is the ramp to/from B-1 along the north side.
  - Car bays are in central double rows, with a small "Car parking" group (about 3 bays) on the north side. "2 wheeler parking" rows run along the north and south walls.
  - Plant rooms: an "STP Plant Room" at the south-east corner, and fire tanks, a fire pump room, a water-supply/RO plant room and treated/raw water tanks at the north-east.
  - Source: [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001)
  - This closes the "B-2 plan missing" gap in the colleague's PDF at concept level. It is the architect's published plan and may differ from as-built.
- **Ground-floor plan**
  - The ramp is drawn, hatched, inside the north-east bay of the building and opens to the east façade.
  - A curved driveway wraps the north-east corner. A second curved driveway serves a "Delivery Area" along the north side, between UC and the tree/fence line on University Road.
  - Rooms directly beside the ramp head: "G.10 – BMS/Security Centre/Hub Room", "UPS/Battery Room" and "G.9 – Service Block, Main LT Panel 100 sqm".
  - A continuous railing and tree line separates the building from University Road.
  - Source: [ArchDaily ground-floor plan](https://images.adsttc.com/media/images/6474/8988/3d39/be5c/ba41/28d1/large_jpg/001-ground-floor-plan-3.jpg?1685359006)
- **Site plan**
  - Labels a "Proposed access road" along UC's north side, parallel to University Road.
  - Labels a separate pedestrian **"Main Entrance Gate"** on the campus's east edge facing SV Desai Marg, at the end of the central green.
  - Source: [ArchDaily site plan](https://images.adsttc.com/media/images/6474/8983/3d39/be5c/ba41/28ce/large_jpg/00-site-plan-1.jpg?1685358996)
- The architects describe UC as "located at the vehicular entrance with underground parking" — [ArchDaily](https://www.archdaily.com/1001655/ahmedabad-university-centre-stephane-paumier-architects)

**Gates on University Road by UC (Google Maps POIs, user/business-created, so names may be informal)**
- "Gate 12 Ahmedabad university": 23.03882, 72.55301 (4.8★, 12 reviews, "Opens 8 AM") — [Google Maps search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z)
- "Gate 13, Ahmedabad University": 23.03886, 72.55289 — same source
- A map label "Gate # 5, Ahmedabad University" was SAW at the same north-east corner of UC on the Google satellite view — [Google Maps](https://www.google.com/maps/@23.03846,72.55214,20z/data=!3m1!1e3)
- An OSM private gate node sits at 23.03870, 72.55296. OSM private service roads form a loop around UC:
  - way 1219474754: gate → south-west, along UC's east and south sides
  - way 1219474755: up UC's west side
  - way 1219474756: along the north side back to the gate
  - Source: [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)

**One-way traffic on University Road**
- University Road is mapped as two one-way carriageways (OSM ways 167449531 and 167449499) — [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
  - The southern carriageway, on UC's side, runs westbound from Commerce Six Roads (72.55502 → 72.54878).
  - The northern carriageway runs eastbound.
- **SAW (Google Street View still, undated; pano at 23.03893, 72.55285):**
  - The view is from the north carriageway beside a planted median.
  - On the south carriageway there are a gate opening in the campus fence with a small brick guard booth and traffic cones, and cars plus 2W parked along the campus-side kerb.
  - Looking south-south-west: roughly 5–6 cars nose-to-tail along the kerb in front of UC's fence, behind a tree line.
  - Looking east-south-east: oncoming westbound traffic on the south carriageway, autos and 2W, and another booth or gate structure further east.
  - Source: [Street View, heading 160](https://www.google.com/maps/@23.0389269,72.5528532,3a,90y,160h,90t/data=!3m4!1e1!3m2!1sMoC2F_35z8tnON2NRI5Tqw!2e0) (also headings 110 and 200)

**Satellite observations (Esri Wayback)**
- **SAW 2023-02-22**
  - Paved aprons run along UC's west side (about 10–15 m wide), south side and east side.
  - A wide paved forecourt on the east side joins University Road at the north-east corner, where the gates are.
  - **No vehicles were parked on the west or south aprons.**
  - Vehicles are visible on University Road itself.
  - Source: [Wayback 2023-06-13 release](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55286%2C23.03850%2C20&mode=explore&active=25982)
- **SAW 2025-12-17:** same aprons, no surface-parked vehicles on the west or south aprons. Tree canopy covers the strip between UC's north façade and University Road — [Wayback 2026-11-18 release](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55188%2C23.03848%2C20&mode=explore&active=3692)
- **SAW (Google satellite, undated):** light-grey paved aprons on UC's west, south and east sides with no parked vehicles visible — [Google Maps](https://www.google.com/maps/@23.03846,72.55214,20z/data=!3m1!1e3)

### Inferences
**Key coordinates**
- Ramp portal (ground) ≈ **23.0385–23.0386 N, 72.5526 E**. It is at UC's north-east bay, faces east, and is about 7 m wide (2 lanes) and about 20 m long. This is derived from the plan scale bar plus the OSM footprint, ±10 m.
- North-east vehicle gate ≈ 23.0387–23.0389 N, 72.5529–72.5530 E. That is about 40–50 m from the portal along a curved driveway.
- B-1↔B-2 ramp ≈ along UC's north side, west of centre, about 30 m long. It is internal, so it is not visible from outside.

**Counting points**
- UC needs **2 counting lines, each 2 lanes**:
  - (a) Ground↔B-1 at the portal or ramp head
  - (b) B-1↔B-2 at the internal ramp
- B-1 occupancy = in(a) − out(a) − [in(b) − out(b)]. B-2 occupancy = in(b) − out(b).
- This matches the colleague's green ramp lines "to B2" and "to Ground".
- A third optional line at the University Road gate would also catch vehicles that enter the compound but do not go underground (deliveries, drop-offs), and would separate them out.

**Arrival and exit path**
- Westbound drivers on the south carriageway turn left into the gate. Exits must turn left, heading west.
- Drivers coming from the west on the north carriageway must loop via Commerce Six Roads circle, or use a median gap if one exists (unverified).
- So **almost all arrivals approach from the east, travelling west**.

**Gate board placement and sun**
- A board on the gate pillar facing east toward approaching westbound traffic will take **direct low morning sun from the ENE–ESE during the 08:30–10:30 arrival peak**. It would need a sun hood and a high-brightness panel (≥5,000 nit-class).
- A north-facing board set perpendicular to the road is better shaded (almost no direct sun except early/late in summer) but is read obliquely.
- **Recommended: two displays.**
  - (1) A pole-mounted, double-faced board on the campus side of the kerb, just east of the gate, angled toward oncoming westbound traffic, with a deep hood.
  - (2) A small "B-1: n / B-2: n" display at the ramp head under the building soffit, which is fully shaded.
- **Inference, unverified:** a pole in the planted median is the most visible spot but would need AMC permission.

**Mounting and power at UC**
- The ramp portal sits under the building's concrete structure, giving ceiling and soffit mounting points for ramp cameras or ToF/LiDAR counters.
- Mains, UPS and the network hub are in the adjacent G.9 Main LT Panel, the UPS room and G.10 BMS/Security Centre.
- **Inference:** G.10 BMS/Security Centre is the likely home of the existing CCTV DVR the colleague wants to tap, and the natural place for the edge PC. Confirm with IT.
- The guard booth seen at the gate can power a gate board.

**Inside the basements**
- Cars sit in central double rows and 2W along the perimeter walls on both levels.
- My rough count of car-shaped bays on the published B-2 drawing is **about 40–50 car bays** (±10; low-resolution reading). Rows of 2W along the north and south walls likely hold a few hundred 2W.
- Replace these with the colleague's and architect's counts. As-built striping may differ.
- B-2 has the STP and water/fire plant along its east end, so its east end is not parking.

### Gaps
- No photo of the actual ramp portal, boom barrier (if any) or the gate's signage. As-built may differ from the 2023 published drawings.
- The gate numbering conflicts (12 vs 13 vs "# 5" for what looks like the same opening).
- Whether the north "Delivery Area" driveway is also used by cars, and whether it connects to a second road opening at UC's north-west (OSM loop way 1219474755 suggests a continuous loop, but no gate node is mapped at the north-west).
- No median-gap check on University Road. No count of the cars parked on the kerb outside UC.

---

## Q2. GICT area(s): where vehicles actually park, counts by date, entry/exit, surface, canopy, mounting and power

### Takeaway
Imagery shows two candidate open-ground areas near GICT. Both are **unpaved, unmarked and heavily shaded at the edges**.
- **A. South patch** (south of GICT, by Google's "Parking Gate to Ahmedabad University"). This is the strongest candidate for "GICT parking".
  - Its 4W park in a line along the tree line on its north edge, not in the open centre.
  - 2W line the internal road edge under trees.
  - Visible use on all three weekday dates was light: 1 car, 1 car, about 6–8 cars.
- **B. West open ground** (west of UC/GICT, about 90 × 200 m of bare earth). It was essentially empty of vehicles on 2025-12-17.
- The "staff 2W + 4W spread out" pattern matches vehicles strung along the internal roads (M G Science Institute Road) and tree lines.
- **Which two areas the project lead means is not confirmed from imagery.**

### Cited Findings
**Gates and roads**
- Google POI **"Parking Gate to Ahmedabad University"**: 23.0357608, 72.5524951 (plus code 2HP2+8X5; 3.5★, 2 reviews) on the campus's south edge — [Google Maps search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z)
- OSM private service roads on the south edge:
  - way 758283602: 23.03569, 72.55247 → 23.03556, 72.55091
  - way 404227762: 23.03627, 72.55083 → 23.03500, 72.55250
  - way 734642636: 23.03649, 72.55483 at SV Desai Marg → 23.03669, 72.55238 south of GICT. It has a private gate node at 23.03648, 72.55466 on SV Desai Marg.
  - OSM also maps a 2-storey "college" building at 23.03612, 72.55275, beside the parking gate, and a "Fabrication Shop" (AU) at 23.03705, 72.55285.
  - Source: [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
- Esri's reference labels name the internal road south of GICT, which turns north between GICT Ground and the Fabrication Shop, **"M G Science Institute Road"** — [Wayback](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55202%2C23.03686%2C19&mode=explore&active=3692)
- The west open ground has its own OSM gate on University Road at 23.03874, 72.55077 (CEPT boundary). It is joined to the private service road way 374922977, which runs to 23.03775, 72.55148 inside the ground — [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)

**South patch (area A)**
- **Location:** bare earth bounded roughly by 23.0359–23.0366 N and 72.5525–72.5533 E, south of the internal road. Tree clumps lie inside it, and the grey-roofed 2-storey building is at its south end.
  - **Inference:** gross ≈ 3,000–4,500 m².
  - The open northern part visible on 2025-12-17 is about 78 m × 31 m (23.03635–23.03663 N, 72.5525–72.5533 E).
- **SAW 2025-12-17 (Wed):**
  - **About 6–8 cars** parked in a line nose-in under the tree line along the patch's north edge (≈23.0366 N, 72.5526–72.5531 E).
  - **0 vehicles** in the open centre. Surface is bare earth with no markings.
  - Source: [Wayback 2026-11-18](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55274%2C23.03658%2C20&mode=explore&active=3692)
- **SAW 2023-02-22 (Wed):**
  - **1 car** on the open ground (≈23.0365 N, 72.5526 E).
  - A dense row of small objects consistent with **2W (roughly 15–30, not individually countable)** along the north edge and the M G Science Institute Road kerb under trees (≈23.0366–23.0367 N, 72.5526–72.5530 E).
  - Source: [Wayback 2023-06-13](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55280%2C23.03658%2C20&mode=explore&active=25982)
- **SAW 2025-04-11 (Fri):**
  - **1 car** on the open ground (≈23.0365 N, 72.5531 E).
  - Small objects consistent with 2W along the road edge under trees.
  - The football ground west of it is green (a soccer pitch per OSM, way 1242718840).
  - Source: [Wayback 2025-07-31](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55261%2C23.03671%2C20&mode=explore&active=49999)
- **SAW, all dates:** the internal road south of GICT is shaded by continuous canopy, and the patch's north edge is a solid tree line.

**West open ground (area B)**
- **SAW 2025-12-17:**
  - Bare earth crossed by dirt tracks. **No vehicles** on the open ground (≈23.0373–23.0383 N, 72.5511–72.5516 E).
  - At its south-west edge (≈23.0372–23.0375 N, 72.5508–72.5511 E) are two long red/pink-roofed sheds and white tents. About **3–4 vehicles** stand under trees in the lane between the sheds.
  - Further west, CEPT's paved lot holds about 10–15 cars.
  - Source: [Wayback 2026-11-18](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55115%2C23.03743%2C20&mode=explore&active=3692)
- OSM places "Material testing lab CEPT" (23.03744, 72.55092) and CEPT's "Radhika" building (23.03738, 72.55065) at that south-west edge. So the red sheds are probably CEPT's, not AU parking sheds — [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
- The Google "Parking lot" POI near there (23.0379081, 72.5505217) is CEPT's lot, matching OSM's "CEPT University Parking Space" — [Google Maps place](https://www.google.com/maps/place/Parking+lot,+Unnamed+Road,+University+Area,+Ahmedabad,+Gujarat+380009/@23.0379081,72.5505217,19z)
- **SAW 2023-02-22:** the strip of the west ground next to UC's west apron is bare earth with no vehicles — [Wayback 2023-06-13](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55200%2C23.03850%2C20&mode=explore&active=25982)

**Around the GICT building**
- **SAW 2025-04-11:** a row of brown pergola/shade slats along GICT's south façade, and a white car on the road south of GICT — [Wayback 2025-07-31](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55261%2C23.03671%2C20&mode=explore&active=49999)
- Google labels "GICT Ground" (a lawn) between GICT and SAS — [Google Maps](https://www.google.com/maps/@23.0375,72.5535,18z/data=!3m1!1e3)

### Inferences
**Which areas the project lead means**
- **Most likely "GICT area 1" (staff + students in one place):** the south patch plus the 2W rows along the internal road beside it. Its vehicle entry is probably the south "Parking Gate" (23.03576, 72.5525) from the residential street, plus internal roads from SV Desai Marg's gate (23.03648, 72.55466).
- **"GICT area 2" (staff 2W/4W spread out):** most likely vehicles strung along M G Science Institute Road and the GICT building edges under canopy. It could also be the west ground. That ground looked unused on 2025-12-17, but it has its own University Road gate and could be used at peak or for events.
- The project lead's "GICT photos" must settle which areas are meant.

**Why satellite counts are low**
- The canopy hides most 2W.
- 4W use is low on these dates: 1–8 cars visible. That fits faculty-only car parking of a few dozen cars spread across sites.

**Surface and markings**
- Bare earth with no bays. Rain turns it to mud (monsoon). In-ground puck sensors are impractical: nothing to anchor to, they get churned, and drainage is unknown.
- "Exact free slot" has no physical meaning here, because there are no slots.

**Mounting and power**
- Candidates:
  - GICT's 4-storey south façade, about 10–30 m north of the patch's north edge, but the canopy in between blocks the view.
  - The 2-storey building at the patch's south end (23.03612, 72.55275).
  - New poles at the patch mouth.
- Power is most easily drawn from either building.
- An overhead camera on the GICT roof looking south would see the open centre but **not** the tree-line row where cars actually park.

**Counting points**
- The patch is open on several sides along internal roads, so it has no single mouth.
- Reliable per-lot entry/exit counting would need a counting line on each road or track that enters it. That is at least the internal road at its north-west corner and the track to the south gate (inferred).

### Gaps
- No ground photo confirms that the south patch is officially "GICT parking", or where staff 4W "spread out" actually stand.
- 2W under canopy cannot be counted from above on any date.
- No streetlight or pole inventory was visible.
- No Street View or Mapillary coverage exists inside the campus.
- The Google reviews on the "Parking Gate" POI could not be read (limited view without sign-in).

---

## Q3. SAS: where the (closed) parking is, counts, entry, surface, mounting

### Takeaway
The only formal-looking surface lot near SAS is a **paved, grid-patterned lot of about 40 × 23 m (about 900–1,000 m²) south of SAS**. It sits between the AMSOM Heritage Building and the Centre for Heritage Management (CHM) and is tagged on Google as "Parking lot". On both dated images it held **no cars and only about 10–20 2W**, which fits "closed to students". Its paver grid could support virtual bays, and it has walls to mount on. It is the easiest open-air site to instrument.

### Cited Findings
- Google POI "Parking lot (Parking grounds), SV Desai Marg": 23.0367058, 72.5543181 — [Google Maps place](https://www.google.com/maps/place/Parking+lot,+SV+Desai+Marg,+University+Area,+Ahmedabad,+Gujarat+380009/@23.0367058,72.5543181,19z)
- OSM: "Centre for Heritage Management" (AU), way 1473289807, at 23.03699, 72.55441 — directly north of the lot. AMSOM Heritage Building, way 374538122, at 23.03684, 72.55357 — west of it — [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
- **SAW 2023-02-22 (Wed):**
  - Lot extent ≈ 23.03668–23.03689 N, 72.55424–72.55465 E. It is paved with a visible grid pattern.
  - **0 cars.** A short row of 2W-sized objects along the north edge, and a column of them along the east edge (roughly 10–15).
  - SV Desai Marg's kerbs east of it are lined with parked vehicles (cars, autos and 2W, dozens).
  - Source: [Wayback 2023-06-13](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55410%2C23.03690%2C20&mode=explore&active=25982)
- **SAW 2025-12-17 (Wed):**
  - The lot is paved and light grey, with **0 cars** and roughly 10–15 2W scattered across it.
  - CHM has a teal roof on the north side. Trees ring the edges, but the centre is open sky.
  - Source: [Wayback 2026-09-24](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55460%2C23.03702%2C20&mode=explore&active=63116)
- **Gates near SAS (Google POIs):**
  - "Ahmedabad University Gate 1": 23.03803, 72.55433
  - "Gate 10 Ahmedabad University (Commerce College Six Road BRTS stand, University Rd)": 23.03799, 72.55458
  - Both are north-east of SAS at the end of the central green.
  - Source: [Google Maps search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z)
- The architect's site plan marks a **"Main Entrance Gate"** at that spot — [ArchDaily site plan](https://images.adsttc.com/media/images/6474/8983/3d39/be5c/ba41/28ce/large_jpg/00-site-plan-1.jpg?1685358996)
- OSM private gates on the campus's south edge near SAS: 23.03620, 72.55386 and 23.03631, 72.55430 — [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)

### Inferences
- The lot's vehicle access is most likely from SV Desai Marg via the AU south service road (gate 23.03648, 72.55466) or via the south-edge gates. That gives **probably 1 vehicle mouth** if the lot's own opening is single (unverified). One counting line could then serve the whole lot.
- **Bays**
  - About 900–1,000 m² ≈ 30–38 cars at about 25–30 m² gross per car, or several hundred 2W if it were all-2W.
  - The paver grid may let virtual bays be drawn, but bays are not painted.
- **Mounting and power**
  - The CHM building's south wall, overlooking the lot from the north, and the AMSOM Heritage Building's east side are candidate camera mounts.
  - One elevated camera on CHM could cover most of this open-sky lot for zone or bay occupancy.
  - Power from CHM.
- The paved apron north of SAS (≈23.0380 N, 72.5541 E) is a pedestrian forecourt by the main gate. No parking was seen there.

### Gaps
- Which SAS lot is "closed to students", and how (chain, barrier or guard) is not visible.
- Whether faculty or CHM staff use it.
- No Street View of SV Desai Marg was opened.

---

## Q4. "BK building inside HL": identification, location and parking

### Takeaway
I **could not find a separate Google or OSM pin for B.K. Majmudar/Majumdar Institute of Business Administration.** Searching Google Maps for it returns only Gujarat University's "BK School of Professional and Management Studies", about 750 m west (23.03603, 72.54816). That is not "inside HL".

However, Google pins **"Amrut Mody School of Management" at 23.03715, 72.55594**. That point is on the large white building that OSM names **"HL Institute of Business Administration"** (23.03704, 72.55576), on the H.L. College campus. AMSOM absorbed BKMIBA in 2009.

**Best estimate: "BK building" = the HLIBA/AMSOM building at ≈23.0370–23.0372 N, 72.5557–72.5560 E.** Confidence is moderate.

H.L. campus is heavily tree-covered. No clear parking lot is visible except a paved yard north-west of H.L. College by SV Desai Marg and roadside parking on SV Desai Marg.

### Cited Findings
- Google Maps search for "B K Majmudar Institute of Business Administration" (auto-corrected to "Majumdar") and for "BKMIBA Navrangpura" both return only "BK School of Professional and Management Studies, Gujarat University" at 23.0360322, 72.5481561 — [Google Maps search](https://www.google.com/maps/search/BKMIBA+Navrangpura/@23.0375,72.5550,17z)
- Google Maps "Amrut Mody School of Management" (4.6★, 60 reviews; listing address text "2HP4+V94, Ahmedabad University, GICT Building Central Campus") is pinned at **23.0371466, 72.5559392** — [Google Maps search](https://www.google.com/maps/search/Amrut+Mody+School+of+Management/@23.0375,72.5550,17z). The address text says GICT, but the pin and plus code fall on the H.L. campus, so the listing is internally inconsistent.
- Google Maps "H L College of Commerce" (4.5★, 1,885 reviews; "H.L Campus, SV Desai Marg") is pinned at 23.0378461, 72.5552576 (on the cricket ground; approximate) — [Google Maps search](https://www.google.com/maps/search/H+L+College+of+Commerce/@23.0375,72.5550,17z)
- OSM buildings on the H.L. campus: "HL College of Commerce" (23.03699, 72.55512) and "HL Institute of Business Administration" (23.03704, 72.55576) — [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
- **H.L. campus access (OSM)**
  - Two private gates on Commerce College Road: 23.03857, 72.55625 and 23.03854, 72.55642.
  - Private service roads from them run south along the campus's east side to the HLIBA building: ways 1201596260, 1201596261 and 775056868 (23.03857, 72.55625 → 23.03732, 72.55577 and 23.03775, 72.55615 → 23.03685, 72.55636).
  - A west gate on SV Desai Marg (23.03679, 72.55487) leads to a private internal road along H.L. College's south side (way 1261785920, to 72.55556).
  - A south gate at 23.03661, 72.55557.
  - Commerce College Road is mapped as one-way carriageways (ways 167046970 and 1202688500).
  - SV Desai Marg (way 167454980) has no one-way tag.
  - Source: [OSM map data](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
- **SAW 2025-12-17**
  - The HLIBA building (large white flat roof) is at ≈23.0369–23.0373 N, 72.5557–72.5561 E. H.L. College (with rooftop solar) is west of it.
  - Dense canopy covers the strip between the buildings and the cricket ground, and the east service road strip next to the apartment row.
  - **No surface parking lot is discernible**, and no cars are visible on the open ground.
  - The cricket ground is bare/brown.
  - Source: [Wayback 2026-09-24](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55588%2C23.03733%2C20&mode=explore&active=63116)
- **SAW 2023-02-22**
  - A **paved, grid-patterned yard of about 50 × 28 m (≈1,400 m²)** sits partly under trees between SV Desai Marg and H.L. College's north face. Its centre is ≈23.03737 N, 72.55506 E. No vehicles were clearly identifiable in it.
  - SV Desai Marg alongside carries many parked and moving vehicles on both kerbs.
  - By 2025-12-17 this yard is largely hidden by canopy.
  - Source: [Wayback 2023-06-13](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55490%2C23.03750%2C20&mode=explore&active=25982)

### Inferences
- "BK building inside HL" is most likely the HLIBA/AMSOM building on the east side of the H.L. campus (≈23.0371, 72.5558).
- **Second candidate:** a wing of the H.L. College block, if BKMIBA occupies part of it.
- The Gujarat University BK School is ruled out ("inside HL" fails).
- **Likely BK parking:** under trees along the east service road from the Commerce College Road gates, and/or the paved yard north-west of H.L. College. Both are canopy-covered, so overhead cameras are useless. Counting at the 1–2 vehicle gates (Commerce College Road pair and/or SV Desai Marg west gate) is the realistic sensing approach.
- The H.L. campus is an AES campus across a public road from the AU compound, as noted in the prior notes. It needs its own network uplink and AES permission for mounting.

### Gaps
- No ground or label confirmation of "BK". I did not find BKMIBA signage in any imagery.
- The project lead's pin drop is still required.
- Where BK users actually park is not visible from above.

---

## Q5. Entry/exit points across the campus (deciding how many counting points)

### Takeaway
The AU compound and the H.L. campus have **many vehicle-capable openings** (6+ for AU, 3–4 for H.L.). Internal service roads connect AU's sites to each other, so a vehicle can move from UC's surroundings to GICT south or SAS without crossing a perimeter gate. That makes **per-lot entry/exit counting leaky for open-ground lots**, unless every internal road into each lot also gets a counting line. UC is the exception: one portal plus one internal ramp seals it.

### Cited Findings
**Gate inventory (Google POIs are user/business-created names; OSM nodes are barrier=gate, access=private)**

| Gate | Coordinates | Location | Source |
|---|---|---|---|
| Gate 12 / Gate 13 / "Gate # 5" | 23.03882–23.03886, 72.55289–72.55301; OSM node 23.03870, 72.55296 | UC north-east, University Rd (vehicles) | [Google search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z); [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395) |
| Gate 1 / Gate 10 ("Main Entrance Gate" on the architect's site plan) | 23.03803, 72.55433 / 23.03799, 72.55458 | East edge by SAS, at the end of the central green, near the BRTS stand | [Google search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z); [ArchDaily site plan](https://images.adsttc.com/media/images/6474/8983/3d39/be5c/ba41/28ce/large_jpg/00-site-plan-1.jpg?1685358996) |
| Gate 2 | 23.03913, 72.55529 | Ganesh Vasudev Mavalankar Chowk, Commerce Six Roads; probably the AU office buildings north of University Rd | [Google search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z) |
| "Parking Gate to Ahmedabad University" | 23.03576, 72.55250 | South edge, beside the GICT south patch | [Google search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z) |
| OSM gate | 23.03648, 72.55466 | SV Desai Marg → AU south service road | [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395) |
| OSM gates | 23.03620, 72.55386 and 23.03631, 72.55430 | South edge near SAS/AMSOM | [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395) |
| OSM gate | 23.03874, 72.55077 | West open ground ↔ University Rd (CEPT boundary) | [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395) |
| H.L. east gates | 23.03857, 72.55625 and 23.03854, 72.55642 | Commerce College Rd | [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395) |
| H.L. west gate | 23.03679, 72.55487 | SV Desai Marg | [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395) |
| H.L. south gate | 23.03661, 72.55557 | South side | [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395) |

- OSM private service road way 374537843 runs about 450 m east–west from near SAS/GICT (23.03772, 72.55300) west to CEPT (23.03635, 72.54874). Way 734642636 links SV Desai Marg to the area south of GICT. This confirms an internal road network across sites — [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
- The Google listing for Gate 12 shows "Opens 8 AM" — [Google search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z)

### Inferences
- **UC:** 2 internal counting lines (portal and inter-floor ramp), independent of perimeter gates.
- **GICT south patch:** at least 2 counting lines (internal road at the north-west and the south "Parking Gate" track), possibly more.
- **SAS lot:** possibly 1, if its opening is single.
- **H.L./BK:** 2–3 gates (Commerce College Road pair, which may count as 1 opening; SV Desai Marg west gate; south gate).
- **West ground:** 1–2 (University Rd gate plus internal tracks).
- Which perimeter gates are actually open to vehicles, and at what hours, must come from Campus Security. Several may be pedestrian-only.

### Gaps
- Which gates are vehicular vs pedestrian, their hours, and whether guards log vehicles. The opening hours on Google listings are user-supplied.

---

## Q6. Other things a parking-system designer should know

### Takeaway
University Road is a divided one-way pair, so UC arrivals come from the east. Both University Road's campus-side kerb and SV Desai Marg are lined with informally parked cars and 2W outside the campus fence. Autos queue around Commerce Six Roads. Canopy dominates every open-air site.

### Cited Findings
- **One-way pairs:** University Road (OSM ways 167449531 westbound, south side; 167449499 eastbound, north side); Commerce Six Road Circle (one-way); Commerce College Road (one-way pair) — [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)
- **SAW (Street View, undated):** cars and 2W parked along University Road's campus-side kerb by UC's gate; autos in the westbound flow; a planted median — [Street View](https://www.google.com/maps/@23.0389269,72.5528532,3a,90y,110h,90t/data=!3m4!1e1!3m2!1sMoC2F_35z8tnON2NRI5Tqw!2e0)
- **SAW 2023-02-22:** SV Desai Marg (between SAS/CHM and H.L.) has vehicles parked along both kerbs for most of its length — [Wayback 2023-06-13](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55490%2C23.03750%2C20&mode=explore&active=25982)
- Google Maps lists the "Commerce College Six Road BRTS stand" at Gate 10 — [Google search](https://www.google.com/maps/search/Ahmedabad+University+gate/@23.0380,72.5530,18z)

### Inferences
- **Drop-off:** pick-up and drop-off by auto or car probably happens on University Road at the UC gate and on SV Desai Marg at the main gate. Neither should count as parking. A gate-level camera must ignore vehicles that stop on the road.
- **Displacement risk:** if on-campus lots show "full", demand will spill onto these already-used kerbs. The roadside is outside AU's control and should be shown as "not monitored", not counted.
- **Canopy:** tree canopy over every open-air lot means overhead or pole cameras see only fragments. Leaf density changes seasonally; the December and February images are leafier at some sites than April.

### Gaps
- No dated street-level imagery at peak time. Median gaps and U-turn options on University Road are unverified.

---

## Committed position: what the open-ground sites imply for sensing design (for the report writer and pending.md)

### Takeaway
**Commit to a two-tier design.**
- **UC (indoor):** exact sensing — ramp-line counting by vehicle class at 2 lines, plus the colleague's bay/zone vision for cars inside.
- **Open-ground sites (GICT south and others, west ground, H.L./BK):** **zone-level occupancy from entry/exit counting at every vehicle opening**, optionally checked by one elevated camera where the sky is open. They should **not** get bay-level sensing.
- **SAS lot:** the one open-air exception where a single elevated camera (on CHM) could give near-bay-level occupancy.

**Confidence**
- High for UC's counting topology, because it comes from the architect's drawings.
- Medium for the open-ground recommendation (consistent imagery across 3 weekday dates, but canopy hides 2W).
- Low for exactly which areas the project lead calls "GICT area 1/2" and "BK".

### Cited Findings
- UC has one ground↔B-1 ramp at the north-east and one B-1↔B-2 ramp. B-2 has no other vehicle connection — [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013); [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001)
- The GICT south patch is unpaved and unmarked. Cars line its tree-lined north edge and 2W line the shaded road edge — [Wayback 2025-12-17](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55274%2C23.03658%2C20&mode=explore&active=3692); [Wayback 2023-02-22](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55280%2C23.03658%2C20&mode=explore&active=25982)
- The SAS lot is paved and gridded, with open sky over its centre and a building (CHM) on its north side — [Wayback 2025-12-17](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55460%2C23.03702%2C20&mode=explore&active=63116)
- The H.L. campus is canopy-covered, with 3–4 OSM-mapped gates — [Wayback 2025-12-17](https://livingatlas.arcgis.com/wayback/#mapCenter=72.55588%2C23.03733%2C20&mode=explore&active=63116); [OSM](https://api.openstreetmap.org/api/0.6/map.json?bbox=72.5500,23.0355,72.5570,23.0395)

### Inferences
**Why not bay-level sensing on open ground**
- (1) No painted bays exist, so "exact free slot" is undefined. Virtual bays on bare earth will not be respected by drivers.
- (2) Canopy blocks overhead and pole cameras exactly where the cars park (along tree lines).
- (3) Unpaved, monsoon-muddy ground rules out in-ground puck sensors.
- (4) Parking is linear and opportunistic along roads.

**What to show users for open-ground sites**
- "Zone X: n of N free (counted at entrances)" — that is, location equals zone.
- Use the proposal's three honesty levels: exact (UC car bays), count (zones), not monitored (roadside).
- This is the honest form of "exact location" for these sites.

**Fail-safe for counter drift**
- Open lots have multiple leaky mouths, so counts will drift.
- Require a daily reset: at night, when the lot is known to be empty or a guard confirms the count.
- Optionally add one camera "drift check" per zone where any sightline exists.
- Never display "free" if the counter's last reset failed, matching the proposal's fail-safe rule.

**Counting points per site (draft, to be confirmed on site)**
- UC: 2 lines × 2 lanes
- GICT south: 2+
- SAS lot: 1
- H.L./BK: 2–3
- West ground: 1–2
- Total open-air ≈ 6–9 counting points
- **Inference:** where AU's perimeter gates are vehicle-controlled, one camera per gate (cheap, shaded, with power at the guard booth) could also give a campus-wide total as a cross-check.

**Hardware implication**
- The same ramp/line-counter module (camera or ToF over a lane, classifying 2W vs 4W, with direction) is reusable at UC ramps and at every open-air mouth.
- That gives one product to build and scale, which matches the "multi-site big picture" requirement.

### Gaps: what on-site photos and videos must confirm (add to pending.md)

**UC**
1. The as-built NE ramp portal: lanes, width, headroom, any boom barrier or guard, and lighting.
2. Where the University Road gate is versus the portal, and which name the gate uses.
3. Whether the north "Delivery Area" driveway or a north-west opening also admits cars.
4. The B-1↔B-2 ramp.
5. Wall and ceiling mounting points at both ramps.
6. Location of the G.9 LT panel, the UPS room and the G.10 BMS/Security Centre, and whether the DVR lives there.
7. A 08:30–10:30 weekday video of the gate showing the approach direction, queueing on University Road and kerb parking.
8. The candidate board locations, photographed facing east, north and at the ramp head.

**GICT**

9. Which two areas are "GICT parking". Pin both.
10. Photos of the south patch (≈23.0359–23.0366 N, 72.5525–72.5533 E) at peak, showing:
    - where 4W line up under the north tree line
    - the 2W rows along M G Science Institute Road
    - every road or track into the patch
    - the south "Parking Gate" (23.03576, 72.5525): is it open to vehicles, and when?
11. Whether the west open ground is ever used for parking, and whether it is AU's or CEPT's.

**SAS**

12. Whether the "closed" SAS parking is the paved lot south of SAS by CHM (≈23.0367–23.0369 N, 72.5542–72.5547 E).
13. How the SAS lot is closed, and its single or multiple vehicle openings.
14. A photo from CHM's roof or upper floor looking at the lot, to test a one-camera bay view.

**BK / H.L.**

15. A pin drop on the BK building. Is it the HLIBA/AMSOM building at ≈23.0371, 72.5558?
16. Where BK users park: the east service road under trees, or the paved yard north-west of H.L. College (≈23.0374, 72.5551).
17. Which H.L. gates admit vehicles: the Commerce College Road pair, the SV Desai Marg west gate, or the south gate.
18. Who (AES or AU) approves mounting and power there.

**All sites**

19. Streetlight poles and power points near each lot mouth.
20. Canopy photos from candidate camera positions in both leaf-on and leaf-off seasons.
21. Gate hours and which gates are pedestrian-only, from Campus Security.
