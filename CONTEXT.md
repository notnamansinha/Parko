# CONTEXT — Ahmedabad University Smart Parking

> **Read this file first, every session.** It is the crux of the project. If anything here becomes
> wrong, fix this file before doing anything else. Last updated: 2026-11-27.

---

## 1. What this is

- **Who:** Student team at **Ahmedabad University** (Navrangpura, Ahmedabad, Gujarat, India).
  Assigned to parking after finishing project **EKI**.
- **What:** A campus-wide, live parking system: anonymous per-vehicle tracking (type, floor/zone,
  bay, timestamps — **no number plates**), per-floor / per-zone occupancy, exact free-slot location,
  a **web app** for everyone, and **display boards at gates**.
- **Big picture:** Phase 1 is the **UC basement**, but **every design decision must work for all
  campus parking sites later** (indoor basements *and* scattered open-ground lots). Site-specific
  tweaks are fine; a UC-only architecture is not.

## 2. Campus parking sites (as told by the project lead, Nov 2026)

| # | Site | Type | Who parks | Vehicles | Status | Phase |
|---|------|------|-----------|----------|--------|-------|
| 1 | **UC — University Centre**, basement **B-1** and **B-2** | Indoor basement, 2 levels, existing CCTV → DVR | Students: **2-wheelers only**. Faculty/profs: **4-wheelers** | 2W + 4W | Active | **Phase 1 (start here)** |
| 2 | **GICT building** — two areas | Mostly **open ground, scattered** | One area has staff *and* students; staff 2W and 4W **spread out** | 2W + 4W (4W for profs) | Active | Later |
| 3 | **BK building (inside HL)** | TBD | TBD | TBD | Active | Later |
| 4 | **SAS** | TBD | Students (closed to them now) | TBD | **Closed for students** currently | Later |

- 4-wheeler parking is **for professors/faculty** — in UC (both floors) and GICT.
- Photos/videos of GICT and the other sites will be supplied later → tracked in `pending.md`.

### Site facts from research (2026-11-28; see `research_notes/.../campus_context.md`)

- All sites sit within ~500 m around University Road / Commerce Six Roads, Navrangpura 380009.
- **UC**: ~23.03846, 72.55214 · G+4 with basements B-1/B-2 · ~20,880 m², completed Mar 2022 ·
  basement "largely" student 2W · a sewage treatment plant is in the basement (possibly B-2).
- **GICT** (SEAS + Central Library): ~23.03734, 72.55212 · ~124 m from UC · satellite (Dec 2025)
  shows unpaved open ground west of UC/GICT and ~8–10 cars on bare ground along a tree line south
  of GICT; tree canopy hides 2W from above.
- **SAS**: ~23.03757, 72.55361 · ~180 m from UC · a gridded paved lot (~850 m², ~30–35 cars) south of it.
- **"HL"** = almost certainly the AES **H.L. College of Commerce campus** (~345 m from UC, across a
  public road). **"BK"** = most likely the **B.K. Majmudar Institute of Business Administration**
  building there — **unconfirmed, needs a pin from the project lead**.
- **People:** ~3,785–3,924 students (NIRF 2026 / AU quick facts), ~175–183 full-time faculty,
  non-teaching staff unknown → peak concurrent app users realistically in the **hundreds**;
  design stress case 20k.
- **Existing rules:** campus parking permit + helmet required for the parking area; no student car
  parking. No public info on RFID/ANPR/barriers/camera counts.
- **Identity:** ahduni.edu.in mail is on **Google Workspace**; the domain is also verified in a
  Microsoft Entra tenant → confirm the authoritative IdP with IT.
- **Climate:** May highs ~45 °C (record 48 °C); monsoon cloudbursts (Jul 2026: >11 in. in 12 h,
  Navrangpura ~6 in.); high dust (PM10 ~100 µg/m³) → outdoor hardware must survive heat, rain, dust.

## 3. Non-negotiable requirements (project lead's words, distilled)

