# Anonymous vehicle tracking for the UC basement (ramp counting by class and direction, drift correction, sensor alternatives, privacy), with ANPR kept only as a rejected option

> **Scope note (2026-11-27):** The task began as ANPR / vehicle-identity research. Mid-task the project lead decided that **no number plates will be read, ever**. These notes now cover anonymous tracking: ramp line-crossing counts by class (2W/4W) and direction, drift correction, non-camera sensors with INR prices, and the privacy position for in-memory analytics. The ANPR evidence already collected is kept only as a short "rejected option" summary at the end. The file name was not changed, as instructed.
>
> **Conventions:** "Measured" means a number from a test with stated ground truth. "Vendor claim" or "listing" means marketing copy or a marketplace asking price, which is unverified, undated or loosely dated, and usually without GST or installation. Legal points marked **[LEGAL CELL]** need confirmation by the university's legal cell or a lawyer.

---

## Q1. Camera-based ramp counting (line-crossing) by vehicle class and direction: achievable accuracy, two-wheelers side by side, camera placement

### Takeaway
Published camera counters (YOLOv8 + DeepSORT/ByteTrack with a virtual line) measure about **86–100% counting accuracy**. In the only Indian study, overall accuracy was about **90%**, with **~93% for bikes** and **~93–96% for cars**. All of that was on open roads. The industry target for a parking count point is **>99% per point**, so an off-the-shelf model will not meet the lead's "no approximation" bar. Getting close needs a controlled ramp view (top-down or steep angle, one lane per camera), a higher frame rate than the colleague's 1–2 fps, site-specific fine-tuning, and video-replay validation. Two-wheelers riding close together or side by side are the main failure mode, and the errors show up as **undercounts**.

### Cited Findings
- **HETRA (MNNIT Allahabad, IJACSA Vol. 17 No. 7, 2026), measured on Indian traffic.** YOLOv8l + DeepSORT with a virtual counting line, directional (entering/leaving), 14 Indian classes. It was tested on ~5-minute videos from a Prayagraj intersection. Overall counting accuracy was **~90%** (1,181 counted vs 1,320 manual), and per-class directional accuracy ranged **80% to 96%**. — [HETRA paper (PDF)](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf)
  - Bike: entry **141 model vs 152 manual**, exit **167 vs 179** (≈92.8% / 93.3%). Car: entry **127 vs 132**, exit **105 vs 113** (≈96.2% / 92.9%). In **every class the model undercounted**. — [HETRA Table III](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf)
  - Detector precision 71.15%, recall 65.52%, mAP@0.5 61.9%. The authors report errors "in highly congested conditions, abrupt direction changes, and intermittent ID changes, near the counting line" and slightly lower accuracy in low light. — [HETRA](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf)
  - Tracking settings: N_INIT = 3 frames to confirm a track, MAX_AGE = 70 frames to hold an ID through occlusion, and a 20-point trajectory buffer, counting on the bottom-centre of the box crossing the line. Speed was ~23 ms per frame (~44 FPS) on an NVIDIA T4. — [HETRA](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf)
