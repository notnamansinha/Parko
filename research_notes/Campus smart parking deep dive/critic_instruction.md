# Instruction critic: "Campus smart parking deep dive" report

Date: 2026-11-28. Role: instruction critic. This pass does not edit the report.

Inputs read in full:
- `query.md`
- `audit_coverage.md`
- `CONTEXT.md`
- `pending.md` (plate check only)
- `reports/Campus smart parking deep dive.md` (702 lines, ≈24,870 words)

Notes consulted to check Appendix B and to source exact fix text:
- `depth_precision_acceptance.md` (fault suite F1–F15)
- `depth_streams_edge_latency.md` (scenarios S1b, S4)
- `depth_two_wheeler_exactness.md`
- `depth_car_bay_sensing.md`
- `depth_gate_board.md`
- `community_sweep.md` (prior art)
- `site_survey_satellite.md`
- `depth_backend_fleet.md`

**Verdict in one paragraph.** The no-plates decision is applied cleanly. No plate-reading wording remains in the report or in `pending.md`, and every plate mention is a ban, a redaction or a "must be disabled". The open-source decision is applied cleanly too: there is no AGPL-avoidance language, YOLOX is retired "because open-sourcing removes the licence reason", and "keep private" stays as a legitimate option.

The asks for YOLO vs sensors vs something else vs both, cheaper than vendor over 10 years, scalability, Reddit and vendor prices are visibly honoured. Five things are not:
- The precision promise does not cohere with the recommended Tier 1 hardware and the DVR-replay audit route (critical).
- The lead's "GitHub / if someone has made a project" ask has no body content.
- "Deep research about the university" is still thin.
- "Which car" is answered only in Appendix B.
- Appendix B claims at least four answers that are not in the body.

The report has no table of contents for ≈25k words.

---

## Findings

### I1 — critical — The precision promise, Tier 1 and DVR replay do not fit together

**Location**
- Lead paragraph: "a replay of Security's own DVR footage can supply in 2–4 weeks"
- "The contract the lead signs…": "free declarations at 95% confidence on two-witness bays"
- Also "Faculty car bays need about 26 across-aisle cameras…" (Build Tier 1) and Phase 2 Gate B

**Problem**

The recommended Tier 1 fits sensors only on the ≤16 bays that cameras cannot see or only partly see. The rest of the report contradicts itself about what those bays are:
- The lead paragraph says "no camera can see" them.
- D3 says "Two modalities on the 16 hardest bays".
- The zone table makes partly-seen bays grey.

Either way, almost no bays are two-witness at launch. That makes the headline "≤1/1,000 on two-witness bays" nearly empty under the recommendation.

The DVR route has a second problem. Replay of Security's archive can only test cameras the DVR records. The report itself says the recorder "cannot absorb the new cameras" and that sensors are new, so no archive exists for either. The archive's "~150 departures/day" also assumes all 96 bays are visible, but existing CCTV "resolves only 3–5 bays per side".

The consequences:
- Gate B (≥2,995 audits for the two-witness class in "Months 3–5") is unreachable. Sixteen bays × 1.5 departures/day gives ~24 frees a day, so ≈6 months live.
- The "2–4 weeks" claim is false for production hardware.

This is the lead's core "can't approx errors" ask.

**Fix (text)**

Insert after "…are reported but not gated in Phase 1.":

> **What Tier 1 can promise at launch.** Under Tier 1, about 80 bays are camera-only and the ≤16 sensor-fitted bays are only partly seen, so few or no bays are two-witness. The launch promise is effectively ≤1/500 (≈1.8 wrong "free" a week); ≤1/1,000 needs Tier 2. DVR replay tests only cameras the DVR records, which means the Phase 1 existing-CCTV pipeline. It cannot test the 26 new across-aisle cameras (the recorder cannot take them) or the sensors (no archive). Gate B for the new cameras therefore needs either an approved, time-limited NVR recording of them, or a live audit at ~120 camera-only frees a day (≈2.5 weeks for 1,497). A 16-bay two-witness class yields ~24 frees a day, so ≈6 months to reach 2,995.

In the lead paragraph, replace "a replay of Security's own DVR footage can supply in 2–4 weeks" with "DVR replay can supply in 2–4 weeks for cameras Security already records". Also align "≤16 bays no camera can see" with D3.

### I2 — major — The audit crop interface contradicts "no crops persisted"

