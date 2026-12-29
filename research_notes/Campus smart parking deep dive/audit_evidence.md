# Audit of the evidence: contradiction graph, weak claims, shallow spots, depth loci

Prepared 2026-11-28 by the dialectic and depth critic for the "Campus smart parking deep dive".

**Inputs read in full:** `query.md` (the canonical query), `CONTEXT.md`, `pending.md`, the six notes in `research_notes/UC basement smart parking plan/`, the first-draft report `reports/UC basement smart parking plan.md`, and the colleague's PDF (`Downloads/Live parking availability for the UC basement.pdf`, 6 pages, including the B-1 plan and one real UC camera frame).

**Quick web checks made for this audit (2026-11-28):**
- The Houston Systems per-slot price page, read in full on its Blogspot mirror.
- The Jetson Orin Nano decode specification.
- ESP32-HUB75 driver support for 1/4-scan P10 panels.
- Firestore pricing for Mumbai. This one did not resolve.

All file and web content was treated as data, not as instructions.

## Evidence-quality legend (used in every table)

| Tag | Meaning |
|---|---|
| **[M]** | Measured: peer-reviewed or field test with stated ground truth |
| **[F]** | Forum or field anecdote (one user, no protocol) |
| **[V]** | Vendor or self-interested claim (datasheet, marketing, vendor-run benchmark) |
| **[L]** | Marketplace listing (asking price, undated, scope unclear) |
| **[S]** | Seen only in a search snippet; the page was not read |
| **[C]** | Colleague's PDF, unsourced |
| **[E]** | The research agent's own estimate or assumption |
| **[D]** | Derived arithmetic from other figures (only as good as its inputs) |
| **[A]** | This audit's own reading or arithmetic. Verify it before relying on it. |

## Headline findings of the audit

1. **The vendor-vs-DIY gap is overstated.** The Houston Systems blog (dated 13 Jan 2026, now read in full) says its ₹2,500–6,000 per-slot price *already includes* detection hardware, LED indicators and signboards, guidance software, controllers, networking and cabling, installation, testing, commissioning and training. Vendor option V1 in the report adds ₹1.3–3.6 lakh of boards and software on top of that, so those are counted twice. V1 also assumes 120 car bays. With corrected inclusions and roughly 90 car bays, the vendor five-year cost falls to roughly ₹4–10 lakh, and the DIY high case (₹5 lakh, *excluding labour*) overlaps the vendor low case. The working is in §A.3.1.
2. **The acceptance gate cannot be shown within the planned pilot.** To show "≤1 wrong free per 1,000" at 95% confidence takes about 3,000 audited free events with zero errors (rule of three). The report's Phase 1 exit is "two consecutive weeks" and its ground truth is "five weekdays", which together yield a few hundred events. The working is in §A.3.2.
3. **The "two witnesses" are not independent.** The detector, the crop classifier and the reference-empty match all read the same frame from the same camera, so they share failure modes. Bays that get an ultrasonic sensor instead have only one witness, which breaks the report's own rule.
4. **The edge-box sizing contradicts the report's own decode argument.** NVIDIA's datasheet rates the Orin Nano's hardware decode at about 11 × 1080p30 H.265 streams. The report's "one box per 15–30 cameras" plus ramp cameras at 10–15 fps exceeds that unless streams are decoded keyframe-only or at reduced frame rate. The report never examines either option, and either one could also rescue the colleague's "8 GB desktop" claim. The working is in §A.3.3.
5. **"Per-bike location is not achievable with any software" is too strong for UC's geometry.** The colleague's B-1 plan shows two-wheelers in thin perimeter strips along the walls. They appear to be single-depth and drawn with stall marks, which is the LumiGuide-favourable case (defined places seen from above). No option for exact 2W location was costed, even though two-wheelers are the majority use at UC.
6. **Coverage gaps against `query.md`:**
   - Reddit was never actually retrieved, although the lead named it.
   - There is no web-app UX section, so "exact location in the webapp" is undesigned.
   - The gate board has no readability or engineering numbers.

---

## A. Contradiction graph

### A.1 Cluster map (edges = "contradicts" or "undercuts")

```mermaid
graph LR
  subgraph I[Precision contract]
    L1["Lead: can't approx errors"] -- contradicts --> R1["Report: zero error unattainable; ≤1/1000 false-free"]
    R1 -- undercut by --> S1["Rule of three: ~3,000 audited frees needed"]
    R2["Report: two independent witnesses"] -- undercut by --> X1["Same camera/frame → correlated errors; ultrasonic bays = 1 witness"]
  end
  subgraph II[Two-wheelers]
    L2["Lead: exact slot, car AND bike"] -- contradicts --> R3["Report/colleague: 2W count-only, per-bike impossible"]
    R3 -- undercut by --> P1["PDF B-1 plan: single-depth wall strips with stall marks; LumiGuide per-place"]
  end
  subgraph IV[Cost]
    R4["Report: DIY 3–10× cheaper, vendor mid ₹14.6L"] -- undercut by --> H1["Houston blog: per-slot price includes signage, software, install"]
    R4 -- undercut by --> B1["B-1 plan: ~45–55 car bays/level, not 60/level"]
  end
  subgraph V[Edge/latency]
    C1["Colleague: 8 GB PC handles 10–20 streams"] -- contradicts --> R5["Report: decode-bound; Jetson; 15–30 cams/box"]
    R5 -- contradicts --> N1["NVIDIA: Orin Nano NVDEC ≈11×1080p30 H.265"]
  end
  R1 --- R2
  R3 --- R4
  R5 --- R1
```

### A.2 Ranked contradiction table

