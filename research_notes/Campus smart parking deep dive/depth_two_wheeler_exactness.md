# Depth locus L2: Two-wheeler exactness at the UC basement (per-stall location vs exact counts), with cost per stall and evidence of accuracy

Research date 2026-11-28. Scope: audit `audit_evidence.md` §D.2 (all 8 key questions) and the coordinator's option list (a)–(f). It also covers Indian practice, the UX question, Indian 2W datasets, stall norms, and a committed position. `query.md` and `CONTEXT.md` were read at the start and re-read before finishing. All fetched content was treated as data, not instructions.

**Capacity baseline (coordinator, 2026-11-28):** UC has **304 drawn 2W places (range 245–355)**.
- B-1: 122 (W1 16, W2 31, W3 15, W4 24, W5 36).
- B-2: 182 (W1 20, W2 34, W3 18, W4 32, W5 44, W6 34 under the B-1↔B-2 ramp).
- Source: `floor_plan_analysis.md`.
- My independent recount from the same ArchDaily drawings gave B-1 122 (identical) and B-2 177. The 5-place gap is the NE group near the lift lobby, which I counted as 13 vs 18. That is agreement within about 3% [A].

**Evidence tags** (the audit's legend, plus one addition):

| Tag | Meaning |
|---|---|
| [M] | Measured |
| [M-abs] | Measured, but only the abstract was read |
| [V] | Vendor claim |
| [L] | Marketplace listing |
| [S] | Search snippet; page not read |
| [C] | Colleague's PDF |
| [E] | My estimate |
| [D] | Derived arithmetic |
| [A] | My own reading or analysis of drawings or geometry |
| [F] | Forum |
| [R] | Regulation or official standard (added in this note) |

**Method and provenance notes:**
- **Scholarly sources.** OpenAlex API: 3 queries. Semantic Scholar API returned HTTP 429 and was not retried.
- **Vendor and official sources.** LumiGuide, Utrecht and DUIC pages; the Amsterdam algorithm register; Benewake; IndiaMART category pages.
- **Retailers.** Robu.in returned HTTP 403. Probots and ElectronicsComp search pages did not render results. IndiaMART search pages are JS-only, so only `impcat` category pages worked.
- **Reddit.**
  - Tried: WebFetch on old.reddit (blocked), curl to www.reddit.com JSON (HTTP 403) and old.reddit (302), and the PullPush archive (off-topic results for a broad query, empty for subreddit-filtered ones).
  - Reddit evidence below therefore comes from the sibling `community_sweep.md`, which reached Reddit through the Arctic Shift archive. Those items are cited by their reddit.com permalinks with "(via community_sweep)".
- **Search budget.** The session's shared WebSearch budget ran out partway through. These searches were planned but never run:
  - Taiwanese "機車停車格" scooter-bay detection;
  - Vietnam motorbike lots;
  - crowd-counting of parked bikes;
  - Indian metro, airport and mall 2W guidance;
  - UX/herding studies.

  Their absence is recorded as gaps, not as "no evidence exists".
- **Adversarial searches run:** "LumiGuide … detection accuracy percent" (English and Dutch), "geomagnetic parking sensor motorcycle …", and a FishEye8K two-wheeler failure check. Results are under Q2 and Q3.

---

## Q1. What do UC's 2W areas physically look like (depth, stall marks, pitch, ceiling height, obstructions)?

### Takeaway
On the architect's published drawings, UC's two-wheeler places are mostly **single-depth wall strips**, about 2.0 m deep. The bikes are drawn at a **0.85 m pitch** in **runs of 12 (≈10.2 m) between columns or service shafts**. The exception is a **34-place, two-row pocket under the B-1↔B-2 ramp**, with only 1.6–3.4 m of headroom. Clear height to the slab soffit is about 3.4 m, so cameras or sensors can realistically go at 2.8–3.0 m. **Whether stalls are actually painted on site is unknown.** The drawings show bike symbols, not paint, so a site check is still needed.

### Cited Findings
- **Drawn geometry (two independent readings of the same drawings):**
  - The coordinator measured bikes at "0.85 m pitch" and "2.0 m depth", mostly in single-depth wall strips [M from drawings] — `floor_plan_analysis.md` §3.
  - My own pixel measurement of the 2000-px ArchDaily plans (scale ≈19.2 px/m; building width 1,845 px ≈ 96 m) agrees [A]:
    - each wall run of 12 bikes spans ≈195 px ≈ 10.2 m, so the pitch is 0.85 m;
    - the strip depth is ≈38–40 px ≈ 2.0 m.
  - Sources: [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013); [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001)
- **Group structure, B-1** (W1–W5, 122 places): mostly 12-bike runs separated by columns or service shafts, plus small odd groups (3–4 bikes) and rotated (parallel-parked) stacks of 3. — `floor_plan_analysis.md` §3 [M from drawings]
- **Group structure, B-2** (182 places):
  - B2-W6 is "2 × 17 facing a middle aisle" under the ramp, with "headroom only 1.6–3.4 m".
  - It has a single east opening.
  - Bikes on the B-2 south wall are drawn in front of shallow service shafts.
  - Source: `floor_plan_analysis.md` §5–6 [M/A]
- **Height:**
  - Clear height to the slab soffit is ≈3.4–3.5 m on B-1 and ≈3.35–3.45 m on B-2 (cross-section) [M from drawing].
  - CGDCR 2017 Reg. 6.8.3 requires a basement clear height of at least 2.80 m to the "bottom-most soffit of beam or slab" [R].
  - Mounting is assumed at 2.8–3.0 m [E].
  - Sources: `floor_plan_analysis.md`; [CGDCR 2017 Part II](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf)
- **Aisles opposite the strips:**
  - the north aisle from W2 bike fronts to the car-row fronts is ≈7.9 m;
  - the across-aisle camera standoff for B1-W4/W5 is D ≈ 5.5 m.
  - Source: `floor_plan_analysis.md` §3, §6 [M/E]
- **Drawn pitch is tighter than the Indian standard bay:**
  - IRC:SP:12-2015 Fig. 6.2 draws 2W bays at **1000 mm × 2000 mm** with a **3000 mm aisle** [R]. I read this from the rendered page image, p. 28.
  - Table 6.2 sets a two-wheeler at **0.25 ECS** [R].
  - Source: [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf)
- **Typical scooter width vs the 0.85 m pitch:** a common Indian scooter is ≈0.70 m wide (Honda Activa class). That figure is from general knowledge and was not re-verified this session [E]. It implies ≈0.15 m between handlebars at the drawn pitch.

### Inferences
- **Why per-stall is plausible at UC.** The strip geometry is the favourable case the audit flagged (C5): one row deep, against a wall, with a clear aisle in front. A camera across the aisle sees each bike **end-on**. Adjacent bikes then sit side by side in the image instead of hiding one another. "Bikes hide bikes" mainly applies to views **along** a row, the likely geometry of security CCTV looking down driveways. It is not a property of the strips themselves [A].
- **The under-ramp pocket (B2-W6, 34 places) is the hard case.** Headroom is 1.6–3.4 m and sloping, so no camera can look down across it. It suits a **chokepoint in/out counter** at its single opening or, if per-stall is insisted on, short-range ToF sensors on the ramp soffit [A].
- **The 0.85 m pitch is tight for real scooters** (≈0.70 m wide). Expect staggered or angled parking and stall-straddling. Painting at a wider pitch (0.9–1.0 m) makes per-stall detection cleaner but costs capacity. At IRC's 1.0 m, the drawn 304 becomes ≈245 places: −19% (coordinator's "low") [D].