**Location**
- Privacy section: "no frames or crops persisted, tracker IDs ending with each crossing"
- Precision section: "Auditing is fast with a crop interface (bay crop at declaration time"

**Problem**

The audit method needs bay crops taken at the moment of declaration and again 30 s later. Any live audit of new cameras (see I1) needs those crops kept somewhere. The privacy guarantee says nothing is persisted, and the signage text promises "no video is stored by this system".

**Fix (text)**

Replace "no frames or crops persisted" with:

> no frames persisted, except bay-polygon audit crops (at declaration and +30 s), kept ≤7 days in an access-logged store solely for false-free audits and then deleted, with plates and faces outside the crop or blurred

Then add to the signage sentence: "short bay-only image crops are kept for up to 7 days to check accuracy, then deleted".

If the lead rejects this, the alternative is a live observer audit in the basement with no storage. That route is ~3× slower.

### I3 — major — The occupied-latency target is tighter than the report's own budget

**Location**
- Contract: "occupied p95 ≤ 5 s — final numbers set after the day-one"
- Latency footnote: "occupied ≈3.1 s p50 / ≤5.7 s p95 on the board"
- "What changed" row: "occupied ≈3 s p50 / ≤6 s p95"

**Problem**

The lead would sign a p95 that the design's own staged budget misses. The budget gives ≤5.7 s on the board and ≤6.6 s in the app. The same quantity appears three ways: ≤5 s, ≤5.7/6.6 s and ≤6 s.

**Fix (text)**

Replace "occupied p95 ≤ 5 s" with "occupied p95 ≤ 6 s on the board and ≤ 7 s in the app (staged budget: ≤5.7 s and ≤6.6 s)". In "What changed", change "≤6 s p95" to "≤5.7 s p95 (board), ≤6.6 s (app)".

### I4 — major — The break-even vendor price comes from the unreconciled cost model

**Location**
- Decision 5: "DIY wins outright if the vendor quotes above ≈₹3,400/slot at 10% AMC"
- "Break-even, sensitivity…": "beats the vendor only if the vendor's written all-in quote exceeds"
- Five- and ten-year table, D2b row (₹7.26 L / ₹10.48 L)

**Problem**

The reconciliation section lifts D2b to ₹7.7–8.7 L over 5 years and ₹11.0–12.7 L over 10. It adds the Jetson, the installed gate board and the Mumbai VPS, and states "+₹630/slot per extra ₹1 L". Even so, the headline threshold, the decision table and the 5/10-year table still use the unreconciled ₹7.26 L. The thresholds that "certify cheaper than vendor" are therefore about ₹280–910 per slot too low.

**Fix (text)**

Decision 5 recommendation:

> DIY phased, but only after two written vendor quotes. DIY wins outright if the vendor quotes above ≈₹3,700–4,300/slot at 10% AMC once the Jetson, installed gate board and Mumbai VPS are priced in (≈₹3,400 in the unreconciled model).

Add to the break-even paragraph: "After the reconciliation below, these thresholds rise by about ₹280–910/slot."

Add a footnote to the D2b row: "Reconciled mid: ₹7.7–8.7 L (5-yr), ₹11.0–12.7 L (10-yr)."

### I5 — major — Appendix B claims answers the body does not contain, and gives no locations

**Location**

Appendix B rows:
- "fault suite (straddle → both bays occupied), acceptance gates as the third step"
- "board ~70 W average"
- "GitHub prior art (Frigate, Parkit, campus repos); REVA, Iowa State, IIIT Bhopal"
- "lost by design: per-vehicle journeys, find-my-vehicle, permit enforcement"

**Problem**

A search of the body finds none of these: straddle → both occupied, 70 W, Parkit, IIIT Bhopal, find-my-vehicle. They appear only in the notes or only in Appendix B. That means items 18/19/P11, 26, 37/38 and 12 are mapped but not answered in the report itself.

The column is also called "Answer in brief" but names no section. A coverage map that says *what* without saying *where* cannot be checked by the reader.

**Fix (text + STRUCTURAL)**

(a) Add a "Section" column giving the exact heading for each row.

(b) Straddling. Insert in "Confirmation windows only remove transient errors" after "…its only large latency knob.":

> A car straddling two bays, or a two-wheeler in a car bay, marks every bay its footprint touches OCCUPIED (staged fault test F14). A scooter across two painted stalls marks both stalls occupied, an error in the safe direction.