- **Semarang, Indonesia (motorcycle-heavy traffic), measured.** YOLOv8 + ByteTrack with a virtual line-crossing counter on city CCTV, two classes (motorcycle, car). Precision was 0.9507, recall 0.9367, and counting accuracy **86.86% to 100%** across four density and lighting scenarios. The per-class motorcycle figure was not visible in the abstract. — [Undip eprint (abstract)](https://eprints2.undip.ac.id/id/eprint/57583/6/7.%20ABSTRACT.pdf)
- **Kathmandu mixed traffic (YOLOv8x + ByteTrack).** Motorcycles needed lower confidence thresholds (0.14–0.15) to capture occluded instances, which shows how often small two-wheelers are partly hidden. — [NepJOL paper](https://www.nepjol.info/index.php/injet/article/download/95661/72389/275722)
- **Industry accuracy target for parking count points:** each count point should exceed **99% accuracy** over a large sample across a typical day, including peaks. Verify by recording several hundred count events per point and replaying them against the system count. — [Walker Consultants, Filice, 27 Mar 2020](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/)
- **Top-down vs angled mounting (vendor guidance).** An angled mount gives a clearer view of object characteristics, which helps classification. A **top-down mount is better where obstructions are frequent**, because angled views raise the risk of occlusion and missed counts. Axis declines to give a single general accuracy figure for counting analytics, since every installation differs. — [Axis counting solutions white paper](https://whitepapers.axis.com/en-us/axis-counting-solutions)
- **Top-down still has limits.** A zenithal (overhead) view only partially mitigates occlusion, which still occurs at the image periphery with wide fields of view. — [Stereo thermal pedestrian counting, PMC4732095](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4732095/). Overhead stereo counters can fail to separate two people walking together. — [USPTO 7409076 background](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7409076). Detectors trained on normal views perform poorly when applied directly to top-view fisheye images. — [Frontiers in Imaging 2024 review](https://frontiersin.org/journals/imaging/articles/10.3389/fimag.2024.1387543/pdf)
- **Frame-rate budget (plate-capture guidance, applies by analogy).** Axis's minimum capture distances assume ~0.2 s detection time, i.e. about 5 analysed frames per second. At 10 km/h the recommended minimum capture distance is 4 m. — [Axis license plate capture white paper (PDF)](https://www.axis.com/dam/public/f4/76/27/license-plate-capture-en-US-335780.pdf)
- **Direction from paired overhead sensors.** Garage-lane patents note that one overhead distance sensor cannot tell direction, while two side by side can. About 20 Hz sampling is suggested for slow garage traffic, and the second sensor also helps filter pedestrians. — [USPTO 11151874 "Vehicle flow monitoring system"](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11151874)

### Inferences
- **Expect better than HETRA on a ramp, but not 99% out of the box.** A basement ramp is slow (about 5–15 km/h), lit by artificial light, has one or two lanes, and has no cross traffic. Those conditions should beat an open Indian intersection. HETRA's systematic ~7–8% bike undercount shows that generic weights miss close-following or partly hidden bikes. Fine-tuning on UC ramp footage plus per-site replay tests are needed before the system claims precision.
- **Suggested placement:** one camera per ramp lane, mounted at the ceiling and looking **down at a steep angle (near top-down)** over the ramp mid-section, away from the ramp mouth where vehicles queue or turn. A steep view separates side-by-side bikes better than a shallow angle. Avoid extreme fisheye lenses unless the model is trained on that view. Ceiling height is unknown (see Gaps).
- **Counting logic:** use **two virtual lines (or an entry zone plus an exit zone) with hysteresis**. Count only when a confirmed track goes fully from zone A to zone B, which gives direction and avoids double counts when a bike stops or reverses on the line. Classify 2W/4W by the track's majority class over its lifetime.
- **Frame rate:** the colleague's 1–2 fps bay sampling is fine for parked vehicles but **too slow for ramp tracking**. Ramp cameras should be analysed at ~10–15 fps or more so that a bike crossing in under a second still gets several confirmed frames (HETRA needs 3 frames just to confirm a track). Event latency would then be roughly 0.2–0.5 s plus network and UI time. This estimate has not been measured.
- **Per-level arithmetic from three directional count points:** B-2 = (B1→B2) − (B2→B1). B-1 = (G→B1) − (B1→G) − (B1→B2) + (B2→B1). An error at the B1↔B2 ramp corrupts **both** levels, so that ramp deserves the best camera.
- **Fail-safe direction:** camera undercounts on entry would show spaces that are actually taken. With the "report occupied when unsure" rule, entry-side undercounts are the dangerous error and should be what testing focuses on.

### Gaps
- No published measurement of ramp or garage counting accuracy for **Indian two-wheelers** under controlled conditions. Every Indian number is from open roads. A UC-specific replay test (several hundred crossings per point, including evening peak) is the only way to get a defensible figure.
- Semarang's per-class motorcycle counting accuracy could not be extracted (abstract only).
- No data on UC ramp geometry: ceiling height, lane width, whether two-wheelers and cars share a lane, typical speeds. This determines top-down feasibility and lens choice.
- No measured accuracy for commercial "AI vehicle counting" cameras on Indian two-wheelers; vendors either give no figures or give unverifiable ones.

---

## Q2. Count drift over a day and auto-correcting it against bay-level occupancy

### Takeaway
Entry/exit (ramp) counting accumulates error. Even with each count point above 99%, one consultancy estimates system accuracy can fall to **~85% over 30 days** without recounts. The established fix is a **hybrid design**: ramp counts give fast, low-latency events, and a periodic **per-bay or per-zone occupancy observation** (video classifier) resets the running count when the two disagree beyond a threshold. That is typically done when occupancy is lowest and nothing is moving, and the reset logic was patented by Xerox/Conduent in 2016. Per-bay (single-space) systems do not accumulate error, so they should be the authority wherever they can see.

### Cited Findings
- **Count accrual:** in-motion (entry/exit/up/down) systems add and subtract counts to estimate occupancy, so errors build up over time. No more than ~50% of errors typically cancel. With each point above 99% and a properly installed system, accuracy "may decline to around 85%" over 30 days without manual intervention such as a recount. The article recommends system-wide **physical counts every few days, ideally off-hours**. — [Walker Consultants (2020)](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/)
- **Single-space (per-bay) systems** generally beat in-motion systems because presence is easier to detect at rest and errors stay confined to individual stalls. The article's target is **>99.5%**, stable over time with no accrual, though stalls can still be misreported. — [Walker Consultants](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/)
- **Patented hybrid reset (US 9,946,936 B2, filed 12 Apr 2016, granted 17 Apr 2018; Xerox → Conduent; listed expired, fee-related).** Inductive loops count +1/−1 at entrances and exits, and their errors accumulate. A per-spot video classifier (ROI + HOG features + threshold) produces an independent occupancy count, which serves as a baseline "typically once a day when occupancy is lowest." Both counts are logged about every minute, with video taken when no vehicles are in transit. The difference is averaged over about an hour, and the sensor count is **replaced by the video count when the averaged difference exceeds a user-set threshold**. — [Google Patents US9946936B2](https://patents.google.com/patent/US9946936B2/en)
- **Baseline-and-adjust designs persist errors** until the baseline is reset. The RedStorm system starts from a baseline of available spaces and subtracts entries or adds exits. — [Signal-Tech RedStorm planning](https://www.signal-tech.com/redstorm/planning)
- **Loop sensors drift too:** loop detector characteristics drift with temperature and other environmental conditions, and running-average filters have proven inadequate for long-range changes. — [USPTO loop-detector patents (e.g., 4491841)](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4491841); [USPTO 7221289](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7221289)

### Inferences
- **Suggested UC design: hybrid, with bays as the authority and ramps for speed.**
  - **Car zones (C0–C3 per level, slot-level visible):** per-bay occupancy from the colleague's bay-polygon detector is the ground truth. A ramp exit event can mark "vehicle leaving level X" immediately, for latency, but a **slot turns free only when the bay detector confirms it empty for N seconds**. That satisfies "free only after definitely left."
  - **Two-wheeler rows (W1–W6, count-only):** "bikes hide bikes", so per-row camera counts are themselves approximate. Ramp counts give the per-level 2W total, and per-row camera estimates act only as a sanity check. The honest UI is **per-level 2W free count with a confidence state, not per-bike slot location**.
  - **Reset rules:**
    - Run a scheduled reset at a known-empty or near-empty time if one exists. Confirm whether any vehicles stay overnight.
    - Reconcile continuously, as in the patent: when |ramp-derived count − bay-observed count| averaged over a window exceeds a threshold, flag the level and snap to the observed count for car zones.
    - Under the fail-safe rule, when sources disagree, show the **more occupied** of the two.
- **Error budget illustration (not measured):** with ~1,000 2W movements a day through a ramp and 99% per-point accuracy, about 10 miscounts a day could accrue unless reconciled. That is why a reconciliation source is required, not optional.
- Log every count event with timestamp, direction, class and track confidence (no images). Accuracy audits by replay against the existing CCTV DVR recordings then need no extra video storage by this system.

### Gaps
- No vendor manual found that documents scheduled zero-occupancy resets in detail. The DSP-21 loop manual lists "Detector Reset" and "Channel Reset" but the content wasn't retrieved.
- Unknown whether the UC basement is empty at any hour (overnight parking, hostel residents, staff).
- No published drift figures specific to camera-based ramp counting of two-wheelers.

---

## Q3. Non-camera alternatives for ramp counting (inductive loops, IR beam-break, mmWave radar, ToF/LiDAR) with INR prices

### Takeaway
Sensors are cheap (a few hundred to a few thousand ₹ per point), but each has a **two-wheeler problem**:
- Loops are known to miss motorcycles and small vehicles, and they drift.
- Beam-breaks count interruptions but cannot reliably tell 2W from 4W or separate bikes riding side by side.
- Low-cost mmWave and ToF modules are hobby-grade and need custom firmware and validation.

They are useful as a **second, independent count** at a ramp, to cross-check the camera and catch camera outages. On their own they won't give class-wise exactness.

### Cited Findings
- **Inductive loops.** Prices (IndiaMART listings, unverified):
  - single-channel loop detectors ₹1,500 (Jenshri, New Delhi), ₹2,200–2,250 (New Delhi sellers), ₹2,600 (Aresa, Ahmedabad);
  - dual-channel ₹2,500–2,850;
  - multi-channel ₹14,500; industrial ₹8,000;
  - loop wire ~₹120/m (100 m MOQ, TradeIndia).

  — [IndiaMART loop detector category](https://m.indiamart.com/impcat/loop-detector.html); [Dual-channel listing](https://m.indiamart.com/proddetail/dual-channel-inductive-vehicle-loop-detector-2854707988697.html); [TradeIndia loop wire](https://www.tradeindia.com/products/600-volts-8206-50-feet-thickness-0-35mm-traffic-inductive-loop-vehicle-coil-wire-cable-7499492.html)
  - **Two-wheeler weakness:** motorcyclists, bicyclists and even small cars "may find that some of these traditional loop detectors do not easily detect their presence". — [SCDOT, How loop detectors work](https://www.scdot.org/travel/loop-detectors.html). Vehicles with little conducting material (motorcycles) may not change loop inductance enough to trigger. — [USPTO 3984764 background](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/3984764)
  - Quadrupole loops are often recommended for sensitivity (Wisconsin DOT). — [WisDOT TSDM 08-01-06](https://wisconsindot.gov/dtsdManuals/traffic-ops/manuals-and-standards/tsdm/08/08-01-06.pdf). A Texas field study found quadrupoles **less** sensitive than comparably sized loops for most vehicles. — [UT Austin CTR study](https://library.ctr.utexas.edu/digitized/TexasArchive/MS4102.pdf)
- **IR beam-break / photocells:**
  - Wireless photocell for parking ~₹2,000/piece, and a boom-barrier photocell ₹2,100 (IndiaMART). — [IndiaMART traffic counters / parking sensors](https://m.indiamart.com/impcat/traffic-counters.html); [Parksmart listings](https://m.indiamart.com/parksmart-technologies-delhi/?pos=6)
  - DIY directional design: two 940 nm beam pairs about 2 m apart. Beam A then Beam B within 3 s counts as entry; the reverse counts as exit. IR LED/phototransistor pairs cost ₹5–15, and outdoor use needs an IP65+ enclosure. — [Zbotic IR beam counter guide](https://zbotic.in/parking-lot-security-ir-barrier-beam-and-counter-system/)
  - Road-traffic counters on IndiaMART are listed at ₹15,000 and ₹45,000 (not parking-specific). — [IndiaMART traffic counters](https://m.indiamart.com/impcat/traffic-counters.html)
- **mmWave radar:**
  - NANORADAR SP15 24 GHz short-range radar ₹7,160/piece (IndiaMART, "made in India"). — [IndiaMART radar detectors](https://m.indiamart.com/impcat/radar-detectors.html)
  - Hi-Link HLK-LD2450 24 GHz tracking radar module: ₹999 (Probots, out of stock) to ₹4,000 (Cart2India). — [Probots](https://probots.co.in/hlk-ld2450-24ghz-mmwave-tracking-radar-sensor.html); [Cart2India](https://www.cart2india.com/motion-detectors/jmt-hlkld2450-24ghz-trajectory-sensor-ism-smart-home-human-movement-tracking-radar-induction-module-distance-angle-speed-measurement-1piece/00000000004391117899)
  - Hikvision markets radar detectors as an alternative to loop and IR detectors for vehicle access control (no price found). — [IndiaMART radar listing context](https://m.indiamart.com/impcat/radar-detectors.html)
  - No Indian listing or price was found for 79 GHz units.
- **ToF / LiDAR (overhead height profiling):**
  - Benewake TF-Luna (8 m) ₹1,699–2,299. — [Probots](https://probots.co.in/benewake-tf-luna-lidar-distance-sensor-8m-uart.html); [Indian Hobby Center](https://indianhobbycenter.com/products/tf-luna-micro-lidar-8m-distance-sensor)
  - TFmini-S (12 m) ₹2,706. — [Indian Robo Store](https://indianrobostore.com/product/benewake-tfmini-s-lidar-sensor-with-i2c-interface-for-compact-distance-measurement)
  - TFmini Plus ₹3,350. — [IndiaMART](https://m.indiamart.com/proddetail/tfmini-plus-lidar-module-short-range-distance-sensor-2853807789188.html)
  - Patents describe overhead distance-sensor pairs over a garage lane: two sensors give direction, ~20 Hz is enough for garage speeds, and they can filter pedestrians. — [USPTO 11151874](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11151874)
- **Other parking sensors:** ceiling ultrasonic nodes detect a car in the space below at up to 4 m. Magnetometers are offered as a loop alternative and sense "large iron objects such as cars", which implies weaker response to bikes. — [Banner Engineering, vehicle detection for traffic and parking](https://www.bannerengineering.com/be/en/solutions/vehicle-detection/traffic-parking-tolls.html)
- **Camera hardware for reference (listings):**
  - Hikvision AcuSense 2 MP turret with human/vehicle classification ~₹27,230 incl. GST and duties. — [Tanotis](https://tanotis.com/products/hikvision-acusense-pci-t12f6s-2-mp-ir-fixed-turret-network-camera-6mm-lens)
  - Hikvision dual-lens people-counting camera ~₹1,04,175 (indoor foot traffic, not vehicles). — [Tanotis](https://www.tanotis.com/products/hikvision-ds-2cd6825g0-c-is-4mp-dual-lens-network-people-counting-camera)
  - Milesight AI road-traffic bullet supports vehicle counting by type; price on request. — [Milesight product page](https://www.milesight.com/product/ai-lpr-motorized-pro-bullet-plus)
  - The colleague's proposal budgets extra plain cameras at ₹3k–8k each. — CONTEXT.md (project file)

### Inferences
- **Ranking for a basement ramp with 2W and 4W traffic:**
  1. Camera with tracking: the only option that gives class and direction, and handles side-by-side bikes if mounted steeply.
  2. Overhead ToF or radar pair: direction plus a height or length profile that could separate cars from bikes, but needs custom development and validation.
  3. Dual IR beams: cheap direction-only cross-check.
  4. Loops: poor for bikes, need slab cutting in a basement ramp, drift.
- **Cheap redundancy pattern:** camera as the primary counter, plus a dual-beam or ToF pair at the same ramp as an independent "something crossed, direction X" signal. If the camera misses a crossing that the beam saw, raise the level's uncertainty (fail-safe: occupied) instead of guessing.
- Hobby modules (HLK-LD2450, TF-Luna) are fine for a prototype. A production install needs industrial enclosures, mounting and power, which can easily cost more than the sensor.
- A beam-break cannot separate two bikes riding abreast, because both break the same beam once. Only a spatially resolving sensor (camera, multi-target radar, or several ToF points across the lane) can.

### Gaps
- No measured 2W/4W classification or counting accuracy found for low-cost mmWave or ToF sensors in a parking-ramp setting.
- No INR price found for a ready-made directional parking counter, whether beam-based or radar-based.
- Installation and labour costs for loops in an existing basement slab were not found.

---

## Q4. Privacy and legal position (DPDP Act 2023 + DPDP Rules 2025) for in-memory camera analytics that store nothing and read no plates or faces

### Takeaway
Outputs that are only **counts and bay-occupied booleans, with no identifier, are almost certainly not personal data**. The momentary capture and in-memory processing of camera frames that may show identifiable riders is arguably still "processing" of digital personal data. The Act has **no express exemption for transient or anonymised processing**; commentary only says anonymised data is *likely* outside the Act. The risk is low, but the sensible posture is:
- clear signage and a short privacy note;
- no frame persistence;
- access controls;
- a written purpose (occupancy display only);
- a separate, approved and time-limited process for any footage kept to train or validate models.

Most DPDP Rules obligations begin around **13 May 2027**, unless MeitY's proposed compression to 12 months is notified; that could not be confirmed. **[LEGAL CELL]**

### Cited Findings
- **Personal data** under the DPDP Act means data about an individual who is identifiable by or in relation to that data. — [Chambers, "Defining the scope of personal data in Digital India"](https://chambers.com/articles/s-r-data-defining-the-scope-of-personal-data-in-digital-india)
- **Processing** (s.2(x)) covers wholly or partly automated operations on digital personal data, including collection, recording, storage, use, and erasure or destruction. — [DPDP Act 2023, India Code (official PDF; fetch was blocked with 403 this session, so verify the wording)](https://www.indiacode.nic.in/bitstream/123456789/22037/2/a2023-22.pdf)
- **Anonymised data:** the Act does not expressly exempt anonymised or pseudonymised data, but anonymised data is "likely to be outside DPDPA's purview." — [Cyril Amarchand Mangaldas DPDPA FAQs (Dec 2025)](https://www.cyrilshroff.com/wp-content/uploads/2025/12/FAQs-DPDPA.pdf). The Act does not apply to personal data in non-digitised form. — [DLA Piper, Data Protection in India](https://www.dlapiperdataprotection.com/?c=IN&t=law)
- **CCTV commentary (practitioners, not statute):**
  - Footage that identifies a person is personal data. — [SS Rana, "Peeping in through CCTV surveillance"](https://ssrana.in/?p=40727)
  - There is little clarity on whether passive CCTV footage falls within scope. Common risks are inadequate notice, overbroad coverage, excessive retention and unrestricted access. — [Mondaq/KS&K, real estate and proptech under DPDP](https://webiis08.mondaq.com/india/privacy-protection/1743308/data-privacy-risks-for-real-estate-and-proptech-businesses-under-dpdp-regime-surveillance-kyc-and-customer-trust)
- **No "legitimate interests" ground.** Section 7 lists closed legitimate uses. These include 7(a), data voluntarily provided for a specified purpose, and 7(i), employment purposes including safeguarding the employer. Everything else needs consent. — [dpdpa.com Section 7](https://www.dpdpa.com/dpdpa2023/chapter-2/section7.html); [Taxmann on s.7](https://www.taxmann.com/post/blog/legitimate-uses-section-7-dpdp-act)
- **DPDP Rules 2025 (G.S.R. 846(E), notified 13 Nov 2025):**
  - Rules 1, 2 and 17–21 took effect on publication, Rule 4 (consent managers) one year later, and **Rules 3, 5–16, 22 and 23 eighteen months after publication** (≈ May 2027).
  - Rule 3: notice must be standalone and in plain language, with an itemised description of the data, the specified purpose, and links for withdrawing consent, exercising rights and complaining to the Board.
  - Rule 6: reasonable security safeguards, including encryption or masking, access control, access logging, and retaining such **logs and personal data for one year** for breach investigation.
  - Rule 7: breach intimation to affected people without delay, and to the Board without delay with details **within 72 hours**.
  - Rule 8(3): retain personal data, associated traffic data and logs of processing for a **minimum of one year**.
  - Rule 9: publish contact details of a DPO or responsible person.

  — [DPDP Rules 2025 gazette text (PDF)](https://dpdpa.com/DPDP_Rules_2025_English_only.pdf)
- **Education-sector carve-out (children only).** The Fourth Schedule exempts educational institutions from verifiable parental consent for tracking and behavioural monitoring done for educational activities or the safety of enrolled children. This only matters if any enrolled students are under 18. — [DPDP Rules 2025, Fourth Schedule Part A item 3](https://dpdpa.com/DPDP_Rules_2025_English_only.pdf)
- **Possible earlier deadline:** MeitY proposed cutting the 18-month window to 12 months (comments due 4 Feb 2026). An April 2026 law-firm note still called it a plan, and no notified amendment was found. — [Mondaq/SS Rana, "MeitY plans to cut short DPDP compliance timeline"](https://www.mondaq.com/india/data-protection/1773554/meity-plans-to-cut-short-dpdp-compliance-timeline-and-notify-cross-border-restrictions-for-sdfs); [Storyboard18](https://www.storyboard18.com/amp/digital/meity-seeks-industry-views-on-fast-tracking-dpdp-act-rollout-proposes-12-month-compliance-timeline-88332.htm)
  - A "Removal of Difficulties Order" was reportedly gazetted on 7 Oct 2026. One source gives 13 Mar 2027 for sections 9–10, which conflicts with other dates. — [India Briefing](https://www.india-briefing.com/news/dpdp-removal-of-difficulties-order-2026-consent-data-audit-47274.html/)
- **Gujarat Public Safety (Measures) Enforcement Act, 2022** (Gujarat Act No. 6 of 2022; translated from the Gujarati bill text):
  - "Public safety measures" means access control and **CCTV with arrangements to store footage for 30 days, at entry/exit points and designated parking areas** of covered establishments.
  - Owners must keep 30 days of footage and hand it over when an authorised officer asks.
  - Non-compliance after inspection carries ₹10,000 for the first month and ₹25,000 per month thereafter.
  - The Statement of Objects names educational institutions among places that attract crowds.

  — [Gujarat Bill No. 6 of 2022 (PRS India)](https://prsindia.org/files/bills_acts/bills_states/gujarat/2022/BillNo.6of2022Gujarat.pdf); [India Code entry](https://www.indiacode.nic.in/handle/123456789/19403). News reports put the coverage threshold at about **1,000 visitors at once or per day**. — [India TV News (Jul 2022)](https://www.indiatvnews.com/news/india/gujarat-cctvs-installation-must-if-1000-guests-visit-premises-august-1-bhupendra-patel-educational-sports-events-religious-places-latest-updates-2022-07-31-796261)

### Inferences
- **Two separate processing activities.**
  1. The university's **existing CCTV → DVR recording**, which Gujarat law likely requires to be kept 30 days if the campus is a notified establishment. It is owned by Security, already exists, and is not this project's responsibility.
  2. **This project's analytics**, which reads the stream, infers counts in memory, and discards frames. Notice should mention the new purpose, because the same cameras are now used for occupancy counting.
- **Sensible notice (short):** signs at each ramp and basement entrance, in English and Gujarati, saying for example: "Camera-based vehicle counting in operation for live parking availability. This system does not read number plates or recognise faces and does not store video. CCTV is recorded separately by Campus Security [retention]. Contact: [DPO/office, email]." Add a one-paragraph privacy note on the web app linking to the university privacy policy. This lines up with Rule 3 and Rule 9 expectations ahead of the 2027 deadline.
- **Engineering guardrails that keep the analytics on the anonymous side:**
  - no frame or crop persistence;
  - no track IDs persisted beyond a crossing event;
  - no plate or face models loaded;
  - the published API returns aggregates only;
  - debug views restricted to named admins on the campus LAN.
- **The risky part is training data.** Recording ramp footage to label for YOLO fine-tuning, or to replay for accuracy audits, *is* storage of personal data. Treat it as a separate, approved activity: written approval from Security and the legal cell, limited duration, blurring of faces and plates before labelling, deletion after use, and notice. Where possible, use the existing DVR recordings under Security's control instead of making new copies. **[LEGAL CELL]**
- Rule 8(3)'s one-year minimum retention applies to "personal data, associated traffic data and other logs of the processing". If the analytics stores no personal data, only aggregate count logs exist. Whether Rule 8(3) creates any duty for transient processing is untested and should be checked. **[LEGAL CELL]**

### Gaps
- No Indian regulator guidance or case law found on whether transient in-memory video analytics counts as "processing personal data" under DPDP. The position above is inference from the definitions and commentary.
- Could not fetch the official DPDP Act text (403 on India Code and MeitY), so the s.2(x) wording is from secondary sources and should be verified.
- Whether Ahmedabad University is a notified establishment under the Gujarat Public Safety Act, and what retention Security currently uses, is unknown.
- Whether the 12-month compression or any other amendment to the DPDP Rules commencement was notified by Nov 2026 is unconfirmed.

---

## Q5. Rejected option, summarised briefly: ANPR (plate reading), for the record only

### Takeaway
ANPR was dropped by the project lead. The evidence also argued against it for Phase 1:
- Open-source accuracy on Indian plates, especially two-line two-wheeler plates, is poor without custom training.
- Dedicated ANPR cameras cost about ₹43k–54k each.
- Commercial software is a recurring cost in USD.
- Plate data would bring full DPDP obligations.
- Owner lookup through VAHAN is effectively closed to private entities.

### Cited Findings
- **Measured on Indian plates (ILPR dataset, 16,192 images and 21,683 plates from 10 states; 5,393 bike images).** Plate detection AP50 was 0.831. LPRNet character accuracy was **75.6% (warped crop) / 66.3% (rectangular crop)**, and the authors say LPRNet "fails to decode characters for two-row plates." — [Tanwar et al., arXiv 2111.06054](https://arxiv.org/pdf/2111.06054)
- **About 95% of two-wheelers and autos have multi-line plates** (vs ~90% single-line for cars). A model pretrained on Chinese CCPD data scored about 3% on Indian images. — [arXiv 2207.06657](https://arxiv.org/pdf/2207.06657)
- **fast-plate-ocr's** global model reaches 93.3% plate accuracy on its own 65+ country validation set; India's inclusion and multi-line support are not stated. — [fast-plate-ocr model zoo](https://ankandrew.github.io/fast-plate-ocr/latest/inference/model_zoo/)
- **Indian trucks (YOLOv7 + PARSeq):** 95.82% validation recognition at a single weighbridge site. — [arXiv 2211.13194](https://arxiv.org/pdf/2211.13194)
- **Plate Recognizer (USD):** Snapshot $50 for 50k lookups/month up to $250 for 500k; Stream $35 per camera per month ($45 with make/model/colour); a perpetual offline licence is priced on request with 20% annual maintenance. — [Plate Recognizer pricing](https://platerecognizer.com/pricing/)
- **ANPR cameras (listings):** Hikvision ₹42,900 (Telenet, Chennai) and CP Plus 4 MP CP-UNC-TT41L3-VM ₹53,500. ANPR boom-barrier systems are listed at ₹80,000–₹2,75,000. — [IndiaMART Hikvision ANPR](https://m.indiamart.com/proddetail/anpr-automatic-number-plate-recognizer-camera-20915103897.html); [IndiaMART CP Plus ANPR](https://m.indiamart.com/proddetail/4mp-anpr-cp-plus-cp-unc-tt41l3-vm-ir-ai-enforcement-camera-2849632340891.html); [IndiaMART ANPR barrier](https://m.indiamart.com/proddetail/magtech-boom-barrier-with-anpr-and-display-2857631286662.html)
- **Pixel requirement:** most LPR software needs 100–150 px across the plate width, and Axis recommends under 30° total angle. An Indian two-wheeler rear plate is 200 × 100 mm in two lines, versus 500 × 120 mm for cars. — [Axis LPC white paper](https://www.axis.com/dam/public/f4/76/27/license-plate-capture-en-US-335780.pdf); [Wikipedia, Vehicle registration plates of India](https://en.wikipedia.org/wiki/Vehicle_registration_plates_of_India)
- **Owner lookup:** NIC said in an RTI reply that VAHAN/SARATHI sharing with private entities was **discontinued with effect from 1 Oct 2026**. — [Internet Freedom Foundation, 20 Oct 2026](https://internetfreedom.in/who-reads-your-vehicle-record-nic-gave-us-numbers-morth-gave-us-a-generic-webpage/)
- **Other identity factors considered (only if identity is ever revisited):** UHF windshield tags cost ₹15–25 each and long-range readers ₹18,000–45,000 (IndiaMART/TradeIndia listings). UHF tags can be copied. — [IndiaMART Eco Track](https://m.indiamart.com/ecotracksystems/integrated-reader.html); [Studio Matrx RFID guide](https://www.studiomatrx.org/guides/rfid-vehicle-access-india). FASTag parking requires onboarding through an NPCI/IHMCL-approved acquirer bank. — [IHMCL parking policy](https://ihmcl.co.in/wp-content/uploads/2025/07/Updated-Parking-Policy.pdf)

### Inferences
- Dropping ANPR removes the hardest accuracy problem (two-line two-wheeler plates) and the heaviest legal burden. The cost is that **per-vehicle identity and per-vehicle entry/exit times are not available**. The system can give accurate counts per class, per level and per direction, plus slot-level car occupancy where bay cameras see. That trade-off should be stated plainly to the project lead.

### Gaps
- A search snippet said Plate Recognizer's own blog reports India accuracy "seldom exceeds 70%" in competitor comparisons. The page could not be verified, so the figure is not used.
- No measured accuracy found for PaddleOCR or EasyOCR on Indian two-wheeler plates. This is no longer needed.
