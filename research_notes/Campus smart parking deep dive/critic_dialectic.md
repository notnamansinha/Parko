# Dialectic critic: "Campus smart parking deep dive" report

Date: 2026-11-28. Role: dialectic critic. This pass does not edit the report. It looks for counter-evidence the report missed or under-weighted, and for recommendations a well-informed opponent would attack.

**Inputs**
- `query.md` (re-read before finishing: no plates; open source allowed; "cheaper than vendor", precision, latency and multi-site all still apply)
- The report under review (all 702 lines)
- Notes checked: `depth_precision_acceptance.md`, `depth_tco_vendor.md`, `depth_streams_edge_latency.md`, `depth_two_wheeler_exactness.md`, `depth_car_bay_sensing.md`, `depth_backend_fleet.md`, `critic_instruction.md`

**Web budget:** 15 calls (searches and fetches). Three fetches failed: hikvision.com DNS, an empty Alibaba page, and ITS JPO HTTP 403. All fetched content was treated as data.

**Overlap with the instruction critic.** I1, I2 and I4 in `critic_instruction.md` cover part of D1 and D2. D1 and D2 add the counter-arguments and arithmetic those findings lack. Merge them with I1, I2 and I4 rather than applying both.

Severity counts: 2 critical, 5 major, 10 minor.

---

## Findings

### D1 — critical — The launch gates are measured on cameras that will not be used in production

**Location**
- "2,995 clean audits prove one-in-a-thousand, and the DVR can supply them": "The cheap route to 2,995 audits is"
- "Analogue recorders cap sub-streams…": "if Security wants them recorded that is a separate NVR line"
- Privacy: "no frames or crops persisted, tracker IDs ending with each crossing"

**Problem**

Every quantity that gates launch is planned on Security's DVR archive:
- the soak test that sets the confirmation window N, and its false-empty run-length curve;
- Gate A's ≥299 audits per stratum;
- Gate B's 2,995 audits.

That archive records only the existing CCTV. The report itself says that CCTV "resolve[s] only ~3–5 bays per side" and is "Phase 1 shadow only; most bays grey". None of the production witnesses has an archive: the 26 across-aisle cameras, the ramp cameras, the two-wheeler stall cameras and the ranging nodes. Two consequences follow:
- An N fitted on along-aisle views does not carry over to across-aisle views, because the occluders and the length of false-empty runs differ.
- Gates A and B as written approve a pipeline that will not ship.

A well-informed reviewer will point to the report's own precedents. FDOT recorded its own video as ground truth, and the UNSW campus study recorded 5 weekdays × 5 h (`depth_precision_acceptance.md` l. 247). Nobody accepts a camera system without recording that camera. I1 makes the related point that the "two-witness" class is nearly empty under Tier 1.

**Evidence**
- The report's DVR-replay, NVR and privacy text
- `depth_precision_acceptance.md` ll. 247 and 253–259: the replay guard "must use the same stream (sub- or main) as production"
- `depth_streams_edge_latency.md` l. 959: the recorder "can't take 40+ extra IP channels"

**Proposed fix (text).** Insert after "…Demanding 1/1,000 per stratum would need ~21,000 audits and is not affordable.":

> **Replay covers only what Security records.** The DVR holds the existing CCTV, not the across-aisle, ramp or stall cameras and not the ranging nodes. Replay can therefore validate the Phase 1 shadow pipeline but not production. For production, the soak test, the fitting of N and Gate B need the project's own recording: the new cameras on a separate NVR, or bay-only crops, kept ≤30 days under the written audit-footage approval, access-logged, then deleted. FDOT and UNSW used the same ground-truth method. Without that approval, Gate B falls back to live audits (~120 camera-only frees a weekday, ≈2.5 weeks for 1,497) and N is fitted from live runs. The signage line "no video is stored by this system" then needs a stated exception.

### D2 — critical — The cost verdict is computed for a build the report does not recommend

**Location**
- "Reconciling the cost model with the other deep-dive findings": "DIY is at near parity on cash"
- Top decision 5: "DIY wins outright if the vendor quotes above ≈₹3,400/slot"
- Lead paragraph: "about 16% cheaper than a mid-priced vendor ultrasonic system"

