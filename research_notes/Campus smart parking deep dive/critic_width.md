# Width critic: corners a real campus deployment would hit

Report under review: `reports/Campus smart parking deep dive.md` (703 lines). Read against `query.md` (no number plates; open source is fine), `CONTEXT.md`, `pending.md` and the deep-dive and first-round notes. This critique does not edit the report.

**Method.** I checked each candidate corner in the brief against the full report text (grep plus reading every section) and against the notes. A finding is kept only if the topic is missing, contradicts itself, or is a one-line "to collect" item whose design consequences the report never draws. I used 10 of the 10 allowed web calls: 3 searches and 7 fetches, 2 of which failed.

**Sources I read myself** (the only external sources cited in the proposed inserts):
- [CERT-In directions of 28 Apr 2022](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf) [official]. I read pp. 1–6 of the PDF: directions (i), (ii) and (iv), and Annexure I.
- [MoUD Harmonised Guidelines 2016, §10.1 "Car Parks"](https://tcp.goa.gov.in/wp-content/uploads/2022/07/Harmonised-guidelinesd.pdf) [official]. This is the 2016 edition; the 2021 revision supersedes it and was not reached.
- [NVD API record for CVE-2021-36260](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-36260) [official].

**Failed or not reached:**
- The AU student handbook returned HTTP 403.
- The DEPwD copy of the 2021 Harmonised Guidelines refused the connection.
- The AU 2026-27 academic calendar was not found. A job site lists fall commencement as about 27 Jul 2026 [snippet, approximate].

**Corners checked and found adequately covered (no finding):**
- **Re-parking and slow manoeuvring.** Covered by stratum S7 "fast re-parks inside the window" and the trial's "slow reverse-out" case.
- **Motorcycles in car bays.** Covered by S6, F14 and the guard's "Blocked" state.
- **Handover and documentation.** Covered by the "Continuous: handover" row, the runbook and the semester drill.
- **Monitoring.** Covered by Prometheus/Grafana, Uptime Kuma, and on-call in exam weeks.
- **Reservations and prediction.** Reservations are rejected with reasons; there is a "pattern" strip, and "no bay is ever coloured free on a prediction".
- **Basic power-cut behaviour.** Covered by the UPS, NUT shutdown, the MQTT Last Will, and the rule that restarted edges start every bay UNKNOWN.

---

## Findings

### W1 — critical — No security design; a forged MQTT message breaks the deterministic guarantee

- **Where:** new subsection after `### Every other service choice, justified` (after the service table). Anchor: "Mosquitto with per-listener read-only ACLs".
- **Missing topic and why it matters:**
  - The report's headline promise is deterministic: "the board, app and guard console always show the same sequence-numbered state", and M8 = 0. Yet its only security content is one ACL phrase, sops/age for secrets, WireGuard, and "IP-restricted" RTSP credentials.
  - Anyone who can reach the site broker can publish a retained FREE to the gate board. That includes a student on campus Wi-Fi if the board uses Wi-Fi, which the report allows ("on Wi-Fi, disable modem sleep"), or a laptop on a basement switch port. Board messages carry no authentication.
  - The open-source repo will publish the topic names and message schema.
  - The edge is dual-homed onto Security's camera network, so the project also inherits the recorder's vulnerabilities.
  - There is no WAF or rate limit on the public app, and no threat model at all.
  - This decides whether the precision contract can honestly be signed.
- **Evidence:**
  - `depth_backend_fleet.md` Q9 "Security" already lists: camera VLAN with no internet; edge dual-homed with IP forwarding off; boards on their own SSID/VLAN with read-only MQTT credentials; per-device MQTT credentials; Cloudflare WAF and rate limits. **The report dropped all of these.**
  - NVD: CVE-2021-36260 (Hikvision web-server command injection), CVSS 9.8, added to CISA's Known Exploited Vulnerabilities catalogue on 2022-01-10 [official].
- **Proposed fix (insert):**

> ### Security: only the edge may write a FREE
> The deterministic guarantees fail if anyone else can publish state, so the site network follows the fleet locus's controls: cameras on a VLAN with no internet, only the edge allowed to pull RTSP; the edge dual-homed with IP forwarding off; boards on their own wired VLAN or a dedicated SSID, never campus Wi-Fi; per-device MQTT credentials over TLS, with the edge the only publisher and every board subscribe-only; Cloudflare WAF and rate limits on public endpoints. Each retained board message also carries an Ed25519 signature from the edge's key, and the board rejects unsigned, replayed or out-of-sequence messages, so a forged FREE becomes "LIVE COUNT OFF" [derived]; fault test F16 injects one. Before the edge joins Security's network, confirm the recorder is patched: Hikvision's CVE-2021-36260, a 9.8-severity command injection, has been on CISA's exploited list since January 2022 ([NVD](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-36260)) [official].

### W2 — major — CERT-In's 2022 directions bind the university and change clocks, logs and incident handling

- **Where:** `## Privacy and law: anonymity holds if training footage and per-bay histories are controlled`. Insert before "This section is engineering guidance, not legal advice." Cross-reference in `### The data model is multi-site from the first row` at "Clocks run chrony on edges and SNTP on boards".
- **Missing topic and why it matters:**
  - The law section covers DPDP and the Gujarat CCTV Act but not the IT Act s.70B directions, which apply to every "body corporate".
  - The directions require clocks synchronised to NIC/NPL or traceable sources; the notes use `in.pool.ntp.org`.
  - They require 180-day retention of ICT-system logs inside India. The report stores heartbeats "only as health transitions" and names no access-log retention.
  - They require reporting listed incidents within 6 hours. Annexure I explicitly lists "Attacks on Internet of Things (IoT) devices" and DoS.
  - These obligations shape hosting (where logs live), the runbook and the NTP configuration.
- **Evidence:** CERT-In directions of 28 Apr 2022, directions (i), (ii), (iv) and Annexure I items viii and xiii [official, read].
- **Proposed fix (insert):**

> The project also falls under CERT-In's April 2022 directions, which bind every "body corporate" (the legal cell confirms AU's status), not only data fiduciaries ([CERT-In](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf)) [official]. Three clauses change the design. Direction (i) requires clocks synced to NIC or NPL NTP servers or sources traceable to them, so chrony on edges and the core points there, or at a campus server traceable to them, rather than a generic pool. Direction (iv) requires logs of all ICT systems kept securely for a rolling 180 days within India, so edge, broker, core-access and admin-action logs get 180-day retention on the Mumbai core, not only in a foreign SaaS. Direction (ii) requires incidents in Annexure I, which names attacks on IoT devices and DoS, to be reported within 6 hours, so the runbook names AU IT's CERT-In point of contact.