1. **Track every vehicle — anonymously.** Cars **and** two-wheelers (even if "car" is said, it
   means both). Know **how many** of each type are on **which floor/zone**, and **when** each one
   entered/left and when each bay became occupied/free. **NO number plates are read** (decided
   2026-11-27, see Decision log) — no identity, only vehicle type, location and timestamps.
2. **Capacity per floor** is limited, separately for **4W** and **2W**.
3. **Exact free-slot location** in the web app, not just a count.
4. **Gate display board** outside the entrance showing live availability.
5. **Precision over everything:** a slot is shown free **only after the vehicle has definitely
   left** (confirmed, not guessed). **No approximation errors.**
6. **Lowest possible latency** from vehicle leaving → web app + gate board updating.
7. **Cheaper than vendors over the long run** (TCO, not just capex). Cost-effective, efficient.
8. **Scalable:** web app must handle the whole university (all students + faculty) at peak;
   architecture must scale to more sites.
9. **Every service choice must be justified** (Firebase vs Supabase vs self-hosted vs AWS etc.) —
   no default picks.
10. Hardware approach is **open**: YOLO on cameras, per-bay sensors, or hybrid — decide on
    evidence (accuracy, cost, scalability).

## 4. The colleague's proposal (PDF: "Live parking availability for the UC basement")

Source: `C:\Users\Naman Sinha\Downloads\Live parking availability for the UC basement.pdf`

- **Approach:** read **existing CCTV** in B-1/B-2 (RTSP/ONVIF from the DVR, read-only, campus LAN),
  **edge PC** at 1–2 fps, **YOLOX (Apache-2.0)** checks "is a vehicle in this bay polygon?".
- **Bay-first, not entry-counting** (ramp counts drift and give no location).
- **Zones (from architect floor plans):**
  - Car zones (slot-level possible): **C0–C3 on each level** (B1-C0, B1-C1, B1-C2, B1-C3, …).
  - Two-wheeler rows (**count only**, "bikes hide bikes"): **W1–W5 in B-1**, **W1–W6 in B-2**.
  - **Ramp counting lines** (green) at "to B2" and "to Ground" — for totals and drift checks.
  - Only the **B-1 floor plan** is in the PDF. **B-1, B-2, ground plans and a section are public on
    ArchDaily** (archdaily.com/1001655, design-stage drawings — confirm as-built on site).
  - **UC capacity measured from drawings (2026-11-28, 3 scale checks agree):**
    | Level | Car bays (C0/C1/C2/C3) | 2W places drawn (range) |
    |---|---|---|
    | B-1 | **49** (5/16/14/14) | **122** (99–144) — W1 16, W2 31, W3 15, W4 24, W5 36 |
    | B-2 | **47** (3/16/14/14) | **182** (146–211) — 6 groups incl. 34 under the ramp |
    | **UC** | **96** | **≈304** (245–355) |
  - **Ramps:** Ground↔B-1 at the NE corner (~8.4 m wide, exits east façade); B-1↔B-2 ~8.1 m wide,
    ~30 m long, ~1:8. Both **two-way, shared by cars and 2W**. B-2 has **one** entrance → its totals
    come from one counting line. Circulation: one-way clockwise loop round C1/C2; C3 aisles are dead ends.
  - **Heights:** clear ~3.35–3.5 m to soffit → cameras at ~2.8–3.0 m.
  - **G.10 "BMS / Security Centre / Hub Room" (68 m²)** on the ground floor next to the ramp mouth —
    likely DVR room and edge-box home (confirm).
  - Likely blind bays for existing CCTV: ≤ ~16 of 96 (C0 zones, C3 dead-end pockets, bays behind
    stair/chiller/STP cores). Sensing layout per level: ~12–13 car-bay views + ~8–10 2W count views
    + 3 ramp counters total (see `research_notes/Campus smart parking deep dive/floor_plan_analysis.md`).
  - CGDCR 2017 Reg 6.15 cross-check: drawn basements ≈ 172 ECS — consistent with the college norm.
  - ⚠️ The PDF's "what the camera sees" photo shows a **readable number plate** — redact before
    publishing anything (repo is going open-source).