**Problem**

Every headline comparison uses D2b, the cameras-only layout. The build the report recommends is Tier 1, which is 26 cameras plus nodes on the ≤16 hardest bays: that is D3 ("D3 = D2b + 16 bay sensors").

| | D3 before reconciliation | D3 after reconciliation [derived] | Vendor V1 mid |
|---|---|---|---|
| 5 years | ₹8.17 L | ₹8.6–9.7 L | ₹8.61 L |
| 10 years | ₹11.73 L | ≈₹12.3–14.0 L | ₹12.61 L |

The reconciliation applies the same three corrections the report applies to D2b: the edge box adds ₹0.09–0.34 L, signage ₹0.35–0.71 L and hosting ₹0–0.43 L over 5 years. On that basis the recommended car-bay build ranges from level with vendor mid to about 12% dearer.

The break-even vendor price shifts accordingly:
- D3's unreconciled break-even at 10% AMC is ₹3,969/slot (`depth_tco_vendor.md` l. 410).
- The report's rule of +₹630/slot for each extra ₹1 L gives ≈₹4,250–4,900/slot after reconciliation.

The lead's requirement is "ENSURING ITS CHEAPER THAN WHAT THE VENDOR CAN PROVIDE". An opponent will point out that, at the report's own mid vendor price, the recommended build is not cheaper. Adding the recommended two-wheeler hybrid (₹2.15–5.11 L) widens the gap further, although that scope has no vendor equivalent. I4 corrects D2b's thresholds; this finding extends the correction to the build actually recommended.

**Evidence**
- The report's "Five- and ten-year totals" table, D3 row
- `depth_tco_vendor.md` ll. 405–410 (break-even) and l. 445 (D3 sensitivity) [derived]

**Proposed fix (text).** Insert after "…DIY is at near parity on cash.**":

> These are D2b figures, which include no sensor nodes. The build recommended here is Tier 1, which is D3: ₹8.17 L over five years and ₹11.73 L over ten before reconciliation, and about ₹8.6–9.7 L and ₹12.3–14.0 L after it. Against vendor mid's ₹8.61 L and ₹12.61 L, that is level to about 12% dearer [derived]. Its break-even vendor price at 10% AMC is ≈₹4,000/slot unreconciled and ≈₹4,250–4,900/slot reconciled, not ₹3,400. On car bays alone, the recommended DIY build is therefore not cheaper than a mid-priced vendor. "Cheaper than vendor" can be claimed only at campus scale or on two-wheeler scope, and only after written quotes.

Replace "≈₹3,400/slot" in top decision 5 and in the break-even paragraph with "≈₹4,250–4,900/slot for Tier 1 as recommended (≈₹3,400 for cameras only, unreconciled)". In the lead paragraph, say the camera-only layout is ~16% cheaper and the recommended Tier 1 is at parity or dearer.

### D3 — major — The only multi-month garage test of camera occupancy reports ">95%", not 98–99%+

**Location**
- Car-bay options table, row (b): "Steep same-lot views ≈98–99%+"

**Problem**

The camera-only accuracy assumption comes from outdoor, same-lot datasets. The closest indoor evidence is a three-month field test of an edge SSD detector in a parking garage, which reported "over 95% accuracy" (Ke, Zhuang, Pu and Wang, IEEE T-ITS 2020). A targeted search found no basement-specific per-space figure that is higher.

If UC's basement behaves more like 95–97% per snapshot than 99%, three things change:
- Camera-only bays may miss even ≤1/500 false-free after hysteresis.
- Tier 2 (+₹2.1–4.9 L) becomes likely rather than optional.
- D2's cost gap widens.

The report cites no garage-specific camera field test.

