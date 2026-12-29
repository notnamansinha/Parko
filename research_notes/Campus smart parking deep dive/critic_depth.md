# Depth critic: "Campus smart parking deep dive" report (2026-11-28)

Scope: shallow spots, unbuildable steps, unverified arithmetic, dropped note specifics, and [estimate]/[derived] inputs that drive a recommendation without a sensitivity statement. Checked against `query.md` (no plates; open source allowed; precision, least latency, cheaper than vendor, scalable). The report was not edited.

Severity counts: **2 critical, 15 major, 7 minor** (24 findings). Arithmetic errors found: P2, P3, P4, P5, P11, P15, P18, P20, P22. A list of arithmetic that checks out is at the end.

---

## P1 — CRITICAL — DVR replay cannot audit the cameras the system will actually use

- **Location:** "2,995 clean audits prove one-in-a-thousand, and the DVR can supply them". Anchor: "The cheap route to 2,995 audits is". Also Privacy: "no frames or crops persisted".
- **Problem:** Security's recorder holds only the existing CCTV channels. The report itself says the new across-aisle, ramp and two-wheeler cameras are "pulled directly" and that recording them "is a separate NVR line" (Edge section). Gate B is a Phase 2 gate on the production camera layout, and the report requires that "replay uses the production stream". So the 30-day archive holds **no footage of the production cameras**. The same gap hits:
  - the ramp gates ("≥300 replayed crossings per class per line"), because the ramp cameras are dedicated;
  - the 12-stall pilot's adjudication.

  The crop-UI audit (bay crop at the declaration and 30 s later) also needs stored crops, which contradicts "no frames or crops persisted". The headline "the DVR can supply them in 2–4 weeks" holds only for the Phase 1 existing-CCTV pipeline.
- **Evidence:** `depth_streams_edge_latency.md` Q11 ("The existing recorder cannot absorb 46 new cameras… Analytics should pull from the cameras directly via go2rtc, not via the recorder"). `depth_precision_acceptance.md` Q7, privacy fit ("If bay-crop thumbnails are ever kept for audit, mask plates and use short retention"). Recomputation: live-only collection needs 2,995 ÷ ~150 frees/day ≈ **20 weekdays**, with every free audited.
- **Fix (insert after the DVR-replay paragraph):** "One caveat governs this route. Security's recorder holds only the existing CCTV channels. The new across-aisle, stall and ramp cameras are pulled directly and are not recorded, so DVR replay validates the Phase 1 pipeline only. Gate B for the production layout, the ≥300-crossing ramp gates and the 12-stall pilot therefore need one of two approved routes. (a) A time-limited recording of the new cameras, on a separate NVR or spare IP channels of the existing recorder, under the training-and-audit-footage approval, with faces and plates masked and deletion after the audit. (b) Live shadow operation with every FREE audited from plate-masked bay crops kept for a short, fixed period: about 20 weekdays at ~150 frees a day. 'No frames or crops persisted' applies to production, not to this approved audit window."

## P2 — CRITICAL — The cost verdict and Decision 5 price the wrong variant and ignore the report's own corrections