### Gaps
- Not known from the drawings, and so needing a site check (new pending items):
  - whether 2W stalls are painted;
  - the real stall pitch and straddling behaviour;
  - beam, duct and sprinkler depths over the strips;
  - whether bikes park in front of shafts as drawn;
  - whether riders park in aisles at peak (informal overflow).
- CGDCR 2017 Part III clause 13.2.3 ("Design of Parking for Two-Wheelers") exists. Both Gujarat copies fetched (ahmedabadcity.gov.in had a TLS error; the auda.org.in copy is scanned images) were unreadable, so the Gujarat 2W bay dimension is unverified.

---

## Q2. What measured precision/recall exists for per-slot 2W occupancy from overhead, fisheye or steep views? LumiGuide accuracy and update rate? Stalls per camera at a 2.7–3.5 m ceiling, and which lens?

### Takeaway
**No peer-reviewed measurement of per-stall scooter or motorcycle occupancy in a basement was found, from any viewpoint.** The closest measured work covers:
- motorcycle **density, count or gap estimation** (unmarked lots, single camera): accuracy around 87–95%, MAE ≈0.9 slots (abstract only);
- traffic datasets, where two-wheelers are the weakest or most error-prone class (FishEye8K, DriveIndia's bicycle class).

**LumiGuide**, the only large per-place two-wheeler system, publishes **no accuracy figure**. Its sources describe:
- stereo optical sensors;
- **40–60 places per sensor (60–70 in a 2016 Utrecht article)**;
- a scan **once a minute**;
- images deleted after analysis.

Geometry suggests 6–12 stalls per across-aisle camera at UC (2.8 mm–4 mm lens, 2–4 MP). A ceiling nadir/fisheye camera is worse here because the ceiling is too low.

### Cited Findings
- **Motorcycle slot estimation in unmarked lots** (YOLOv8n + "Dynamic Gap Analysis", single fixed camera at the edge): recall 100%, F1 94%, mAP@0.5 98.5%, accuracy 94.7%, "Mean Absolute Error of 0.9 slots". Dataset size, country and camera angle not stated [M-abs]. — [ICCRAIDS 2026, DOI 10.1109/iccraids67816.2026.11519679](https://doi.org/10.1109/iccraids67816.2026.11519679) (abstract via [OpenAlex](https://api.openalex.org/works?filter=doi:10.1109/iccraids67816.2026.11519679))
- **Motorcycle parking-violation detection** (YOLOv12 segmentation + ROI orientation against painted "parking guides", 3 locations): accuracy 87.29%, precision 93.14%, recall 92.23%, F1 92.68% at a 30° tolerance [M-abs]. — [PETI 2026, DOI 10.46604/peti.2026.16020](https://doi.org/10.46604/peti.2026.16020)
- **Motorcycle density by counting** (YOLOv8): mAP50 0.978, mAP50-95 0.681. It counts vehicles rather than classifying slots [M-abs]. — [ICISS 2026, DOI 10.1109/iciss67859.2026.11453553](https://doi.org/10.1109/iciss67859.2026.11453553)
- **Background-subtraction (MOG2) motorcycle count/density** on Raspberry Pi: one video at accuracy 89.7%, precision 93.2% [M-abs]. — [Jurnal Media Elektrik 2024, DOI 10.59562/metrik.v21i2.1536](https://doi.org/10.59562/metrik.v21i2.1536)
- **Adversarial: fisheye two-wheelers are the noisiest class.**
  - FishEye8K's "Bike" class is people riding "bicycles, motorcycles, or scooters".
  - For YOLOR-P6 at 1280 px, "The Bike has the maximum normalized FP rate at 0.65".
  - Normalised FN ranged 0.29–0.72 across classes.
  - The paper notes peripheral blur: distant objects "appear minuscule and indistinct".
  - This is moving traffic from road fisheyes in Hsinchu, Taiwan, not parked bikes [M].
  - Source: [Gochoo et al., FishEye8K, CVPRW 2023 / arXiv 2305.17449](https://arxiv.org/abs/2305.17449)
- **LumiGuide (vendor and municipal sources, no accuracy figure anywhere):**
  - "one sensor detects 40 to 60 parking places at the same time", every minute; ceiling-mounted indoors, pole-mounted outdoors; logs photos of "orphaned" bikes for removal; no accuracy or reliability claims on the page [V]. — [Dutch Cycling Embassy, LumiGuide](https://dutchcycling.nl/participants/lumiguide/)
  - Utrecht 2016: "Een sensor controleert 60 tot 70 fietsplekken per minuut" (one sensor checks 60–70 places per minute). Each sensor has two video cameras for depth (stereo). "Camerabeelden worden na analyse direct verwijderd" (images deleted right after analysis). About €600,000 was reserved for expanding the P-route. No accuracy figures [News, quoting the vendor]. — [DUIC, 2 Sep 2016](https://www.duic.nl/algemeen/utrechts-wereldprimeur-p-route-wordt-groter-en-vernieuwender/)
  - Amsterdam's official algorithm register lists LumiGuide (in use since Jan 2022) for **orphaned-bike detection**. The system "maakt een paar keer per dag foto's" (takes photos a few times a day). A human operator ("beheerder") checks the photos before removal. No accuracy figure; the impact-assessment field is "not filled in" [R]. — [Algoritmeregister, Gemeente Amsterdam](https://algoritmes.overheid.nl/en/algoritme/76679272)
  - A ProRail contract covers ~100,000 bicycle places over 8 years (search summary) [S]. — [Dutch Cycling Embassy news](https://dutchcycling.nl/knowledge/cycling-news/lumiguide-awarded-prorail-contract/)
- **A campus bike-rack video test (weak):** ASU's Edge Impulse model, trained on ~150 web images, had 60% training precision and "90.7%" accuracy on unseen data. No occlusion analysis [M, weak]. — [ASU News 2021](https://news.asu.edu/20210819-student-intern-cox-collaboratory-tests-video-analytics-improve-bike-parking-asu)
- **Practitioner limits on bays per camera (car context; via community_sweep):**
  - CCTV at 3–8 m on a 5–15° angle works for "6-10 spots max" in an unobstructed side view [F]. — [Reddit r/computervision 1u7qe13, comment oschzi3](https://www.reddit.com/r/computervision/comments/1u7qe13/comment/oschzi3/)
  - YOLO + IoU accuracy "drops off a cliff" at oblique capture angles [F]. — [Reddit 1wg6of9, comment p9rvfkn](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/p9rvfkn/)
  - DeepParking (indoor) recommends "No more than five parking spots" per frame [F/GH]. — [GitHub DeepParking](https://github.com/DeepParking/DeepParking)

### Inferences
- **Stalls per camera at UC** (geometry [A], camera at h ≈ 2.9 m, across-aisle standoff D ≈ 5.5 m to the stall fronts):
  - **One 10.2 m run (12 stalls) per camera:** needs HFOV ≥ 2·atan(5.1/5.5) ≈ **86°**, i.e. a 2.8 mm lens on a 1/2.7–1/2.8″ 2–4 MP sensor.
    - At 1920 px and 90° HFOV, the centre stall subtends ≈2·atan(0.425/5.5) ≈ 8.8°, about **190 px**.
    - The end stall subtends ≈ atan(5.1/5.5) − atan(4.25/5.5) ≈ 5.2°, about **110 px**.
    - Resolution is ample in both cases.
  - **Six stalls per camera (two per run):** needs HFOV ≈ 2·atan(2.55/5.5) ≈ **50°** (a 4–6 mm lens). The worst off-axis angle drops from ≈43° to ≈25°.
  - **Off-axis overlap,** perpendicular to the line of sight:
    - At 40° off-axis, a 0.7 m × 1.8 m bike projects ≈0.7·cos40° + 1.8·sin40° ≈ **1.69 m**, against a stall width of 0.85·cos40° ≈ 0.65 m. Its image therefore spans ≈2.6 stall-widths.
    - At 25° the figures are ≈1.40 m vs 0.77 m, about 1.8 stall-widths.
  - **Mitigation:** classify each stall on its **near-end footprint**, the first ~0.5 m behind the stall front line. Parked neighbours never occlude it (only aisle traffic does).
  - **Error direction:** for an empty off-axis stall, the far parts of the neighbour further off-axis project into its image region. That reads as **occupied**, which is the **safe** direction for the precision contract [A]. This needs pilot confirmation.
- **Ceiling nadir/fisheye is a poor fit at a 2.9 m mount.**
  - The lens is only ~2.0 m above seat height.
  - Covering a 10.2 m run from overhead needs ≈2·atan(5.1/2.0) ≈ **137°**, so the edge stalls fall in the distorted, blurred fisheye periphery where FishEye8K shows two-wheelers fail most.
  - Overhead only works at ~2 stalls per standard lens, which costs more than across-aisle cameras [A].
- **LumiGuide's 40–70 places per sensor** applies to bicycle racks seen from above, with stereo depth. It shows that per-place two-wheeler occupancy is operated at scale, but **not** how accurate it is. UC's geometry (a low ceiling over wall strips) does not let one sensor see 40–70 places [A].
- **Existing CCTV.** If UC's cameras look along driveways (unknown until the camera inventory), they give the "along-row" view where per-stall fails and even counts undercount. Reuse them for counts or row hints only; per-stall needs **new across-aisle cameras** [A].

### Gaps
- No measured per-stall precision/recall for marked scooter stalls from an across-aisle or overhead basement camera, in any country. Taiwan, Vietnam and Malaysia searches could not run (search budget).
- No LumiGuide accuracy, price, or published error analysis.
- None of the 2026 motorcycle papers above could be read in full (IEEE or small journals; abstracts only). Dataset sizes, camera angles and false-free behaviour are unknown.

---

## Q3. How reliable are per-slot DIY sensors on a scooter (ToF, ultrasonic, IR, mmWave, pressure), and what do they cost per slot, wired how?

### Takeaway
Per-stall DIY sensors are **physically feasible and become a genuinely independent second modality** next to a camera, which is what the audit's C3 asks for. But **no measured scooter-specific accuracy exists**, and the 0.85 m pitch imposes beam constraints:
- **narrow-beam ToF/LiDAR (TF-Luna class) fits**;
- **wide-cone ultrasonic and wide-FoV ToF overlap neighbouring stalls**.

At 304 places, sensors cost **≈₹1,055–3,360 per place, or ₹3.2–10.2 lakh** [D on L+E], before labour (150–300 h [E]). That is 2–5× the camera hybrid, with 304 devices to maintain. **Recommended only as a pilot auditor and for camera-blind places** (the under-ramp pocket).

### Cited Findings
- **TF-Luna (Benewake):** range "0.2 ~ 8 m", accuracy "± 6 cm @ (0.2 ~ 3 m)", 1–250 Hz, UART/I²C/I-O, ≤0.35 W [V]. Price in India **₹1,699–2,299** [L]. — [Benewake TF-Luna](https://en.benewake.com/TFLuna/index.html); prices via first-round note: [Probots](https://probots.co.in/benewake-tf-luna-lidar-distance-sensor-8m-uart.html), [Indian Hobby Center](https://indianhobbycenter.com/products/tf-luna-micro-lidar-8m-distance-sensor)
- **Other price points:** TFmini-S ₹2,706; HLK-LD2450 24 GHz radar ₹999–4,000 [L] — first-round `anpr_vehicle_identity.md` ([Indian Robo Store](https://indianrobostore.com/product/benewake-tfmini-s-lidar-sensor-with-i2c-interface-for-compact-distance-measurement); [Probots LD2450](https://probots.co.in/hlk-ld2450-24ghz-mmwave-tracking-radar-sensor.html)).
- **MCU listings (Probots, 2026-11-28):** ESP32-C3 with 0.42″ OLED dev board ₹899; ESP32-C6-WROOM-1 board ₹999; NodeMCU ESP8266 ₹230; Waveshare ESP32-S3 ETH + PoE camera kit ₹3,999 (out of stock) [L]. — [Probots listing page](https://probots.co.in/catalogsearch/result/?q=vl53l1x)
- **Campus IoT fusion result (vehicle type unstated):**
  - HC-SR04 ultrasonic + HMC5883L magnetometer on an ESP32, 400 trials.
  - Fused detection 99.25% (95% CI 97.82–99.74%); **ultrasonic-only 90.75%**; **magnetic-only 91.50%**; latency 142.9 ms [M-abs].
  - Source: [Telkom University campus, ICOEINS 2026, DOI 10.1109/icoeins69996.2026.11605440](https://doi.org/10.1109/icoeins69996.2026.11605440)
- **An Indonesian design for per-slot ultrasonic + RFID motorcycle parking** in a multilevel campus building: design only, no accuracy [M-abs, none]. — [UPI, Qeios 2024, DOI 10.32388/2nbnyp](https://doi.org/10.32388/2nbnyp)
- **Magnetometers favour cars:** Banner describes them sensing "large iron objects such as cars" [V]. — first-round note citing [Banner Engineering](https://www.bannerengineering.com/be/en/solutions/vehicle-detection/traffic-parking-tolls.html)
- **Commercial per-bay parts (car-oriented) in India:**
  - ultrasonic parking sensor ₹7,500;
  - LED bay indicator ₹3,499;
  - magnetic flush-mount sensor ₹380 [L].
  - Source: `vendor_pricing_india.md` ([IndiaMART ultrasonic](https://www.indiamart.com/proddetail/ultrasonic-parking-sensor-2851854570097.html); [IndiaMART magnetic](https://www.indiamart.com/proddetail/car-parking-sensor-2850950188955.html))

### Inferences
- **Beam geometry at 0.85 m pitch** [A]:
  - The ceiling is ~2.9 m and the seat or floorboard sits 0.4–0.8 m high, so target range is ≈2.1–2.5 m.
  - **Footprints:** a 2° beam is ≈8 cm wide at 2.3 m. A 27° FoV is ≈1.1 m (this VL53L1X default figure is from general datasheet knowledge and not re-verified [E]). A 45–60° ultrasonic cone is ≈1.9–2.7 m.
  - Only narrow-beam sensors keep each stall's measurement inside its own stall. Wide sensors need ROI narrowing or will read the neighbour's bike, which risks **false-occupied** (safe) and also cross-stall confusion.
- **Aim point** [A/E]:
  - A narrow beam must hit the vehicle body. Aim at the stall centreline, ≈1.0–1.2 m from the wall: rear-in and front-in scooters both put their seat or floorboard there in a 2.0 m stall.
  - The residual false-free risk is a bike parked well off-centre or straddling stalls, where the beam lands on bare floor beside it. Two beams per stall (2 × TF-Luna) or an 8×8 multizone ToF would reduce this; neither was priced or tested here.
- **Ultrasonic on scooters** [E]: curved, angled body panels deflect echoes away. Combined with the Telkom ultrasonic-only 90.75% (vehicle type unknown), ultrasonic should not be the per-stall 2W sensor.
- **Wiring topology** [E]:
  - I²C does not run along a 10 m strip. Use one MCU per 6–12 stalls (TF-Luna over UART or short I²C stubs), then an **RS-485 or CAN trunk with a 12/24 V DC pair along each wall run**, or a PoE splitter per MCU node.
  - Per stall: wiring and conduit ₹150–300, enclosure and mount ₹150–300, MCU share ₹75–150.
  - Wi-Fi is viable only if a basement AP exists (unknown). The basement has no reliable mobile signal [F: r/ahmedabad comment, via community_sweep].
- **Per-place cost** [D]:
  - TF-Luna build: ₹1,699–2,299 + 75–150 + 150–300 + 150–300 ≈ **₹2,075–3,050**.
  - Cheap ToF build: VL53L1X-class sensor at ₹500–900 (**[E], unverified**: Robu returned 403) ≈ **₹875–1,650**.
  - Add stall paint ₹180–310 (Q7).
  - **Per place ≈ ₹1,055–3,360. At 304 places: ₹3.2–10.2 lakh.**
- **Maintenance** [E]: 304 optical windows in a dusty city (PM10 ~100 µg/m³ per CONTEXT) need periodic cleaning. Expect some node failures per year (rate unknown). Every node needs remote health monitoring, so a dead sensor must read UNKNOWN = occupied, never free.
- **Where per-stall sensors are worth it:** the **under-ramp pocket** (34 places, 1.6–3.4 m headroom, no camera standoff) and a **12-stall pilot strip** used as an automated auditor of the cameras (the audit's L1 question 6) [A].

### Gaps
- No measured detection rate of overhead ToF, ultrasonic, IR or mmWave on parked scooters or motorcycles.
- No verified Indian retail price for VL53L1X, JSN-SR04T, A02YYUW or RS-485 transceivers this session: retailer pages refused or did not render, and the DFRobot A02YYUW wiki URL returned 404.
- Pressure mats and IR reflective sensors were not researched: no source reached, and both need floor works or close range.

---

## Q4. Segment counting: what accuracy from side vs overhead views, and what segment size k still gives useful guidance?

### Takeaway
UC's natural segment is **k = 12 stalls (one 10.2 m run between columns or shafts)**, plus a few 3–4-stall stubs. Count-only per segment uses the **same across-aisle cameras** as per-stall detection; per-stall only adds paint. So segment counting and per-stall state are the same hardware at two confidence levels, not two options. No measured accuracy for either was found. Errors in **counts are in the unsafe direction** (missed bikes look like free space), while per-stall errors on painted stalls skew safe (Q2).

### Cited Findings
- The coordinator's 2W camera plan for counting already places "one camera per 10.2 m segment (5), looking south from y 28.8, D ≈ 5.5 m" for B1-W4/W5, plus 2 cameras for W2 and 1 for W3 [E]. — `floor_plan_analysis.md` §6
- **Unmarked-row designs exist but are demos:**
  - Parkit (MIT licence) does "Parking Row Calibration" and empty-space calculation per row, with no field metrics [GH].
  - A practitioner reports fitting "ghost cars" into row gaps "worked very well", without numbers [F].
  - Sources: [GitHub fikriaf/UPJ-Parking-Detection](https://github.com/fikriaf/UPJ-Parking-Detection); [Reddit zjugmp, comment izwx4qa](https://www.reddit.com/r/computervision/comments/zjugmp/comment/izwx4qa/) (both via community_sweep)
- Gap-based slot estimation in an unmarked motorcycle lot reached an **MAE of 0.9 slots** [M-abs], about one slot wrong on average per estimate. — [ICCRAIDS 2026](https://doi.org/10.1109/iccraids67816.2026.11519679)
- **Undercounting is the typical two-wheeler error in measured Indian counting:** HETRA bike counts were 141 vs 152 (entry) and 167 vs 179 (exit), and "every class" was undercounted [M]. — first-round note citing [HETRA, IJACSA 2026](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf)

### Inferences
- **Why counting is the less safe output** [A]:
  - A row count from a detector that misses a partly hidden scooter reports **one more free place than exists**, which is a false-free.
  - With painted stalls and per-stall classification on the near-end footprint, the dominant failure is a neighbour's body leaking into an empty stall's region, a false-**occupied**.
  - So for the lead's "can't approx errors", **painted stalls plus per-stall state is the safer design**, not just the more detailed one.
- **Useful k for guidance:**
  - A rider choosing a row needs to know "W5 (east end): 3 free" at the segment level (k ≈ 12, ≈10 m). Within a 10 m run the free stall is visible on arrival.
  - Finer granularity on boards adds little. The app's stall map serves the lead's "exact location" requirement and supports auditing [A].
- **Side view vs overhead** [A]:
  - An along-row side view, typical of security CCTV, is the worst case for both counts and stalls.
  - An across-aisle end-on view is good for both.
  - Nadir overhead is impractical at 2.9 m (Q2).

### Gaps
- No measured count error for parked two-wheeler rows from across-aisle cameras, Indian or otherwise.
- No crowd-counting or density-map study of parked bikes was reached (search budget).

---

## Q5. 2W ramp counting in a low-speed garage: class-wise directional accuracy, side-by-side riders, ToF/radar help, validation size

### Takeaway
UC's ramp topology makes ramp balance unusually strong for **per-floor 2W totals**:
- **B-2 has a single vehicular entrance**, so the B-2 total is one line's net count;
- B-1 = Ground net − B-2 net.

Measured two-wheeler counting from open-road Indian video, though, **undercounts by ~7%**, and no garage-ramp measurement exists. Exact totals therefore depend on fine-tuning, steep mounting, redundant lines, and reconciliation. Validating ≥99% per point needs **≥300 crossings with zero errors** (95% confidence).

### Cited Findings
- **Topology:**
  - "B-2 has only one vehicular entrance, so its per-class totals are fully determined by one line".
  - Both ramps are two-way and shared by cars and 2W.
  - The coordinator recommends counting B1↔B2 at both the ramp head (B-1) and foot (B-2) so disagreements raise alarms.
  - Source: `floor_plan_analysis.md` §4 [A]
- **HETRA (Indian traffic, YOLOv8 + DeepSORT):** bikes 92.8% (entry) and 93.3% (exit), all classes undercounted [M]. — [HETRA](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf) (via first-round note)
- **Semarang** (motorcycle-heavy, YOLOv8 + ByteTrack line crossing): counting accuracy 86.86–100% across scenarios [M-abs]. — [Undip eprint](https://eprints2.undip.ac.id/id/eprint/57583/6/7.%20ABSTRACT.pdf) (via first-round note)
- **UNSW:** 59.3% of entry errors were duplicates, i.e. overcounting. The error direction depends on the setup [M]. — `audit_evidence.md` C13
- A beam-break "cannot separate two bikes riding abreast"; only spatially resolving sensors can [E]. — first-round `anpr_vehicle_identity.md`
- **Sample size:** for ≥99% per count point at 95% confidence, n ≈ 300 crossings with 0 failures (475 with 1, 630 with 2) [A]. — `audit_evidence.md` §A.3.2

### Inferences
- **Side-by-side riders:**
  - Use a steep-angle ceiling camera over the ramp body, plus two-zone hysteresis (count only fully completed A→B traversals).
  - Add a second, independent line on the same flow (ramp head + ramp foot) as a consistency check.
  - A ToF or radar pair can only flag that something crossed in a direction. It cannot separate two abreast bikes or classify, so it is an alarm signal, never a count source [A/E].
- **Drift budget** [D]:
  - Model miscounts as a ±1 random walk. After n crossings at per-crossing error p, σ ≈ √(n·p).
  - Example: n = 600 2W crossings by mid-afternoon at p = 1% gives σ ≈ 2.4, so a one-sided 95% margin is ≈1.645 × 2.4 ≈ **4 places**.
  - At p = 3%, σ ≈ 4.2 and the margin ≈ **7 places**.
  - This margin, not the detector, sets how "exact" a floor total can honestly be.
- **Reconciliation** needs a known state: a near-empty basement at night (unverified, W19), or a once-daily per-stall census from the stall cameras. Per-stall cameras therefore also **fix ramp drift**, a second reason to paint stalls [A].

### Gaps
- No measured class-wise directional counting accuracy on an indoor parking ramp with Indian 2W, nor drift data over weeks. UC ramp-video replay (≥300 crossings per class per line) is the only route.
- Whether UC empties overnight (hostel, staff, guards) is unknown.

---

## Q6. How do Indian operators (metro, malls, airports, campuses, cities) handle 2W guidance and capacity? What should the display formula be?

### Takeaway
**No Indian per-stall 2W guidance deployment was found.** Indian practice for two-wheelers is:
- entry/exit counting with a "space available" display (turnkey 2W+4W systems at ~₹10 lakh);
- or, now, **city tenders for AI cameras on existing parking** (Ahmedabad: 35,237 two-wheeler spaces).

Indian vendor per-bay products are car-oriented. The international reference (Utrecht) also guides cyclists with **counts on signs**, not per-place lights. With painted stalls, 2W capacity stops being elastic, and a defined formula becomes possible (below).

### Cited Findings
- **Ahmedabad Smart City tender:**
  - "AI cameras will be installed at all parking locations to detect real-time occupancy";
  - covered sites hold **35,237 two-wheeler spaces** (on-street 18,774, off-street 14,517, multi-level 1,946);
  - "no such system exists at most parking sites" [News].
  - Source: [Gujarat Samachar, 2026-02-18](https://english.gujaratsamachar.com/news/gujarat/ahmedabad-to-get-fully-digital-ai-based-smart-parking-system-39158072795.html) (via community_sweep)
- **Chennai CUMTA:** "Edge AI-based smart parking" on CCTV for 2,100 equivalent car spaces [News]. — [DT Next, 2026-11-16](https://www.dtnext.in/news/chennai/cumta-turns-to-ai-for-smart-parking-system-pilot-soon-in-anna-nagar) (via community_sweep)
- **Chandigarh's** municipal LED occupancy boards were reported as showing wrong information ("LED screens lie") [News]. — [inkl/TOI](https://www.inkl.com/news/paid-parking-across-chandigarh-fact-led-screens-lie) (via community_sweep)
- **Turnkey "2W & 4W counting + display"** system listed at ₹10,00,000 ex-tax [L]. — [IndiaMART ID Tech](https://m.indiamart.com/proddetail/automatic-vehicle-counting-systems-solution-23321993197.html) (via `vendor_pricing_india.md`)
- **Indian vendor PGS listings** (ultrasonic indoor, geomagnetic outdoor) describe car bays. None claims two-wheeler bay detection [L]. — `vendor_pricing_india.md` (e.g. [IndiaMART ParkX](https://m.indiamart.com/impcat/parking-sensor.html))
- **Utrecht Stationsplein** (12,500 bicycle places): a digital system "directs cyclists to free spaces" through **161 digital signs** and an app. The page mentions no per-place lights [R/official]. — [Utrecht.nl Stationsplein](https://www.utrecht.nl/city-of-utrecht/mobility/cycling/bicycle-parking/bicycle-parking-stationsplein/bicycle-parking-stationsplein-utrecht-largest-in-the-world/)
- **Utrecht P-route street signs:** "Groene cijfers tonen het aantal vrije plekken" (green numbers show the count of free places) [News]. — [DUIC 2016](https://www.duic.nl/algemeen/utrechts-wereldprimeur-p-route-wordt-groter-en-vernieuwender/)
- **ECS norm:** a two-wheeler = 0.25 ECS (URDPFI 2014, in IRC:SP:12-2015 Table 6.2) [R]. — [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf)

### Inferences
- **Proposed 2W display formula** [A/D], per floor f and row r:
  - **Row free:** `FreeRow_r` = number of painted stalls in row r in the confirmed **FREE** state. UNKNOWN and stale count as occupied.
  - **Floor occupancy from ramps:** `Occ_f(ramp)` = 2W net count from the ramp lines since the last reconciliation.
  - **Margin:** `m_f` = ⌈1.645·√(n_f·p)⌉, where n_f is 2W crossings on floor f's lines since reconciliation and p is the validated per-crossing error rate (Q5).
  - **Displayed floor free:**
    `Free_f = max(0, min( Σ_r FreeRow_r , Cap_f − Occ_f(ramp) − m_f ))`, where `Cap_f` = painted stalls on floor f (B-1 122 and B-2 182 if painted as drawn).
  - **Rule:** if the two terms disagree by more than m_f + 3, flag a reconciliation alarm and keep showing the **lower** value.
  - **Why `min`:** bikes parked off-stall (aisles, in front of shafts) push the ramp count above the stall count and drive the display toward FULL. Stall-camera misses (unknowns) push the first term down. Either error therefore shows less free, never more.
  - **Unpainted rows:** no numeric per-row value. Show "space likely / unlikely" from a row-fill fraction (Parkit-style), never a number.
- **Boards** show `FreeRow_r` per row, or per row group near the ramp foot, and `Free_f` per floor at the gate. The **web app** shows stall dots only for rows that passed the pilot gate. This follows the colleague's anti-herding principle ("counts first, slot map second") [C].

### Gaps
- Indian metro (DMRC/BMRCL), airport (BLR/AMD) and mall two-wheeler guidance practice was not researched (search budget). No Indian per-stall 2W system is known, but none was ruled out either.
- No published operator rule for 2W display margins.

---

## Q7. Cost per stall at UC scale (304 places), including stall painting; what does each option deliver?

### Takeaway
Costs per place at 304 places, ex-GST and before in-house labour:

| Option | ₹ per place | ₹ total |
|---|---|---|
| (a) existing-CCTV counts | ≈ 0–80 | — |
| (e) ramp balance | ≈ 45–110 | — |
| **(b) painted stalls + across-aisle cameras** | **≈ 620–2,470** | **₹1.9–7.5 lakh** |
| (c) DIY per-stall ToF | ≈ 1,055–3,360 | ₹3.2–10.2 lakh |
| (d) commercial ultrasonic PGS | ≈ 2,500–6,000 | ₹7.6–18.2 lakh (no vendor claims 2W) |
| **(f) recommended hybrid** | **≈ 706–2,115** | **₹2.1–6.4 lakh** |

Painting costs only ≈₹180–310 per stall, about ₹0.55–0.95 lakh for all 304.

### Cited Findings
- **Marking rates (IndiaMART category page, live 2026-11-28)** [L]:
  - Thermoplastic road-marking painting "₹90/running m" (Albion Technology, Vadodara);
  - gangway/walkway epoxy marking "₹40/sq ft" (SK Technofloors, Mehmedabad, ~30 km from Ahmedabad);
  - parking marking contractor ₹55/running m (Bahadurgarh);
  - thermoplastic with glass beads ₹60/running m (Pune);
  - per-area thermoplastic ₹250–455/sq m (various cities; 2.5 mm thickness where stated).
  - Source: [IndiaMART thermoplastic-road-marking-service](https://m.indiamart.com/impcat/thermoplastic-road-marking-service.html)
- **Extra camera cost** ₹3,000–8,000 each (colleague) [C]. — `CONTEXT.md` §4
- **Commercial guidance price:** "Automated (sensor-based) systems: ₹2,500 – ₹6,000 per slot", which already includes indicators, signs, software, cabling and installation per the full blog [V]. — [Houston Systems blog](https://www.houstonsystems.in/blogs/parking-guidance-system-cost-in-india-camera-based-and-automated) (as read by `audit_evidence.md` C4)
- **Per-bay retail parts** (car): ultrasonic ₹7,500; LED indicator ₹3,499 [L]. — `vendor_pricing_india.md`

### Inferences (all arithmetic [D]; inputs tagged)
- **Paint per stall:**
  - Lines per stall = one 2.0 m divider + 0.85 m front line ≈ 2.85 running m.
  - At ₹55–90/running m [L] that is ₹157–257/stall, plus a stencilled number at ₹20–50 [E]: **₹180–310 per stall**.
  - × 304 = **₹54,700–94,200**.
  - Epoxy cross-check: 2.85 m × 0.10 m = 0.285 m² ≈ 3.1 sq ft × ₹40 ≈ ₹123/stall [D].
  - Repaint every ~2–3 years under tyre wear [E].
- **Camera unit all-in:** camera ₹3,000–8,000 [C] + Cat6 30–40 m at ₹20–30/m [E] + PoE port ₹500–900 [E] + mount/conduit ₹300–800 [E] ≈ **₹4,500–11,000**.

| Option | What it delivers | Hardware at 304 places | ₹ per place | Accuracy evidence | Latency (departure → shown free) | Physical works and maintenance |
|---|---|---|---|---|---|---|
| (a) Row counts from existing CCTV | Approximate row counts, no location; errors toward false-free | ₹0 cameras + compute share ₹0–25k [E] | 0–80 | None for parked 2W rows. Proxies: MAE 0.9 slots [M-abs]; HETRA −7% undercount [M] | ~2–15 s [E] | None; re-annotation after camera moves |
| (b) Painted stalls + across-aisle cameras (1–2 per 12-stall run) | **Per-stall state on wall strips**; errors skew false-occupied [A] | Low: 30 cams × ₹4.5k + paint ₹180 × 304 = ₹1.90 L. High: 55 × ₹11k + ₹310 × 304 + ₹50k compute = ₹7.49 L | **624–2,465** | None measured for 2W stalls. Car analogues ("6-10 spots max" per camera [F]) | ~5–15 s (L1 confirmation window) [E] | Paint (Estate), ~40–165 h camera installation [E]; repaint every 2–3 yr |
| (c) DIY per-stall ToF (+ paint) | Per-stall state including camera-blind places; a true second modality | ₹1,055–3,360 × 304 = ₹3.21–10.21 L | 1,055–3,360 | None on scooters. Ultrasonic-only 90.75% and fused 99.25% in a campus trial, vehicle type unknown [M-abs] | ~3–10 s [E] (sensor 1–250 Hz [V]) | 304 nodes; 150–300 h install [E]; dust cleaning; bus wiring per row |
| (d) Commercial per-stall (ultrasonic PGS / geomagnetic) | Per-bay LEDs and signs, if it works for 2W | ₹2,500–6,000 × 304 = ₹7.6–18.2 L [V] | 2,500–6,000 | **No vendor claims 2W detection** [L]. Magnetometers favour "large iron objects such as cars" [V]. Geomagnetic would need slab coring | ~3–4 s filter [V] (`audit_evidence.md` C11) | Vendor AMC; in-floor coring in a waterproofed basement slab [E] |
| (e) Ramp balance by class + direction, with nightly reconciliation | **Per-floor totals** (B-2 exact up to counter error) | 3 ramp cameras × ₹4.5–11k = ₹13.5–33k (shared with cars) | 45–110 | HETRA bikes 92.8–93.3% [M]; Semarang 86.9–100% [M-abs]; target ≥99% needs ≥300 clean crossings [A] | <1 s per event + pipeline [E] | Drift; needs a reconciliation source |
| (f) **Hybrid (recommended)** = (e) + paint everywhere + (b) on wall strips (1 camera per run, a 2nd only where the pilot fails) + chokepoint counter for the under-ramp pocket + 12 ToF on the pilot strip as auditor | Exact-as-validated floor totals; per-stall on ~270 wall-strip places; pocket count | Low: 13.5k + 54.7k + 26 × 4.5k + 4.5k + 12 × ₹2,075 + 0 = **₹2.15 L**. High: 33k + 94.2k + 26 × 11k + 11k + 12 × ₹3,050 + 50k = **₹5.11 L**; plus contingency of 12 extra cameras (₹0.54–1.32 L) = **₹6.43 L** | **706–2,115** | As (b) + (e), with the ToF auditor measuring the camera false-free rate | Free ~5–15 s; totals <1 s | Paint, ~26–38 cameras, 3 ramp cameras, 12 ToF |

- **Sensitivity:**
  - At 245 places (painted at IRC's 1.0 m pitch), the camera count barely changes because the runs stay 10.2 m long. Hybrid per-place cost rises ≈24%, to ≈₹880–2,620.
  - At 355 places (dense informal packing), stalls are not respected and per-stall detection breaks down. Fall back to row and floor counts.
- **Not like-for-like:** (d) includes per-bay LED indicators and vendor installation. (b), (c) and (f) exclude in-house labour (estimated 80–200 h total for (f)) and per-stall LEDs.

### Gaps
- No written quotes from Ahmedabad for stall painting (rates are listings from Vadodara and Mehmedabad, not Ahmedabad itself).
- Camera, cable and PoE line items are estimates. L5 should replace them with a real BOM.
- No vendor quote for 2W per-stall detection exists to compare against.

---

## Q8. What update latency does each option give?

### Takeaway
- Ramp counting reacts fastest (sub-second per event).
- Per-stall cameras and DIY sensors are bounded by the **confirmation window** the precision contract sets (seconds), not by the sensor.
- LumiGuide-style scanning updates once a minute.
- For "free only after the vehicle has definitely left", a 5–15 s free latency is the realistic floor for any per-stall method [E].

### Cited Findings
- LumiGuide scans its places every minute [V] (60–70 places per minute in Utrecht, 2016 [News]). — [Dutch Cycling Embassy](https://dutchcycling.nl/participants/lumiguide/); [DUIC](https://www.duic.nl/algemeen/utrechts-wereldprimeur-p-route-wordt-groter-en-vernieuwender/)
- TF-Luna frame rate 1–250 Hz [V]. — [Benewake](https://en.benewake.com/TFLuna/index.html)
- Telkom ultrasonic + magnetometer system latency 142.9 ms [M-abs]. — [ICOEINS 2026](https://doi.org/10.1109/icoeins69996.2026.11605440)
- A vendor (Gavazzi) uses a 3–4 s filter; a measured ~10 s Pi→TX2 transmission delay at SJSU [V/M]. — `audit_evidence.md` C11
- Practitioner: for car occupancy "one frame per 15-30 seconds would also do" [F]. — [Reddit 1p8u9mw, comment nrry61w](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nrry61w/) (via community_sweep)

### Inferences
- **Camera per-stall at 0.5–2 fps:** occupied in ≈2–4 s; free after the confirmation window. Suggested starting point: 3 consecutive empty observations over ≥6 s with no aisle occlusion, then a confirmed-free event. Total ≈6–15 s [E]. A rider takes ≥10–20 s to walk a scooter out and leave the row [E], so this is not the bottleneck for the next arrival.
- **Ramp events:** ≈0.2–1 s plus network [E, first-round estimate].
- **ToF per-stall:** ≈3–10 s with the same confirmation logic [E].

### Gaps
- No measured end-to-end latency for any option at UC. L3 owns the stopwatch test through the DVR.

---

## Q9. Indian 2W detection datasets/models and their accuracy on occluded scooters; stall-norm implications for sensor spacing; do riders need the exact stall?

### Takeaway
- **Datasets:**
  - Indian datasets give **good motorcycle detection on roads** (DriveIndia motorcycle mAP50 0.947).
  - Accuracy collapses for heavily overlapped two-wheelers (DriveIndia bicycle 0.645, attributed to occlusion and overlap with motorcycles).
  - None is a parked-basement dataset. Roboflow "Parked_Two_Wheeler" sets exist (up to 11.7k images, licences unverified).
  - UC must annotate its own basement frames.
- **Norms:** they set the spacing. IRC 1.0 × 2.0 m vs the drawn 0.85 × 2.0 m. A per-stall sensor's footprint must stay under ~0.85 m at seat height.
- **Riders:** no UX study was found on whether riders need the exact stall. The strongest reference system (Utrecht, 12,500 bicycle places) guides with counts on signs, and a 2W rider finds a free stall within a 10 m run by sight. **Row counts are sufficient for guidance. Per-stall state is valuable for precision, auditing and the lead's map requirement.**

### Cited Findings
- **DriveIndia** (66,986 images, vehicle-mounted 1920×1080 cameras, 24 classes):
  - Motorcycle mAP50 **0.947**, mAP50:95 0.703, on 9,795 validation instances.
  - Car mAP50 0.945.
  - Bicycle mAP50 **0.645**, "likely due to frequent occlusion and visual overlap with motorcycles".
  - Occluded objects were annotated "only for the visible parts" [M].
  - Source: [arXiv 2507.19912](https://arxiv.org/html/2507.19912v1)
- **two-wheeler-yolo** (Hugging Face): about 10,341 images in one `two_wheeler` class, merged from IDD Detection (~6,680) and COCO motorcycles (~3,661) [dataset card]. — [HF](https://huggingface.co/datasets/sparshagra51/two-wheeler-yolo) (via first-round note)
- **Roboflow "Two Wheeler Parking Detection":** 11.7k images, classes `Moving_Two_Wheeler` / `Parked_Two_Wheeler`. Licence and source unverified [dataset page]. — [Roboflow](https://universe.roboflow.com/ramavaths-workspace-u0qnh/two-wheeler-parking-detection-hteof) (via community_sweep)
- **FishEye8K** Bike class: highest normalised FP (0.65) [M]. — [arXiv 2305.17449](https://arxiv.org/abs/2305.17449)
- **Stall norms:**
  - IRC:SP:12-2015 Fig. 6.2: 2W bay 1000 × 2000 mm, aisle 3000 mm [R].
  - MCGM (Mumbai) 2015 circular: "min. 1.20 mt. x 2.50 mt." [S].
  - NBC 2016 Part 3 is cited by a third-party site as 1.25 m² per two-wheeler [S, unverified].
  - Sources: [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf); [MCGM circular](https://portal.mcgm.gov.in/irj/go/km/docs/documents/EODB/Construction%20Permit/Related%20Circulars/Policy%20guidelines%20for%20allowing%20two%20wheeler%20parking%20(Scooter%20Motorcycle_03.12.2015).pdf); [Infralens](https://infralens.in/thumbrules/two-wheeler-parking-space)
- **Utrecht guidance:** 161 digital signs plus an app "directs cyclists to free spaces"; signs show free-place counts [official/News]. — [Utrecht.nl](https://www.utrecht.nl/city-of-utrecht/mobility/cycling/bicycle-parking/bicycle-parking-stationsplein/bicycle-parking-stationsplein-utrecht-largest-in-the-world/); [DUIC](https://www.duic.nl/algemeen/utrechts-wereldprimeur-p-route-wordt-groter-en-vernieuwender/)
- **Basement connectivity:** an Ahmedabad resident says "no network in basement parking" [F]. — [Reddit r/ahmedabad 1vxy0up, comment p5y1xhe](https://www.reddit.com/r/ahmedabad/comments/1vxy0up/comment/p5y1xhe/) (via community_sweep)

### Inferences
- **Training plan:**
  - Start from a COCO/IDD/DriveIndia-pretrained detector, or a crop classifier per stall, which is easier than detection.
  - Fine-tune on a few hundred to ~2,000 annotated UC stall crops per camera geometry, sampled across the day [E].
  - Per-stall crop classification (occupied/empty on the near-end footprint) sidesteps the "overlapping motorcycles" detection failure DriveIndia documents [A].
- **Spacing rule:** at 0.85 m pitch, any overhead sensor footprint at seat height must be <0.85 m.
  - TF-Luna's ~2° beam qualifies.
  - 27° ToF and 45–60° ultrasonic do not, without ROI narrowing.
  - Painting at IRC's 1.0 m pitch eases this, at −19% capacity [A/D].
- **Do riders need the exact stall?** [A/E]
  - Riders decide at the **gate or ramp** (floor) and at the **row** (which side of the aisle). Inside a 10 m run, the gap is visible.
  - The basement likely has no mobile signal, so in-basement guidance must come from boards, not phones.
  - Conclusion: **row-level boards are sufficient for riders**, and the per-stall map is a precision, audit and transparency feature. This matches the colleague's anti-herding advice [C].

### Gaps
- No user study of two-wheeler riders' guidance needs (searched for indirectly; dedicated UX searches blocked).
- IDD per-class motorcycle AP under occlusion not extracted.
- The Roboflow datasets' licences and camera angles are unverified.

---

## Q10. Committed position: recommended 2W approach for UC and open ground, cost at ~304 places (245–355), confidence, and what would overturn it

### Takeaway
**For UC, use the hybrid (f).**
1. **Exact per-floor 2W totals** from class- and direction-aware ramp counters. B-2's single entrance makes it one line, and a redundant head/foot pair gives a consistency check. Reconcile nightly or against a daily stall census.
2. **Paint numbered 2W stalls everywhere** (≈₹0.55–0.95 lakh), turning elastic capacity into a defined number.
3. **Per-stall state on all wall strips** from **across-aisle cameras**, starting with one per 12-stall run. Each stall is classified on its near-end footprint, with UNKNOWN = occupied.
4. A **chokepoint counter** for the 34-place under-ramp pocket.
5. A **12-stall ToF auditor strip** for the pilot.

- **Cost:** **₹2.15–5.11 lakh (≈₹706–1,680 per place), up to ₹6.43 lakh (≈₹2,115 per place) with contingency cameras**, ex-labour.
- **Outputs:** boards show per-floor and per-row counts; the app shows stall dots only for rows that pass the gate.
- **Confidence:**
  - **medium-high** on cost and geometry;
  - **low-medium** on achievable per-stall false-free rate (no 2W per-stall measurement exists anywhere);
  - **medium** on ramp totals reaching ≥99% per crossing after fine-tuning.
- **Open ground (GICT):** do not promise per-stall. Use access-point counting plus paved, marked 2W bays with pole cameras only where the ground is paved and not under canopy; decide after the site photos.

### Cited Findings
- B-2 single entrance; two-way shared ramps; camera mount 2.8–3.0 m; 2W pocket headroom 1.6–3.4 m — `floor_plan_analysis.md` [A/M].
- **Per-place 2W detection works at scale** where places are defined and seen from above (LumiGuide: 40–70 places per stereo sensor, per-minute scans), but its accuracy is unpublished [V/News]. — [Dutch Cycling Embassy](https://dutchcycling.nl/participants/lumiguide/); [DUIC](https://www.duic.nl/algemeen/utrechts-wereldprimeur-p-route-wordt-groter-en-vernieuwender/)
- Measured two-wheeler counting undercounts ~7% on Indian roads (HETRA) [M]. Fisheye two-wheeler detection is the most false-positive-prone class (FishEye8K) [M].
- **GICT:** satellite shows unpaved open ground, and "tree canopy hides 2W from above" [A, first-round]. — `CONTEXT.md` §2

### Inferences
- **Why not the colleague's count-only rows:**
  - Count errors fall in the unsafe direction, as missed bikes appear as free space.
  - Counting already needs the same across-aisle cameras, so the move to per-stall costs only paint.
- **Why not per-stall sensors everywhere (c):**
  - 2–5× the cost of (b) or (f) (₹3.2–10.2 lakh) and 304 devices to maintain.
  - Wide-beam sensors cross-talk at the 0.85 m pitch.
  - No scooter accuracy evidence.
  - Worth it only as an independent auditor and in camera-blind places.
- **Why not a vendor (d):** no Indian vendor claims 2W per-stall; ultrasonic PGS is designed for 2.5 m car bays; it costs ₹7.6–18.2 lakh; and geomagnetic needs slab coring.
- **One-strip pilot (go/no-go):**
  - **Site:** one B1-W5 12-stall run with a clear across-aisle camera position (x ≈ 35–46 m, camera at y ≈ 28.8 m, h 2.8–3.0 m).
  - **Set-up:** paint and number stalls 1–12; mount 1 camera (90° HFOV) plus 1 trial camera (50° HFOV) on half the run; add 12 TF-Luna sensors on the ceiling over the stall centrelines as an independent witness.
  - **Event rate:** at 2–4 departures per stall per day [E], expect ≈24–48 free events/day. ≥300 events take ≈7–13 days.
  - **Gate 1 (proceed to roll-out):**
    - **0 camera false-free** in ≥300 confirmed free events, i.e. ≤1/100 at 95% confidence [A, rule of three]; ToF–camera disagreements adjudicated by DVR review;
    - grey/unknown share ≤5% of stall-hours;
    - stall-straddling ≤5% of parked bikes;
    - free latency p95 ≤15 s.
  - **Gate 2 (claim per-stall "exact"):** ≤1 false-free per 1,000 over ≈3,000 events with 0 failures. That needs several strips or months, hence the ToF auditor. Until Gate 2 passes, the app labels stall dots "beta" and boards show row counts only.
  - **Ramp gate:** ≥300 replayed crossings per class per line with 0 errors before the floor totals are called exact.
- **What would overturn this position:**
  1. The pilot shows camera false-free above 1/100 on painted stalls, or a straddling rate above ~10%, i.e. riders ignore stalls. Then fall back to row counts with ramp totals, and consider repainting at 1.0 m pitch.
  2. The camera survey shows mounts are forced below ~2.6 m, or ducts block the across-aisle line of sight. Then use more cameras per run, or ToF on those runs.
  3. Existing CCTV turns out to give near-perpendicular views of the strips, which would make (b) cheaper.
  4. A written vendor quote for 2W per-stall detection below ≈₹800/place, including LEDs.
  5. Estate refuses floor painting. Then per-stall is not defensible and the design reverts to segment counts plus ramp totals.
  6. The basement does not empty at night and stall cameras cannot provide a census. Then ramp drift margins must widen.

### Gaps
- Site facts:
  - whether stalls are painted now;
  - real pitch and straddling behaviour;
  - obstructions over the strips;
  - the existing camera positions;
  - the overnight state.
- No measured per-stall 2W accuracy in any comparable setting. The pilot is the evidence.
- Not costed:
  - GICT pole, power and solar costs (photos pending);
  - in-house labour (≈80–200 h estimated for (f));
  - per-stall LED indicators.