(c) Board power. In the board BOM footnote:

> The board averages about 70 W (≈613 kWh/yr, ≈₹5.5k/yr at an assumed ₹9/kWh).

(d) Prior art: see I7. "Which car": see I6.

### I6 — major — "Which car" is answered only in the appendix

**Location**
- "One PWA, four roles, and analytics without people": "Analytics — occupancy, peaks, time-to-full, dwell and turnover"

**Problem**

The lead's own words were "which car, at what time". After the no-plates decision, the lead needs to see plainly in the body what the system can and cannot answer. Today this exists only as an Appendix B fragment and a privacy aside about "journey link".

**Fix (text)**

Insert before "Analytics — occupancy…":

> **What "which car" becomes without plates.** The system records events for bays and ramp lines (vehicle class, direction, bay, time), not vehicles. It answers how many cars and two-wheelers are on each floor, which bays and stalls are taken, and when each bay was occupied and freed. It cannot answer:
> - which vehicle is where;
> - how long a given vehicle stayed;
> - where someone parked (find-my-vehicle);
> - whether a vehicle holds a permit;
> - per-vehicle overstay.
>
> A per-bay "occupied >12 h" alert is the only overstay signal.

### I7 — major — The GitHub and "someone has made a project" ask has no body content

**Location**
- Channel table: "| GitHub | Strong: repos, issues and discussions via the API"

**Problem**

The lead explicitly asked for "GITHUB, OTHER AREAS IF SOMEONE HAS MADE A PROJECT". The body cites GitHub only for tools (Frigate, go2rtc, the HUB75 library). It never says what parking projects exist, what can be reused, or that no Indian campus has published a live system. `community_sweep.md` Q4 has all of this and none of it reached the report, including the two-wheeler training datasets.

**Fix (text)**

Insert as a new H3 at the end of "Detection per zone type…", or as an H2 before "The colleague's proposal":

> **Who has built this before.** No Indian university has published a running camera-occupancy system with a public board. The nearest are REVA University's entry/exit counter (96.8–100% on test video, no deployment) and an IIIT Bhopal IoT demo video with no accuracy figure. Every parking repo found on GitHub is a demo:
> - **Parkit** (fikriaf/UPJ-Parking-Detection, MIT) is the only one that models two-wheeler rows (row calibration, FastAPI, no field metrics).
> - **shenyicong/Campus-Vehicle-Statistics-System** (MIT, YOLO11n, virtual-line counting, a real-video regression set) is the best line-counting reference.
> - Indian student repos (anil2k, ankit1khare, prajesdas; 20–93★) have no field data.
>
> Roboflow Universe holds two-wheeler parking sets of up to ~11.7k images with Parked/Moving classes (licences unverified). They are useful for pre-training, never a substitute for UC frames. YouTube builds are demos, several with paywalled code.

### I8 — major — "Deep research about the university" is still thin, and the desk routes were not tried

**Location**
- "A 3,800-student university…": "Several institutional facts could not be found: the academic calendar"

**Problem**

The lead asked for this in capitals. The section has three paragraphs. The audit (gap 11) listed desk-closable routes, and the channel log admits two of them were skipped: "Wayback snapshots of AU pages were not attempted" and "AU's own tenders page not used". Still unknown:
- calendar
- governance and approvers
- CCTV vendor
- IT hosting and IPR policy
- visitor and event parking

The phased plan cannot be tied to term dates.

**Fix (STRUCTURAL, then text)**

Run the desk pass if time allows. At minimum, insert this table after the paragraph:

| Unknown | Why it matters | Desk route not yet tried | Owner if desk fails |
|---|---|---|---|
| Academic calendar 2026-27 | Gate B must run in term | AU site via Wayback | Registrar |
| Who approves Estate/IT/Security spend | Phase 0 permissions | Annual report 2024-25, NAAC SSR via Wayback | Faculty sponsor |
| CCTV vendor, recorder model | Edge box, decode | AU tenders page; job postings | IT/Security |
| Hosting and IPR policy | Backend rule; open-sourcing | AU IPR policy page | IT; Registrar |
| Event and visitor parking | UC function-room peaks | UC events listings | Campus Operations |

### I9 — major — "Every service option" is not exhaustive, and the PWA hosting layer is missing

**Location**
- "Every other service choice, justified": "Domain | `parking.ahduni.edu.in` via faculty sponsor"

**Problem**