### W3 — major — Publishing config-as-code would publish Security's CCTV blind-spot map

- **Where:** `## Privacy and law: …`, after "live in sops/age or Docker secrets, never the repo". Also decision checklist row 15 (Open-source scope).
- **Missing topic and why it matters:**
  - The report's own fleet design puts "bay polygons, zones and capacities as config-as-code validated in CI", plus a coverage table of seen / partial / not-seen bays, in the repo.
  - In a public repo that is a map of camera positions and unseen corners in a university basement. Security is likely to refuse RTSP access or replay permission if it sees it, which would stall Phase 0.
  - The report's open-source hygiene stops at secrets, footage and the PDF plate. It has no public/private repo split, no secret scanning in CI, and no contributor-IP terms for a student-turnover project.
- **Evidence:** report service-choice table, "CI/CD and config" row; `depth_backend_fleet.md` Q9 repo layout (`sites/uc/cameras/*.yaml` with polygons and reference-frame hashes; coverage drives NOT_MONITORED). No web source needed.
- **Proposed fix (insert):**

> Config-as-code is the second leak path: `sites/uc/` would publish every camera's position and the coverage register of bays no camera sees, which is a map of Security's blind spots. The public repository therefore holds code, firmware, schemas, model weights (AGPL) and a synthetic demo site. A private, university-owned repository holds real site configs, polygons, reference-empty hashes, IP plans and the coverage register. CI runs a secret scanner and blocks commits containing RTSP URLs, camera-VLAN addresses or images. Contributors sign off each commit (DCO), so AU's IP position stays clean as students change. If AU declines AGPL publication, the fallback is the Apache stack (RF-DETR), not a closed repository.

### W4 — major — Retention contradicts itself, and nothing stops per-bay data from becoming faculty attendance surveillance

- **Where:** `### The data model is multi-site from the first row`, at "raw events are kept 13–24 months and 15-minute zone aggregates indefinitely". Reconcile with `### One PWA, four roles, and analytics without people` at "per-bay sessions stay admin-only for about 90 days".
- **Missing topic and why it matters:**
  - The raw event log keeps `bay_state` events (bay id plus timestamp) for 13–24 months. Those events *are* per-bay sessions, which another section limits to about 90 days because they "can re-identify a person".
  - There is no written purpose limitation or analytics-governance rule. In an Indian university the obvious secondary use is faculty attendance or punctuality monitoring from parking data. That would turn a plate-free system into exactly the identity-linked tracking the lead dropped.
  - The report also cites DPDP Rule 8(3) one-year log retention without reconciling it with the 90-day limit.
- **Evidence:** the report's own text (data-model and PWA sections; DPDPA s.2 quote; Rules list in the Privacy section). No new source needed.
- **Proposed fix (insert):**

> **Retention, stated once.** Raw `bay_state` events identify a bay and a time, so for faculty car bays they *are* the per-bay sessions. They are rolled up to zone level and deleted after 90 days, not kept with the 13–24-month raw log. `zone_count`, `ramp_cross` and health events keep the 13–24-month window, 15-minute zone aggregates are kept indefinitely, and system and access logs are kept for 180 days (CERT-In). A purpose clause approved by the legal cell limits the data to availability, capacity planning and accuracy auditing. It is never used for attendance, discipline or locating a person, and any Security or HR request for per-bay history is refused unless a legal order compels it. Every admin export is logged. The legal cell should also reconcile the 90-day limit with the DPDP Rules' one-year log-retention minimum (Rule 8(3)), which this report already cites.