- **Three honesty levels:** exact slots / section counts / "not monitored" (grey, never guessed).
- **Fail-safe rule:** when unsure → report **occupied, never free**.
- **Stack:** FastAPI (Python) · PostgreSQL 16 · React + TypeScript PWA · Server-Sent Events.
- **Hardware:** 8 GB desktop handles 10–20 streams at 1–2 fps; extra cameras ₹3k–8k each
  (₹12k–64k total if needed); LED panel ~₹8k or screen ~₹15k; ESP32 + HUB75 LED for gate board;
  HDMI capture stick ~₹1.5k fallback if RTSP refused.
- **Accuracy process:** coverage survey (bay graded seen/partly/not) → ground truth (person marks
  bays every 15 min incl. evening peak) → compare. (PDF says three steps, only two are listed.)
- **Permissions needed (from IT/Security):** camera inventory (count/make/model/DVR), read-only
  RTSP, IP-restricted credentials, one always-on PC.
- **Privacy stance:** no video stored, **no number plates read**, frames discarded in memory.

### ⚠️ Where the project lead's requirements go beyond the colleague's proposal

| Topic | Colleague's PDF | Project lead wants | Implication |
|-------|----------------|--------------------|-------------|
| Number plates | Explicitly **not read** | ~~Read every plate~~ → **Agreed: no plates** (2026-11-27) | Aligned with the PDF. Track type + location + time only. Keep the privacy pitch: no plates, no stored video |
| 2W precision | Count-only per row | Exact, precise | Likely needs anonymous ramp counting (by class + direction) + per-row counts; per-bike slot location may be infeasible → must be stated honestly |
| Corners cameras can't see | Shown grey "not monitored" | No approximation | Extra cameras or sensors for blind bays |
| Latency | 1–2 fps sampling | "Very least latency" | Define a latency budget (event → screen) and design to it |
| Scope | UC only | UC first, **all sites** later | Multi-site data model and deployment from day 1 |

## 4b. Research conclusions (2026-11-28 — full detail in `reports/Campus smart parking deep dive.md`)

> The first-round report (`reports/UC basement smart parking plan.md`) is **superseded** where these differ.

- **Recommended build ("Tier 1")**: existing CCTV + **~26 new across-aisle cameras** for car bays + per-bay
  ranging sensors only on **≤16 "grade-C" bays** cameras see poorly + **3 ramp counting cameras at 12 fps**
  (Ground line, B1↔B2 head, B1↔B2 foot) + numbered/painted 2W stalls with across-aisle cameras on wall strips.
  "Tier 2" = a ranging sensor on **all 96** car bays (true second witness) — needed to promise ≤1/1,000.
- **Precision contract**: deterministic guarantees (no stale FREE — 15 s lease; dead/stale camera → grey; board
  = app; guard can never force FREE) **+** statistically bounded false-free. Honest launch promise:
  **≤1/500 under Tier 1**, **≤1/1,000 needs Tier 2**. Proving 1/1,000 needs **2,995 audited frees with 0 errors**.
  Security's DVR replay only covers *existing* cameras → new cameras need an approved ≤30-day project recording
  or live audits. Acceptance (Gate B) realistically **Apr 2027 best case, else Aug–Sep 2027**.
- **Latency**: occupied p95 **≤6 s board / ≤7 s app**; free ≈ **11–15 s** at a 10 s confirmation window
  (≈6–10 s at 5 s); ramp floor totals ~1–2 s. The confirmation window, not compute, sets it.
- **Edge**: Phase 1 = borrowed 8 GB PC (keyframe-only decode + Intel iGPU), gated by a day-one benchmark.
  Full build-out (55–67 cameras, ~88–100 inferences/s) = two Jetson Orin Nano Super or one Orin NX, in room G.10.
  Don't buy N100-class boxes for ramp sites.
- **Backend**: site-local MQTT broker drives the gate board (works offline) → FastAPI + PostgreSQL 16 +
  Centrifugo on a ~₹1.3k/month Mumbai VPS or campus VM via Cloudflare Tunnel; public app needs no login;
  guards/admins via Google (ahduni.edu.in). **Runner-up: Firestore (Mumbai)** — pick it if IT gives no VM and no
  staff member owns a server. Cost gap is small either way; **ownership decides**.