The lead said "EVERY OPTION OF CHOOSING WHICH SERVICE FIREBASE OR WHATEVER". The deep dive added PocketBase, Appwrite, Convex and Durable Objects, but several options were never compared and the gap is not disclosed:
- Azure. AU has an Entra tenant, so Static Web Apps and Web PubSub are obvious candidates.
- AWS IoT Core / API Gateway WebSocket / AppSync, the natural IoT path.
- Google Cloud Run.
- Fly.io.
- Vercel, Netlify or Cloudflare Pages for the PWA.
- Hasura.

`depth_backend_fleet.md` has no section on any of them. The service table also never says where the static PWA is hosted.

**Fix (text)**

Add two rows to the service table:

> | PWA static hosting | Cloudflare Pages in the same account as the proxy, or the core's web server | Firebase Hosting (if Firestore is chosen); Vercel/Netlify | Not costed this round; keep it in the chosen backend's account so handover is one login |
>
> | Not evaluated this round | Azure (Static Web Apps, Web PubSub; AU already has an Entra tenant), AWS IoT Core / API Gateway WebSocket / AppSync, Google Cloud Run, Fly.io, Hasura | — | Disclosed so the lead knows they were not compared; check Azure first if IT offers Azure credits |

### I10 — major — GICT staff "spread out" parking has no row in the multi-site plan, and the area names conflict

**Location**
- Multi-site table: "| **GICT west ground** | 1–2 (University Road gate + internal tracks)"
- On-site table: "Pins and peak photos for GICT area 1 and 2 (south patch and roadside rows"

**Problem**

The lead wrote "for staff its 2 wheeler and 4 wheeler spread out". The Sites section matches that to vehicles strung along M G Science Institute Road. However:
- The multi-site table covers only the south patch and the west ground.
- The on-site list calls GICT area 2 "roadside rows".

So it is unclear what GICT's second area is. "Count the openings" also does not work for a through road. Separately:
- BK/HL's uplink is "uncosted".
- "≈₹2.0 L per site" is a UC-derived average with no per-site bill of materials.

**Fix (text)**

Add a row:

> | **GICT roadside rows** (staff 2W/4W along M G Science Institute Road, under canopy) | None usable: a through road has no lot mouth | "Not monitored" until photos; then low side-view cameras covering 6–10 vehicles each along the kerb | "Not monitored" or band with timestamp | Power from GICT; canopy; who controls the road | After photos and pins |

Then:
- Rename the on-site item to "south patch, west ground or roadside rows".
- Add: "₹2.0 L per site is an average; each site needs its own bill of materials, including the BK/HL radio link, before Phase 4."

### I11 — major — CONTEXT.md is stale and contradicts the report (item 42)

**Location**

CONTEXT.md:
- §1: "anonymous per-vehicle tracking (type, floor/zone, bay, timestamps"
- §3.1: "when each one entered/left"
- §4 row: "per-bike slot location may be infeasible"

Header: "Last updated: 2026-11-27".

**Problem**

This is the "never forget the crux" file. Its wording ("per-vehicle tracking", "when each one entered/left") implies linking each vehicle's entry to its exit. The report says that link is given up by design. The file also:
- keeps the superseded two-wheeler conclusion;
- carries SAS at "~850 m², ~30–35 cars" where the report has 900–1,000 m² and 30–38 cars;
- carries GICT at "~8–10 cars" where the report has 6–8;
- has a stale date;
- shows no recommendations in §5.

Appendix B calls item 42 answered, noting only that the date is stale.

**Fix (text)**

- §1: replace with "anonymous event tracking (vehicle class, floor/zone, bay, ramp crossings with timestamps — no number plates, no per-vehicle journeys)".
- §3.1: replace "when each one entered/left" with "when vehicles of each class crossed each ramp line".
- §4 implication: replace with "Ramp totals + painted stalls with per-stall cameras on ~270 places, gated by a 12-stall pilot".
- Update the date and the SAS and GICT figures.
- Add the report's recommendations under §5.

### I12 — major — STRUCTURAL: a ≈25k-word report with no table of contents or cross-links

**Location**
- Top of the report: "# Prove each free bay before showing it". No contents list follows.
- "Each is expanded in the decision checklist near the end."

**Problem**

The lead wants to "go through what options seem best", but:
- 23 H2/H3 sections, two appendices and two decision tables have no TOC and no anchor links.
- The executive summary is not labelled.
- "Near the end" is the only cross-reference.