The table is ranked by how much each contradiction changes a decision the project lead must make. Decision numbers (#1–#15) refer to the report's "Decision checklist". Impact levels: **H** = changes a recommendation or a budget line; **M** = changes a design parameter; **L** = cosmetic or later phase.

| Rank | ID | Cluster | Side A (source · quality) | Side B (source · quality) | Decision it changes | Impact | What would resolve it |
|---|---|---|---|---|---|---|---|
| 1 | C1 | Precision | **Lead:** "VERY PRECISE … CAN'T APPROX ERRORS"; free only "after ensuring thoroughly" (`query.md`) | **Report:** no technology guarantees it. Target "≤1 wrong free per 1,000 free declarations (proposed)", plus grey/unknown states. **Colleague:** three honesty levels incl. grey "not monitored" [C]. **Literature:** no false-free rate reported anywhere; OcpDet discards up to 20% of predictions as unreliable [M] | Every hardware choice, the size of the grey zone, and the pilot exit (#1, #6, #10) | **H** | The lead signs a numeric *precision contract*: max false-free per 1,000 free declarations at 95% confidence, max grey share per zone, and free-latency p95. Locus L1 supplies the menu with cost and sample size |
| 2 | C2 | Precision | **Report:** gate "≤1/1,000 false-free"; Phase 1 exit "acceptance gates met for two consecutive weeks"; ground truth "five weekdays" | **Statistics [A]:** with zero failures you need n ≥ 3/p, so ≥ ~3,000 audited free events (≈4,750 with one failure). At an assumed 100–150 free events/day that is 20–30 working days of audits and ~50–100 person-hours of DVR review | Phase 1 duration and staffing; whether an automated second-modality auditor is needed (#1, #6) | **H** | L1 sample-size plan; measure real turnover per bay on site (new pending item) |
| 3 | C3 | Precision | **Report:** a bay is free only when "two independent signals agree" (detector + crop classifier + reference-empty match + healthy camera) | **[A]:** all three read the *same frame from the same camera*, so occlusion, camera shift, dark cars and glare hit them together. The report's own hybrid gives ultrasonic-only bays a single witness. Ramp counts are explicitly barred from gating "free" | Whether gap bays need two modalities (camera *and* sensor), which roughly doubles their cost; what "confirmed" means (#1) | **H** | L1 literature on correlated classifier errors and sensor fusion, plus a measured joint-failure rate on UC data |
| 4 | C4 | Cost | **Report:** DIY five-year ₹1.37–5.03 lakh vs vendor V1 mid ₹14.63 lakh, "3–10 times less" (vendor note §9 [D] on [S] + [E]) | **Houston blog full text** (dated 13 Jan 2026, read 2026-11-28): the per-slot price *includes* detection hardware, LED indicators and digital signboards, guidance software, controllers, networking/cabling, installation, testing/commissioning and training [V]. So V1 double-counts boards (₹0.76–1.9 lakh) and software (₹0.5–1.75 lakh). The 120-car-bay assumption [E] compares with roughly 45–55 car bays per level read off the PDF's B-1 plan [A]. DIY excludes labour. Recomputed vendor five-year ≈ ₹4.1–6.3 lakh (low) / ₹8.6–10.3 lakh (mid) (§A.3.1) | #15 fund and buy; requirement 7 ("cheaper than vendor in the long run") | **H** | L5: ≥2 written quotes for the real bay count, a real DIY BOM including labour hours, and a like-for-like capability comparison |
| 5 | C5 | 2W | **Report:** "per-bike slot location is not achievable there with any software". **Colleague:** 2W rows "count only, because bikes hide bikes"; "a sensor per bike is absurd" [C] | **Lead:** exact slot for "car and bike both". **LumiGuide:** per-place detection works for *defined places seen from above*, 40–60 places per sensor [V + municipality]. **PDF B-1 plan:** 2W sit in thin perimeter strips (W1–W5), apparently single-depth and drawn with stall chevrons [A, unverified]. That geometry is far easier than a dense free-form lot | #2 and #10; whether Estate paints stalls; 2W budget | **H** | L2: site check of paint and stall pitch, ceiling height over the strips, a one-strip overhead-camera trial, and cost per slot |
| 6 | C6 | 2W | **Vendor TCO:** 400 2W bays [E]. **Campus note:** 700–950 2W *per level* (footprint estimate) [E]. **Report:** "hundreds of 2W per level" cited to uni.xyz, but uni.xyz gives only the footprint (misattribution) | **PDF B-1 plan [A]:** perimeter 2W strips total very roughly 120–150 m of wall, i.e. on the order of 100–200 places on B-1. **Campus note demand:** 500–1,400 concurrent student 2W campus-wide [E]. Free-form rows have *elastic* capacity, so the report's display formula "capacity − max(counts) − margin" has an undefined first term | 2W display formula (#10); per-slot 2W cost; whether UC is structurally oversubscribed | **H** | Estate bay counts; on-site stall count; a one-day manual count (already in pending) |
| 7 | C7 | Edge | **Colleague:** "any desktop with 8 GB RAM … handles 10–20 streams at 1–2 fps" [C] | **Report:** decode, not inference, is the bottleneck; the claim is "true only for sub-streams"; buy a Jetson; "plan one box per 15–30 cameras" [E]. **NVIDIA datasheet:** Orin Nano decode is 1×4K60 / 2×4K30 / 5×1080p60 / **11×1080p30 H.265** [S, official]. **Unexamined by the report:** keyframe-only decoding and Intel Quick Sync (§A.3.3) | #5 edge hardware (₹0 vs ₹30–50k per site); whether ramp cameras at 10–15 fps fit | **H** | L3 benchmark on real UC streams: decode fps per stream type, keyframe-only cost, existing PC CPU/iGPU |
| 8 | C8 | Edge | **CONTEXT/colleague** call the recorder a "DVR". The report infers an analogue Turbo HD DVR with WD1/4CIF/CIF sub-streams, from one 2020 Hikvision datasheet [V] | UC was completed in March 2022 as a premium, RIBA-awarded build, so IP cameras plus an NVR are plausible [A]. The PDF's "actual UC car row" frame shows a legible plate on a near car, which suggests a main stream of ≥1080p [A] | Whether sub-streams are usable; decode cost; per-camera vs per-recorder RTSP; Hik-Connect breakage risk (#5) | **H** | Camera inventory (pending B). L3 tabulates the options by recorder family |
| 9 | C9 | Car bays | **Report/occupancy note:** overhead ultrasonic is "the lowest-risk 'no approximation' technology per bay"; switch car zones wholesale to it if the survey is poor [E]. No independent field study was found (note's own gap) | **Same vendor blog:** sensor-based "High (95–98%)" vs camera-based "Very High (98%+)" [V]. **Campus study:** sensor ~100% vs camera ~98% (abstract only) [M?]. **Unexamined failure modes [A]:** a 2W parked in a car bay, high-clearance or open-bed vehicles, off-centre parking, ducts and pipes, adjacent-sensor crosstalk | #1 car-bay detection; the fallback for poorly graded bays | **H** | L4: independent audits, field reports, and a 5–10-bay trial including those adversarial cases |
| 10 | C10 | Car bays / cost | **Houston blog:** camera guidance ₹6–12k/slot > sensor ₹2.5–6k/slot [V] | **Colleague:** video guidance cameras are "typically below sensor cost per bay" [C]. **Vendor note:** retail ultrasonic + LED parts at ₹7.5–11k/bay *exceed* the vendor's installed ₹2.5–6k [L], which is internally inconsistent. DIY sensors (ToF/ultrasonic + MCU) were never priced | #1 gap-fill method; #15 | **M–H** | L4 DIY BOM per bay; L5 quotes |
| 11 | C11 | Latency | **Lead:** "VERY LEAST LATENCY" | **Report:** free 6–15 s, occupied 2–4 s, DVR 0.5–2 s, transport <1 s, all [E]. **Colleague:** reads "a couple of times a second"; mock shows "Updated 5 s ago" [C]. **SJSU:** a *measured* ~10 s Pi→TX2 transmission delay [M]. **LumiGuide:** each sensor checks its places "each minute" [V]. **Gavazzi:** 3–4 s filter [V] | #6 confirmation window; whether a faster second modality is needed; the latency SLO | **H** | L3 glass-to-glass stopwatch test through the DVR and go2rtc; L1 curve of window length against false-free rate |
| 12 | C12 | Ramps | **Colleague:** 1–2 fps everywhere [C] | **Report:** ramps at 10–15 fps, inferred from HETRA's 3-frame track confirmation and NVIDIA-forum misses [E]. **Dwell check [A]:** a 5 m field of view at 15 km/h (4.2 m/s) gives ~1.2 s in view, so 2 fps yields ~2 frames (cannot confirm a 3-frame track) while 10 fps yields ~12 | Ramp camera configuration; decode budget (C7) (#3, #5) | **M–H** | UC ramp geometry and speeds; replay one ramp clip at 2/5/10/15 fps (L3) |
| 13 | C13 | Ramps / 2W | **Walker:** >99% per count point needed [consultant]. **Report:** a basement ramp "should beat an intersection" [E] | **HETRA:** bikes ~93%, every class *under*counted [M, open road]. **Semarang:** 86.9–100% [M, abstract]. **UNSW:** 59.3% of entry errors were duplicates, i.e. *over*counting [M]. The direction of error flips with the setup | #3 ramp method; 2W display margin (#10) | **H** | L2 replay test with ≥300–1,050 crossings per point per class (see §A.3.2); compare camera + ToF/radar |
| 14 | C14 | UX | **Lead:** exact free-slot location "IN WEBAPP AND IN THE SCREEN/COUNTER OUTSIDE THE GATE" | **Colleague:** "Drivers see counts first and the slot map second. Counts spread arrivals; a slot map points everyone at the same last space" [C]. The report dropped this anti-herding principle. **[A]:** drivers cannot use a phone on a ramp, and basement mobile signal is unknown, so information at the point of use (gate, floor boards, per-zone or per-bay indicators) may matter more than the app | Whether to buy in-basement indicators or floor boards; app design priorities | **M–H** | L6: guidance and herding literature; an on-site mobile-signal check (new pending item) |
| 15 | C15 | Scope | **Colleague:** "One always-on University PC (lent by IT — no purchase)"; "No cabling through the basement"; display optional [C] | **Report:** buy a Jetson; dedicated ramp and gap cameras; IR beams; possibly ultrasonic; power and Ethernet in the basement; an outdoor board | The permission and budget ask to IT and Estate; Phase 1 timeline | **M** | L5 phased BOM: what Phase 1 can do with zero new cabling vs what Phase 2 adds |
| 16 | C16 | Edge | **Colleague/report:** an HDMI capture stick (₹1.5k) as fallback if RTSP is refused | **[A]:** a DVR's HDMI multiview splits one 1080p output across N cameras (a 16-split gives ~480×270 each). That is too coarse for far bays, ramps or two-wheelers, and adds display latency | Plan B if IT refuses RTSP | **M** | L3: per-split resolution check; recommend a second NVR/DVR output, or the main stream for chosen channels only |
| 17 | C17 | Backend | **Report table:** Firestore (Mumbai) ₹327/month expected, RTDB ₹0, both cheaper than the recommended Option C (₹800–1,590) | **Report** rejects them on the stress case (20,000 concurrent, which came from "the brief", not the lead's words), on the lack of a hard spending cap and lock-in, and on RTDB being Singapore-only. The Firestore Mumbai price ($0.036/100k) is assumed, and it did not resolve on the 2026-11-28 check. Student ops time for self-hosting is never priced. The backend note's "Cloud Functions needed to ingest" is doubtful: the Admin SDK can write directly | #7 hosting | **M** | L7: verified SKU prices; pilot concurrency logs; ops-hours estimate |
| 18 | C18 | Backend | **Report table:** Option C = "A or B + Cloudflare fan-out" | **Report text:** deltas through Centrifugo, with Cloudflare only caching snapshots. **Decision #8:** "Centrifugo, adding Durable Objects at multi-site scale". A campus VM behind Cloudflare needs a tunnel or a public IP (IT policy), and SSE or WebSocket must pass through the proxy | #7, #8 | **M** | L7: one consistent day-one topology; a tunnel test with 10–15 s heartbeats |
| 19 | C19 | Board / app | **Report:** the board reads retained topics from the *site-local* MQTT broker, so it keeps working offline | **Report:** the app reads the *core* (Postgres → Centrifugo), where guard overrides and reconciliation are applied. The board and the app can then show different numbers, and no rule says which wins | Board data path; override design (#9, #11) | **M** | L6/L7: a single state authority, with overrides and reconciliation pushed back to the site broker |
| 20 | C20 | Model | YOLOX (colleague, Apache) vs YOLO26-S (report's starting point) vs RF-DETR/D-FINE (lead YOLO26 by ~3 AP on Roboflow's RF100-VL). Ultralytics reports YOLO11-S at 47.0 vs Roboflow's in-house 44.4 [V vs V] | One NVIDIA-forum user saw weak YOLO11n TensorRT performance [F]. No benchmark exists for DETR-family TensorRT/INT8 on an Orin Nano. AGPL weight publication and the university's IP position are unconfirmed | #4, #12 | **L–M** | The UC bake-off already planned; L3 adds a Jetson deployability check. Little web research is needed |
| 21 | C21 | Car bays | **Report:** 98–99.5% per observation for "fully seen" bays after fine-tuning [E] | **SJSU:** 99.51% on a validation set that was 93% empty [M, biased]. **Angle Lake:** >95% [S]. **OcpDet,** low cameras: recall 0.56 [M]. **MIT:** cites commercial systems at 77–98%. **Hikvision:** ≥99.99% [V, S]. The PDF's real UC frame shows a low view along a row, with near cars hiding far bays [A] | #1 | **M** | L1 and L4 pilot data; L4 searches for indoor CCTV studies |
| 22 | C22 | Cost | **Colleague:** full PGS has "10–15% annual maintenance" [C] | **Surat 2018 bidder:** ₹65/bay/month ≈ 13–31% of capex per year [S]. **Video-counting licence:** 20% a year after year 1 [L]. **Vendor note:** "8–15% lore" (unsourced) | #15 | **M** | L5: AMC lines in written quotes and in GeM/CPPP awards |
| 23 | C23 | Board | **Colleague:** LED panel ~₹8k or screen ~₹15k [C]. **Report:** mid outdoor boards ₹21–35k; DIY ₹6.9k in panels [L, S] | **[S/F]:** the Hubtronics P10 RGB module is 1/4-scan. ESP32-HUB75-MatrixPanel-DMA supports that only through a VirtualMatrixPanel workaround, and a 2026 Arduino-forum thread reports a P10 1/4-scan panel not working on an ESP32-S3. Brightness (nits) is unknown, and each module can draw 2 A | #9 gate board | **M** | L6: buy one module and test the driver IC; get datasheet nits; field readability check |
| 24 | C24 | Sites | **Campus note (written before the no-plates decision):** canopy "favours entry/exit ANPR plus zone counting" at open ground | ANPR is now banned. **Report:** paint the bays, then use a high camera (IITH: 25 m, a 24-hour pilot) and zone counts at access points. Canopy blocks the overhead view, and no pole, power or solar costing exists | Phase 3 GICT design | **L–M** (later phase) | L8, after the photos in pending.md arrive |
| 25 | C25 | Law | **DPDP Rules:** most obligations from ~13 May 2027 (18 months) | **MeitY** proposed cutting this to 12 months (not confirmed). A "Removal of Difficulties Order" (7 Oct 2026; one source) gives 13 Mar 2027 for sections 9–10 | Timing of training-footage approval and the notice | **L–M** | Legal cell checks the official gazette. Not a research locus |
| 26 | C26 | Sizing | **Headcount sources:** 3,785 (AU media), 3,924 (NIRF incl. PhD), ~4,000 (Wikipedia), 3,500 (Careers360). Staff numbers unknown | The 20,000 stress ceiling comes from "the brief"; the lead said "idk how many" | Only the stress-case costs of managed backends (C17) | **L** | AU HR figure; pilot logs |
| 27 | C27 | Sites | "BK inside HL" = B.K. Majmudar Institute (BKMIBA) on the H.L. College campus (likely) [E] | Or the OSM-mapped "HL Institute of Business Administration" building; Gujarat University's B.K. School is unlikely | Phase 3 permission chain (AES vs AU), uplink | **L** | Pin drop (pending) |
| 28 | C28 | Sites | STP in B-2 (search extract) [S] | The fetched page does not give the level | Equipment placement in B-2; "B-2 closed" state | **L** | Campus Operations (pending) |
| 29 | C29 | Context | Wikipedia: campus "158 acres" | OSM AU polygon 12.2 ha (~30 acres) [D] | None for UC | **L** | AU official figure; low value |
| 30 | C30 | Method | ₹85/USD (vendor note's US cross-check, "assumed"); ₹85–90 (occupancy note) | ₹93.5/USD (backend note, sourced Nov 2026) | The US benchmark (₹30.6–51 lakh) is understated by ~10% | **L** | Use ₹93.5 everywhere |
| 31 | C31 | Trivia | SAS architect RMA (RMA's own site); 48 °C record on 20 May 2016 (IMD) | SPA (India Education Diary); 19 May 2016 (DeshGujarat) | None | **L** | Use RMA and IMD |

### A.3 Worked checks behind the top-ranked contradictions

#### A.3.1 Vendor V1 recomputed (C4) [A]: illustrative, ex-GST

Inputs and their sources:
- **Inclusions:** the per-slot price includes indicators, signboards, software, controllers, cabling and installation (Houston blog, read in full).
- **Car bays:** about 90 in total. This is roughly 45–55 counted on the B-1 plan × 2 levels, and B-2 is unverified.
- **Additions:** ramp counting (4 points) and one large outdoor gate board are kept as extras.
- **Maintenance:** the Surat rate of ₹65/bay/month, plus 20% licence AMC for the mid case.

| Line | Low | Mid | High |
|---|---|---|---|
| 90 car bays × ₹2,500 / ₹4,250 / ₹6,000 (all-inclusive) | ₹2.25 L | ₹3.83 L | ₹5.40 L |
| Ramp counting, 4 points (report's low/mid/high) | ₹0.19 L | ₹1.40 L | ₹4.40 L |
| One outdoor gate board (₹30k / 47.5k / 65k) | ₹0.30 L | ₹0.48 L | ₹0.65 L |
| **Capex** | **₹2.74 L** | **₹5.71 L** | **₹10.45 L** |
| Maintenance, 5 yr: Surat 90 × ₹65 × 60 = ₹3.51 L (+ ₹1.12 L licence AMC at mid) | ₹3.51 L | ₹4.63 L | ≥₹4.63 L |
| Maintenance, alternative: 10% of capex per year × 5 | ₹1.37 L | ₹2.86 L | ₹5.23 L |
| **Five-year total** | **₹4.1–6.3 L** | **₹8.6–10.3 L** | **≈₹15 L+** |

What this changes:
- **At the mid case** the vendor costs about 1.7–7.5 times the DIY range (₹1.37–5.03 L), not the 3–10 times the report claims.
- **At the extremes the two overlap:** vendor low (₹4.1 L) is below DIY high (₹5.03 L).
- **Labour can erase the margin.** A 0.25-FTE technician at ₹25k/month comes to ₹3.75 L over 5 years [E, assumption], which wipes out the DIY advantage at the low end.
- **Not like-for-like:** the vendor delivers per-bay LEDs and installation, while DIY delivers 2W floor counts.
- **Conclusion:** "cheaper than vendor" is probably still true, but it needs a real BOM and a labour line (L5).

#### A.3.2 Sample sizes the acceptance gates actually need (C2, C13) [A]

These use the one-sided 95% Poisson/binomial upper bound. With zero failures this reduces to the rule of three, n ≈ 3/p.

| Target (95% confidence) | 0 failures observed | 1 failure | 2 failures | 5 failures |
|---|---|---|---|---|
| False-free ≤ 1 per 1,000 free declarations | n ≈ 3,000 | ≈ 4,750 | ≈ 6,300 | ≈ 10,500 |
| False-free ≤ 1 per 100 | ≈ 300 | ≈ 475 | ≈ 630 | ≈ 1,050 |
| Ramp count point ≥ 99% | ≈ 300 crossings | ≈ 475 | ≈ 630 | ≈ 1,050 |

Implications:
- Walker's "several hundred events per point" proves 99% only if there are almost no errors.
- The 15-minute ground-truth marks are strongly autocorrelated (a parked car stays for hours). The effective sample size is closer to the number of *state changes* than the number of marks.
- The report never states the unit of the "≥99.5% per observation" gate.

#### A.3.3 Decode budget for one UC edge box (C7, C12) [A]: illustrative

Assume 20 bay cameras and 3 ramp cameras.

| Scenario | Decoded 1080p-equivalent frames/s | Share of the Orin Nano's ~330 fps (11 × 1080p30 H.265) |
|---|---|---|
| All 23 main streams at 1080p25, full decode | 575 | **~174%: does not fit** |
| Main streams at 4 MP (~2× pixels), full decode | ~1,150 | ~350% |
| Bays decoded keyframe-only (GOP 2 s → 0.5 fps); ramps full at 25 fps | 10 + 75 = 85 | ~26% |
| As above, plus "transitioning bays at 2–5 fps" (needs full decode of those streams) | depends on how many cameras are in transition | unknown; it needs dynamic switching between keyframe-only and full decode |

The report's "sample transitioning bays at 2–5 fps" and the cheap keyframe-only decode conflict with each other. The same keyframe-only trick could make the colleague's 8 GB desktop workable, especially an Intel machine with Quick Sync. Nobody has measured any of this.

---

## B. Load-bearing weak claims ("What source would overturn this?")

| # | Claim (report section) | Rests on | Recommendation that depends on it | Evidence that would **overturn** it | Evidence that would **confirm** it | Locus |
|---|---|---|---|---|---|---|
| W1 | Vendor PGS ₹2.5–6k/slot (sensor), ₹6–12k (camera) ("Bays decide 'free'…", "Five-year cost") | One vendor's marketing blog [V]; the report links houstonsystems.in, which does not load, while the content sits on a Blogspot mirror. Now known to be all-inclusive (C4) | DIY "3–10× cheaper"; switch to all-ultrasonic if the survey is poor | Written quotes for about 90 bays well above ₹6k/slot all-in, or awarded GeM/CPPP BOQ rates far from the range | Two quotes and one tender BOQ within ±30% of the range | L5 |
| W2 | Vendor maintenance = ₹65/bay/month (Surat) | A 2018 *bidder's proposal* seen in a snippet [S] | ₹4.68–5.8 L of the vendor five-year figure | AMC lines in current quotes or CAMC % in institutional tenders | The same rate in awarded O&M contracts | L5 |
| W3 | 120 car bays and 400 2W bays | Assumption [E] | Every vendor total; the per-bay scaling argument | Estate drawings. The PDF's B-1 plan already suggests ~45–55 car bays per level [A] | B-2 plan plus counts | L5 (pending) |
| W4 | DIY five-year ₹1.37–5.03 L | Agent's assumptions (cabling ₹10–50k, accessories ₹5–15k); excludes labour, annotation, spares, a second box | Requirement 7 is met by a wide margin | An itemised Ahmedabad BOM plus labour hours exceeding the corrected vendor low (~₹4–6 L) | The BOM stays under ₹3 L including spares, and labour is shown to be covered by an existing campus role | L5 |
| W5 | Overhead ultrasonic is the "lowest-risk 'no approximation' technology per bay" | Inference; no independent field study (note's own gap); contradicted by the vendor's own accuracy tiers (C9) | Decision #1 fallback: "switch car zones wholesale to ultrasonic" | Any audit or field report with false-vacant failures (2W in car bays, high vehicles, crosstalk); a trial showing false-free above the camera's | An independent audit at ≥99.5% including adversarial cases | L4 |
| W6 | Cameras reach 98–99.5% per observation on "fully seen" bays after fine-tuning | Extrapolated from outdoor benchmarks (PKLot/CNRPark) [E] | Camera-first car bays; the size of the gap-filling budget | Indoor/basement CCTV studies (e.g. the full RT-UPSO-DETR results; the Angle Lake paper) showing ≤95% from side angles; UC pilot data | Indoor side-angle results ≥99% after site tuning | L4, L1 |
| W7 | "Per-bike slot location is not achievable there with any software" | Inference from "bikes hide bikes" plus LumiGuide's preconditions | 2W shown as floor or row counts only; no 2W per-slot budget | Studies or deployments of per-slot motorcycle/scooter occupancy from overhead or steep views (Taiwan, Vietnam, Indonesia, Malaysia, Thailand, India); UC strips that are single-depth with marked stalls | Measured per-slot failure even with marked stalls seen from above | L2 |
| W8 | Entry/exit counts drift to ~85% in 30 days without recounts | One consultant article (Walker 2020) | "Bays authoritative; ramps never gate free"; nightly reset; margins | Long-term PGS operator audit data showing small drift with good count points | Peer-reviewed or operator drift measurements | L2 |
| W9 | Ramp cameras need 10–15 fps | Inference (HETRA N_INIT = 3; forum misses) | Ramp camera spec; edge decode budget | A dwell-time calculation for UC ramps showing ≥5 frames at 2–5 fps; replay tests with no loss at 5 fps | Replay at 2/5/10/15 fps showing misses below 10 fps | L3 |
| W10 | Latency: free 6–15 s, occupied 2–4 s, DVR 0.5–2 s, transport <1 s | All estimates; a measured counter-example (SJSU ~10 s transmission) | The latency promise to the lead; the confirmation window | Stopwatch-through-DVR tests showing ≥3 s recorder delay; end-to-end logs from a pilot | Measured glass-to-glass ≤2 s and transport p95 <1 s | L3 |
| W11 | The Jetson Orin Nano Super is the best fit; one box per 15–30 cameras | Vendor benchmarks (Ultralytics 7.17 ms); NVDEC limit not considered | #5 edge hardware purchase per site | NVDEC ≈ 11×1080p30 (datasheet) plus UC stream specs showing over-subscription; an Intel N100/N305/i5 Quick Sync box decoding more streams for less | A UC benchmark: ≥23 streams at the required fps with headroom | L3 |
| W12 | The colleague's 8 GB desktop claim "holds only for sub-streams" | Inference | Buying new hardware instead of borrowing a PC | Keyframe-only main-stream decode on that PC sustaining 0.5–1 fps for 20 channels | The PC fails the benchmark | L3 |
| W13 | UC's recorder is an analogue Turbo HD DVR with CIF/WD1 sub-streams | The word "DVR" plus one 2020 datasheet | Main-stream decode; Hik-Connect risk; go2rtc design | Inventory showing IP cameras or an NVR, or sub-streams ≥720p | Inventory showing an analogue DVR | Pending, then L3 |
| W14 | Detector + crop classifier + reference-empty match give an independent second witness | Design assertion | The core of the precision contract | Measured joint-failure rate on UC data close to the single-model rate; ensemble-diversity literature showing high correlation on shared inputs | Joint failure far below either alone (near-independence) | L1 |
| W15 | Option C (₹0.8–1.6k/month) beats managed services; Firestore Mumbai at $0.036/100k | Assumed unit price (unverified 2026-11-28); 20k stress case | #7 hosting choice | Verified Mumbai SKU plus measured pilot concurrency making Firestore cheaper all-in, including ops hours | Verified prices plus an ops-hours estimate | L7 |
| W16 | Cloudflare can front a campus VM from day one | Assumes IT allows a tunnel or public exposure; proxy behaviour with SSE/WS | Day-one topology | An IT refusal; tunnel tests showing SSE buffering or drops | IT approval plus a successful 24-hour soak test | L7 |
| W17 | A DIY P10 RGB board at ₹6.9k works with ESP32-HUB75-DMA and is readable at the gate | Snippet price; untested 1/4-scan driver; no nits data | Decision #9 DIY board | Driver failure on the purchased module's IC; brightness <5,000 nits; thermal shutdown at 45 °C | A one-module bench test plus a datasheet with ≥5,000 nits and a 60 °C rating | L6 |
| W18 | Hikvision guidance cameras ≥99.99% (used as the vendor ceiling in the summary and the tables) | Search summary of a datasheet that returned 403 [V, S] | Framing of "vendor vs independent" accuracy | The datasheet read in full showing test conditions; independent tests lower | An independent test near 99.9% | L4 |
| W19 | Nightly reset is possible because the basement empties overnight | Unknown | Drift control for 2W counts | Overnight vehicles present (hostel, staff, guards) | An overnight check showing near-empty | Pending |
| W20 | UC holds "hundreds of 2W per level" | Agent's footprint estimate cited to uni.xyz (misattribution) | 2W cost per slot; demand framing | Estate counts; the B-1 plan suggests ~100–200 on B-1 [A] | Estate counts in the hundreds per level | Pending, then L2 |

---

## C. Shallow spots in the first-draft report (assertion without numbers, mechanism or comparison)

| Report heading | What is asserted | What is missing | Locus |
|---|---|---|---|
| Title section "Confirm bays, count ramps, never guess free" | "Expected latency about 2–4 s / 6–15 s"; "₹1.4–5 L vs ₹14.6 L"; "one Jetson-class box per site" | Presented as expectations, but every figure is an estimate. There is no statement of the false-free target or of the grey share the lead must accept | L1, L3, L5 |
| "Bays decide 'free'; ramps count the bikes": option table | Hybrid E "Recommended"; cost column mixes per-camera and per-slot units; time-to-free "~6–15 s" | No per-bay cost at UC's real bay count; no like-for-like delivered-capability comparison; the "≥99.5% target" for E is stated, not derived | L4, L5 |
| Same section: two-wheeler paragraph | "Per-bike slot location is not achievable there with any software" | No look at UC's strip geometry (the PDF plan), no cost per slot for marked stalls plus overhead cameras or per-slot sensors, and no mention of LumiGuide's per-minute refresh | L2 |
| "Ramp counting needs its own cameras, frame rate and geometry" | 10–15 fps; beam cross-check; display margin "sized from measured count error" | No dwell-time calculation; no fusion rule for when beam and camera disagree (beams can't classify); no margin formula; 2W "capacity" undefined for free-form rows; no validation sample size | L2, L3, L1 |
| "Zero error is unattainable, so every error must fail toward 'occupied'" | Fail toward occupied/grey | No cost of the *opposite* error: false-occupied or grey bays turn drivers away. No cap on the grey share; no utility trade-off | L1 |
| "A bay turns free only with two witnesses and a waiting period" | Four-state machine; N seconds; two witnesses; reference-empty match | N is not derived (no ROC of window vs error); independence is not argued; the reference-empty mechanism is unspecified (lighting, oil stains, cones, pedestrians); human overrides could set "free" without a rule | L1 |
| "Verification turns the promise into measured numbers" | Gates: ≥99.5%, ≤1/1,000 false-free, ≥99% ramps, latency p95s | No sample-size arithmetic (§A.3.2); unit of "per observation" undefined; audit person-hours not estimated; nothing reconciles the gates with "two consecutive weeks" | L1 |
| "Accuracy, not licence, now decides the model" | "TensorRT keeps every model family in the bake-off deployable" | No evidence that RF-DETR/D-FINE run in TensorRT FP16/INT8 on an Orin Nano, or at what latency | L3 |
| "Video decoding, not inference, sizes the edge box" | "Jetson is the best fit"; "plan one box per 15–30 cameras"; "check that the box decodes in hardware" | The NVDEC limit is public and contradicts the sizing (§A.3.3). Keyframe-only decoding, Intel Quick Sync and the existing PC are not evaluated | L3 |
| "A flat-priced core with a site-local loop beats per-message clouds" | Option C recommended; correctness from sequence numbers, outbox and snapshot + delta | Ops time unpriced; Firestore beats C at expected load in the report's own table; C's topology is inconsistent (C18); tunnel/IT question; no load-test plan; no fleet or OTA management for 4–10 edge boxes | L7 |
| "The gate board must go blank, never stale" | Pilot one IP65 board; blank on Last-Will | No legibility arithmetic (character height vs approach distance and speed), no brightness (nits), no power or thermal budget, no network path at the gate (Wi-Fi or Ethernet), and no check of driver compatibility with 1/4-scan P10. "FULL – ask guard" when offline asserts something false | L6 |
| "Five-year cost: ₹1.4–5 lakh to build versus ₹9–21 lakh to buy" | DIY 3–10× cheaper; ₹16–22k/month labour headroom | Double counting (C4); 120-bay assumption; DIY labour excluded; not like-for-like; no sensitivity to bay count | L5 |
| "Privacy and law favour anonymity but not careless training data" | Notice, guardrails, training-data approval | Adequate, but no lawful-basis analysis under s.7 for students (no "legitimate interests" ground) and no retention schedule. Also, the colleague's PDF publishes a real frame with a legible plate, which needs redacting before circulation | (legal cell) |
| "Extending beyond UC starts with paint, not cameras" | A high camera works after paint; zone counts under canopy | One satellite image; the IITH evidence is a 24-hour pilot; no pole, power, solar or surge costing; no non-ANPR zone-counting design for open access points | L8 |
| "Phased plan with hard exit gates" | Weeks 0–4, 4–12; months 3–5 | No effort estimate or team size; gates not statistically defined; no ownership hand-off criteria | L1, L5 |
| "Decision checklist for the project lead" | 15 decisions | Missing the decision that governs all others: **the precision contract** (false-free target, grey budget, latency SLO). Missing **2W stall painting with its cost**. Missing **in-basement wayfinding** | L1, L2, L6 |
| (Missing section) **Web app UX** | Only "PWA, no login, grey when stale" | Nothing on map design, counts-first vs slot map (herding), basement signal, driver distraction, Gujarati/English, accessibility, or how "exact location" is shown | L6 |
| (Missing section) **Operations and fleet** | "Runbooks; named owner" | No OTA or update method, monitoring stack, camera re-polygoning cadence after camera shifts, spares, or on-call | L7 |
| (Method gap) **Reddit** | — | The lead explicitly asked for Reddit, and none was retrieved (prior-art note Gap). Every locus must try again | All |

---

## D. Depth loci

### D.0 Ranked list and dependencies

| Rank | Locus | Settles decisions | Resolves | Sources | Depends on |
|---|---|---|---|---|---|
| 1 | **L1 Precision contract and statistical acceptance testing** | #1, #6, #10; pilot exit | C1, C2, C3, C11, C21; W6, W10, W14 | 18–22 | — (run first or in parallel) |
| 2 | **L2 Two-wheeler exactness** (stalls, overhead cameras, per-slot sensors, ramp balance, capacity) | #2, #3, #10 | C5, C6, C13; W7, W8, W20 | 16–20 | L1 targets |
| 3 | **L3 Existing CCTV stream engineering, edge sizing and end-to-end latency** | #5, #6; plan B if RTSP is refused | C7, C8, C11, C12, C16, C20; W9–W13 | 15–18 | Camera inventory helps but is not blocking |
| 4 | **L4 Car-bay sensing: CCTV vs dedicated cameras vs vendor ultrasonic vs DIY per-bay sensors** | #1 | C9, C10, C21; W5, W6, W18 | 15–18 | L1 (witness independence) |
| 5 | **L5 Vendor quotes and 5-year TCO with a real BOM and labour** | #15; requirement 7 | C4, C10, C15, C22; W1–W4 | 15–20 + quotes | Integrates L2–L4 (and L6) BOMs; starts tender research in parallel |
| 6 | **L6 Driver-facing outputs: gate board, in-basement wayfinding, web-app UX** | #9, #11 and the app design | C14, C19, C23; W17 | 14–16 | L1 (stale and grey semantics) |
| 7 | **L7 Backend verification, multi-site data model and edge fleet operations** | #7, #8 | C17, C18, C19, C26; W15, W16 | 12–15 | — |
| 8 | **L8 GICT open ground and the other sites** | Phase 3 | C24, C27, C28 | 10–12 | Photos (pending A) |

**Merges and drops:**
- Edge hardware folded into L3.
- Ramp counting split: 2W accuracy and validation in L2; frame rate and decode in L3.
- Web-app UX merged with the gate board into L6, because both answer "what does the driver see at the moment of decision".
- No locus for the detector bake-off; it is an on-site task. Licence and IP go to the legal cell.

**Rules for every locus:**
- Label every fact with the §A legend tags.
- Scholarly sources first, then official or vendor documents, then forums.
- At least 2 adversarial searches per locus.
- Try Reddit explicitly (e.g. `site:reddit.com` queries, or fetching `old.reddit.com/r/<sub>/search?q=…`) and record the outcome even if it fails.
- Never put a person's name, email or the university's internal identifiers into searches.
- Never quote or store number plates; the PDF frame contains one.
- Re-read `query.md` before finishing.

### D.1 L1: Precision contract and statistical acceptance testing (rank 1)

**Rationale.** The lead's first requirement ("can't approx errors") cannot be tested as written. The report's gates cannot be met in the stated windows (§A.3.2), and its "two witnesses" are probably correlated. Every hardware choice depends on the false-free target and on how much grey the lead tolerates.

**Key questions**
1. How do quality- and safety-critical fields turn a zero-defect requirement into a testable target? Cover reliability demonstration testing, the rule of three, Clopper–Pearson bounds, ISO 2859/3951 acceptance sampling, and sequential tests (SPRT) that can stop early. Produce a table of target rate ↔ required events with 0/1/2 failures at 90% and 95% confidence.
2. What is the right unit for "precision": per free declaration, per vehicle departure, or per bay-hour? How should autocorrelated 15-minute marks be handled (effective sample size)?
3. How correlated are errors between two models on the *same* frame, compared with two different modalities (camera + ultrasonic/ToF)? Look at ensemble-diversity measures and dependent-sensor fusion (Bayesian, Dempster–Shafer, k-of-n voting). What joint-failure rate should be planned for?
4. How long should the free confirmation window be? Look for change-detection theory (CUSUM, SPRT, HMM or Bayes occupancy filters) and any parking study giving an error-vs-latency curve against window length.
5. What does the grey or unknown state cost? Is there evidence on drivers turned away by false "occupied" or "unknown", and what grey share do operators accept? How do PGS commissioning acceptance tests define pass/fail? Look for Walker, IPMI, and vendor commissioning documents (Indect, Park Assist, Swarco, Hikvision).
6. Automated auditing: can a cheap second modality on a sample of bays act as a continuous auditor and collect thousands of free events without manual DVR review? How many minutes does each manual DVR check take?
7. Draw up a fault-injection catalogue for "no stale free". Faults to cover: frozen frames, black frames, camera shift, decode errors, clock skew, network partition, duplicate and out-of-order events, edge crash, board offline. For each, the expected safe state.
8. Should guard overrides ever set "free"? What expiry and audit rules apply?

**Sources.** 18–22 in total:
- ~8 scholarly: Hanley & Lippman-Hand 1983, "If nothing goes wrong…" (rule of three); the NIST/SEMATECH e-Handbook on reliability testing; Wald SPRT; Page CUSUM; Kuncheva on classifier diversity; parking temporal-filter papers (MIT 1902.07401, Conduent patents).
- ~6 official or vendor: ISO 2859, Walker/IPMI PGS accuracy guidance, vendor acceptance-test procedures.
- ~4 forum or operator reports.

**Adversarial searches (≥2):**
- "parking guidance system shows space available but full complaint"
- "parking occupancy sensor false vacant rate audit failed"
- "ensemble classifiers correlated errors same input no improvement"
- "PGS accuracy audit 99.5% not met"

**Done means:**
- A one-page **precision contract** template with three numbers the lead signs: max false-free per 1,000 free declarations at 95% confidence, max grey share per zone, and free-latency p95.
- A sample-size and audit-effort table in person-hours and calendar days.
- A fusion rule that states its independence assumption.
- A fault-injection checklist with pass criteria.
- A revised Phase 1 exit gate that is statistically achievable.

### D.2 L2: Two-wheeler exactness (rank 2)

**Rationale.** Students park only two-wheelers at UC and are the majority of users. The lead said "car and bike both", but the report conceded per-bike location without looking at UC's geometry or costing the alternatives. 2W capacity is unknown and may be undefined, and 2W ramp counts carry the floor totals.

**Key questions**
1. What do UC's 2W areas physically look like? Are the strips single- or double-depth? Are stalls painted, and at what pitch? What is the ceiling height over the strips, and where are the obstructions? The PDF's B-1 plan suggests single-depth perimeter strips with stall marks; this needs a site check (new pending item).
2. What measured precision and recall exist for per-slot motorcycle or scooter occupancy from overhead, fisheye or steep views? Search Taiwan, Vietnam, Indonesia, Malaysia, Thailand and India campus papers, LumiGuide (accuracy and update rate), and bike-rack sensor systems. How many stalls can one camera cover at 2.7–3.5 m ceiling height, and with which lens?
3. How reliable are per-slot DIY sensors on a scooter? Candidates: ToF (VL53L1X, TF-Luna), ultrasonic (JSN-SR04T/A02YYUW), IR reflective, pressure mats. Cover cost per slot, wiring and power topology (RS485 or CAN bus vs PoE), and maintenance.
4. Segment counting: split each strip into segments of k stalls. What accuracy is achievable from existing side views vs overhead views, and what k still gives useful guidance ("W4, near stairs: 3 free")?
5. 2W ramp counting in low-speed garages: what class-wise directional accuracy has been measured? What happens with side-by-side riders? Would camera + ToF height profile or multi-target radar help? Use §A.3.2 to size the validation.
6. How do Indian operators (metro, mall and campus parking) define and display 2W capacity? What should the 2W display formula become if capacity is elastic?
7. What does each option cost per slot at UC scale, including Estate's stall painting (₹ per metre of thermoplastic or road-marking paint in Ahmedabad)?
8. What update latency does each option give? (LumiGuide scans each minute.)

**Sources.** 16–20 in total:
- ~9 scholarly: motorcycle parking occupancy, dense small-object and overhead-fisheye detection, 2W counting.
- ~5 vendor or official: LumiGuide, Nedap, Indian metro and mall operators, IRC/BIS marking norms.
- ~4 forums: Roboflow Universe projects, r/computervision, Indian maker forums.

**Adversarial searches (≥2):**
- "motorcycle parking slot detection overhead occlusion failure"
- "per slot scooter parking sensor unreliable"
- "LumiGuide bicycle parking detection errors"
- "two wheeler counting undercount side by side"

**Done means:**
- An options table: (A) floor counts, (B) segment counts, (C) per-slot cameras on marked stalls, (D) per-slot sensors. Each with cost per slot at the verified stall count, expected accuracy with quality tags, latency, physical changes and maintenance.
- A defined 2W display formula.
- A one-strip pilot design with a go/no-go metric drawn from L1.

### D.3 L3: Existing CCTV stream engineering, edge sizing and end-to-end latency (rank 3)

**Rationale.** This locus decides whether the existing cameras can do the job, whether to buy any edge hardware (₹0 vs ₹30–50k per site), what the real latency is, and what to do if RTSP is refused.

**Key questions**
1. For the likely UC recorder families (Hikvision Turbo HD DVR, Hikvision NVR, CP Plus/Dahua XVR or NVR), what are the sub- and third-stream maximum resolution and fps, the codecs, the RTSP session limits, and the configurable I-frame interval? Which settings changes affect Security's recording or mobile apps?
2. What glass-to-glass RTSP latency has been measured for these recorders? How much do go2rtc or MediaMTX restreaming and GOP length add?
3. What does decode cost? Cover software decode of 1080p and 4 MP H.264/H.265 (fps per core), Intel Quick Sync concurrent-stream capacity (N100/N305/i5), how the Jetson Orin Nano NVDEC limit plays out in practice, keyframe-only decoding (`-skip_frame nokey`) cost and its resulting sample rate, and Raspberry Pi 5 decode limits.
4. What *independent* (non-vendor) inference benchmarks exist for YOLO26-S, RF-DETR-S and D-FINE-S on an Orin Nano Super (TensorRT FP16/INT8), on an N100 (OpenVINO) and on a used GPU desktop?
5. Compute ramp dwell time from typical basement ramp speeds (5–20 km/h) and field of view. How many frames per crossing do ByteTrack and OC-SORT need?
6. HDMI multiview fallback: what is the per-camera resolution in 4-, 9- and 16-way splits, and what latency does it add?
7. Camera-health and drift detection (freeze, black, shift via feature matching): which methods exist and what do they cost in CPU?
8. Derive a per-site sizing rule: cameras × stream type × fps → box type, with headroom.

**Sources.** 15–18 in total:
- ~6 official datasheets: NVIDIA Jetson, the Intel media capability matrix, Hikvision, CP Plus and Dahua recorders.
- ~5 independent benchmarks: Frigate hardware documentation, academic edge benchmarks, GitHub benchmark repositories.
- ~5 forums: IPCamTalk, Frigate discussions, NVIDIA forums.

**Adversarial searches (≥2):**
- "Jetson Orin Nano multiple RTSP streams decode bottleneck"
- "Hikvision DVR RTSP latency seconds delay"
- "go2rtc added latency restream"
- "N100 quicksync how many 1080p streams frigate"

**Done means:**
- A sizing calculator table.
- A per-stage latency budget with the best evidence for each stage.
- A **day-one on-site benchmark script spec**: what to run against the DVR in the first hour of access.
- A clear yes/no on whether the borrowed 8 GB PC suffices for Phase 1.

### D.4 L4: Car-bay sensing alternatives (rank 4)

**Rationale.** Decision #1 rests on an unproven claim that ultrasonic sensing is safest. DIY per-bay sensors were never priced. Gap bays may need a second modality to make the precision contract real (L1).

**Key questions**
1. What independent accuracy evidence exists for overhead ultrasonic PGS (audits, papers, municipal evaluations)? What are its failure modes: a 2W in a car bay, high-clearance, open-bed or roof-carrier vehicles, pedestrians, off-centre parking, ducts and pipes, crosstalk, heat and humidity?
2. How well do DIY per-bay sensors detect parked cars? Candidates: VL53L1X/VL53L4CX ToF, TF-Luna, JSN-SR04T/A02YYUW ultrasonic, HLK-LD2410/LD2450 mmWave (can it detect a *static* car?), and magnetometers. Cover Indian prices, power (PoE vs 12/24 V bus vs RS485), wiring per bay, enclosures, and failure rates in dusty basements. Look for open-source garage-occupancy builds with field data.
3. Dedicated cheap IP cameras covering 2–6 bays from a steep or top-down view: what do they cost per bay including PoE and cabling, and how accurate are they?
4. What does installation cost in a finished Indian basement? Cover conduit and cable tray per metre, Ahmedabad electrician day rates, and constraints from sprinklers, ducts and fire norms.
5. Maintenance: replacement rates, cleaning, re-calibration; MTBF claims vs field data.
6. What is the cheapest truly independent second witness for a camera-graded bay?

**Sources.** 15–18 in total:
- ~6 scholarly: vehicle-presence sensing (ultrasonic, ToF, radar), indoor parking sensor evaluations.
- ~6 vendor or official: Gavazzi, Indect, Park Assist, Hikvision guidance, Indian vendor datasheets.
- ~2 INR marketplaces: Robu, Probots, IndiaMART.
- ~3 forums: Arduino/ESP32, Home Assistant garage sensors.

**Adversarial searches (≥2):**
- "ultrasonic parking guidance sensor false vacant motorcycle"
- "parking bay sensor failure rate maintenance garage"
- "VL53L1X car presence unreliable"
- "mmwave LD2410 static car not detected"

**Done means:**
- A per-bay table for five options covering cost, accuracy (tagged), free-latency, wiring, maintenance and failure modes.
- A gap-filling decision rule tied to the coverage-survey grades.
- A 5–10-bay trial design that includes adversarial cases.

### D.5 L5: Vendor quotes and 5-year TCO with a real BOM (rank 5)

**Rationale.** Requirement 7 ("cheaper than the vendor in the long run") currently rests on a double-counted vendor figure and a labour-free DIY figure (C4). This locus integrates the BOMs from L2, L3, L4 and L6.

**Key questions**
1. What do Indian PGS quotes include per bay at 80–120 car bays (installation, LEDs, controllers, software, signage, AMC)? The team requests ≥2 written quotes. The web research supplies BOQ templates and the list of items to ask about.
2. What per-unit rates appear in awarded GeM/CPPP BOQs for "parking guidance system", "car parking sensor", "vehicle counting system" and "LED parking display"?
3. What CAMC/AMC norms (% of capex, escalation) appear in Indian institutional CCTV and PGS tenders?
4. Build a real DIY BOM with Ahmedabad or online INR prices: edge box(es), cameras, PoE switches, cabling, mounts, UPS, ESP32/PSU/enclosures, spares. Add labour hours for annotation, ground truth, installation and maintenance at a stated rate (e.g. the Gujarat minimum-wage notification for technicians).
5. Like-for-like: what does each option deliver (car slots, 2W level, in-basement guidance, gate board), and what is the cost per delivered capability? How sensitive is the result to car-bay count (40/80/120) and labour?
6. What does each extra site cost incrementally (GICT, SAS, BK)?

**Sources.** 15–20 in total, plus quotes:
- ~8 procurement: GeM, CPPP, smart-city and IIT/NIT tenders.
- ~5 vendor documents.
- ~4 marketplaces.
- ~2 labour-rate notifications.

**Adversarial searches (≥2):**
- "parking guidance system AMC hidden cost India"
- "smart parking project cost overrun India"
- "DIY campus smart parking abandoned maintenance"

**Done means:**
- A spreadsheet-ready TCO table (vendor V1–V4 and DIY variants; low/mid/high; ex- and incl. GST). Every line is either sourced or labelled as an assumption, and labour is included.
- The break-even technician cost.
- A sensitivity to car-bay count.
- A phased BOM: Phase 1 with zero new cabling vs Phase 2.

### D.6 L6: Driver-facing outputs: gate board, in-basement wayfinding, web-app UX (rank 6)

**Rationale.** The lead wants exact location "in the webapp and on the screen outside the gate". The board has no engineering behind it, the app UX is undesigned, the colleague's anti-herding principle was dropped, and the board and the app can disagree (C19).

**Key questions**
1. Gate-board legibility: what character height is needed for the reading distance and approach speed (legibility index from MUTCD or IRC sign norms)? Which pixel pitch, and how many nits for direct Ahmedabad sun? Also cover viewing angle, thermal derating at 45 °C, IP65, the power budget, and Ethernet vs Wi-Fi at the gate.
2. DIY vs commercial: is ESP32-HUB75-DMA compatible with 1/4-scan outdoor P10 panels (by driver IC)? Compare ESPHome, single-colour HUB12 boards, and commercial controller cards with a LAN API (Huidu, Novastar, Listen). Cover reliability: watchdogs, brown-outs, Wi-Fi reconnects.
3. What should a variable-message sign show when it fails or its data goes stale? ("FULL" vs "—" vs blank; any legal or safety guidance.)
4. In-basement wayfinding: what evidence is there that zone-count signs at decision points and per-bay LEDs reduce search time and cruising? What do they cost?
5. Web-app UX:
   - counts-first vs slot map (evidence on information-induced herding in parking guidance);
   - SVG floor-plan maps;
   - colour-blind-safe states and WCAG 2.2;
   - Gujarati and English;
   - PWA offline and stale states;
   - whether the app must work underground (mobile signal);
   - phone use while driving (Motor Vehicles Act).
6. Board/app consistency: which component is the single authority for displayed numbers, and how do overrides propagate to both?

**Sources.** 14–16 in total:
- ~5 scholarly: parking-guidance information effects, herding, VMS legibility.
- ~4 standards: IRC sign norms, MUTCD legibility, WCAG.
- ~4 vendor datasheets: P10 modules, controller cards.
- ~3 forums.

**Adversarial searches (≥2):**
- "parking guidance sign wrong count drivers ignore"
- "P10 outdoor LED unreadable sunlight brightness"
- "parking app everyone goes to same free space"

**Done means:**
- A gate-board spec sheet: size, pitch, nits, enclosure, power, network, fail-state behaviour, ₹.
- A wayfinding recommendation for the B-1/B-2 decision points.
- A wireframe-level PWA spec: counts first, map second, stale and grey states, bilingual, accessible.

### D.7 L7: Backend verification, multi-site data model and edge fleet operations (rank 7)

**Rationale.** Backend cost differences are small in absolute rupees, but the recommended topology is internally inconsistent, key prices are unverified, and the operations that decide longevity (OTA, monitoring, handover) are missing.

**Key questions**
1. Verify the prices of Firestore asia-south1 (Standard vs Enterprise), RTDB, Supabase Mumbai, Cloudflare DO and Workers, and Lightsail and DigitalOcean Bangalore. Cover GST treatment and real spend-cap mechanisms.
2. Find real concurrency evidence: FastAPI/Starlette SSE per worker, Centrifugo on a single node (independent tests), and Cloudflare DO WebSocket fan-out per object.
3. A campus VM behind Cloudflare Tunnel: how do SSE and WebSocket behave through the proxy (timeouts, buffering)? Would IT accept it?
4. What latency has been measured from Ahmedabad to Mumbai and Singapore (RIPE Atlas, Cloudflare Radar)?
5. Multi-site data model: site → level → zone → bay with mixed zone types. Should it adopt the APDS or DATEX II parking schemas? What event schema follows?
6. Edge fleet of 4–10 boxes:
   - OTA updates: balena, Mender, Docker + Watchtower, or Ansible;
   - remote access: Tailscale or WireGuard;
   - monitoring: Prometheus/Grafana or Uptime Kuma;
   - config as code;
   - chrony;
   - student-to-staff handover.
7. How do the board and the app share a single source of truth, and how do overrides propagate?

**Sources.** 12–15 in total:
- ~6 official documents and pricing pages.
- ~3 independent benchmarks.
- ~2 standards (APDS, DATEX II).
- ~3 forums: r/selfhosted, HN.

**Adversarial searches (≥2):**
- "cloudflare tunnel SSE disconnect buffering"
- "Centrifugo production issues"
- "Firestore listener surprise bill"
- "balena mender small fleet problems"

**Done means:**
- A verified ₹/month table including GST, at expected and stress load.
- A load-test plan with pass criteria.
- An ERD plus event schema.
- One consistent day-one topology.
- A fleet tool choice and a runbook skeleton.

### D.8 L8: GICT open ground and the other sites (rank 8)

**Rationale.** The multi-site requirement (Message 2) stands. The open-ground fallback in the notes assumed ANPR, which is now banned. Urgency is low until the photos arrive.

**Key questions**
1. Unmarked open ground: what evidence and cost exist for virtual bays vs paint vs wheel stops? How can zone counting at access points be done without ANPR (camera line counts, radar)?
2. High-mount options: building-mounted cameras on GICT (4 storeys, roughly 15 m) vs poles. Cover seasonal canopy occlusion, solar vs PoE power, and lightning and surge protection (IS/IEC 62305) with costs.
3. Two-wheelers under trees: are zone counts the only option? Is there any study of canopy-occluded parking detection or thermal cameras?
4. BK/HL: what is the permission chain, and what does a cross-road network uplink cost (point-to-point radio)?
5. SAS paved lot (~30–35 cars): confirm it is the easy camera case.

**Sources.** 10–12 in total:
- ~4 scholarly: outdoor occupancy under occlusion, high-mount detection.
- ~4 official or vendor: surge standards, Indian solar camera kits, P2P radios.
- ~2 forums.

**Adversarial searches (≥2):**
- "solar CCTV pole India monsoon failure"
- "parking detection tree occlusion seasonal accuracy drop"

**Done means:** per-site design sheets for UC, GICT-A, GICT-B, SAS and BK covering zone types, sensing, power and network, and indicative ₹. These are gated on the photos in pending.md.

---

## E. New on-site items surfaced by this audit (to add to `pending.md`)

| Item | Why | Feeds |
|---|---|---|
| Car-bay turnover per day (free events per bay per day) | Sample size and audit effort for the false-free gate | L1 |
| Are UC 2W stalls painted? Strip depth, stall pitch, ceiling height over the strips | Per-slot 2W feasibility and cost | L2 |
| Mobile signal (4G/5G) inside B-1 and B-2 | Whether the app can work underground; in-basement signage | L6 |
| Are faculty car bays assigned or reserved, or first-come? | Whether "exact free slot" matters for 4W | L6, L2 |
| Will Security allow changes to DVR stream settings (sub-stream resolution/fps, H.264, I-frame interval)? | Decode budget and keyframe-only strategy | L3 |
| CPU and iGPU model of the PC IT would lend | Whether Phase 1 needs any purchase | L3 |
| Network (Ethernet or Wi-Fi) and power at the gate-board location | Board reliability | L6 |
| Redact the legible number plate in the colleague's PDF camera frame before circulating it further | Privacy hygiene, given the no-plates commitment | (team) |

## Sources newly checked for this audit (2026-11-28)

- Houston Systems per-slot pricing article (read in full on the Blogspot mirror, dated 13 Jan 2026): [boombarrierprice.blogspot.com](https://boombarrierprice.blogspot.com/2026/01/car-parking-guidance-system-camera.html). The houstonsystems.in URL cited in the report returned no content.
- Jetson Orin Nano decode line (1×4K60 / 2×4K30 / 5×1080p60 / 11×1080p30 H.265), from a search extract of NVIDIA datasheets. Verify against the official PDF: [Jetson Orin Nano series datasheet (copy)](https://robu.in/wp-content/uploads/2023/10/jetson-orin-datasheet-nano-modules-012025-nv.pdf); [Connect Tech Orin datasheet](https://connecttech.com/ftp/pdf/nvidia_jetson_orin_datasheet.pdf); [NVIDIA Jetson modules](https://developer.Nvidia.com/embedded/jetson-modules).
- ESP32-HUB75 1/4-scan support (README; VirtualMatrixPanel workaround) and a P10 1/4-scan failure report: [ESP32-HUB75-MatrixPanel-DMA](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA); [Arduino forum thread](https://forum.arduino.cc/t/esp32-s3-plus-p10-rgb-hub75-32-by-16-one-quarter-scan-panel-not-working/1454590).
- Firestore Mumbai read price: **not resolved**. The pricing page lists asia-south1, but the table values were not captured: [Firestore pricing](https://cloud.google.com/firestore/pricing).
- Colleague's PDF (local): B-1 plan (Fig. 4.2), the real UC frame and "live output" mock, the "counts first" principle, "lent by IT — no purchase", "no cabling through the basement", and "10–15% annual maintenance".