- **Gate board**: 6×3 outdoor RGB P10 (1.92×0.48 m), ESP32-S3 open firmware, Ethernet + local MQTT, shows
  "--"/"ASK GUARD" when stale; ≈₹46–73k installed. One indoor sign per level entrance. No per-bay LEDs in Phase 1.
- **Web app**: show exact confirmed-free bays but **recommend by level/zone, never a single bay**; warn
  "may be taken" at ≥90% full; colour-blind-safe states; app greys after 30 s; it's a before-you-drive tool
  (driving rules + likely no basement signal) — boards guide drivers on site.
- **Cost (honest)**: at UC, Tier 1 DIY ≈ **₹8.6–9.7 L (5-yr)** vs vendor-mid **₹8.61 L** → **parity to ~12% dearer**.
  DIY wins on cash only if vendors quote above **≈₹4,300–4,900/slot** (10% AMC). DIY's real advantages:
  2W per-stall scope, privacy, open data, campus scale (0–9% cheaper). **Need ≥2 written quotes.**
- **Multi-site**: open ground (GICT, BK/HL) = count by vehicle type at every vehicle opening + daily reset
  (~87–122 h/yr labour per site); bay-level only after bays are painted. SAS lot = one elevated camera could do
  near-bay-level. ~6–9 outdoor counting points total; one reusable lane-counter module.
- **Security & governance**: camera VLAN isolation; MQTT auth/TLS/ACLs; read-only board credentials; patch
  Hikvision CVE-2021-36260 class flaws; CERT-In 6-hour incident reporting; don't publish blind-spot maps in the
  open-source repo; parking data must never be used for attendance; per-bay history kept 90 days.

## 5. Open decisions (to be settled by the research + project lead)

- [ ] Detection: existing CCTV + YOLO vs dedicated cameras vs per-bay sensors vs hybrid
- [x] ~~Vehicle identity (ANPR / RFID)~~ → **No plates, no identity** (2026-11-27)
- [ ] Ramp/entry counting method (anonymous, by vehicle type and direction) for per-floor totals
- [ ] Edge compute hardware
- [ ] Backend / realtime / hosting (Firebase, Supabase, AWS, Cloudflare, campus self-host, …)
- [ ] Gate display hardware (HUB75 LED vs screen) and its offline behaviour
- [ ] Privacy notice for camera analytics (frames processed in memory, nothing stored, no plates)
- [ ] Auth (university SSO?) and roles (public counts vs guard/admin override screen)

## 6. Decision log

| Date | Decision | Why / note |
|------|----------|------------|
| 2026-11-27 | **No number plates will be read.** Vehicles are tracked anonymously (type, floor/zone, bay, timestamps). | Project lead's call; matches the colleague's privacy-first proposal and avoids DPDP Act consent/retention burden for plate data. |
| 2026-11-28 | **Open-sourcing the project is fine.** AGPL/GPL components (Ultralytics YOLOv8/11/26, BoxMOT trackers, YOLOv9 GPL) are therefore allowed, not just Apache/MIT (YOLOX, RT-DETR, D-FINE, RF-DETR, Supervision, ByteTrack). | Project lead's call. AGPL means the full app source (and, per Ultralytics, fine-tuned weights) must be published. Confirm the university is OK with code it may own being public. Pick models on accuracy, not licence. |

## 7. File map

| Path | What |
|------|------|
| `CONTEXT.md` | This file — the crux. Always read first. |
| `pending.md` | Things the project lead will supply later (photos, videos, B-2 plan, camera inventory…) |
| `reports/Campus smart parking deep dive.md` | **Current** planning report (rigorous pass: audits → 8 deep dives → 4 critics → patches → cite-check) |
| `reports/UC basement smart parking plan.md` | First-round report — superseded where the deep dive differs |
| `research_notes/` | Raw research notes behind each report |