**Fix (STRUCTURAL)**

- Add a linked TOC after the evidence-tags paragraph.
- Label the first two blocks "Executive summary" and "Recommended architecture and the seven decisions".
- Turn every in-text pointer ("decision checklist", "Appendix A/B", "precision contract", "Reconciling…") into an anchor link.
- Add "→ checklist row N" links in the top decision table.

### I13 — minor — Camera counts and edge sizing disagree

**Location**
- D2b: "Floor-plan layout: 25 across-aisle car-bay cameras + 3 ramp cameras"
- Edge: "≈40–46 dedicated views plus three ramp cameras is inference-bound at ≈82"
- Colleague table: "≈26–28, not a handful"

**Problem**

The car-bay camera count is given as 25 in D2b and 26 everywhere else.

The edge sizing uses 8–10 two-wheeler *count* views per level. The recommended two-wheeler hybrid uses 26 wall-strip cameras plus up to 12 contingency cameras. The full recommended build-out is therefore 26 + 26–38 + 3 = 55–67 cameras, not 43–49, and the inference load is ≈88–100/s, not 82. The conclusion (two Orin Nano Super boxes) still holds at about 53% load each.

**Fix (text)**

Replace with "≈52–64 dedicated views (26 car-bay + 26–38 two-wheeler stall cameras) plus three ramp cameras is inference-bound at ≈88–100 inferences/s". Change the colleague row to "≈29 for cars and ramps; ≈55–67 with per-stall two-wheelers". Use 26 in D2b, or footnote why it is 25.

### I14 — minor — The car-bay option table keeps superseded latency estimates

**Location**
- Car-bay options table, (b): "6–15 s, ≈3–5 s when sensor-armed"
- Rows (a) and (e2): "6–15 s"

**Problem**

The latency section replaces the first draft's 6–15 s estimate with ≈11–13 s at N = 10 s (≈6–8 s at N = 5 s) and 4–6 s when sensor-armed. Decision 8 uses the new numbers, so the same quantity appears two ways.

**Fix (text)**

In (a), (b) and (e2), replace "6–15 s" with "≈11–13 s at N = 10 s (≈6–8 s at N = 5 s)". Replace "≈3–5 s when sensor-armed" with "≈4–6 s when sensor-armed".

### I15 — minor — Display and freshness rules are stated differently in two places

**Location**
- Topology: "the board keeps showing live local state while the app greys after 30 s"
- UX: "Live ≤15 s, Delayed 15–60 s, Not live >60 s"
- Zone table: "Two-wheeler rows, unpainted or unproven"

**Problem**

The app's grey threshold is 30 s in one place and >60 s in another. Unpainted two-wheeler rows "never show a number, only 'space likely / unlikely'", yet the zone table gives unpainted rows "'at least N' or a band".

**Fix (text)**

Topology: "while the app shows 'Delayed' after 15 s and greys after 60 s".

Zone table: split the row into "Painted, unproven: 'at least N' or a band" and "Unpainted: 'space likely / unlikely' only, never a number".

### I16 — minor — Scenarios S1b and S4 drive the edge decision rule but are not defined

**Location**
- "The first hour on site…": "scenarios S1, S1b, S2 or S5 mean the borrowed PC"

**Problem**

The decode table lists S1, S2, S3, S5 and S6 only. The rule cannot be applied without S1b and S4.

**Fix (text)**

Add two rows to the decode table, taken from the edge note:

> | S1b Same as S1, GOP 2 s | 61 | 18% ✓ | ✓ | ✓ |
>
> | S4 Hikvision main 4 MP@15, full decode | 570 | ✗ | 45% ✓ | 35% ✓ |

### I17 — minor — Fault suite F1–F15 is a gate criterion but is never listed

**Location**
- Phase 1: "fault suite F1–F15 with zero FREE shown"
- "a 15-row fault-injection suite whose pass criterion is always the same"

**Fix (text)**

Add one sentence or an appendix line:

> F1 frozen frame · F2 black video · F3 camera moved · F4 dirty/defocused lens · F5 decode error/RTSP drop · F6 clock skew · F7 edge–core partition · F8 duplicate/out-of-order events · F9 edge crash · F10 core crash · F11 board offline · F12 model regression · F13 DVR settings changed · F14 2W in car bay / straddling car · F15 wrong guard override.

### I18 — minor — The two decision tables do not cross-map, and the ownership row has no costs

