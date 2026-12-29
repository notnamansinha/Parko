# PENDING — inputs still needed

> Things the project lead (or IT/Security/admin) still has to supply. Tick each one when it lands and
> note where the file was saved. See `CONTEXT.md` for the project crux. Last updated: 2026-11-27.

## A. Media from the project lead (promised: "I will attach pictures and videos later")

| ✓ | Item | Why we need it | Saved at |
|---|------|----------------|----------|
| [ ] | **GICT parking photos + videos** — both areas (staff area with 2W/4W spread out; student area), from ground level | Open-ground, scattered layout → decides camera-on-pole vs ground sensors vs anonymous entry/exit counting only | |
| [ ] | **GICT satellite / Google Maps screenshots** with the parking areas marked, and all entry/exit points | Count entry points (each one needs an anonymous counting point) | |
| [ ] | **BK building (inside HL) parking** — photos/videos + where exactly it is | Site type unknown; needed for the multi-site design. Satellite survey's best guess: the HL Institute / AMSOM building at ~23.03715, 72.55594 (BKMIBA merged into AMSOM in 2009) — confirm with a pin | |
| [ ] | **Pins for "GICT area 1" and "GICT area 2"** — satellite shows a bare-earth south patch (~23.0359–23.0366 N, 72.5525–72.5533 E, near the "Parking Gate to Ahmedabad University") and an empty west open ground; which are the two areas? | Each vehicle opening = one counting point | |
| [ ] | **SAS lot** (~40 × 23 m paved, gridded, between AMSOM Heritage Building and CHM): how is it closed now? photo from CHM's upper floor | Only outdoor site where one elevated camera could do near-bay-level | |
| [ ] | **Which campus gates admit vehicles, and their hours** (UC NE gate on University Road; HL gates on Commerce College Road / SV Desai Marg / south) | Sizing the 6–9 outdoor counting points | |
| [ ] | **Peak-hour video of the UC ramp entrance + NE University Road gate** (traffic arrives westbound from Commerce Six Roads; low morning sun on an east-facing board) | Ramp counter placement and gate board orientation/hood | |
| [ ] | **SAS parking** — photos/videos + why it's closed and whether it reopens | Plan whether it's in scope | |
| [ ] | **UC ramps** — photos/videos of ground→B-1 and B-1→B-2 ramps, both directions, day **and** night | Ramp counting camera placement (angle, height, lane width, lighting, power/network points) | |
| [ ] | **UC gate / junction** — where the display board would go (power, network, sun, viewing distance from a moving car) | Board size, LED pitch, brightness, mounting | |
| [ ] | **Is the ramp mouth visible from the gate/junction?** Approach speed and reading distance at each; can IT run an Ethernet cable + power to the board spot? | One board (≈₹46–73k) vs gate board + ramp board (+₹16–27k); readability is designed for ≤ 25 km/h and ≤ 50 m | |
| [ ] | **Sample frames from every existing UC camera** (one daytime + one evening frame each) | Coverage survey: which bays are clearly seen / partly / not seen; image quality at night/IR | |

## B. From IT / Security / Estate (the colleague's PDF lists the first four as prerequisites)

| ✓ | Item | Owner | Notes |
|---|------|-------|-------|
| [ ] | **Camera inventory** — count, make, model, resolution, IR, IP vs analog (HD-TVI/AHD), **DVR/NVR make + model** | Security / IT | Analog DVRs often limit concurrent RTSP streams and add latency |
| [ ] | **Read-only RTSP/ONVIF access** on campus LAN | IT | The whole camera approach depends on this |
| [ ] | **IP-restricted, IT-issued credentials** | IT | Revocable |
| [ ] | **One always-on machine** (or permission to install our own edge box) + switch port + power at the DVR room | IT | |
| [ ] | **B-2 floor plan** (architect drawing, same as the B-1 plan in the PDF) | Estate / colleague | PDF only shows B-1. A B-2 plan seems to be public on ArchDaily (being verified) — still get the official CAD/PDF from Estate for exact bay counts |
| [ ] | **Redact the number plate** visible in the colleague's PDF photo ("what the camera sees") before anything is published | Colleague | Repo will be open-source |
| [ ] | **Exact bay counts** per zone — cars (C0–C3 per level) and two-wheeler rows (W1–W5 on B-1, W1–W6 on B-2) | Estate / site survey | Capacity per floor per vehicle type |
| [ ] | **Hosting policy** — can we run on campus servers, use cloud (which?), and get a subdomain (e.g., `parking.<university domain>`)? | IT | Decides the backend option |
| [ ] | **SSO** — does the university use Google Workspace or Microsoft 365 for staff/student accounts? | IT | Login for the web app |
| [ ] | **A named staff owner** for the server + edge boxes after the students graduate (~4–8 h/month ops) | IT / Estate | Decides self-hosted core (recommended) vs Firestore (runner-up, if no VM and no owner) |

## B2. Gaps the research could not close (only on-site data can)