- **Location:** "Break-even, sensitivity and what happens when the students leave". Anchor: "beats the vendor only if the vendor's written". Decision table, row 5: "DIY wins outright if the vendor quotes above ≈₹3,400/slot at 10% AMC".
- **Problem:** The recommended car-bay build is **Tier 1**: 26 across-aisle cameras plus nodes on ≤16 grade-C bays. That is the TCO model's **D3** (D2b + 16 bay sensors), not D2b, yet every headline uses D2b: "≈16% cheaper", ₹3,400/slot, ₹63k labour, the SSIP effect. The report never maps Tier 1 to D3. It also derives "each extra ₹1 L raises the break-even by ₹630/slot" but never applies that rule to its own +₹0.44–1.48 L reconciliation. So Decision 5 hands the lead a threshold that is too low.
- **Evidence:** `depth_tco_vendor.md` Q4 (D3 mid 5-yr ₹8.17 L, 10-yr ₹11.73 L) and Q5 (D3 break-even vs V1 mid ₹3,969 / ₹3,871). Recomputation, with P = (DIY ÷ (1.18 × 1.4) − ₹1.13 L video counting) ÷ 96:
  - D2b unreconciled ₹7.26 L → ₹3,401 (the report's figure);
  - D2b reconciled ₹7.70–8.74 L → **₹3,680–4,330**;
  - D3 reconciled ₹8.61–9.65 L (5-yr) → **₹4,250–4,910/slot**, which is **0–12% dearer** than vendor mid (₹8.61 L);
  - D3 at 10 years: ₹11.73 L + edge ₹0.18–0.68 L + board ₹0.35–0.71 L + VPS ₹0–0.87 L = ₹12.3–14.0 L, against vendor ₹12.61 L.
- **Fix:** In Decision 5 and the checklist, replace "DIY wins outright if the vendor quotes above ≈₹3,400/slot at 10% AMC" with "DIY wins only if the vendor quotes above ≈₹3,700–4,300/slot (cameras only, D2b) or ≈₹4,300–4,900/slot (recommended Tier 1, = model D3) at 10% AMC, once the Jetson, installed board and VPS are priced". In the reconciliation paragraph add: "The recommended Tier 1 is the model's D3 (₹8.17 L at five years, ₹11.73 L at ten). With the same three corrections it is ₹8.6–9.7 L and ₹12.3–14.0 L: parity to ~12% dearer than vendor mid."

## P3 — MAJOR — The labour headroom is overstated once the right variant and the corrections are used

- **Location:** Break-even section. Anchor: "stays cheaper than vendor mid only while operations labour". Also "rests on a named in-house owner at ≤0.15–0.2 FTE".
- **Problem:** The ₹63k/yr (~0.2 FTE) headroom is D2b before reconciliation. The base case already assumes ₹36k (0.1 FTE).
- **Evidence:** headroom = ₹36k + (₹8.61 L − DIY 5-yr) ÷ 5.
  - D2b reconciled (₹7.70–8.74 L) → **₹33–54k/yr**.
  - D3/Tier 1 reconciled (₹8.61–9.65 L) → **₹15–36k/yr (≈0.04–0.10 FTE)**.
  - `depth_tco_vendor.md` Q5 table 2 gives D3 unreconciled at ₹44.9k.
- **Fix:** Replace "≤ about ₹63k a year (5-yr) or ₹57k (10-yr) — about 0.2 FTE, or ₹5,000 a month" with "≤ about ₹63k a year for the camera-only D2b before reconciliation, but only ₹15–36k a year (≈0.04–0.1 FTE, ₹1,300–3,000 a month) for the recommended Tier 1 once the Jetson, installed board and VPS are priced". Change "≤0.15–0.2 FTE" to "≤0.1 FTE".

## P4 — MAJOR — The like-for-like sensor comparison uses the AMC proxy the report says it dropped

- **Location:** Reconciliation section. Anchor: "the same 26 DIY cameras". Car-bay table row (d1): "+ ≈₹3.7 L AMC over 5 yr".
- **Problem:** ₹3.7 L is 96 bays × ₹65 × 60 months, the Surat ₹65/bay/month proxy that C22/W2 say was "dropped". The note's table header claims "+ GST on both", but its sums (3.5 + 3.7 = 7.2; 7.9 + 3.7 = 11.6) add no GST. With the model's own AMC bands the "DIY Tier 2 wins" claim becomes **parity**.
- **Evidence:** `depth_car_bay_sensing.md` §10 table ("Vendor ultrasonic + DIY cameras | ₹3.5–7.9 L | ₹3.7 L AMC | ≈ ₹7.2–11.6 L"). Recomputation, with 5–10% AMC for 4 post-warranty years and 18% GST on the vendor share:
  - low: ₹1.11 L + ₹2.40 L × 1.18 × 1.20 = **₹4.5 L**;
  - high: ₹2.15 L + ₹5.76 L × 1.18 × 1.40 = **₹11.7 L**;
  - DIY Tier 2: ₹4.7–10.7 L.
- **Fix:** Replace "is ₹7.2–11.6 L over five years versus ₹4.7–10.7 L for DIY Tier 2" with "is ≈₹4.5–11.7 L over five years (vendor sensors at ₹2,500–6,000/slot incl. GST with 5–10% AMC after a one-year warranty, plus the DIY cameras) versus ₹4.7–10.7 L for DIY Tier 2. That is parity, so the choice rests on open data and the trial, not price". In row (d1), replace "+ ≈₹3.7 L AMC over 5 yr" with "+ ₹0.5–2.3 L AMC over 5 yr (5–10%/yr after warranty, ex-GST)".

## P5 — MAJOR — The latency contract undercuts the report's own budget, and N has an unstated ceiling

- **Location:** Contract: "occupied p95 ≤ 5 s — final numbers set after". Budget footnote: "≤5.7 s p95 on the board". Summary: "11–13 s to show it free".
- **Problem:** The board's occupied-latency p95 sum is mis-added (the board stage was omitted). Both the board and app sums exceed the signed 5 s target, so the contract fails by design. The free p95 at N = 10 s sits right at the contract's 15 s floor. Because N is fitted from the soak test with a 1.5× margin, any longest non-occluded false-empty run over ~7 s pushes N past 10.4 s and breaks "free p95 ≤15 s". The 2W Gate 1 also requires ≤15 s. Nowhere is this coupling stated.
- **Evidence:** recomputation from the report's latency table (sums of p95s are conservative):
  - occupied, board: 0.4 + 1.0 + 0.1 + 0.95 + 0.25 + 3.0 + 0.15 = **5.85 s**;
  - occupied, app: **6.6 s**;
  - free at N = 10 s: board 3.85 + 10 = **13.85 s**, app 4.6 + 10 = **14.6 s** (p50 11.1–11.3 s).
  - `depth_streams_edge_latency.md` Q12 contains the same 5.7 slip.
- **Fix:** Footnote: change "≤5.7 s p95 on the board" to "≤5.9 s p95 on the board". Contract (3): replace "occupied p95 ≤ 5 s" with "occupied p95 ≤ 6–7 s (≤5 s only if the day-one stopwatch puts recorder buffering under 0.2 s)". Add: "Free p95 ≈ N + 3.9 s (board) or N + 4.6 s (app), conservative sums. A 15 s contract therefore caps N at ≈10.4 s and a 20 s contract at ≈15.4 s. If the soak test needs a longer N, the affected bays need a second witness or a grey grade, not a looser contract."

## P6 — MAJOR — The lease TTL is never given, and the report's freshness timers contradict each other

- **Location:** "Leases, health checks and override rules…". Anchors: "lease on every displayed FREE" and "re-assert it every half-lease". Also "while the app greys after 30 s", "Live ≤15 s, Delayed 15–60 s" and "heartbeat × 2 and × 4".
- **Problem:** The lease, the central "no stale free" mechanism, has no duration, so neither the M8 tests nor the fault suite can be run. The app goes grey at 30 s in one place and at 60 s in another. "Heartbeat × 2 / × 4" gives 10/20 s with the board's 5 s heartbeat, or 20/40 s with the edge's 10 s heartbeat, never 15/60 s. During the 15–60 s "Delayed" tier the app would still show FREE bays whose lease has already expired. The MQTT expiry and keep-alive values appear nowhere.

  Renewal method is also unspecified. If every renewal is a stored sequenced event, 30 free bays renewed every 7.5 s over 10 h make ≈144,000 events per site per day, against the 3,000/day behind the 0.55 GB/yr storage estimate.
- **Evidence:**
  - `depth_precision_acceptance.md` Q7, F7: "Lease TTL (e.g. 15 s)"; re-assert every TTL/2.
  - `depth_gate_board.md` §5: "MQTT 5 Message Expiry = 30 s", `hb_s` = 5, stale at 15 s, "keep-alive 10 s … 15 s".
  - `depth_backend_fleet.md` Q7–Q8: "app greys after 30 s"; heartbeats "at 10 s cadence", not stored as events.
  - `depth_webapp_ux.md` R-UNKNOWN: "start at 60 s".
  - `community_sweep.md` Q5: Seeed marks bays unknown ~10 s after stream loss.
- **Fix (insert a timer table after the lease paragraph):** "Starting timers. Lease TTL 15 s on every FREE. The site state message renews all leases every 5 s; renewals update `expires_at` in retained state and are not stored as events. Board: state every 5 s; stale at 15 s by its own clock; MQTT 5 Message Expiry 30 s; engine keep-alive 10 s (Last Will within ≈15 s). Edge → core heartbeat every 10 s. App: a FREE bay greys when its lease lapses (15 s). Counts show 'Delayed' at 15–30 s and 'Not live' after 30 s. The UX note's 60 s value is superseded. Every timer is a config value tested in the fault suite."

## P7 — MAJOR — Firestore's cost advantage assumes a heartbeat too slow for the freshness design

- **Location:** "Firestore is cheapest at expected load; the self-hosted core is cheapest in the worst case". Anchor: "Firestore is cheaper at expected load". Summary: "they are ~₹10,000 a year apart".
- **Problem:** The Firestore model prices "a 1/min heartbeat document read by every listener". The report's 15 s "Live" tier and 15 s leases need the level or heartbeat document rewritten every 5–7.5 s, and every rewrite is one read per listener. The "~₹10,000 a year apart" gap holds only for one site: at four sites, the model's own table gives ₹64–504/month (≈₹0.8–6k/yr).
- **Evidence:** `depth_backend_fleet.md` Q5 ("Heartbeat 2.5M reads → ₹87" at campus, expected load). Recomputation at $0.312 per million reads, ₹93.5/$ and 18% GST:
  - heartbeat every 7.5 s: 20M reads, **+₹600/month**;
  - every 5 s: 30M reads, **+₹950/month**;
  - campus Firestore becomes **≈₹1.4–2.2k/month**, above the ₹1,324 VPS;
  - the pilot rises to ≈₹0.85–1.3k/month.
- **Fix (append to the Firestore paragraph):** "This advantage assumes a one-minute heartbeat. Matching the app's 15 s freshness and the 15 s FREE lease needs a rewrite every 5–7.5 s, which every listener pays for. That adds ≈₹0.6–0.95k/month at campus load, bringing Firestore to ≈₹1.4–2.2k/month, above the self-hosted core, and the pilot to ≈₹0.85–1.3k. At equal freshness the two are at cost parity, which strengthens the ownership rule."

## P8 — MAJOR — The per-sample decision rule is unspecified, so the single witness cannot be built

- **Location:** "Confirmation windows only remove transient errors". Anchor: "occupied after 2–3 positive samples; free only after N seconds".
- **Problem:** Nothing defines when one sample counts as EMPTY, OCCUPIED or UNKNOWN. Missing:
  - the detector confidence threshold;
  - the bay-polygon overlap fraction;
  - the crop-classifier threshold;
  - how the reference-empty crop is compared (lighting, oil stains, cones, people);
  - how the three outputs combine;
  - what resets the window (an occupied sample? an unknown sample?);
  - a starting N for the Phase 1 shadow pilot.

  "2–3 positive samples" (text) and "2 of 3 samples" (table) differ. The audit flagged "the reference-empty mechanism is unspecified" and the gap remains.
- **Evidence:** `audit_evidence.md` §C ("the reference-empty mechanism is unspecified (lighting, oil stains, cones, pedestrians)"). `depth_precision_acceptance.md` Q6 (Frigate's median-of-score-history filter, "padded to at least 3 values"). `depth_two_wheeler_exactness.md` Q8 ("3 consecutive empty observations over ≥6 s with no aisle occlusion"). `depth_car_bay_sensing.md` §10 (the detector includes the 2W class).
- **Fix (insert after the asymmetric-state-machine sentence):** "Per-sample rule (starting values, refit on a UC hold-out set before Gate A). A sample is OCCUPIED if the detector (2W class included) or the crop classifier reports a vehicle in the bay polygon, using the median of the last three scores. It is EMPTY only if detector, classifier and reference-empty comparison all agree. Anything else, or any failed health check, is UNKNOWN. OCCUPIED needs 2 of the last 3 samples. PENDING_FREE starts at the first EMPTY. Any OCCUPIED sample returns the bay to OCCUPIED, and any UNKNOWN sample restarts the window. Phase 1 starts at N = 10 s. Thresholds are chosen to minimise grey subject to zero false-free on the hold-out set."

## P9 — MAJOR — The M1b target is never stated, and Gate A's soak is too short to bound it

- **Location:** Anchors: "meet the M1b target" (windows section) and "within the M1b target" (Gate A).
- **Problem:** N is fitted "so spontaneous false frees meet the M1b target", but the contract gives no M1b number, so N cannot be computed. If M1b inherits the 1/1,000 budget, the 5,000 bay-hour soak in Gate A cannot demonstrate it.
- **Evidence:** recomputation from the report's own figures (~150 frees and ~540 known-occupied bay-hours per weekday):
  - M1b consistent with M1 = 1/1,000: 0.001 × 150 ÷ 540 × 1,000 = **≈0.28 per 1,000 occupied bay-hours**;
  - proving that with zero events needs 3 ÷ 0.00028 ≈ **10,800 bay-hours** (~20 DVR weekdays);
  - 5,000 bay-hours prove only ≤0.6 per 1,000, i.e. ≈2.2 wrong frees per 1,000 declarations;
  - for the camera-only 1/500 class, the targets are ≈0.56 per 1,000 and ≈5,400 bay-hours.
  - Inputs: `depth_precision_acceptance.md` Q4 (540 bay-hours/day; 11,800/month gives ≤0.25 per 1,000).
- **Fix:** Contract item (1): add "M1b ≤0.28 spontaneous false frees per 1,000 known-occupied bay-hours on two-witness bays (≤0.56 camera-only), the whole M1 budget at ~150 frees and ~540 occupied bay-hours a day". Gate A: replace "soak ≥5,000 known-occupied bay-hours" with "soak ≥10,800 known-occupied bay-hours (≥5,400 for camera-only bays) with zero spontaneous frees".

## P10 — MAJOR — Turnover is an estimate that decides the audit calendar and the trial verdict, with no sensitivity statement

- **Location:** Anchors: "96 bays × ~1.5 departures" and "480–960 free events can show ≤1/100–1/300".
- **Problem:** Gate B's "2–4 weeks" and the 8-bay trial's statistical power both rest on turnover. The notes use three inconsistent values:
  - 1.5 departures/bay/day (audit sizing);
  - ≈1.0/day, implied by the 6 h occupied + 4 h free Markov model used for the effective-sample-size argument;
  - 3–6 events/bay/day (trial sizing).
- **Evidence:** `depth_precision_acceptance.md` Q3 (Markov dwell 6 h / 4 h). `depth_car_bay_sensing.md` §9 ("8 bays × 3–6 events/day × 20 days ≈ 480–960"). Recomputation:
  - a single 30-day DVR batch (22 weekdays) reaches 2,995 only if turnover ≥ 2,995 ÷ (22 × 96) = **1.42 departures/bay/weekday**;
  - at 1.0/day it yields 2,112 events, a bound of only ≤1.4/1,000, and needs ~31 weekdays;
  - the trial at 1.5/day gives 8 × 1.5 × 20 = **240 events**, which shows only ≤1/80, not even ≤1/100.
- **Fix:** After "That is the plain-language sentence the lead should sign" add: "Sensitivity: one 30-day replay reaches 2,995 only if turnover is ≥1.42 departures per bay per weekday. At 1.0 it needs ~31 weekdays (two batches)." In the 8-bay trial, replace "(480–960 free events can show ≤1/100–1/300, not 1/1,000)" with "(240–960 free events at 1.5–6 departures per bay per day can show ≤1/80–1/300; pick high-turnover bays or extend to six weeks to reach ≤1/100)".

## P11 — MAJOR — The two-wheeler margin formula is mis-rounded and ignores bias, so "never over-reports" is false

- **Location:** "Two-wheeler strips…". Anchors: "after 600 crossings at 1%" and "the minimum never over-reports".
- **Problem:**
  1. ⌈1.645·√(600 × 0.01)⌉ = ⌈4.03⌉ = **5**, not 4.
  2. The margin models miscounts as a zero-mean ±1 random walk. Two-wheeler counting is biased (HETRA undercounted every class). During the morning fill, missed entries bias ramp occupancy down by ≈ p·n_in, which the √ term does not cover. Example: B-2 fills with 180 bikes at p = 3%, giving a bias of 5.4 against a margin of 4. Cap − Occ − m then over-reports.
  3. The protecting `min` term covers only painted, camera-seen stalls. It excludes the 34-place under-ramp pocket and unpainted rows, and does not exist before painting.
  4. B-1 = Ground net − B-2 net, so both lines' errors add, but "n crossings" is ambiguous.
- **Evidence:** `depth_two_wheeler_exactness.md` Q5 ("Model miscounts as a ±1 random walk… ≈1.645 × 2.4 ≈ 4 places") and Q6 (the formula and "Why `min`"). The report cites HETRA's "undercounts by about 7%".
- **Fix:** Replace "about **4 places** after 600 crossings at 1% and 7 at 3%" with "about 5 places after 600 crossings at 1% and 7 at 3%". Replace the margin definition with "m_f = ⌈p_in·n_in + 1.645·√(n_f·p)⌉, where n_in is entries since reconciliation, p_in the validated entry-miss rate (validated per direction), and n_f all 2W crossings on every line bounding floor f (Ground and B1↔B2 for B-1)". Replace "the minimum never over-reports" with "the minimum does not over-report at the stated confidence where the stall term covers every place. The under-ramp pocket is a separate zone with its own counter and margin."

## P12 — MAJOR — There is no rule for ramp-line disagreement or for the car-side mismatch threshold

- **Location:** "One portal and two ramps seal UC…". Anchor: "so disagreements raise alarms". Two-witness section anchor: "can grey a zone".
- **Problem:** Several rules are missing:
  - which of the redundant B1↔B2 head and foot counts feeds the floor totals;
  - what difference counts as a disagreement;
  - what the board shows during one;
  - the threshold at which the car bay-sum vs ramp-derived count mismatch greys a zone.

  B-1 occupancy is a subtraction, so no single choice is conservative for both floors. Taking the higher B-2 count lowers B-1's occupancy.
- **Evidence:** `floor_plan_analysis.md` §6c (B1-R2 head lines at x ≈ 46–49; B2-R3 foot lines at x ≈ 18–22; "mismatch raises an alarm"). `depth_precision_acceptance.md` Q5 ("trigger UNKNOWN on a zone when the mismatch exceeds a threshold", no value given). `depth_two_wheeler_exactness.md` Q6 ("disagree by more than m_f + 3 … keep showing the lower value").
- **Fix (insert after "so disagreements raise alarms"):** "Per class: B-2 occupancy = max(head net, foot net), and B-1 occupancy = Ground net − min(head net, foot net). Each choice errs toward less free on its own floor. If |head − foot| exceeds the margin + 3, raise an alarm and show two-wheeler cells as bands until a reconciliation. For cars, a zone greys when |Σ occupied bays − ramp-derived car count| exceeds its margin + 3. A whole-row or frozen-stream failure exceeds that by construction."

## P13 — MAJOR — Two edge boxes per level conflict with the "single writer" rule

- **Location:** Edge section anchor: "one per level, also halving the failure domain". Architecture anchor: "the only component allowed to write occupancy".
- **Problem:** The production recommendation is two Orin Nano Super boxes, one per level. The notes deliberately put the B1↔B2 head counter on the B-1 box and the foot counter on the B-2 box. Yet the design requires one state machine as sole writer and one retained state message per board. The report never says which process computes "B-1 = Ground − B-2" from counters on two boxes, which publishes the gate board's state, or how the per-edge `(edge, epoch, seq)` streams merge into one board sequence.
- **Evidence:** `depth_streams_edge_latency.md` Q11 ("The B1↔B2 head counter (B-1 box) and foot counter (B-2 box) stay on different boxes"). `depth_gate_board.md` §5 ("one retained `state` message published by the single occupancy authority").
- **Fix (append to the "single source of truth" paragraph):** "With two edge boxes, detection runs on both but state does not. One site authority process, in G.10 on the B-1 box, consumes both boxes' detections and ramp crossings over the site broker. It runs every bay state machine and the floor arithmetic, and is the only publisher of retained board state and sequenced events. If the B-2 box falls silent, its bays and the foot counter go UNKNOWN through their leases. If the authority dies, its Last Will blanks the board."

## P14 — MAJOR — Grade-B bays have no rule under Tier 1, and the camera layout was dropped

- **Location:** "Faculty car bays need about 26 across-aisle cameras…". Anchor: "remain hard enough to need a per-bay sensor".
- **Problem:** Tier 1 defines only grade A (camera) and grade C (≤16 nodes). Grade-B bays have no rule: partly seen, or occluded 5–50% of the time, e.g. column-flanked singles (~5–9 per level) and lift-lobby bays at a 5.2 m standoff. The floor-plan note puts the sensor ceiling at **16–26 bays**, while the report states only ≤16. The per-camera mounting table (x, y, facing, standoff, worst angle for all 13 B-1 cameras, the B-2 deltas and the ramp lines) is dropped, and the team needs it to place 26 cameras.
- **Evidence:** `depth_car_bay_sensing.md` §6 grade table (grade B: "move or add a camera if occluded >5% of the time (otherwise the bay sits grey while occluded)"). `floor_plan_analysis.md` §6 (a), (c), (d) ("about 16 to 26 of 96 car bays, expected ≤ 16"). Cost sensitivity: 10 more nodes × ₹2.7–7.2k = **+₹0.27–0.72 L**.
- **Fix:** Insert after "…need a per-bay sensor": "Grade B (seen but occluded 5–50% of sampled frames, including the evening peak): first move or add a camera. If occlusion stays above 5%, fit a node. Otherwise the bay sits grey while occluded and counts against the 2% grey budget. The floor-plan ceiling is 16–26 noded bays; the upper end adds ₹0.27–0.72 L to Tier 1." STRUCTURAL: add the `floor_plan_analysis.md` §6 camera and ramp-line table as an appendix.

## P15 — MAJOR — "Cheaper at campus scale" and "₹2 L a site" are unreconciled and not like-for-like

- **Location:** Break-even section anchor: "~19–21% cheaper". Conclusion anchor: "for about ₹2 L a site".
- **Problem:** The campus figure (₹16.0 L vs ₹19.7 L) has several flaws:
  - It is D2b-style and unreconciled: four gate boards are priced at the model's ₹16.6k each, not ₹46–73k, and the edge boxes are N150-class.
  - The point-to-point radio for BK/HL is not costed.
  - The bay count is an estimate (~200 bays: GICT ~40, SAS ~33, BK ~30).
  - It compares DIY **zone counts** outdoors against vendor **per-bay** guidance, which the report itself says would need in-ground sensors outdoors.
- **Evidence:** `depth_tco_vendor.md` Q5 table 3. Recomputation:
  - four boards: +₹1.18–2.26 L;
  - three Jetson edges: +₹0.27–1.02 L;
  - VPS: +₹0.43 L;
  - DIY becomes ₹17.9–19.7 L against vendor ₹19.7 L: **0–9% cheaper**;
  - per added site: ₹2.0 L + ₹0.30–0.56 L (board) + ₹0.09–0.34 L (edge) = **≈₹2.4–2.9 L**, before any radio.
- **Fix:** Replace "is ~19–21% cheaper (D2b-style ₹16.0 L vs vendor ₹19.7 L at 5 years; ₹22.6 L vs ₹28.8 L at 10)" with "is ~19–21% cheaper on the model's prices but only 0–9% after pricing installed boards, Jetson edges and a VPS. Outdoors DIY delivers zone counts while the vendor quote assumes per-bay sensors, and the ~200-bay total is an estimate". In the Conclusion, replace "about ₹2 L a site" with "about ₹2.4–2.9 L a site plus any uplink radio".

## P16 — MAJOR — The fault-injection suite that gates Phase 1 is never listed

- **Location:** Anchor: "15-row fault-injection suite". Gate A: "fault suite F1–F15 with zero FREE shown".
- **Problem:** Gate A cannot be run from the report. The faults, injection methods and maximum detection times exist only in the notes.
- **Evidence:** `depth_precision_acceptance.md` Q7, fault catalogue table.
- **Fix (insert after "…recovery and re-confirmation**."):** "The suite, with maximum detection times: F1 frozen frame (10 s); F2 black video (10 s); F3 camera moved 2–5° (30 s, grey until polygons are re-registered by a person); F4 lens dirt or defocus (sharpness trend, hours); F5 RTSP drop or decode errors (5 s); F6 clock shifted ±2 min (1 min); F7 uplink pulled (lease TTL); F8 old event batch replayed (discarded by seq); F9 edge `kill -9` (all UNKNOWN until re-confirmed); F10 core stopped (lease TTL); F11 board unplugged (board stale timer); F12 deliberately worse model (canary replay before rollout); F13 stream settings changed (checked on reconnect); F14 scooter in car bay or straddling car (both bays OCCUPIED); F15 wrong guard 'free' (expires at the next sensor decision or ≤10 min)."

## P17 — MAJOR — The Tier 2 go/no-go correlation threshold does not deliver the contract

- **Location:** Car-bay recommendation anchor: "If correlation is ≥0.3 the sensor does not buy enough". Decision 2: "correlation well below 0.3".
- **Problem:** With each witness at 1%, the joint false-free is 1e-4 + ρ × 0.0099. At ρ = 0.2, still "below 0.3", the joint rate is 2.08 per 1,000, which fails the 1/1,000 two-witness contract the Tier 2 spend is meant to buy. The trial's error counts (~10 single-witness errors in ≤960 events) cannot estimate ρ that precisely. Only the known-occupied soak on the trial bays can.
- **Evidence:** `depth_car_bay_sensing.md` §6 table (ρ = 0.2 gives 2.08 per 1,000). `depth_precision_acceptance.md` Q5 (measure β on soak intervals). Recomputation: ρ ≤ (0.001 − 0.0001) ÷ 0.0099 = **0.09** for 1/1,000 and ≤0.19 for 1/500.
- **Fix:** Replace "If correlation is ≥0.3 the sensor does not buy enough" with "Tier 2 meets the 1/1,000 contract only if the measured error correlation is ≤≈0.09 at 1% per witness (≤≈0.19 for 1/500). It is measured on the trial bays' known-occupied soak intervals, not on the few hundred free events. Above ≈0.2 the second witness does not buy the contract." In Decision 2, change "well below 0.3" to "≤≈0.09".

## P18 — MINOR — Board legibility arithmetic and cell width do not hold

- **Location:** Anchors: "enough for a 6-second read-and-decide at ≤20 km/h" and "SPACE / FEW / FULL". Also "≤4 characters per cell".
- **Problem:**
  - The note's own table needs 33 m at 20 km/h (6 s × 5.56 m/s). The conservative reading distance is 29 m, which covers ≤17 km/h (5.2 s at 20 km/h).
  - "SPACE" is 5 characters, in cells sized for 4 ("FULL", "FEW", "--", "150").
  - IRC's line spacing is not met with 14-px glyphs in 16-px rows (2 px apart). The note's mitigations were dropped.
- **Evidence:** `depth_gate_board.md` §1 inferences (distance table; "4 characters per cell"; "4S line spacing… not met").
- **Fix:** Replace "enough for a 6-second read-and-decide at ≤20 km/h" with "enough for a 6-second read at ≤17 km/h conservatively, or ≤30 km/h at MUTCD's index". Replace the band word "SPACE" with a ≤4-character word (e.g. "OK"). Add: "14-px digits in 16-px rows miss IRC line spacing: use a 10–12 px header row, colour-separate rows, or go to 6 × 4 modules if the drive test shows rows running together."

## P19 — MINOR — Edge sizing and cabling predate the recommended two-wheeler hybrid

- **Location:** Anchor: "≈40–46 dedicated views".
- **Problem:** The 40–46 views come from D2c (18 2W count views). The recommended hybrid adds 26–38 per-stall cameras to the 26 car-bay cameras: 52–64 views + 3 ramp cameras, ≈88–100 inferences/s, not 82. Two Orin Nano Super boxes still fit (≈44–50 inferences/s each against ≈95/s after pre/post, ~46–53%), but the number shown is stale. The "~1,380 m" of cable is D2b only; the hybrid's 26–38 cameras at 30–40 m each add roughly 0.8–1.5 km.
- **Evidence:** `depth_streams_edge_latency.md` Q11 (46 views); `depth_two_wheeler_exactness.md` Q7 hybrid (26 + 12 contingency cameras; 30–40 m Cat6 each).
- **Fix:** Replace "≈40–46 dedicated views plus three ramp cameras is inference-bound at ≈82 inferences/s" with "≈52–64 dedicated views (26 car-bay + 26–38 stall cameras) plus three ramp cameras is inference-bound at ≈88–100 inferences/s"; keep the two-box verdict. Change "~1,380 m of cable" to "~1,380 m for car bays and ramps, plus ~0.8–1.5 km for stall cameras".

## P20 — MINOR — Several cost-table figures are internally inconsistent

- **Location:** 2W table row (f): "≈706–2,115". Tier 2 row: "≈₹3.7–8.1 L". Checklist: "AMC ≤₹30/bay/month". DIY BOM: "25 across-aisle car-bay cameras".
- **Problem:**
  - 706–2,115 × 304 = ₹2.15–**6.43** L, so the per-place range matches the contingency total, not ₹5.11 L.
  - The 2W costs are ex-GST and exclude labour, while the TCO's DIY lines are GST-inclusive.
  - The Tier 2 range omits the TF-Luna high end (₹1.11 + 6.86 = ₹7.97 L at the low end of cameras, up to ₹9.0 L).
  - The vendor witness-2 trigger is ₹3,000/slot in one place and ₹3–3.5k in another; AMC ≤₹30/bay/month is 12% a year of ₹3,000, outside the 5–10% bands.
  - D2b prices 25 car-bay cameras while the design uses 26.
- **Evidence:** recomputation shown; `depth_two_wheeler_exactness.md` Q7 ("ex-GST and before in-house labour"); `depth_car_bay_sensing.md` §10.
- **Fix:** Change "≈706–2,115" to "≈706–1,681 (≈2,115 with contingency cameras)" and add "ex-GST, labour excluded". Add "(≈₹9.0 L with TF-Luna)" to the Tier 2 range. Use one trigger: "≤₹3,000/slot all-in with open data and AMC ≤10%/yr".

## P21 — MINOR — Two different electricity tariffs are used

- **Location:** Board table: "capex + ~₹5.5k/yr electricity". TCO footnote: "power at ₹4.60/kWh".
- **Problem:** The board's running cost assumes ₹9/kWh; the TCO assumes ₹4.60/kWh. Neither states which tariff a university connection pays.
- **Evidence:** `depth_gate_board.md` §9 ("≈ ₹5.5k/yr electricity (at an assumed ₹9/kWh)"); `depth_tco_vendor.md` Q3.
- **Fix:** Add to the board footnote: "Electricity assumes ₹9/kWh (≈600 kWh/yr). At the TCO's ₹4.60/kWh it is ≈₹2.8k/yr. Confirm AU's tariff."

## P22 — MINOR — The 97.5% "occupancy accuracy" example counts arrivals as late departures

- **Location:** Anchor: "3 transitions per bay per 10-hour day".
- **Problem:** "Reports every departure five minutes late" delays only departures. At the report's ~1.5 departures per bay per day that is 7.5 min wrong in 600, i.e. **98.75%**. 97.5% needs every transition delayed, or 3 departures a day. The rhetorical point survives either way, but the arithmetic does not match the stated scenario.
- **Fix:** Replace "(3 transitions per bay per 10-hour day × 5 min = 15 min wrong in 600)" with "(1.5 departures per bay per 10-hour day × 5 min = 7.5 min wrong in 600, i.e. 98.75%; 97.5% if arrivals lag too)".

## P23 — MINOR — The phased plan has no team size or effort per phase (audit flagged this)

- **Location:** "Phased plan with pass/fail gates".
- **Problem:** A student team cannot staff Phases 0–2 from the table. The notes contain the effort figures, but they are scattered or dropped.
- **Evidence:** `audit_evidence.md` §C ("No effort estimate or team size"). Notes give:
  - audits: 17–25 h (`depth_precision_acceptance.md` Q4);
  - 2W installation: 80–200 h (`depth_two_wheeler_exactness.md` Q7);
  - self-hosted core setup: 40–60 h; Firestore setup: ~20 h (`depth_backend_fleet.md` Q5);
  - commissioning and ground truth: 50–100 h (`depth_tco_vendor.md` Q3);
  - fleet operations: 4–8 h/month (`depth_backend_fleet.md` Q5).
- **Fix:** Add a column "Effort (person-hours)": Phase 0 ≈20–40 (benchmark, surveys, quotes); Phase 1 ≈150–250 (core 40–60, ground truth 50–100, pilots and trial); Phase 2 ≈150–300 (install, 2W paint and cameras 80–200, audits 17–25 with a crop UI); steady state 4–8 h a month plus the daily 20-bay audit.

## P24 — MINOR — Interface specifics a builder needs were dropped (topics, payload, event envelope, override expiry)

- **Location:** "One day-one topology with a single source of truth" and "Sun, heat and a controller that owns the stale timer". Anchor: "carrying a sequence number, per-cell values and a quality flag".
- **Problem:** The notes specify:
  - the MQTT topic tree (`au/parking/v1/site/uc/board/gate1/state`, engine status, board status, override, config);
  - the board payload (`seq`, `ts`, `hb_s`, `cells{v,q}`);
  - the JSON event envelope (`v`, `event_id`, `ts_edge`, `prev`, `confidence`, `evidence{window_s,frames,sources}`, `config_sha`);
  - override expiries: liberal "free (guard)" ≤10 min or until the next sensor decision; conservative overrides auto-expire at end of day.

  The report keeps only prose ("expires within minutes"). The envelope also lacks `expires_at`, which the lease needs.
- **Evidence:** `depth_gate_board.md` §5 (topics and payload); `depth_backend_fleet.md` Q8 (envelope and key columns); `depth_precision_acceptance.md` Q7 (override rules).
- **Fix:** STRUCTURAL. Add an "Interfaces" appendix reproducing the topic tree, board payload, event envelope (with an added `expires_at` on `bay_state` FREE) and override expiry rules from those notes.

---

## Arithmetic verified as correct (no action)

- **Capacity:** 49 + 47 = 96; 2W 122 + 182 = 304 (99 + 146 = 245; 144 + 211 = 355); group sums; ECS 96 + 304 × 0.25 = 172; footprint 96.6 × 36.6 ≈ 3,540 m².
- **Exact binomial table:** 299/473/628/1,049; 1,497/2,371/3,146/5,254; 2,995/4,742/6,294/10,511, all recomputed exactly.
- **SPRT:** p₀ 0.25%, p₁ 1%, α = β = 0.05: accept at 390.1 → 391.
- **Rule of three:** ≈21,000 for 7 strata.
- **Weekly false frees:** 0.9/1.8/9 per six-day week; ESS ≈1,010 from 19,200 marks at ρ = 0.9; 17–25 h audit effort; ≤0.25 per 1,000 bay-hours from 11,880 h.
- **Common-cause table:** β-table values (1.0e-4, 2.98e-4, 1.09e-3, 5.05e-3) and gains; correlation form 2.08 per 1,000.
- **Decode and inference table:** S1 86 (I-frame weight 2.5), S2 171, S3 536, S5 186, S6 926, with percentages; inference 56/s ≈59%; 20 × 4 Mbps = 63% of 128 Mbps.
- **Backend:** Lightsail $12 → ₹1,324; Convex ₹2,758; DO ₹552; Supabase/Firestore ≈8×.
- **Cost tables:** V1/V2/V3 5- and 10-year totals; D1–D3 5-year totals; D2b-R; ₹630/slot rule; reconciled D2b ₹7.7–8.7 L / ₹11.0–12.7 L; SSIP effect.
- **Board:** BOM ₹46,030–72,780; signage ₹0.78–1.25 L.
- **Ramps:** frames per crossing 1–4 at 2 fps and 7–27 at 12 fps; 2W pilot 7–13 days.
- **Paint:** ₹0.55–0.95 L.
- **Lens geometry:** 13 m at ±40°; 10.2 m at 86°/5.5 m; 137° fisheye.