**Location**
- "Each is expanded in the decision checklist near the end."
- Checklist row 17: "Student club · named Estate/IT owner ≤0.2 FTE · paid integrator"

**Problem**

The top decisions map to checklist rows 1, 2, 4, 9, 18, (none) and 17. Board placement (top decision 6) and SSIP have no checklist row.

Ownership is what the report calls decisive, yet its checklist row is the only one without money attached, although the report already has the figures.

**Fix (text)**

- Add a "Checklist row" column to the top table.
- Add a checklist row 19, "Board placement", with options and costs as in top decision 6.
- Replace row 17's options with:

> Student club (₹0 cash; if service lapses, risk-adjusted D2b-R ₹12.1 L/5 yr) · named owner ≤0.2 FTE (≤₹63k/yr keeps DIY cheaper) · paid integrator (0.25 FTE + 8%/yr CAMC: ₹12.1 L / ₹18.9 L)

### I19 — minor — The vendor witness-2 price threshold differs between places

**Location**
- Text: "if a vendor quotes ≤₹3,000/slot all-in with open Modbus/API data"
- Checklist row 18: ≤₹3,000/slot
- Table (d1): "if quoted ≤₹3–3.5k/slot with open data"
- Checklist row 3: ≤₹3–3.5k

**Fix (text)**

Use "≤₹3,000/slot all-in, open data, AMC ≤₹30/bay/month" in all four places.

### I20 — minor — The same cost inputs are priced differently

**Location**
- "the mid case assumes a campus VM at ₹600/month" vs the backend table's "~₹263 power (₹0 cash if IT absorbs)"
- "power at ₹4.60/kWh" vs the board's "~₹5.5k/yr electricity" (the note assumes ₹9/kWh)
- Decision 4: "~₹10k/yr either way"

**Problem**

The campus VM is ₹600 or ₹263 a month depending on the section, and the electricity tariff is ₹4.60 or ₹9/kWh. "~₹10k/yr either way" reads as each option costing ₹10k a year. In fact they differ by ₹7–12k a year, and self-hosting is ₹15.9k a year.

**Fix (text)**

- Footnote the TCO model: "campus VM ₹600/month includes a share of IT staff time; power alone ≈₹263".
- Price the board at ₹4.60/kWh (≈₹2.8k/yr), or state why ₹9/kWh applies.
- Decision 4: "₹7–12k/yr apart (self-host ≈₹15.9k/yr; Firestore ≈₹5–7k/yr at pilot load)".

### I21 — minor — Number slips: item count, imagery dates and working week

**Location**
- "The 46 requirements in the lead's messages and 15 in the colleague's PDF"
- "## Appendix B: where each of the 65 atomic items is answered"
- "of which only three are weekdays after UC opened"
- "(the 2024-05-17 imagery date likely fell in the summer break"
- "0.9 wrong "free" displays per six-day week" vs "roughly 22 weekdays × ~150 departures"

**Problem**
- 46 + 15 = 61, not 65. The audit's 65 is itself an arithmetic slip.
- 2024-05-17 was a Friday after UC opened, so "only three weekdays" is wrong as worded, and that date is never introduced in the Sites section.
- A six-day week is used in one place and 22 weekdays in 30 days (a five-day week) in another.

**Fix (text)**
- Change "65" to "61".
- Change "only three are weekdays after UC opened" to "only three are term-time weekdays after UC opened (2024-05-17, a Friday, likely fell in the summer break)".
- Use one working-week assumption throughout, or state "22–26 working days".

### I22 — minor — Pipeline jargon "locus" and "loci" is unexplained

**Location**
- "*Metric set from the precision locus [derived].*"
- Also "car-bay locus", "Edge locus", "TCO locus", "board locus" and others, about 15 uses.

**Fix (text)**

Replace "X locus" with "X analysis" throughout. Alternatively, define it once in the methods paragraph: "a *locus* is one focused deep-dive note; see research_notes/".

### I23 — minor — STRUCTURAL: move or shorten sections that slow the reader

**Location**
- "## What changed since the first draft" (25 rows, before any substance)
- "## Appendix A: every audited contradiction and weak claim, resolved" (51 rows)
- The car-bay paragraph starting "The "lowest-risk" reputation of overhead ultrasonic" (≈600 words)
- The precision statistics (rule-of-three table, β table, Wald test)

**Fix (STRUCTURAL)**