### W5 — major — No change control: any model or config update silently voids the Gate B proof

- **Where:** `## Phased plan with pass/fail gates`, Gate C row, after "quarterly re-proof on ≥1,000 audits". Cross-reference the service table "Edge OTA" row ("Docker Compose with pinned digests").
- **Missing topic and why it matters:**
  - The 2,995-audit proof is of a *frozen* pipeline (`depth_precision_acceptance.md`: "through the frozen pipeline (same model, thresholds and state machine…)").
  - The report's OTA rolls back only on a failed health endpoint, which catches crashes, not accuracy regressions.
  - New weights, a re-fitted N, an edited polygon after a camera is bumped, or a decoder change can raise false-free rates with no gate. The only backstop is the 20-a-day SPRT, which needs about 391 clean audits (weeks) to accept.
  - There is no regression or test strategy for the deterministic guarantees beyond the one-off fault suite, and no CI test of the state machine.
  - There is no loop for users reporting a wrong "free".
- **Evidence:** `depth_precision_acceptance.md` (frozen-pipeline replay; SPRT 391); `depth_backend_fleet.md` Q9 (auto-rollback on health check only). Design reasoning [derived].
- **Proposed fix (insert):**

> **Change control.** The Gate B proof covers one frozen pipeline. Any change to weights, thresholds, window N, polygons or decoder path voids it for the bays affected, and OTA rollback catches crashes, not accuracy loss. Cosmetic changes (UI, board layout) ship freely. Detection-affecting changes first run in shadow beside production for at least two weeks, and only declarations where the old and new pipelines disagree are audited: dozens, not 2,995. A release needs zero false-frees among those disagreements, plus a replay of the current 30-day DVR window for the changed bays. The deterministic guarantees get their own CI suite: property-based tests over synthetic event streams (drops, duplicates, reordering, clock jumps, lease expiry) asserting that no FREE is ever emitted past its lease. A public "this bay was not free" link opens an incident and adds an audit.

### W6 — major — Aisle traffic and waiting cars sit exactly in the across-aisle cameras' sightline

- **Where:** `### Faculty car bays need about 26 across-aisle cameras, with sensors as the independent check`, after "Looking *across* an aisle from 2.8–3.0 m at a 7–8 m standoff".
- **Missing topic and why it matters:**
  - The recommended geometry puts the aisle between every camera and its row. The report analyses occlusion by *parked* neighbours ("an SUV protruding 0.5 m hides only ~0.4 m") but never by vehicles *in* the aisle.
  - This affects:
    - **The peak.** Cars and roughly 300 two-wheelers share one-way loops in the 08:30–10:00 wave.
    - **Cars waiting for a bay or double-parked.** These are the brief's "outside bays/aisle" case.
    - **The grey budget (≤2%) and free p95 (≤15–20 s)** in the contract.
  - With an N-second "consecutive empty" rule, every pass interrupts the run.
  - None of the eight strata (S1–S7) or the trial's scripted cases includes "vehicle stopped in the aisle".
- **Evidence:**
  - Geometry from the report (2.8–3.0 m mount, 7–8 m standoff) [derived]: at 2.9 m, the line to the far bay's floor crosses mid-aisle at ≈1.45 m, and the line to 0.8 m on a parked car at ≈1.85 m.
  - `depth_webapp_ux.md` quotes the SFpark evaluation: double parking "increases dramatically as parking occupancy exceeds 80 percent" [official, on-street context].
  - `community_sweep.md`: "cars manoeuvring into a bay sweep across neighbouring bays".
- **Proposed fix (insert):**

> **Aisle traffic crosses every across-aisle sightline.** From 2.9 m to a bay 7.7 m away, the line to the bay floor crosses mid-aisle at about 1.45 m and the line to a parked car's mid-body at about 1.85 m [derived]. Every passing car, and many riders, briefly hide the opposite row, and a car waiting for a bay or double-parked hides it for minutes. SFpark found double parking "increases dramatically" above 80% occupancy (via the UX locus). The edge therefore tracks vehicles inside an aisle mask between camera and row. While a track overlaps a bay's sightline, that bay's empty run is paused, neither reset nor advanced. A stationary occluder lasting over 60 s turns those bays UNKNOWN and alerts the guard ("aisle blocked at C2"). The 8-bay trial adds a "car stopped in the aisle" case, and grey share and free latency are reported separately for the 08:30–10:00 peak.

### W7 — major — Vehicles that are on the floor but in no bay will trip the ramp reconciliation and grey zones daily