| ✓ | Item | Why |
|---|------|-----|
| [ ] | **Drop a map pin for the "BK building inside HL"** — research thinks it's the B.K. Majmudar Institute building on the H.L. College campus; confirm | Site identity |
| [ ] | **DVR/NVR type**: analog Turbo-HD/XVR vs IP NVR; sub-stream resolution; does Security use Hik-Connect (pulling the main stream over RTSP can break it on some models) | Decides main- vs sub-stream reading and stream fan-out (go2rtc) |
| [ ] | **UC ramp details**: ceiling height, lane count/width, one-way or two-way, typical speed, where 2W and 4W share lanes | Ramp counting camera placement (top-down/steep, 10–15 fps) |
| [ ] | **Is the UC basement ever (nearly) empty?** e.g., late night | Nightly baseline to reset ramp-count drift |
| [ ] | **One-day manual gate count** of 2W and 4W (in/out, by hour) at UC | Real demand numbers instead of estimates |
| [ ] | **Non-teaching staff headcount** | Sizing |
| [ ] | **Authoritative identity provider** (Google Workspace vs Microsoft Entra) | Guard/admin sign-in |
| [ ] | **Has UC B-2 ever flooded?** Where exactly is the STP? | Hardware placement in B-2 |
| [ ] | **Phone signal + Wi-Fi in B-1 and B-2** (Jio/Airtel/Vi bars, campus Wi-Fi?) — community reports say Ahmedabad basements often have no network | If no signal, the gate/ramp board is the real interface and the app is for before arrival |
| [ ] | **DVR room conditions**: temperature, UPS coverage, rack space, spare switch ports | Heat/dust are the main DVR/edge-box killers in India |
| [ ] | **DVR retention period + permission to replay existing footage** through our pipeline for accuracy audits (nothing exported/kept) | Proving ≤1 false-free per 1,000 needs ~3,000 audited free events; replaying ~30 days of DVR history is the cheap way |
| [ ] | **DVR clock accuracy** (vs real time) | Latency and audit timestamps depend on it |
| [ ] | **Does basement lighting dim/switch off at night?** | Night/IR is its own accuracy stratum |
| [ ] | **Who does the daily 20-bay spot audit**, and how many minutes a day they can give | Ongoing accuracy monitoring (SPRT alarm) |
| [ ] | **Ceiling survey per car zone**: ducts, pipes, lights, sprinklers, beam depths above each bay; soffit height | Where an overhead sensor/camera can physically mount |
| [ ] | **10-minute floor test** with one ultrasonic (A02YYUW) + one ToF sensor held at ceiling height over an empty bay and a parked car (incl. a dark car) | ToF range at ~3.4 m is marginal; confirms which sensor works before buying 96 |
| [ ] | **Structural + fire sign-off**: anchoring into the hollow-core slab; low-voltage cabling along basement ceilings | Estate/fire may refuse ceiling cabling → changes sensor plan |
| [ ] | **2W stalls today**: are they painted/numbered? real pitch? do riders straddle two stalls? photos of each W-row at peak | Per-stall 2W location is feasible on ~270 of ~304 wall-strip places *if* stalls are painted |
| [ ] | **Will Estate agree to paint numbered 2W stalls** (~₹0.55–0.95 L for all 304)? | Turns "elastic" bike capacity into a defined number |
| [ ] | **Existing camera positions + which way each faces** (mark on the floor plan) | Cameras looking *along* a bike row can't do per-stall; *across* the aisle can |
| [ ] | **⚠️ DECISIVE: ≥2 itemised written vendor quotes** for UC (96 car bays + ~304 2W places + 3 ramp counting points + gate board) — one Gujarat Hikvision/Prama partner, one Ahmedabad parking-system seller. Ask for: all-in per-slot price, AMC % per year, and an **open-data clause** (Modbus/API access to bay states) | Cost model: DIY beats a vendor only if the all-in quote is above ~₹3,400/slot at 10% AMC (or ~₹5,200/slot at 5% AMC). Without real quotes, "cheaper than vendor" can't be certified |
| [ ] | **Permission to record short labelled clips** (ramps + bays) for training/testing — separate approval, short retention, faces/plates blurred | Model fine-tuning and accuracy proof need real UC footage |

## C. Decisions / approvals (people, not files)

| ✓ | Item | Who decides |
|---|------|-------------|
| [x] | ~~Approval to read number plates~~ — **dropped 2026-11-27: no plates will be read** | Project lead |
| [ ] | Privacy notice / signage for camera analytics (frames processed in memory, nothing stored, no plates) — confirm wording with admin | University admin / IT |
| [ ] | Alignment with the colleague who wrote the UC proposal (sensors vs cameras; slot-level vs counts) | Team |
| [ ] | **Budget ceiling** and who funds hardware (dept? estate? project grant?) | Admin |
| [ ] | **Apply for Gujarat SSIP 2.0 prototype grant** (up to ~₹2.5 L per student prototype; closes **March 2027**; listed by AU VentureStudio) | Team / faculty mentor |
| [ ] | **OK to open-source the code?** Project lead is fine with it (2026-11-28); confirm the university doesn't claim IP that blocks a public repo (matters if we use AGPL models like Ultralytics YOLO) | Admin / faculty mentor |
| [ ] | Peak hours and current guard process (when does UC fill up? how many turn-backs a day?) | Guard / Security |
| [ ] | Is SAS parking coming back, and when? | Admin |

## D. Gaps noticed in the colleague's PDF

- [ ] Hardware cost table (Section 5) shows only two tiers and refers to "All of C" — the other tiers are missing.
- [ ] Section 6.1 says "Three steps" for earning accuracy but lists two.
- [ ] No B-2 drawing; zones for B-2 are only named (C0–C3, W1–W6).