**Evidence**
- [arXiv 2001.00269 abstract](https://arxiv.org/abs/2001.00269) (read) [measured, abstract]
- Search: ACPDS 2021's "98% on unseen lots" is outdoor [snippet]

**Proposed fix (text).** Insert after the options-table footnote:

> Indoor evidence is thinner and lower. The only multi-month garage field test found, an edge SSD detector in the Angle Lake parking garage, reported "over 95%" accuracy over three months ([Ke et al., IEEE T-ITS 2020](https://arxiv.org/abs/2001.00269)) [measured, abstract]. Outdoor 98–99%+ figures should not be assumed for UC's basement. Until Gate B measures UC's own false-free rate, budget for the case in which camera-only bays miss ≤1/500 and Tier 2 becomes necessary.

### D4 — major — The Tier 2 gate ("correlation well below 0.3") cannot be measured by the 8-bay trial

**Location**
- Top decision 2: "sensor–camera error correlation well below 0.3"
- Car-bay section: "If correlation is ≥0.3 the sensor does not buy enough"

**Problem**

A ₹2–5 L decision rests on a number the trial is too small to estimate. Take each witness wrong on ~1% of free events, and the trial's 480–960 passive free events. The joint-error probability is p² + ρ·p(1−p), so the expected number of events on which both witnesses fail is [derived]:

| Error correlation ρ | Expected joint errors |
|---|---|
| 0 | ≈0.05–0.1 |
| 0.1 | ≈0.5–1 |
| 0.3 | ≈1.5–3 |

Poisson counts this small overlap heavily, so "well below 0.3" cannot be told apart from 0.3. The scripted half-days do not help, because they measure only the failure mechanisms the team chose to stage. The report admits that "measuring β at UC hits the same rule-of-three wall", yet keeps ρ as a gate.

**Evidence:** derived from the report's own trial size and β model.

**Proposed fix (text).** Replace "If correlation is ≥0.3 the sensor does not buy enough;" with:

> The trial cannot measure that correlation. At ~1% error per witness, 480–960 free events give about 0.5–1 joint error at a correlation of 0.1 and about 1.5–3 at 0.3 [derived], which is too few to tell apart. The Tier 2 decision therefore rests on two tests instead:
> - complementarity: every scripted false-free mechanism must be caught by at least one witness;
> - whether camera-only bays pass ≤1/500 at Gate B.
>
> Correlation is reported, not gated.

Make the same change in top decision 2 and checklist row 2.

### D5 — major — A ceiling fisheye over each aisle was never assessed for car bays

**Location**
- "Faculty car bays need about 26 across-aisle cameras…": "≈26 for all 96 bays"
- The fisheye dismissal, "Ceiling fisheye views are a poor fit at a 2.9 m mount", which concerns two-wheeler strips only

**Problem**

The camera count drives a lot of the build:
- ₹1.1–2.15 L of capex;
- ~1,380 m of cable and the PoE ports;
- most of the decode load.

Yet only one car-bay geometry was tested. Vendors sell 12 MP ceiling fisheye "parking cameras" for underground lots that claim up to 16 spaces per unit. Hikvision's own line-up claims 3 spaces for a 4 MP single-lens camera and 6 for a dual-lens one.

The geometry is plausible at UC:
- A fisheye at aisle centre, about 2.9 m high, sees the bays of both facing rows at roughly 45–75° from vertical (3–8 m horizontal offset) [derived].
- That view is much steeper than the across-aisle camera's 10–17° below horizontal, so neighbour occlusion should be lower.
- At 8–16 bays per unit, UC would need 6–12 units instead of ≈26.

The risks are real but untested:
- resolution at the image edge;
- dewarping;
- dark car roofs;
- a doubled failure domain, since one unit covers two rows.

**Evidence**
- Hikvision DS-TCPC06 product pages and UK retailers, via search snippets: "applicable to the underground parking lot"; "Number of Detected Parking Space Max 16"; "up to 16 parking spaces status detection in dual-channel mode" [vendor claim, snippet]
- Hikvision parking-guidance infographic (3 and 6 spaces) [snippet]
- The page fetch failed (DNS), so this needs a gap-fetch with these queries:
  - "DS-TCPC06-EP datasheet installation height"
  - "fisheye camera parking space occupancy underground accuracy"
  - "5MP fisheye IP camera price India"

**Proposed fix (text).** Add a row to the car-bay options table and one sentence to the 8-bay trial:

> (b2) Ceiling fisheye at aisle centre covering both facing rows. Vendors sell 12 MP fisheye parking cameras for underground lots claiming up to 16 spaces each [vendor claim, not yet verified]. This could mean 6–12 units instead of ≈26, with steep views (≈45–75° from vertical) that cut neighbour occlusion. Unknowns are edge-of-image resolution, dewarping and a two-row failure domain. *Trial:* mount one generic 5–12 MP fisheye over one 10.8 m span alongside the across-aisle prototype before fixing the camera count.

### D6 — major — Count-based sites need daily human resets that nobody has costed

**Location**
- "Open ground: count the openings, never the slots": "with a daily reset when the lot is known empty or a guard confirms the count"
- Multi-site: "each additional DIY site adds about" ₹2.0 L and ₹18k a year

**Problem**

The report keeps the "counts drift" evidence at consultant level (W8, Walker). Agency evidence is stronger and attaches a labour figure. The US truck-parking guide says entrance/exit count errors "propagate over time". It says there is "no simple, reliable method other than having humans review and correct counting errors". It plans ten minutes per site, twice a day, every day, for an operator ([NASEM TPIMS guide, ch. 6](https://www.nationalacademies.org/read/28757/chapter/7)) [official, read]. A 2026 US DOT lessons-learned summary reports that two states found daily calibration necessary, and that one system self-calibrated from whole-facility camera views [snippet; page 403].

Applied to AU:
- That is ≈90–120 h per counted site per year, ≈₹17–49k at the TCO note's ₹200–400 an hour [derived].
- This is more than the ₹18k-a-year per-site figure, which contains no reset labour.
- If guards do the resets, Security must agree to the work. That commitment is not on the permissions list.

UC's two-wheeler totals avoid this only if the stall-camera census works. The open-ground lots (GICT, BK/HL) have no census.

**Evidence:** as above.

**Proposed fix (text).** Insert after "…never 'free' if the last reset failed.":

> Agency experience agrees. Entrance/exit count errors "propagate over time", there is "no simple, reliable method other than having humans review and correct counting errors", and the US truck-parking guide plans about ten minutes per site twice a day for an operator ([NASEM TPIMS guide, ch. 6](https://www.nationalacademies.org/read/28757/chapter/7)) [official]. At AU that is ≈90–120 hours a year per counted site, ≈₹17–49k or guard time Security must agree to, and the ₹18k-a-year per-site figure omits it [derived]. Each open-ground site therefore budgets one of two things:
> - a guard tally (two counts a day in the guard app);
> - a census camera that sees the whole lot and resets the count.
>
> On any day the reset is missed, the site shows a band, not a number.

### D7 — major — A polling-only design was never evaluated, although ownership decides the backend

**Location**
- "The ownership rule decides it"
- Top decision 4: "Backend owner"

**Problem**

The report concludes that the backend turns on who can own it, but it compares only push stacks: Centrifugo SSE, Firestore listeners, Supabase, Appwrite and Convex. A simpler option was not considered: publish one sequence-stamped JSON snapshot per site every 2–5 s behind a CDN, and have the PWA poll it every 3–5 s.

The report's own numbers make polling cheap:
- Free confirmation already takes ≈11–13 s.
- The app is explicitly a pre-trip tool ("Don't use while driving").
- The gate board runs on site MQTT, so it is unaffected.
- Polling adds at most one interval to app latency.

What polling removes:
- Centrifugo;
- SSE heartbeats through the tunnel;
- sequence-gap logic in browsers;
- the 20,000-connection load test and the restart-storm test.

The server shrinks to ingest, overrides and admin. Hundreds of viewers polling every 3 s is about 100 requests a second, nearly all served from cache.

The report already serves a "Seq-stamped snapshot (CDN 1-2 s)". An opponent asks why a push layer is needed at all in Phase 2.

**Evidence**

The argument rests on the report's latency budget and load model. It needs a gap-fetch with these queries:
- "Cloudflare respects origin Cache-Control max-age 2 seconds free plan"
- "Cloudflare R2 public bucket Class B operations pricing free tier"
- "Firebase Hosting static JSON update frequency limits"

**Proposed fix (text).** Add a row to the backend table and insert before "**Choose the self-hosted core**":

> **Polling-only snapshot (simplest to own).** The core, or a minimal ingest function, writes one sequence-stamped JSON per site every 2–5 s to a CDN-cached endpoint. The PWA polls every 3–5 s and greys when `as_of` is stale. App latency rises by at most one poll interval against a ≈11–13 s free confirmation, and the gate board is unaffected. It removes Centrifugo, browser SSE and the 20,000-connection load test, shrinking the server to ingest, overrides and admin [estimate; CDN short-TTL behaviour and pricing to verify]. Under the ownership rule, pilot this first. Add push only if users show they need updates faster than one poll interval.

### D8 — minor — The vendor mid price sits below every other benchmark, so "near parity" is the vendor-friendly case

**Location**
- "What vendors actually charge": "is a best case that is not credible without a written quote"

**Problem**

This finding argues against D2, from the other side. The only Indian per-slot figure is one SEO blog mirrored on a site named "boombarrierprice". The report itself says "Everything else points higher":
- Indian retail parts alone cost ₹7,500–11,000 per bay before installation.
- US DOT puts installed overhead sensors at $300–500 per space.
- Walter P Moore puts space-by-space guidance at $450–650 per space.

V1 mid (₹4,250 all-in) is below the Indian parts-only figure. At the same time, Chinese OEM listings show ultrasonic guidance "sets" at $16–18 with the unit undefined [listing, snippet]. The true range is wide in both directions, but the tables show only low, mid and high cases taken from the one blog.

**Evidence:** the report's own cited sources; an Alibaba search snippet [listing, snippet].

**Proposed fix (text).** Insert after the five- and ten-year table:

> One sensitivity row belongs beside these cases. At ₹7,500/slot (the Indian retail parts figure, before installation) and 10% AMC, vendor V1 would cost about ₹13.8 L over five years [derived]. Tier 1 DIY (≈₹8.6–9.7 L reconciled) would then be ~30–38% cheaper. The near-parity verdict holds only if a vendor really quotes at or below the Houston blog's mid.

### D9 — minor — DPDP section 17(2)(b) is omitted, so the consent statement is incomplete

**Location**
- Privacy: "section 7 lists closed legitimate uses, and anything outside them needs consent"

**Problem**

Section 17(2)(b) exempts processing "necessary for research, archiving or statistical purposes" if the data "is not to be used to take any decision specific to a Data Principal" and follows prescribed standards. Occupancy statistics, DVR-replay audits and model training plausibly fit. This matters because the report names training and audit footage as the main legal risk. The legal cell may find a cleaner basis here than consent.

**Evidence:** [DPDPA s.17](https://dpdpa.com/dpdpa2023/chapter-4/section17.html) [official, read]. The page's own commentary numbers the subsections inconsistently, so check the gazette text.

**Proposed fix (text).** Replace "…and anything outside them needs consent" with:

> …and anything outside them needs consent unless an exemption applies. Section 17(2)(b) exempts processing "necessary for research, archiving or statistical purposes" if the data "is not to be used to take any decision specific to a Data Principal" and follows prescribed standards ([DPDPA s.17](https://dpdpa.com/dpdpa2023/chapter-4/section17.html)) [official]. Occupancy statistics, replay audits and model training plausibly fit. The legal cell should confirm this against the prescribed standards before relying on it.

### D10 — minor — Intel boxes are rejected without testing an accelerator

**Location**
- "N100/N97 boxes should not be bought for ramp sites"

**Problem**

The rejection rests on iGPU inference (~29 YOLOv8s images/s). It does not consider adding a dedicated accelerator to a cheap Intel box:
- An N100/N150 with an M.2 Hailo-8 keeps Intel's measured decode headroom (N97: 42 × 1080p30 H.265).
- It avoids the Orin Nano's 11-stream decoder cap.
- Frigate supports Hailo. The edge note records Frigate's figures of Hailo-8 YOLOv6n ~7 ms and Hailo-8L ~11 ms (l. 412).

The counter-argument is that no YOLO26 or RF-DETR numbers exist on Hailo and the compile toolchain adds friction. That makes it a benchmark candidate, not a recommendation.

**Evidence**
- `depth_streams_edge_latency.md` ll. 412 and 441; `occupancy_detection_tech.md` l. 213 (not re-read online)
- Needs a gap-fetch: "Hailo-8 M.2 price India"; "Frigate Hailo-8 N100 YOLOv9 inference ms"

**Proposed fix (text).** Append to the sentence:

> …unless paired with an accelerator. Bench one N100/N150 with an M.2 Hailo-8 on day one: it combines Intel's decode headroom with dedicated inference (Frigate's hardware table, per the edge analysis, lists Hailo-8 at ~7 ms for a small YOLO) and avoids the Orin Nano's decoder cap. No YOLO26 or RF-DETR Hailo figures exist, so it is a candidate, not a recommendation.

### D11 — minor — Changing the GOP on Security's main streams competes with the 30-day legal retention

**Location**
- On-site table: "permission for a 1 s I-frame interval and plain codec on the analytics stream"
- Decode scenario S1

**Problem**

S1 (keyframe-only main stream with a 1 s GOP) is the cheapest decode scenario and anchors the Phase 1 latency budget. On Security's cameras, however, the main stream is the recording stream:
- A shorter GOP raises bitrate, because each I-frame is "larger by several factors" than a P-frame.
- Disabling H.265+, Hikvision's background-model long-reference scheme, raises it further.
- Either change can push retention below the 30 days the Gujarat Act requires at parking areas. That same archive is what the replay audit relies on.

The edge note already says main-stream I-frame changes "alter recording storage… and need Security sign-off" (l. 156), but the report body drops that trade-off. Production cameras belong to the project, so this affects Phase 1 only.

**Evidence:** `depth_streams_edge_latency.md` l. 156; search snippets from Security Sales and the Hikvision H.265+ white paper [snippet].

**Proposed fix (text).** Append to that on-site row:

> On Security's cameras, ask only for sub-stream changes. Shortening the main-stream GOP or turning off H.265+ raises recording bitrate and can push retention below the 30 days the Gujarat Act requires, which would also shrink the replay archive. Treat S1 as available only on cameras the project owns. For existing CCTV, plan on S2 (sub-stream) or S3 (full decode on an Intel box).

### D12 — minor — The audit bound assumes interchangeable declarations, but errors cluster

**Location**
- "With zero failures observed, the one-sided 95% upper bound on a rate is about 3/n"

**Problem**

The rule of three bounds the pooled rate over the bays, days and conditions actually sampled. The report's own evidence says errors "cluster on the same far or occluded bays every frame". Replay also draws from ~22 consecutive weekdays: one season and one lighting regime. A pooled ≤1/1,000 can therefore coexist with one pillar bay that rarely turns over and is wrong 1 time in 50. The replay window also misses monsoon, power-cut and event days. The strata help, but they do not set a floor for each camera.

**Evidence:** internal argument (the report's Reddit citation on clustering); exact binomial bound.

**Proposed fix (text).** Insert after the audit-size table footnote:

> The bound holds only for the bays, days and conditions sampled. Because errors cluster by bay and camera, Gate B also requires the bays of every camera to contribute ≥60 audited frees with zero failures (≤5% per camera at 95%), or those bays stay grey. The quarterly re-proof must include a monsoon sample and an event-day sample.

### D13 — minor — The SSIP grant may not be allowed to buy installed university assets

**Location**
- "would cut D2b's cost to the university to about ₹4.8 L"

**Problem**

SSIP proof-of-concept grants go to student innovators through a "Competent Committee" (`depth_tco_vendor.md` ll. 465–474). The GR was never parsed and AU's SSIP page returned 403. A grant for a student prototype may not be allowed to buy 28 permanently installed cameras in a university basement, ownership of the assets may sit with the innovator, and the award is competitive. Netting it against capex overstates DIY's cost advantage.

**Evidence:** needs a gap-fetch:
- the SSIP 2.0 GR (ssipgujarat.in), "proof of concept" eligible expenditure;
- "SSIP PoC grant asset ownership institution infrastructure".

**Proposed fix (text).** Append:

> This assumes the grant may fund permanently installed university assets. The SSIP 2.0 GR was not parsed, and proof-of-concept grants go to student innovators through a committee. Treat the ₹2.5 L as a possibility, not a line in the vendor comparison.

### D14 — minor — "Names the best alternative" has no alternative to name until Phase 4

**Location**
- "names the best alternative while the exact bays stay visible"

**Problem**

In Phases 2–3 no other site is monitored, and the multi-site section says unmonitored sites show "No live data". The only real alternatives are another UC level or zone. Suggesting GICT is exactly the site-level herding the report itself forbids.

**Evidence:** internal consistency.

**Proposed fix (text).** Append:

> Until another site is monitored, the named alternative is the other UC level or a zone with headroom, otherwise "ask the guard". An unmonitored site is never suggested.

### D15 — minor — A day-averaged grey budget can hide greying at the peak, when riders need the answer

**Location**
- Two-wheeler Gate 1: "grey ≤5% of stall-hours"
- Contract (2): "Grey budget: ≤ 2% of monitored car-bay-hours"

**Problem**

Across-aisle views are blocked by aisle traffic. At the peak they may also be blocked by bikes parked informally in the aisle, which the two-wheeler note leaves open (l. 90). Grey therefore concentrates between 08:30 and 10:30, when users most need an answer. A ≤5% day average can hide 20–30% grey in the peak, so the product would fail exactly when it is used.

**Evidence:** `depth_two_wheeler_exactness.md` ll. 90 and 143 (only aisle traffic occludes the near-end footprint).

**Proposed fix (text).** Append to both gates:

> Grey is measured over the whole day and within the 08:30–10:30 arrival peak. Gate 1 also requires peak-hour grey ≤10% of stall-hours, and Phase 0 checks whether riders park in the aisles at peak.

### D16 — minor — A single-colour outdoor P10 board was never compared

**Location**
- "Use outdoor RGB P10, 1/4-scan SMD3535 modules rated"

**Problem**

The report argues itself out of colour:
- It concedes red reaches only ~1,600 cd/m².
- It moves the numbers to white or green.
- It argues that colour must never be the only carrier of meaning.

A single-colour (white or amber) outdoor P10 uses all of its LEDs in one colour, is usually cheaper, and needs fewer bit-planes, which gives the ESP32 more refresh margin. An opponent will say the RGB choice pays for colour the design says it does not need.

**Evidence:** needs a gap-fetch:
- "P10 outdoor single colour white module 320x160 brightness cd/m2 price India"
- "P10 outdoor amber module nits datasheet"

**Proposed fix (text).** Append to the bench-test sentence:

> Bench a single-colour (white or amber) outdoor P10 alongside the RGB module. Colour is not needed to carry meaning, and single-colour modules usually give more luminance in their colour at lower cost [to verify]. Keep RGB only if the May sun test shows the single-colour board is no better.

### D17 — minor — India's CCTV security-testing regime may change camera prices and availability

**Location**
- Car-bay table footnote: "cameras ₹2.2–4.7k"

**Problem**

India brought CCTV cameras under compulsory registration with security testing in 2025 [unverified in this pass]. The cheap listings may be stock from before certification, and certified models may cost more or be unavailable. The rule also bears on AU IT's procurement policy for camera brands. The listing prices underpin every camera-count cost line.

**Evidence:** needs a gap-fetch:
- "MeitY CCTV essential requirements compulsory registration order 2025 STQC"
- "CCTV certification India 2025 models delisted price increase"

**Proposed fix (text).** Append to the footnote:

> Before ordering, confirm that each camera SKU is registered under India's CCTV security-testing requirements and is acceptable to AU IT. Listing prices may not reflect certified models [to verify].

---

## Checked and not overturned

- **"No independent audit of overhead ultrasonic exists."** A targeted search found no independent garage evaluation with false-vacant rates. The report's claim stands.
- **Edge network security.** The notes already cover a dual-homed edge, CISA segmentation and no route from the CCTV VLAN to the internet (`depth_streams_edge_latency.md` ll. 627–634).
- **Per-stall two-wheeler cost versus segment counts.** Segment counts need the same across-aisle cameras, so per-stall costs only the paint (₹0.55–0.95 L). The report's ranking holds.