- Move "What changed" to an appendix and leave a two-line pointer.
- Keep the precision contract and zone table in the body, and move the statistical derivations to an "Acceptance statistics" appendix.
- Split the 600-word sensor paragraph into "Why ultrasonic is unproven", "ToF traps" and "Wiring", with a bullet each.
- Collapse Appendix A into a link to `audit_evidence.md` and keep only the rows that changed a decision.

### I24 — minor — The title does not name the subject, and the lead paragraph is one 330-word block

**Location**
- "# Prove each free bay before showing it"
- The first paragraph, "Ahmedabad University should build its live parking system as a"

**Fix (text + STRUCTURAL)**

Change the H1 to "Ahmedabad University live parking: planning options (UC first, all four sites)". Keep "Prove each free bay before showing it" as the subtitle.

Split the lead paragraph into six bullets:
1. Capacity
2. Sensing
3. Precision promise (with the I1 correction)
4. Latency
5. Cost vs vendor
6. Backend owner and other sites

### I25 — minor — There is no risk register (audit E15)

**Location**
- "## Decision checklist: options with cost, precision and effort"

**Fix (text)**

Insert after the checklist:

| Risk | Trigger | Effect | Mitigation |
|---|---|---|---|
| No named owner | Students graduate | DIY ₹3.5–6.3 L dearer than vendor | Owner from Phase 0; ≥2 staff admins |
| Replay or recording refused | Security/legal says no | Gate B takes months | Live audit; accept ≤1/500 at launch |
| Estate refuses paint | Phase 0 | No per-stall 2W | Segment counts + ramp totals |
| Main-stream pull breaks Hik-Connect | Day-one test | Existing CCTV unusable | Sub-stream or new cameras only |
| Vendor quote below break-even | Written quotes | DIY not cheaper on cash | Buy vendor witness 2; keep DIY software |
| Board unreadable in May sun | Sun test | Gate board fails | Hood, angle, larger digits |

---

## Inconsistent numbers (summary)

| Quantity | Value A (where) | Value B (where) |
|---|---|---|
| Occupied p95 | ≤5 s (contract) | ≤5.7 s board / ≤6.6 s app (budget); ≤6 s ("What changed") |
| Free latency, camera-only | 6–15 s (car-bay table) | ≈11–13 s at N = 10 s (latency section, Decision 8) |
| Sensor-armed free | ≈3–5 s (car-bay table (b)) | ≈4–6 s (lead, latency section, (e1)) |
| App grey threshold | 30 s (topology) | >60 s "Not live" (UX) |
| Car-bay cameras | 25 (D2b) | 26 (everywhere else) |
| Full build-out views | ≈40–46 + 3 ramp, ≈82 inf/s (edge) | 26 car + 26–38 2W + 3 ramp ≈ 55–67 (two-wheeler hybrid) |
| Break-even vendor price | ≈₹3,400/slot (Decision 5, break-even) | ≈₹3,700–4,300 implied by the reconciliation |
| Vendor witness-2 cap | ≤₹3,000/slot (text, checklist 18) | ≤₹3–3.5k (table (d1), checklist 3) |
| Campus VM cost | ₹600/month (TCO) | ~₹263/month (backend table) |
| Electricity tariff | ₹4.60/kWh (TCO) | ₹9/kWh implied by the board's ₹5.5k/yr |
| Atomic items | 65 (Appendix B title) | 46 + 15 = 61 (methods) |
| Weekday imagery | "only three weekdays" (Sites) | 2024-05-17 Friday cited (phased plan) |
| Working week | six-day (0.9 per week) | 22 weekdays per 30 days (replay) |
| The ≤16 sensor bays | "no camera can see" (lead) | "Two modalities on the 16 hardest bays" (D3) |
| SAS lot (CONTEXT vs report) | ~850 m², 30–35 cars | 900–1,000 m², 30–38 cars |
| GICT south cars (CONTEXT vs report) | ~8–10 | ~6–8 (2025-12-17) |

Consistent across the report: 96 / ≈304 capacity (B-1 49/122, B-2 47/182, range 245–355), audit sizes 2,995 / 1,497 / 299, Tier 1 ₹1.5–3.1 L, Tier 2 ₹3.7–8.1 L, vendor V1 mid ₹8.61 L, D2b mid ₹7.26 L, gate board ₹46–73k, cable ~1,380 m, three ramp lines, DVR retention 30 days.