- **Where:** `### Two witnesses on one frame are one witness`, after "a mismatch between a floor's bay sum and its ramp-derived car count". Cross-reference the precision-contract grey budget.
- **Missing topic and why it matters:**
  - Ramp-derived car occupancy exceeds the bay sum whenever a car is on the floor but in no bay. Examples:
    - a car waiting in the aisle;
    - a staff or visitor car at a pillar or the C3 dead end;
    - a car parked across a two-wheeler strip (the brief's "cars in 2W areas");
    - a car stopped on the ramp;
    - a service vehicle for B-2's STP, RO, pump and fire-tank rooms.
  - The report's rule greys the zone on mismatch. Ordinary mis-parking therefore consumes the ≤2% grey budget and trains guards to ignore the alarm.
  - The 2W display formula also says nothing about a car sitting in a stall row.
- **Evidence:** report text (B-2 plant rooms; mismatch rule; 2W formula). No external source; needs a site check for service-vehicle access (add to "Still to collect").
- **Proposed fix (insert):**

> That reconciliation must budget for cars that are on the floor but in no bay: a car waiting in the aisle, a car left at a pillar or the C3 dead end, a visitor car across a two-wheeler strip, a car stopped on the ramp, or a service vehicle for B-2's plant rooms. Each makes ramp-derived occupancy exceed the bay sum, and if each greys a zone, the 2% grey budget fails on ordinary days. The edge therefore keeps a third term: cars seen outside any bay, from the same across-aisle cameras and a car class on the two-wheeler stall cameras. It greys a zone only when ramp count minus bay sum minus non-bay cars stays beyond ±1 for about 10 minutes. A car in a two-wheeler row marks the stalls it covers occupied and alerts the guard.

### W8 — major — Accessible parking is a legal input that changes capacity, camera layout and tiering, not an attribute to fill later

- **Where:** `### UC holds 96 car bays and about 304 two-wheeler places on two 96.6 × 36.6 m levels`, after "These are design drawings, not a site count". Also replace "(accessible-parking norms were not researched)" in `## Still to collect on site`.
- **Missing topic and why it matters:**
  - The report admits the accessible-parking norms "were not researched" and keeps "accessible" only as a badge.
  - The guidelines' ratio implies about 8 of UC's 96 car bays are accessible bays.
  - Those bays are 3.6 m wide versus UC's drawn 2.48 m, so marking them costs roughly 4 standard bays. That changes capacity, polygons and the vendor per-slot count.
  - They must sit within 30 m of a lift lobby, which is where the car-bay locus found the hardest views (lift-lobby bays at a 5.2 m standoff, grade B).
  - They are the bays where a grey or wrong state hurts most, since a wheelchair user cannot easily search or turn back. They should be two-witness and never grey.
  - The guidelines' 2.4 m entrance clearance also bounds the report's ToF drop rods: a 0.7–1.0 m rod under a 3.35–3.5 m soffit leaves 2.35–2.8 m.
  - Two-wheeler side: adapted scooters with side wheels, used by riders with locomotor disabilities, probably do not fit a 0.85 m stall pitch.
- **Evidence:**
  - Harmonised Guidelines 2016 §10.1.3–10.1.5 (read) [official]:
    - entrance height clearance ≥2400 mm;
    - accessible lots "within 30 meters" of an accessible entrance or lift lobby;
    - minimum 5000 × 3600 mm with a 1200 mm transfer zone;
    - "Two accessible parking lot should be provided for every 25 car parking spaces";
    - International Symbol of Accessibility 1000–1500 mm, white on blue, at the lot centre; vertical sign ≥2100 mm.
  - `depth_car_bay_sensing.md` grade table (lift-lobby 5.2 m standoff).
  - **Needs gap-fetch:**
    - "Harmonised Guidelines and Standards for Universal Accessibility in India 2021 car park 10.1 accessible parking ratio" (CPWD/MoHUA PDF);
    - "UGC Accessibility Guidelines and Standards for Higher Education Institutions 2022 parking";
    - "retrofitted side wheel scooter disabled width India".
- **Proposed fix (insert):**

> **Accessible bays are a legal input.** India's harmonised accessibility guidelines ask for two accessible car spaces per 25, each at least 5.0 × 3.6 m with a 1.2 m transfer zone, within 30 m of an accessible entrance or lift lobby. They also require a 1.0–1.5 m wheelchair symbol at the bay centre, a sign at least 2.1 m high, and 2.4 m height clearance at the car-park entrance ([MoUD Harmonised Guidelines 2016, §10.1](https://tcp.goa.gov.in/wp-content/uploads/2022/07/Harmonised-guidelinesd.pdf)) [official; check the 2021 revision]. For 96 bays that means about eight accessible bays near the lift lobbies. At 3.6 m instead of 2.48 m they cost roughly four standard bays (96 → about 92) [derived], and they fall where the car-bay locus found the hardest views. They should be two-witness and never grey, and drop-rod sensors must keep at least 2.4 m clear.

### W9 — major — Named or assigned faculty bays change both the display and the privacy class

- **Where:** `### The data model is multi-site from the first row`, after "bays with a `reserved_for` attribute (faculty, accessible, none)".
- **Missing topic and why it matters:**
  - "Reserved car bays" appears only as an Admin to-collect item.
  - If some UC bays are assigned to named people (deans, directors, VIP or faculty-club bays), three things change:
    - **(a) Display.** An empty assigned bay is not available to anyone else, so showing it FREE produces exactly the "board said free, there was no space" complaint.
    - **(b) Privacy class.** Its state history is directly a named person's presence log, not merely re-identifiable.
    - **(c) Value case.** If most car bays are assigned, bay-level guidance for cars is worth little and money should shift to two-wheelers and visitors.
  - The brief's "reserved faculty bays vs first-come" question is not engaged.
- **Evidence:** report "Still to collect" Admin row; DPDPA s.2 quote in the report. Site question for Estate; no web source needed.
- **Proposed fix (insert):**

> Whether UC's car bays are first-come or assigned to named people changes three things. An empty assigned bay is not available to anyone else, so it renders as "Reserved" and is excluded from free counts on the board and in the app; otherwise the system advertises bays drivers cannot use. Its state history is a named person's presence log, so assigned bays keep no stored per-bay history at all; they appear only inside zone aggregates. And if most bays are assigned, bay-level car guidance is worth little, and the money is better spent on two-wheelers and visitors. Estate's allocation list (assigned versus pool bays, and whether assignment is enforced) is therefore a Phase 0 input.

### W10 — major — Visitors, events and semester-start newcomers, the users who gain most, have no persona or policy

- **Where:** `### A 3,800-student university with Google mail, a helmet rule and 45 °C summers`, after "so events will produce peaks the timetable does not predict". Cross-reference the four-role PWA section.
- **Missing topic and why it matters:**
  - The report designs for faculty cars and student two-wheelers only. Its own herding and signage analysis says regular users of a ~48-bay level find space easily.
  - The people who most need the gate board and a no-login app are irregular users:
    - visitors and guest faculty;
    - interview candidates and parents at admissions;
    - event-goers at UC's function room, faculty club and food street;
    - new students in the first weeks of term.
  - Gujarat's rules expect colleges to provide visitor parking on top of the requirement. Where visitor cars go (UC faculty bays? GICT?) decides capacity rules, a `visitor` value for `reserved_for`, the app's default view and event workflows.
  - Exam-day and event surges ("convocation", "exam") appear only as a reserved-state example and an on-call note.
- **Evidence:** `floor_plan_analysis.md` (CGDCR 2017 Part II: college parking "plus 10% visitors parking", "50% of visitors' parking at ground level") [official]; `depth_webapp_ux.md` reserved variant "Convocation (set by Security)"; `audit_coverage.md` item 32 (no visitor persona).
- **Proposed fix (insert):**

> The users who gain most from live guidance are the irregular ones: visitors, guest faculty, interview candidates, parents at admissions, event-goers at the function room and faculty club, and new students in the first weeks of term. Regular faculty already know a 48-bay level. Gujarat's rules add 10% visitor parking for colleges, half of it at ground level (CGDCR 2017 Part II, as read by the floor-plan locus) [official], yet the user model has only faculty cars and student two-wheelers. The design therefore needs four things:
> - a stated visitor policy saying which UC zone, or GICT, takes visitor cars;
> - a `visitor` value for `reserved_for`;
> - a no-login "Visiting AU?" view and an events line on the board;
> - an event workflow in which Security reserves a block of bays a day ahead, with expiry.

### W11 — major — Emergencies: an evacuation produces a burst of genuine FREEs that invite drivers into a basement being cleared

- **Where:** `### Leases, health checks and override rules make "no stale free" provable`, after 'there is never a bulk "set floor free"'.
- **Missing topic and why it matters:**
  - In a fire alarm, flood or bomb-threat evacuation, every car leaves. The detector correctly declares dozens of bays free, and the board and app then advertise them.
  - Guard "Closed" exists per bay or zone, but there is no site-level emergency state, no one-tap action, and no link to the fire-alarm or BMS panel, even though G.10 is literally the "BMS / Security Centre".
  - Installation also needs fire-code constraints:
    - sprinkler clearance around ceiling cameras and drop rods;
    - fire-retardant low-smoke cable along basement ceilings;
    - fire-tender access at the gate for the board pole.
  - The report reduces all of this to "Estate / fire sign-off" for anchors and cabling.
- **Evidence:** report G.10 label; override rules; NBC 2016 Part 4 "not reached" (channel log). **Needs gap-fetch:** "NBC 2016 Part 4 basement car parking sprinkler obstruction clearance"; "IS 15105 sprinkler deflector clearance obstruction cable tray"; "FRLS LSZH cable requirement basement NBC 2016 Part 8"; "fire tender access road width clearance NBC 2016 Part 4 4.5 m".
- **Proposed fix (insert):**

> **Emergencies invert the logic.** In a fire, flood or evacuation every car leaves, and the detector will correctly declare dozens of bays free, so board and app would invite drivers into a basement being cleared. A site-level CLOSED state therefore sits above all bay states. It is set by one button on the guard console, optionally by a dry contact from the fire-alarm panel in G.10 into an opto-isolated edge input, and automatically if water is detected at B-2. CLOSED shows "PARKING CLOSED – DO NOT ENTER" on the boards and a banner in the app, outranks every lease, and clears only by staff action. The board is advisory, not life-safety signage. Ceiling cameras, drop rods and cable runs need fire-officer sign-off for sprinkler clearance and fire-retardant, low-smoke cable.

### W12 — major — No "do-minimum" baseline and no measured problem size, so the spend cannot be justified to a funder

- **Where:** `## Cost: DIY beats vendors on scope and scale, not on UC's sticker price`. Add a short subsection, and an Option 0 row in decision #5 / #18. The report's own anchor for the tension: "with ~48 bays per level and regular users the search is easy".
- **Missing topic and why it matters:**
  - Every option compares DIY with vendor; none compares either with improving today's guard process.
  - The report concedes the search is easy for regular users at UC's scale, and that guidance benefit rises with search difficulty.
  - The problem size is unmeasured: turn-backs per day, portal queueing, search minutes and guard effort are all "to collect".
  - An admin or SSIP reviewer will ask why ₹7–8 L beats a ₹0 guard tally plus a "FULL" flap.
  - Without a baseline, the system's benefit cannot be shown after launch either.
- **Evidence:** report (KonSULT citation; "Guards / Security | Peak hours, turn-backs per day, current guard process" to-collect row; colleague's problem framing "guard turns cars back"). No web source needed.
- **Proposed fix (insert):**

> **Option 0: improve the guard process.** Funders will ask why a guard cannot do this. A guard at the portal with a two-button in/out tally on a phone, feeding the same public page, plus a "UC FULL" flap at the gate, gives UC's car and two-wheeler totals for staff time instead of capex. It gives no B-1/B-2 split, no location, and no reliability when the guard is busy. This report also finds bay-level guidance worth most where search is hard, and UC's ~48-bay levels are easy for regular users. The system's value therefore rests on numbers nobody has measured: turn-backs per day, queueing at the portal, search minutes, guard minutes and visitor confusion. Phase 0 records that baseline over one term-time week, so the benefit can be stated after launch. The SSIP application needs the same problem statement.

### W13 — major — No stakeholder approval path, procurement lead times or dated, calendar-anchored timeline

- **Where:** `## Phased plan with pass/fail gates`, after "The AU academic calendar was not retrieved". **STRUCTURAL.**
- **Missing topic and why it matters:**
  - The plan uses relative weeks ("Weeks 0–4" for every permission, two quotes, the SSIP application and a named owner) with no approval sequence or owner.
  - Sequencing gates the launch date (decision #1):
    - Security's replay and training-footage approvals gate Gate B;
    - Estate's paint decision gates the 2W pilot;
    - fire sign-off gates ceiling work;
    - IT's VM answer decides the backend;
    - the legal cell reviews signage and DPDP;
    - the purchase committee and quotation rules gate every buy;
    - the faculty mentor and SSIP cell handle the grant;
    - AES handles BK/HL.
  - Dates already in the report are scattered and never put on one calendar:
    - SSIP closes March 2027;
    - most DPDP Rules apply about 13 May 2027;
    - the board's May sun test;
    - the 15:00–21:00 monsoon storm window from June;
    - the term-time requirement for Gate B.
  - Starting Phase 0 now (late November 2026) likely runs into end-semester exams and winter break (`site_survey_satellite.md` flags mid-December as probable exams). The one-day ramp count and coverage frames would then understate demand.
- **Evidence:** report (phase table; SSIP and DPDP dates; Gate B term-time note); `audit_coverage.md` items 6 and 33. **Needs gap-fetch:** Wayback copy of `https://ahduni.edu.in/academics/schools-centres/office-of-the-dean-of-students/academic-calendar/`; the student handbook PDF (`https://s3.ahduni.edu.in/site/assets/files/27594/studenthandbook2025_aug8_25.pdf` returned 403 to the fetcher; try via the Wayback Machine); queries "Ahmedabad University academic calendar 2026-27 end semester examination", "Ahmedabad University purchase policy quotations committee".
- **Proposed fix:** STRUCTURAL. Add a RACI table (Security, Estate, IT, fire officer, legal cell/Registrar, purchase committee, faculty mentor/SSIP cell, AES, colleague × each permission and purchase). Re-express the phase table on a dated Gantt chart anchored to the AU calendar, with procurement lead times for imported Jetsons, cameras and the LED cabinet. Mark the hard dates (SSIP March 2027, DPDP ~13 May 2027, May sun test, monsoon onset, first week of term for the newcomer peak).

### W14 — major — Guards may not have university Google accounts, and guard audits need integrity checks

- **Where:** `### One PWA, four roles, and analytics without people`, after "sign in with Google and get a live mirror of the gate board". Cross-reference decision #14 (Auth).
- **Missing topic and why it matters:**
  - The design assumes guards sign in with Workspace accounts (`hd` check), log every override "with author", and perform the 20-a-day audits that feed the SPRT alarm.
  - Campus guards in India are commonly contract-agency staff on rotating shifts [estimate; confirm with Security], so they may have no `ahduni.edu.in` accounts.
  - Shared logins would void the override audit trail.
  - Unchecked audit rounds can be rubber-stamped, which corrupts Gate C silently.
- **Evidence:** report text (roles, overrides, SPRT staffing in "Still to collect"). **Needs gap-fetch / site question:** "Ahmedabad University security services agency tender"; ask Security whether guards are employees or agency staff and what device the booth has.
- **Proposed fix (insert):**

> Campus guards are often agency staff on rotating shifts without university Google accounts, and shared logins would destroy the override audit trail. If Security confirms agency staffing, the guard console runs on a university-owned tablet at the booth, registered as a device. Each guard gets a personal PIN issued from the Security supervisor's admin account, so every override still names a person; admins keep Google sign-in. The daily 20-bay audit gets integrity checks: each round includes one or two seeded crops whose answer is already known, and only rounds that pass feed the SPRT. The console is icon-first in Gujarati and Hindi, and works over the booth's own network.

### W15 — minor — B-2 flood mode and equipment height are left as a to-collect line

- **Where:** `## Still to collect on site`, at "B-2 flood history; whether basement lighting dims at night". Design text belongs in `### One edge box per CCTV island, with only events leaving the site`.
- **Missing topic and why it matters:**
  - B-2 is the lowest level and holds the STP and pump rooms; its under-ramp pocket and ramp foot collect water first. CONTEXT records a July 2026 cloudburst of over 11 inches in 12 hours.
  - The report places the edge in G.10, which is good, but says nothing about:
    - the height of B-2's PoE switch, RS-485 gateways and power supplies;
    - a flood-triggered closure (see W11);
    - a monsoon audit stratum (wet-floor reflections, headlights on a wet ramp, dark storm afternoons).
- **Evidence:** first-round `campus_context.md` Q6 ("Mount equipment high, avoid floor-level sensors in B-2 … fail-safe UI state … when B-2 is closed or flooded"); CONTEXT.md climate line; report IMD storm-window citation.
- **Proposed fix (insert):**

> B-2 is the lowest point and holds the STP and pump rooms, and its under-ramp pocket and ramp foot take water first. Its PoE switch, RS-485 gateways and power supplies are wall-mounted at least 1.5 m above the floor and away from the ramp foot [estimate], and no sensing sits on the floor. A pump-failure or float-switch contact sets B-2 to CLOSED, and after any closure every B-2 bay restarts UNKNOWN. Monsoon months form their own audit stratum: wet-floor reflections, headlights on a wet ramp, and dark afternoons during the 15:00–21:00 storm window.

### W16 — minor — Theft, vandalism and physical tampering of outdoor and basement hardware

- **Where:** `## Multi-site design: one product, four kinds of site`, after "Outdoor poles need lightning and surge protection".
- **Missing topic and why it matters:**
  - GICT's open ground and the BK/HL gates on public roads are reachable at night, and pole cameras, PoE injectors and cabinets are routinely stolen or knocked.
  - In the basement, an open switch port or RS-485 junction is the easiest way to inject state (W1).
  - The report covers lightning, surge and ONVIF tamper events only.
- **Evidence:** report text; design reasoning [derived]. No source needed.
- **Proposed fix (insert):**

> They also need theft and tamper protection. GICT's open ground and the BK/HL gates are reachable at night and from public roads. Counting cameras go at least 3.5–4 m up on poles with anti-climb guards, with tamper-proof fixings, locked junction boxes and conduit-run cables. Each pole sits inside a guard's or existing CCTV's view, and "camera offline" after hours is a Security alert, not just a grey zone. In the basement, the edge rack, PoE switches and RS-485 junctions sit in locked enclosures, and unused switch ports are disabled, because a laptop on an open port is the simplest way to forge state.

### W17 — minor — Power budget and UPS cover only the G.10 rack, not the basement cameras and sensor buses

- **Where:** `### One edge box per CCTV island, with only events leaving the site`, after "The edge rack draws about 50–75 W".
- **Missing topic and why it matters:**
  - The 50–75 W rack figure and the 600–1,000 VA UPS include only the ramp cameras.
  - Production adds two basement PoE switches feeding about 26 car-bay cameras and 26–38 two-wheeler cameras, plus 24 V RS-485 sensor buses.
  - The report does not say whether these ride the UPS or diesel-generator (DG) circuit, nor how long full re-convergence takes after an outage or DG changeover, when every camera reboots at once.
- **Evidence:** report numbers (camera counts, rack budget) [derived]; per-camera draw is an assumption.
- **Proposed fix (insert):**

> That budget covers the G.10 rack only. Production adds two basement PoE switches feeding about 26 car-bay and 26–38 two-wheeler cameras, plus 24 V sensor buses, which at an assumed 4–6 W per camera is another 200–400 W [estimate]. Either those loads go on the same UPS/DG-backed circuit, or the plan states that a power cut blinds the basement while the edge stays up. That is safe, because every bay greys, but it makes most of the UPS runtime pointless. The fault suite should time full re-convergence after an outage (cameras up, every bay re-confirmed, board numbers back) and publish it as the expected post-outage blackout.

### W18 — minor — The Ground-line ramp camera looks into the east-facing portal during the morning peak

- **Where:** `### One portal and two ramps seal UC, and B-2 has a single entrance`, after "hangs the Ground-line camera from the B-1 ceiling at the ramp foot". Cross-reference `### Ramps need 12 fps cameras at three counting lines`.
- **Missing topic and why it matters:**
  - The Ground↔B-1 ramp exits through the east façade, and arrivals peak 08:30–10:30 with low eastern sun (the report notes this for the board, not for the camera).
  - A camera looking up-ramp at a bright opening from a dim basement silhouettes vehicles. That is exactly where 2W/4W class and direction errors on the floor totals' main line would come from.
- **Evidence:** report text (portal on the east façade; morning-sun note for the board) [derived].
- **Proposed fix (insert):**

> Looking up-ramp, that camera faces the east-façade portal: bright daylight, possibly low sun during the 08:30–10:30 arrivals, against a dim basement. Silhouetted or flared vehicles are where class and direction are most likely to be wrong. Specify a true-WDR camera, aim it down across the ramp body rather than at the opening, check a morning video before buying, and make "portal glare" its own stratum in the 300-crossing validation.

### W19 — minor — EV charging bays and e-scooter charging are not considered

- **Where:** `### The data model is multi-site from the first row`, after "bays with a `reserved_for` attribute (faculty, accessible, none)". Add a row to "Still to collect" (Estate).
- **Missing topic and why it matters:**
  - Chargers for faculty cars or student e-scooters would create EV-only bays (another `reserved_for` value), pedestals inside camera polygons, and "charged but still parked" turnover.
  - E-scooter charging in a basement may draw fire-officer conditions that move 2W charging to ground level.
  - Building bye-laws increasingly require EV-ready parking.
- **Evidence:** **needs gap-fetch:** "Model Building Bye-Laws 2016 amendment 2019 electric vehicle charging 20% parking"; "Gujarat GDCR EV charging infrastructure parking provision"; "EV two-wheeler charging basement fire safety advisory India".
- **Proposed fix (insert):**

> If Estate plans chargers in UC, for faculty cars or student e-scooters, EV bays become another `reserved_for` value, camera polygons must exclude charger pedestals, and "charged but still parked" becomes a turnover metric. E-scooter charging in a basement may also draw fire-officer conditions that move two-wheeler charging to ground level, so Estate's plans are a Phase 0 question.

### W20 — minor — "Open data" is claimed as a DIY advantage but never specified; no integration surface for AMC or campus channels

- **Where:** `### Reconciling the cost model with the other deep-dive findings` (final paragraphs of the Cost section), after "no plate-capable hardware, open data, no single-vendor lock-in".
- **Missing topic and why it matters:**
  - The verdict counts open data as a reason to build, and asks vendors for an "open-data clause", yet the report never defines the project's own feed. It does not say:
    - which endpoint and granularity;
    - which licence;
    - which rate limits;
    - whether AMC's smart-parking programme, AU's own app or lobby screens, or mapping services could consume it.
  - The APDS/DATEX mapping in the notes is reduced to a concept borrow.
- **Evidence:** `depth_backend_fleet.md` Q8 "Standards stance" (APDS Place/Occupancy export and DATEX II-like JSON "only if a city or national feed is ever requested"); report Gujarat Samachar citation on Ahmedabad's AI-parking tender.
- **Proposed fix (insert):**

> "Open data" needs a definition. The feed is a documented, cacheable public endpoint (`/v1/sites/{site}/status`) at zone level only, sequence-stamped, with `as_of` and monitoring level. It is served from the same 1–2 s CDN snapshot, so third parties add no load, and published under a stated licence. An APDS or DATEX II-style mapping is added only if AMC's smart-parking programme or a campus app asks for it, along with an embeddable widget for AU sites and lobby screens. Bay-level state and per-bay history stay out of the public feed.

---

## Summary for the coordinator

- **Critical:** W1 (no security design; a forged board message breaks the deterministic guarantee).
- **Major:**
  - W2 CERT-In obligations
  - W3 public config leaks CCTV blind spots
  - W4 retention contradiction and function creep
  - W5 no change control after Gate B
  - W6 aisle occlusion of across-aisle cameras
  - W7 non-bay vehicles versus ramp reconciliation
  - W8 accessible bays
  - W9 assigned faculty bays
  - W10 visitors, events and newcomers
  - W11 emergency closure
  - W12 Option 0 and baseline
  - W13 approvals, procurement and dated timeline
  - W14 guard identity and audit integrity
- **Minor:**
  - W15 B-2 flood mode
  - W16 theft and tamper
  - W17 power budget
  - W18 portal glare
  - W19 EV charging
  - W20 open-data definition
- **Gap-fetch still open:** 2021 Harmonised Guidelines parking clause; AU calendar and handbook (403); NBC Part 4 fire constraints; EV bye-laws; guard staffing model.
