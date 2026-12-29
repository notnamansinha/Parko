# Slot-Level Parking Occupancy Detection Technologies: Camera Vision vs Per-Bay Sensors vs Hybrids (UC basement B-1/B-2, then GICT open ground)

Research date: 2026-11-27. Scope: detection hardware/software per zone type (indoor car bays, indoor two-wheeler rows, outdoor open ground), with accuracy, latency, cost (INR where possible), failure modes, model licensing and edge compute.
Currency note: USD figures are given as found. Where converted, an assumed rate of about ₹85–90 per USD is used. That rate is the writer's assumption, not a sourced figure; check the live rate. Indian retail listings below generally already include import duty and often GST (stated per item where the listing says so). No sourced import-duty figure was found (see Gaps).
Evidence labels used below: **[measured]** = peer-reviewed or field-measured result; **[vendor claim]** = datasheet or marketing figure; **[listing]** = retail or marketplace price; **[secondary]** = figure repeated by a third party.

---

## 1. Real-world accuracy of camera-based per-bay occupancy (indoor garage vs outdoor), failure modes and mitigations

### Takeaway
Camera-based bay classification reaches about 95–99.9% accuracy when trained and tested on the same lot and camera views. It falls to roughly 87–93% on an unseen lot or a very different viewpoint, and well below that for low-mounted (1–3 m) cameras across many sites. Almost all benchmark evidence is outdoor (PKLot, CNRPark-EXT). Indoor-garage evidence is thin: one field study reports more than 95%, and one simulation study looks at occlusion. No source reports a 0% "false-free" rate. The project lead's "no approximation errors" cannot be promised from the literature. It has to be engineered through camera placement, site-specific training, temporal confirmation, and a fail-safe "occupied/unknown" default, and then verified with the team's own ground-truth survey.

### Cited Findings
**Within-dataset or same-lot accuracy (mostly outdoor) [measured]**
- Deep CNN + SVM on PKLot: average accuracy 99.7% across weather conditions. A transfer-learning-only variant averaged 96.65%. The paper flags frequent occupancy changes during office hours as a source of ambiguity for partially occupied spaces. — [Acharya et al. 2021 (TU Wien)](https://repositum.tuwien.at/bitstream/20.500.12708/18078/1/Acharya-2021-Parking%20Occupancy%20Detection%20and%20Slot%20Delineation%20Using%20Deep%20...-vor.pdf)
- APSD-OC (slot detection + occupancy classification) on PKLot. Slot detection precision/recall was 97.73%/97.73% (UFPR05) and 95.76%/92.94% (PUCPR). Classification trained on one PKLot lot and tested on another gave 95.29%–99.19% (same-lot 99.92–99.98%). On CNRPark-EXT, training on all data gave 99.67% (vs 98.11% for CarNet). Across weather pairings (sunny/overcast/rainy), accuracy was above 98% throughout. — [APSD-OC, arXiv 2308.08192](https://arxiv.org/pdf/2308.08192)
- The same paper also measured viewpoint sensitivity. Trained on CNRPark camera C1, accuracy on cameras C2–C9 was 95.75–99.19%. Trained on C8, accuracy on C1 was 92.79%, the worst case, caused by a side-view vs front-view mismatch. A moving camera broke the fixed-camera assumption, so UFPR04 results were withheld. Distant, small slots were excluded. Trees and objects caused occlusion that lowered recall. — [arXiv 2308.08192](https://arxiv.org/pdf/2308.08192)
- Real outdoor deployment (Gachon University, Korea): YOLOv8n on a Raspberry Pi 4–class box, two cameras, aerial-style view from above 15 m. Precision 0.991, recall 0.975, mAP@0.5 0.992. F1 works out to about 0.98 (computed). A majority-vote temporal window was used, but its length was not stated. — [Real-Time Parking Space Management on Low-Power Embedded Platform, PMC12656557](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/)

**Generalization to a new lot or camera (most relevant to "train once, deploy at GICT") [measured]**
- A related-work table averages **87–93% accuracy when no target-lot samples are used**. Hochuli et al. 2022 custom CNN: 89–97% on PKLot. Grbić & Koch 2023 ResNet34: 92–99% on PKLot + CNRPark. — [arXiv 2309.16495](https://arxiv.org/html/2309.16495v1)
- Early PKLot work reached about 90% without domain-specific adaptation. A 2025 few-shot approach reached about 97% with **only 256 labelled samples** from the target lot under a cross-dataset protocol. — [BRACIS 2025 PKLot paper](https://www.ppgia.pucpr.br/~jean.barddal/assets/pdf/2025_BRACIS_PKLOT.pdf)
- Mixed indoor/outdoor lots with **low cameras mounted at 1–3 m** (SNU-SPS: ~3,500 full-HD images, 15 training lots, 6 unseen test lots). The OcpDet detector got recall 0.56 and per-class scores of about 0.83 (occupied) and 0.80 (available). On high-view PKLot the same model got recall 0.88–0.98. The authors filter out unreliable predictions using a spatial mask and a training-error estimate. Up to 20% of test samples were discarded as unreliable. This is effectively an "unknown" state. — [OcpDet, "Towards an Error-free Deep Occupancy Detector", arXiv 2208.08220](https://ar5iv.labs.arxiv.org/html/2208.08220)
- A detector "may not distinguish a car, a motorcycle, or even a bicycle" without a further grouping step. The same source treats >95% as the needed accuracy for parked-vehicle detectors across all poses and conditions. — [US patent 9542609 (search summary)](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9542609)

**Indoor garage evidence**
- Angle Lake parking garage (Seattle area): a three-month field test reported that the final method (background-based detection + SSD single-shot detector) achieved **over 95% accuracy** in real-world conditions **[measured; attribution from search summary, paper not opened]**. — [par.nsf.gov 10092486](https://par.nsf.gov/servlets/purl/10092486)
- One paper argues that top-view detection is unrealistic for indoor facilities because garage CCTV is side-angled. Camera geometry is a first-order factor. — [arXiv 2208.08220](https://ar5iv.labs.arxiv.org/html/2208.08220)
- Simulated underground garage (YOLO). Light intensity had "virtually no impact" on YOLO performance. **Where** the occlusion falls mattered more than how much was occluded. The hardest case was compound occlusion, where a larger vehicle hides a distant bay. Caveat: this is simulation, and the lighting result may not transfer to real low-light/IR CCTV. — [arXiv 2311.08410](https://arxiv.org/pdf/2311.08410)
- A Chinese underground-parking study (RT-DETR based) treats dim illumination, strong light interference (headlights), complex backgrounds and severe occlusion as the core underground challenges. It built a dedicated occlusion test set and low-light experiments. Numbers were not extracted. — [RT-UPSO-DETR (ejournal.org.cn)](https://www.ejournal.org.cn/rc-pub/front/front-article/download/155766081/lowqualitypdf/融合视觉与几何推理的地下车位全场景检测算法.pdf)
- A parking analytics paper names vehicle occlusion and unclear slot boundaries as the main failure conditions, and chose fixed viewpoints to avoid them. — [arXiv 2203.07792](https://arxiv.org/pdf/2203.07792)
- No reliable source was found that measures pillar occlusion, IR night mode, headlight glare or lens dirt on real basement CCTV (see Gaps).

**Benchmark vs field caution**
- Studies report >99% occupancy-detection accuracy when validated on unseen samples from the *same* dataset. Performance on other data is a separate question. — [Revising deep learning methods in parking lot occupancy detection, arXiv 2306.04288](https://arxiv.org/pdf/2306.04288)
- Street-parking CCTV at MIT, with frames every 15 s and Mask R-CNN. Frame-wise occupancy-time accuracy was 64.9% over the full day and 72.2% at peak. With a tracking/temporal filter (100-frame memory) it rose to **87.5% full-day and 95.8% peak** (96.1% at 150 frames). Accuracy was lower at night, which the authors attribute to poor lighting. A low camera across the street suffered the most occlusion. The authors cite commercial systems ranging from 77% to 98%. — [Deep Learning Based Video System for Accurate and Real-Time Parking Measurement, arXiv 1902.07401](https://ar5iv.labs.arxiv.org/html/1902.07401)

**Mitigations documented**
- Temporal filtering: median, running-average or weighted filtering of per-frame occupancy. When the occupancy state flips, the patches are correlated, and if the correlation is low the prior state is kept. This removes transient occlusions such as passing cars or open doors. — [US 10325165 (Conduent)](https://uspto.report/patent/grant/10325165); [US app 20160093214](https://uspto.report/patent/app/20160093214)
- Frame differencing + detection (Coral Edge TPU system). Solid-colour cars do not change every pixel, so differencing alone can miss parts of a vehicle. — [par.nsf.gov 10518109](https://par.nsf.gov/servlets/purl/10518109)
- Spatial masks: detections outside a soft parking-region mask (overlap threshold γ = 0.7) are suppressed. Low-confidence outputs are discarded and collected for retraining. — [arXiv 2208.08220](https://ar5iv.labs.arxiv.org/html/2208.08220)
- Clustering and spread analysis to reject passing cars and parking violations. — [arXiv 2308.08192](https://arxiv.org/pdf/2308.08192)
- Data hygiene for the training set: blur filtering (variance of Laplacian), low-brightness filtering, de-duplication, occlusion filtering. — [PMC12656557](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/)

### Inferences
- For UC car bays (C0–C3), the realistic target is about 98–99.5% per-bay-observation accuracy **for bays graded "fully seen"** after site-specific fine-tuning on a few hundred to a few thousand labelled UC crops. Bays behind pillars, or bays that a parked SUV/van hides from a single side-angled CCTV, will not reach that. They need a second viewpoint, a dedicated low-cost camera, or a per-bay sensor (consistent with the compound-occlusion and low-camera findings above).
- Classifier-on-bay-crop methods (PKLot/CNRPark style) are reported at higher accuracy than generic detectors for fixed views (OcpDet authors note a classifier scored about 0.99 on PKLot vs their detector). A practical pattern is a detector (YOLOX/RT-DETR/D-FINE) for a vehicle-in-polygon test **plus** a small per-bay crop classifier trained on UC footage, with both required to agree before a bay is declared free.
- "False-free" (bay shown free while occupied) is the error the project lead cares about, but the literature almost never reports it separately from overall accuracy. The team must define and measure it themselves in the ground-truth survey (e.g., false-free rate per 1,000 bay-observations, split day/evening/night).
- Retraining or few-shot adaptation per site is unavoidable for GICT and later sites. Generalization without target data is about 87–93%. About 256 labelled target samples recovered about 97% in one study.

### Gaps
- No peer-reviewed measurement of YOLO-family accuracy on real Indian basement CCTV (low ceilings, pillars, IR night mode, dust on lenses) was found.
- No source separately quantifies headlight glare, camera shake or lens dirt effects on bay classification.
- No published false-free rate (FP-free / FN-occupied split) for any camera system was found.
- The Angle Lake garage attribution and details came from a search summary; the paper was not opened.

---

## 2. Making "freed" events trustworthy and fast: confirmation logic and end-to-end latency

### Takeaway
Every smoothing method trades latency for accuracy. Published sensor products filter over several measurements (for example 3–4 s for an ultrasonic bay sensor). Camera systems using long tracking memories (the MIT system) lag by minutes. Inference itself is fast: per-frame processing is about 0.2–0.4 s even on a Raspberry Pi 4. The dominant latency in a camera system is therefore the **confirmation window** the team chooses, not compute. An asymmetric rule (fast to mark occupied, slower to mark free, e.g., about 5–10 s of consecutive "empty" at 1–2 fps) gives a realistic vehicle-leaves → screen time of about 6–15 s for cameras, versus about 4–8 s for wired ultrasonic sensors. The camera figure is the writer's estimate, not measured.

### Cited Findings
- Carlo Gavazzi SBPSUSL indoor ultrasonic bay sensor (with coloured LED): **total response time 3.0–4.0 s with 8-measurement filtering**, mounting height 2.0–4.0 m, MTBF 70,000 h **[vendor datasheet]**. — [Gavazzi SBPSUSL datasheet (Mouser)](https://www.mouser.com/datasheet/2/1032/SBPSUSL_eng-1806076.pdf); [Gavazzi SBPSUSL45](https://www.gavazzi.no/wp-content/uploads/sbpsusl45.pdf)
- A general RS485 ultrasonic ranger lists 15–750 ms output response time (a single measurement before any filtering) **[vendor spec]**. — [DFRobot SEN0592](https://www.dfrobot.com/product-2729.html); [Core Electronics listing](https://core-electronics.com.au/ultrasonic-distance-ranging-obstacle-avoidance-sensor-5m-rs485-ip67.html.plain.md)
- Embedded YOLOv8n pipeline (Pi 4–class, 10 FPS sustained): **end-to-end p50 195 ms, p95 about 400 ms** per frame. Temporal majority voting over a window was used, but its length and the added delay were not reported **[measured]**. — [PMC12656557](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/)
- MIT tracking filter: sampling every 15 s with a 100-frame memory. The filter infers a car's location for a frame about half the memory window in the past, so output is "almost real-time". By the writer's calculation from the paper's parameters this is about 12.5 min of lag. The authors say inferring from more recent frames trades accuracy for immediacy **[measured design trade-off]**. — [arXiv 1902.07401](https://ar5iv.labs.arxiv.org/html/1902.07401)
- Conduent temporal filters (median/running average over current + previous frames; keep prior state when patch correlation is low) are designed to suppress transient occlusions. No frame-count delay is stated. — [US 10325165](https://uspto.report/patent/grant/10325165)
- Hikvision describes its guidance cameras as updating "immediately when a space fills, or becomes free" **[vendor claim, no latency number]**. — [Hikvision parking guidance page](https://www.hikvision.com/uk/products/ITS-Products/Parking-Guidance)
- TI recommends sampling an ultrasonic bay sensor at intervals to save power, which trades responsiveness for energy (relevant to battery sensors) **[vendor app note]**. — [TI SLAA911](https://ti.com/lit/pdf/slaa911)
- Battery geomagnetic sensors report on events (life is quoted per "parking events per day", e.g., 10 years at 20 events/day). Transmission is event-driven, but a detection-confirmation delay is not stated in the snippets found **[vendor claim]**. — [Nwave NPS310SM (Helium docs)](https://docs.helium.com/network-iot/devices/ready-to-use/nwave/nps310sm)

### Inferences
- **Writer's latency budget for the UC camera design (to be validated, not sourced):**
  | Stage | Typical | Note |
  |---|---|---|
  | RTSP/NVR stream delay | ~0.5–2 s | depends on DVR, GOP and buffer settings; measure on UC hardware |
  | Frame sampling at 1–2 fps | 0.5–1 s | average wait for the next sampled frame |
  | Inference + polygon test | 0.05–0.4 s | 0.2–0.4 s p50/p95 on Pi 4 per PMC12656557; much faster on GPU/NPU |
  | Free-confirmation window (N consecutive empty) | N/fps, e.g., 10 frames at 2 fps = 5 s | the main tunable; occupied can be confirmed on 2–3 frames |
  | Server + SSE push to web/board | <1 s on campus LAN | backend-dependent |
  | **Total vehicle-leaves → "free" shown** | **~6–10 s (optimistic) to ~15 s** | vs ~4–8 s for a wired ultrasonic sensor (3–4 s sensor filter + controller/network) |
- An asymmetric hysteresis (occupied after 2–3 frames, free after about 5–10 s continuous empty **and** a stable empty-bay crop that matches a reference "empty" appearance) meets the "free only when definitely left" requirement without minutes of lag. A long MIT-style tracking memory is unnecessary indoors because bays are fixed and pedestrians and cars only pass transiently.
- Ramp/exit events are useful as **consistency checks**, not as gates for "free". A car can leave a bay and still be inside the basement (re-parking, waiting on the ramp). Requiring an exit event before showing "free" would add the drive-out time (tens of seconds to minutes) and would be wrong for re-parks. Use ramp counts to raise an alarm when the sum of bay states and the ramp-derived total disagree beyond a threshold.
- To lower latency without losing precision, sample the **sub-stream** at 2–5 fps only for bays in a "transitioning" state (recent detection change). Steady-state bays can run at 1 fps.

### Gaps
- No published measurement of end-to-end "vehicle leaves → app shows free" latency for either camera or sensor guidance systems was found. Vendor pages say only "real-time" or "immediately".
- No source gave RTSP latency for Hikvision/Dahua DVRs. The team should measure it at UC.
- Geomagnetic sensor confirmation delays (seconds before reporting a departure) were not found in datasheets reviewed.

---

## 3. Per-bay sensors: ultrasonic overhead, geomagnetic, IR, radar/mmWave, camera-per-few-bays guidance cameras

### Takeaway
Wired overhead ultrasonic sensors with red/green LEDs are the established indoor technology. They are simple, fast (3–4 s response) and well suited to basements with a ceiling. Indian per-bay prices from vendor sources are about ₹2,500–6,000 per slot for sensor-based guidance, versus about ₹6,000–12,000 per slot for camera-based guidance. Independent data shows magnetometer-only in-ground sensors can be much worse than vendor claims (SFpark about 86%), and they fail around metal and when batteries die. Camera-per-1–6-bays guidance cameras (Hikvision DS-TCP series) also read plates in the bay, but the only accuracy figure is a vendor claim (≥99.99%), and no INR price was found.

### Cited Findings
**Overhead ultrasonic (indoor)**
- Purpose-built indoor bay sensor with coloured LED status: 40 kHz, 0° angle, mounting 2.0–4.0 m, response 3–4 s with 8-measurement filtering, MTBF 70,000 h **[vendor datasheet]**. — [Gavazzi SBPSUSL](https://www.mouser.com/datasheet/2/1032/SBPSUSL_eng-1806076.pdf)
- TI recommends ceiling mounting, transducer face-down above the bay, for indoor lots **[vendor app note]**. — [TI SLAA911](https://ti.com/lit/pdf/slaa911)
- Chinese-made ultrasonic guidance sensors with red/green bay indicators and an RS485 bus are sold in India (no price shown) **[listing]**. — [TradeIndia ultrasonic guidance sensor](https://www.tradeindia.com/products/ultrasonic-sensor-for-parking-guidance-794025.html)
- **India per-slot price (vendor blog, Houston Systems, Jan 2026)**: sensor-based ₹2,500–6,000/slot, camera-based ₹6,000–12,000/slot, hybrid ₹5,000–10,000/slot. Mall average ₹3,500–9,000/slot. Accuracy is claimed as "95–98%" for sensor-based and "98%+" for camera-based. The vendor calls these "indicative ranges" **[vendor claim]**. — [Houston Systems blog](https://boombarrierprice.blogspot.com/2026/01/car-parking-guidance-system-camera.html)
- IndiaMART listings: "Parking Guidance System ₹6,000/piece" (unit unclear) and a complete guidance system at ₹3,20,000/piece (no bay count). An LED parking light indicator is ₹3,499/piece **[listing]**. — [IndiaMART parking guidance](https://www.indiamart.com/proddetail/parking-guidance-system-16066792062.html); [The Parking Scout (IndiaMART)](https://m.indiamart.com/theparkingscout/parking-sensor-system.html)
- US benchmark: ultrasonic bay sensors with indicator lights cost **$300–500 per space installed**, depending on labour. An older study put advanced parking management at $250–800/space **[secondary; page returned 403, figures from search summary]**. — [US DOT ITS Knowledge Resources 2020-SC00464](https://www.itskrs.its.dot.gov/2020-sc00464)
- Literature CAPEX table: in-ground sensors $250–800/slot, on-surface IoT sensors $300–500/slot, centralized cameras $100–400/camera **[secondary]**. — [PMC12656557, Table 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/)
- No independent field accuracy study of indoor ultrasonic guidance was found. A University of South Florida garage prototype was tested for 5 days with no accuracy numbers. A University of Washington multi-sensor "Smart Road Sticker" reported over 95% detection and over 1-year battery **[measured, multi-sensor]**. — [USF UPark paper](https://ece.ucf.edu/seniordesign/sp2016su2016/g09/UParkConferencePaper.pdf); [UW thesis](https://digital.lib.washington.edu/researchworks/bitstreams/7a35c77c-b42e-4377-b18d-5e932a52ac0f/download)

**Geomagnetic / radar in-ground or surface (mostly outdoor)**
- Vendors claim about 99% to ≥99.99% accuracy. Dual-mode radar + geomagnetic is claimed at 99%+. Nwave claims 99.7% **[vendor claims]**. — [Semtech/MOKO customer story](https://www.semtech.com/resources/customer-stories/lora-powered-smart-parking-brings-precision-occupancy-management-to-three-continents); [Nwave NPS310SM](https://docs.helium.com/network-iot/devices/ready-to-use/nwave/nps310sm); [AKE LoRaWAN sensor](https://www.akeparking.com/product/lolawan-parking-sensor/)
- Battery life claims depend on event rate: "3 years @ 12 detections/day", "5 years (15 parking times/day)" on a 3.6 V 17 Ah Li cell, "up to 4 years", and Nwave "10 years @ 20 sessions/day" **[vendor claims, across listings]**. — [MOKO LW005](https://www.mokosmart.com/lorawan-geomagnetic-parking-sensor-lw005-ps); [MOKO LW009](https://www.mokosmart.com/lorawan-wireless-vehicle-detection-sensor-lw009/); [Nwave NPS310SM](https://docs.helium.com/network-iot/devices/ready-to-use/nwave/nps310sm); [AKE](https://www.akeparking.com/product/lolawan-parking-sensor/)
- Unit prices: MOKO LW009-SM is **$119** on the official store. Resellers list $135 (Pro, marked down from $180) and $239.99–270 **[listing]**. — [MOKO store](https://store.mokosmart.com/?p=747); [Ozrobotics](https://ozrobotics.com/shop/lorawan-surface-mount-and-inground-parking-sensor/); [EmbeddedWorks](https://embeddedworks.net/product/sens1086)
- Hikvision sells a geomagnetic on-street detector (DS-TDP110-L) **[product page]**. — [Hikvision DS-TDP110-L](https://www.hikvision.com/my/products/parking-management/on-street-parking/geomagnetic-management-system/ds-tdp110-l/)
- **Independent evidence:** SFpark (magnetometer) accuracy is cited at about 86% **[secondary]**. — [arXiv 2203.13976](https://arxiv.org/pdf/2203.13976). Effects of surrounding infrastructure and fluctuating local magnetic fields "do not seem to have been fully understood, resulting in a loss of accuracy". — [Parking Today](https://parkingtoday.com/article/big-ben-on-technology)
- Walnut Creek (US): early false "occupied" reads were traced partly to a large metal drainage grate next to a space. SFpark discontinued sensor data collection when sensor batteries reached end of life. — [RFID Journal](https://www.rfidjournal.com/?p=73858)
- India: NDMC Delhi installed sensors imported from Italy at 35 of 87 ground-level lots. The sensors were reported as causing "major headaches". The headline attributes the problem to air pollution; the article body could not be fetched **[news, search summary]**. — [NewsBytes](https://www.newsbytesapp.com/news/delhi/delhi-s-air-pollution-chokes-parking-slot-sensors/story)
- The LoRa Alliance says Indian smart-parking projects have "not been found to yield expected results due to choosing sub-optimal technologies" **[industry body]**. — [LoRa Alliance white paper](https://lora-alliance.org/wp-content/uploads/2020/11/pdf-_automated_illegal_smart_parking_white_paper.pdf)

**Camera-per-few-bays guidance cameras (Hikvision style)**
- Hikvision DS-TCP140-B: parking-space status accuracy **≥99.99%** and in-bay ANPR **≥99.5%** **[vendor claim]**. Datasheet download returned 403; figures from search summary of the datasheet. — [DS-TCP140-B datasheet](https://assets.hikvision.com/prd/normal/all/doc/m000035452/DS-TCP140-B_Datasheet_20240428.pdf)
- Coverage: 1.3 MP cameras monitor 1–2 spaces, a 4 MP camera covers 3, a dual-lens 4 MP covers 6 bays **[vendor infographic]**. — [Hikvision Parking Guidance infographic](https://www.hikvision.com/content/dam/hikvision/uk/marketing-portal/product-infographic/HIK_Parking-Guidance-Solution_Infographic-1.pdf)
- A 2019 Hikvision brochure quotes "recognition accuracy ≥98.5%" and LPR capture ≥99.5% **[vendor claim]**. — [Hikvision Parking Video Guidance 2019](https://www.hikvision.com/content/dam/hikvision/eu/support/brochures/vertical-solution-brochure/Parking%20Video%20Guidence%20System%20Apr.2019.pdf)
- No INR price for DS-TCP140-B or DS-TCP440-B was found. Both are listed for the India region. — [Hikvision DS-TCP440-B](https://www.hikvision.com/vn/products/ITS-Products/Parking-Guidance/Parking-Guidance/ds-tcp440-b)

**Infrared and mmWave**
- No independent, parking-specific accuracy or India price data for standalone IR or mmWave bay sensors was found. Radar appears mainly as the second mode in dual-mode surface sensors (see Semtech/MOKO above).

### Inferences
- For indoor UC car bays, wired overhead ultrasonic with integrated LED is the lowest-risk "no approximation" technology per bay. It is cheap per unit, has a short response time and a single-bay field of view, and has no line-of-sight issue from pillars or adjacent vehicles. Its weaknesses are wiring and installation labour in a finished basement, plus the RS485/CAN controller and software. Vendor per-slot ranges (₹2,500–6,000) include these.
- Rough UC example (bay count unknown; replace with real numbers): if UC has about 60–100 car bays across B-1/B-2, full ultrasonic guidance would be about ₹1.5–6 lakh at vendor indicative rates. A camera-only design reusing existing CCTV costs mostly the edge PC plus any extra cameras (₹3k–8k each per the colleague's PDF). The ultrasonic design does **not** give plate identity per bay; the Hikvision in-bay ANPR cameras do.
- Geomagnetic in-ground sensors are a poor fit for the UC basement. There are rebar/metal and adjacent-car magnetic effects, the floor must be cored, and the battery-replacement cycle is a long-term TCO and failure risk (the SFpark experience).

### Gaps
- No INR quote for Hikvision/Dahua per-bay guidance cameras or for branded ultrasonic sensors (per-unit, ex-installation) was found. Itemised quotes from 2–3 Ahmedabad integrators are needed.
- No independent indoor field accuracy for ultrasonic bay sensors was found. No India-specific IR or mmWave bay-sensor data was found.
- Installation labour cost (conduit/cabling per bay in a basement) in INR was not found.

---

## 4. Two-wheelers: is per-slot detection feasible?

### Takeaway
No source measured camera accuracy for densely parked Indian two-wheeler rows. Per-place two-wheeler detection exists in practice only where bikes are put into **defined places** (racks/marked bays) and viewed **from above**. The Utrecht/LumiGuide bicycle garages are the reference: ceiling or pole optical sensors each watch 40–60 places. For free-form scooter rows from side-angled CCTV, row-level counting (the colleague's "count-only") or entry/exit counting is the defensible approach. The "honest" display is a count with uncertainty, or a per-bay state only if UC introduces marked 2W bays and overhead cameras.

### Cited Findings
- **LumiGuide / P-route (Utrecht, NL):** optical sensors with software check whether each space is occupied. Images are not captured or saved. Sensors are ceiling-mounted indoors and pole-mounted outdoors. **One sensor detects 40–60 parking places each minute** in single- or two-tier racks and stand-less spots. Free-space counts are shown on street signs and an app. The system also logs "orphaned" bikes **[vendor + municipality; no accuracy figure]**. — [LumiGuide (Dutch Cycling)](https://dutchcycling.nl/participants/lumiguide/); [Utrecht Stationsplein](https://www.utrecht.nl/city-of-utrecht/mobility/cycling/bicycle-parking/bicycle-parking-stationsplein/bicycle-parking-stationsplein-utrecht-largest-in-the-world/); [The Next Web 2015](https://thenextweb.com/news/meet-the-internet-connected-dutch-system-making-it-easier-to-find-a-spot-to-park-your-bike)
- Stationsplein has 12,500 places under this system. — [Utrecht Stationsplein](https://www.utrecht.nl/city-of-utrecht/mobility/cycling/bicycle-parking/bicycle-parking-stationsplein/bicycle-parking-stationsplein-utrecht-largest-in-the-world/)
- Dense motorcycle tracking and counting in **traffic** is noted as under-studied ("no prior work focusing on the highly common, dense and size-variant vehicles such as motorcycles") **[search summary of a paper]**. — [search result, Adaptive multi-vehicle motion counting](https://bvbvf1.bib-bvb.de/vufind/PrimoRecord/cdi_proquest_journals_2719732379)
- Labelled motorcycle-parking datasets exist on Roboflow Universe (e.g., classes "Empty Motorcycles", "Non-Empty"; a Universitas Gadjah Mada "motorcycle_parking_lot" project). No accuracy metrics are published. — [Roboflow motorcycles_parking](https://universe.roboflow.com/tony-cs-workspace/motorcycles_parking); [UGM motorcycle_parking_lot](https://universe.roboflow.com/universitas-gadjah-mada-uiyyk/motorcycle_parking_lot)
- A YOLOv3 + DeepSORT parking analytics framework includes a bicycle/motorcycle class with polygon slots. — [arXiv 2203.07792](https://arxiv.org/pdf/2203.07792)
- Indian smart-parking proposals pair ANPR entry/exit cameras (operator confirms the plate at check-in) with per-slot ground detectors **[proposal, not deployment]**. — [Cybercinatics smart parking proposal (NIUA SmartNet)](https://smartnet.niua.org/sites/default/files/smart_parking_cybercinatics_pvt_ltd.pdf)
- Ahmedabad's vehicle mix was about 74.9% two-wheelers (2021), which underlines why 2W matters. — [ORF](https://www.orfonline.org/public/uploads/posts/pdf/20240314104231.pdf)

### Inferences
- With side-angled basement CCTV, scooters parked handlebar-to-handlebar occlude each other. A per-bike count from one camera will undercount at high density (consistent with the "bikes hide bikes" note in the colleague's PDF and the occlusion literature). Per-slot 2W location is infeasible unless UC (a) paints numbered 2W bays or installs racks, and (b) mounts overhead or high-angle cameras (LumiGuide-style). Then each 2W bay becomes a small polygon, and occupancy is a crop-classification problem, which is much easier than counting overlapping bikes.
- The most accurate 2W **count** is likely conservation of flow at the ramps (entries − exits per floor) using ANPR or line-crossing. Camera row counts can correct drift when the basement is near-empty (e.g., overnight reset). Two-wheeler ANPR accuracy, however, is unknown (see Gaps).
- An alternative that needs no per-bay hardware is to show 2W availability **per row/section** with a conservative margin, e.g., "Row W3: ~5 free" only when both the row count and the ramp balance agree. This is honest relative to the precision requirement.

### Gaps
- No measured accuracy for camera counting of densely parked two-wheelers (any country) was found.
- No measured ANPR read rate for Indian two-wheeler plates (small, often non-standard, rear-only) was found. This is critical to the plate-tracking requirement and needs a dedicated search or pilot.
- No LumiGuide accuracy figure or price was found.

---

## 5. Detector model choice and licensing for an institutional deployment

### Takeaway
Use Apache-2.0 models (YOLOX, RT-DETR/RT-DETRv2 from the original repo, D-FINE, RF-DETR N/S/M/L) to avoid any open-sourcing obligation. Ultralytics YOLOv8/YOLO11/YOLO26 are AGPL-3.0, and Ultralytics' own terms extend that to trained/fine-tuned weights and internal tools. Its Enterprise License is quote-only, and there is no academic exception unless the project is fully open-sourced. YOLOv9 (original repo) is GPL-3.0 and YOLOv10 is AGPL-3.0. YOLO-NAS code is Apache-2.0, but its pre-trained weights are non-commercial (Deci licence).

### Cited Findings
- **Ultralytics (YOLOv8/YOLO11/YOLO26):** AGPL-3.0 applies to code, models, architectures, training pipelines and **trained/fine-tuned models** ("All Ultralytics YOLO trained models fall under the AGPL-3.0 License by default"). Ultralytics says an Enterprise License is required for internal business tools, closed-source software, SaaS/APIs, embedded/edge devices, custom-trained models in proprietary settings, and R&D that is not fully open-sourced. Academic research is under the free AGPL tier only if completely disclosed or open-sourced. **No price stated**; quotes via form. — [Ultralytics License](https://www.ultralytics.com/license)
- Enterprise is custom-priced. The $29/seat/month Pro tier is a platform plan, separate from software licences. — [Ultralytics billing docs](https://docs.ultralytics.com/platform/account/billing)
- Roboflow plans include a commercial licence for Ultralytics models when deployed through Roboflow. Self-hosting or deployment outside Roboflow needs Enterprise. — [Roboflow × Ultralytics](https://roboflow.com/ultralytics)
- Roboflow argues AGPL-3.0 is a risk for CV teams (vendor with its own competing model; potential bias). — [Roboflow blog](https://blog.roboflow.com/why-agpl-3-0-is-a-risk-for-computer-vision-teams/)
- **YOLOX:** Apache License 2.0 (LICENSE file). — [YOLOX LICENSE](https://raw.githubusercontent.com/Megvii-BaseDetection/YOLOX/main/LICENSE)
- **RT-DETR / RT-DETRv2 (lyuwenyu/RT-DETR repo):** Apache License 2.0. — [RT-DETR LICENSE](https://raw.githubusercontent.com/lyuwenyu/RT-DETR/main/LICENSE)
- **D-FINE (Peterande/D-FINE):** Apache License 2.0. — [D-FINE LICENSE](https://raw.githubusercontent.com/Peterande/D-FINE/master/LICENSE)
- **RF-DETR:** the core `rfdetr` package and the Nano/Small/Medium/Large detection sizes (and segmentation) are Apache-2.0. Some other sizes (e.g., XL/2XL, and per Roboflow also Atto/Femto/Pico) are under the Platform Model License 1.0. — [Roboflow RF-DETR licensing](https://roboflow.com/model-licenses/rf-detr); [Roboflow blog: RF-DETR free commercially](https://blog.roboflow.com/rf-detr-is-free-to-use-commercially/)
- **YOLO-NAS:** code Apache-2.0. Deci pre-trained weights are under Deci's licence (research/non-commercial without Deci consent). Sources conflict on whether the architecture itself is restricted. A forum states Deci was acquired by NVIDIA and the project is no longer maintained. — [Roboflow YOLO-NAS licensing](https://roboflow.com/model-licenses/yolo-nas); [NVIDIA forum](https://forums.developer.nvidia.com/t/licensing-and-usage-terms-for-yolo-nas-model/326342)
- **YOLOv9:** the original WongKinYiu repo is GPL-3.0. An MIT-licensed re-implementation (MultimediaTechLab/YOLO) exists. Roboflow's YOLOv9 page is internally inconsistent (mentions AGPL). — [Roboflow YOLOv9](https://roboflow.com/model-licenses/yolov9); [issoh.co.jp guide](https://www.issoh.co.jp/md/tech/2571)
- **YOLOv10 (THU-MIG):** AGPL-3.0. — [Roboflow YOLOv10](https://roboflow.com/model-licenses/yolov10)
- NVIDIA DeepStream publishes RT-DETR throughput on Jetson AGX Orin (96 FPS at 640×640, FP16), so RT-DETR has first-class TensorRT/DeepStream support. — [NVIDIA DeepStream performance](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Performance.html)

### Inferences
- The colleague's YOLOX (Apache-2.0) choice is licence-safe. RT-DETRv2-S and D-FINE-S/N (Apache-2.0) are newer, more accurate drop-in alternatives with good TensorRT support. RF-DETR-N/S (Apache-2.0) is another option. Avoid the `ultralytics` pip package for production. Its RT-DETR implementation also sits inside the AGPL-licensed package, so use RT-DETR from the original repo, not via Ultralytics. This is a writer's inference from the Ultralytics licence scope.
- A university-internal web app is probably not "distribution" under GPL-3.0. AGPL §13's network clause and Ultralytics' stated position ("internal tools need Enterprise") make Ultralytics models a legal grey zone for a closed campus app. Choosing Apache-2.0 avoids needing the university's legal office to rule on it.
- Model size matters less than training data. A small detector fine-tuned on UC frames plus a crop classifier will beat a large generic COCO model.

### Gaps
- The Ultralytics Enterprise License price is not public. No academic-discount figure was found.
- No head-to-head parking benchmark of YOLOX vs RT-DETRv2 vs D-FINE vs RF-DETR was found.

---

## 6. Edge compute: throughput and price in India; can the NVR do it?

### Takeaway
At 1–2 fps per camera, inference is cheap. **RTSP decoding of the full-rate stream is usually the bottleneck**, so pulling low-resolution, low-fps sub-streams from the DVR/NVR matters more than the accelerator choice. A Jetson Orin Nano Super (about ₹30k–50k in India) runs YOLO-n/s TensorRT in about 4–7 ms per image, which covers dozens of streams at 1–2 fps if decode keeps up. A Pi 5 + AI HAT+ 26 TOPS (HAT about ₹11.2k) measured about 5.4 fps per stream at 12 streams with YOLOv8m. An Intel N100 gets about 4–7 FPS on CPU or about 21 FPS on the iGPU for YOLO-n. Coral is effectively retired. Hikvision DeepinMind "Parking" NVRs exist, but UC's existing DVR model is unknown.

### Cited Findings
**Jetson Orin Nano Super**
- Global price $249 **[listing]**. — [DFRobot](https://www.dfrobot.com/product-2900.html); [SparkFun](https://www.sparkfun.com:443/products/22098)
- India: IndiaMART ₹30,000–33,000. Electropi ₹31,959 + 18% GST (out of stock). ThinkRobotics ₹49,999.99. A "Made in India" Waveshare-based deployment kit is ₹65,550–70,800 and is not the official dev kit **[listing]**. — [IndiaMART](https://m.indiamart.com/proddetail/nvidia-jetson-orin-nano-super-ipc-2200-on-computers-2855704346562.html); [Electropi](https://www.electropi.in/nvidia-jetson-orin-nano-super-developer-kit); [ThinkRobotics](https://thinkrobotics.com/products/nvidia%C2%AE-jetson-orin%E2%84%A2-nano-developer-kit); [ThinkRobotics deployment kit](https://thinkrobotics.com/products/nvidia-jetson-orin-super-nano-deployment-kit-made-in-india); [Robu.in listing](https://robu.in/product/nvidia-jetson-orin-nano-super-developer-kit)
- Ultralytics benchmark (inference only, 640 px): YOLO26n TensorRT FP16 4.57 ms, INT8 3.80 ms. YOLO26s FP16 7.17 ms. YOLO26m 13.59 ms **[measured by vendor]**. — [Ultralytics: Jetson vs Raspberry Pi 5](https://www.ultralytics.com/blog/jetson-vs-raspberry-pi-5)
- Third-party YOLOv8n benchmark in MAXN_SUPER: about 225 FPS TRT FP16, about 286 FPS INT8, about 48 FPS PyTorch FP32 **[measured]**. — [jetson-orin-nano-benchmarks (GitHub)](https://github.com/hokwangchoi/jetson-orin-nano-benchmarks)
- A user reported poor YOLO11n TensorRT performance on the Orin Nano Super in practice. — [NVIDIA forum](https://forums.developer.nvidia.com/t/low-performance-jetson-orin-nano-super/318862)

**Raspberry Pi 5 + Hailo**
- AI HAT+ official price $70 (13 TOPS, Hailo-8L) / $110 (26 TOPS, Hailo-8). — [Tom's Hardware](https://tomshardware.com/raspberry-pi/raspberry-pi-release-higher-performance-ai-hat-13-and-26-tops-variants); [Raspberry Pi AI HAT+](https://www.raspberrypi.com/products/ai-hat/)
- India: 26 TOPS HAT ₹11,199 incl. GST (Robocraze), ₹11,197 (Atomlab), ₹18,636 (Mouser India) **[listing]**. — [Robocraze](https://robocraze.com/products/official-raspberry-pi-ai-hat-26-tops); [Atomlab](https://atomlabindia.com/product/official-raspberry-pi-ai-hat-26-tops); [Mouser India](https://www.mouser.in/en/c/embedded-solutions/?q=SC2166)
- Pi 5 2 GB lists at $77.50 (Nov 2026). Pi 5 prices were raised more than once in 2026 because of memory costs. — [Ultralytics blog](https://www.ultralytics.com/blog/jetson-vs-raspberry-pi-5)
- Seeed multistream benchmark (Pi 5 + Hailo-8, YOLOv8m, 640, int8, batch 8, 720p sources), FPS likely per stream, at PCIe Gen3: 1 ch 76.99, 2 ch 38.21, 4 ch 16.94, 8 ch 8.15, **12 ch 5.43**. Gen2 is about half **[measured by vendor]**. — [Seeed wiki](https://wiki.seeedstudio.com/benchmark_of_multistream_inference_on_raspberrypi5_with_hailo8/)
- The Pi 5 has a single PCIe lane, so the Hailo Model Zoo figure (YOLOv8s 491 FPS on 4 lanes) is an upper bound. — [Hailo community](https://community.hailo.ai/t/the-performance-on-the-raspberry-pi-5-with-the-hailo-8-chip-seems-not-good-as-he-official-results/17473)
- On a Pi 5 the bottleneck for a single stream is video decode, not the NPU. — [ComputingForGeeks](https://computingforgeeks.com/best-ai-accelerator-raspberry-pi-5/)
- Pi 5 CPU only: YOLO26n NCNN 67 ms, YOLO26s 173 ms per image. — [Ultralytics blog](https://www.ultralytics.com/blog/jetson-vs-raspberry-pi-5)
- A Pi 4–class box ran YOLOv8n at 10 FPS sustained, 3.35–4.42 W, 24 h. — [PMC12656557](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/)

**Intel N100 / OpenVINO**
- LattePanda Mu (N100) CPU: YOLOv8n detection about 4–7 FPS. — [DigiKey Maker](https://www.digikey.com/en/maker/projects/run-yolov8-on-lattepanda-mu-intel-n100-processor-with-openvino/e8bac6c250be401cb5bdfdf3ad1e1056)
- N100 iGPU + OpenVINO: YOLO11n detection about 21 FPS (camera pipeline incl. overhead). — [DigiKey Maker (YOLO11 OpenVINO)](https://www.digikey.com/en/maker/tutorials/2025/yolo11-speed-boosted-by-7x-with-openvino-on-lattepanda-mu)

**Google Coral**
- The USB Accelerator is listed as **retired** at retailers. The PCIe/M.2 "gasket" driver was archived April 2026 and doesn't work on Linux kernels newer than 6.2 without patches. The USB version does not depend on gasket. — [Core Electronics](https://core-electronics.com.au/google-coral-usb-accelerator.html.plain.md); [Frigate issue 10056](https://github.com/blakeblackshear/frigate/issues/10056)

**Used desktop GPU**
- MIT system: i7-7700K + GTX 1080 Ti ran Mask R-CNN at 0.4–0.67 s/frame. At 15-s sampling, the authors estimate about 89 lots per machine and about $17/lot processing cost. — [arXiv 1902.07401](https://ar5iv.labs.arxiv.org/html/1902.07401)

**NVR-side analytics**
- Hikvision bundles a DeepinMind NVR, "iDS-7716NXI-I4/16P/16S(B)/Parking", in its parking solution. — [Hikvision Parking Brochure 2021](https://www.hikvision.com/content/dam/hikvision/eu/support/brochures/vertical-solution-brochure/Parking-solution-Brochure-A4-Jan.-2021.pdf)
- A 2019 Hikvision outdoor parking document: the DS-9600NI-I8 NVR enables "Parking Lots Detection"/"Parking Space Detection" via browser, using built-in deep learning **[vendor doc]**. — [Hikvision Outdoor Parking Lots Management 2019](https://email1.hikvision.com/hubfs/EU/2019/Hikvision%20Outdoor%20Parking%20Lots%20Management%20Solution_20190130.pdf)

### Inferences
- **Throughput maths for UC (writer's estimate).** Suppose 20 cameras at 2 fps = 40 inferences/s. A YOLOX-s/RT-DETR-S at 640 needs about 7–15 ms each on an Orin Nano Super (TensorRT), which is under 40% of one accelerator. On a Pi 5 + Hailo-8 the Seeed data implies about 65 aggregate FPS with YOLOv8m, enough for about 30 streams at 2 fps. An N100 iGPU (about 21 FPS for YOLO-n) handles about 10 streams at 2 fps. A CPU-only "8 GB desktop" with OpenVINO plausibly handles 10–20 streams at 1–2 fps with a nano/small model, **provided** it decodes low-res sub-streams, not 1080p/4 MP main streams. This makes the colleague's claim plausible but unverified; benchmark on the actual PC.
- **Decode is the real limit.** Configure the DVR/NVR sub-stream (e.g., D1/720p, 2–5 fps, H.264) for analytics. Decoding many 4 MP H.265 main streams at 25 fps is expensive even when only 1–2 fps are inferred, because inter-frame codecs must decode every frame unless you use I-frame-only tricks. From the writer's memory (verify against NVIDIA's datasheet), the Orin Nano has hardware NVDEC but no NVENC, so decode is covered there; Pi 5/N100 decode capacity must be measured.
- **TCO view.** Edge hardware is ₹30k–60k one-time (Orin Nano Super + SSD + case, or Pi 5 + HAT + PSU + SSD, or a used desktop with a GTX 1650/3060). That is small next to per-bay sensors at ₹2.5k–6k × bays, but camera re-coverage (extra cameras for blind bays) and labour for ground truth/annotation are the hidden costs.
- **NVR analytics** would lock the logic into the vendor and generally needs new AI NVRs/cameras. The existing UC DVR (likely an analogue/HD-TVI "DVR", per CONTEXT) probably lacks this. Confirm with the camera inventory.
- Prefer one standard per site: one Orin Nano Super (or Pi 5 + Hailo-8) per 15–30 cameras, with the same container image everywhere. That gives multi-site scalability without per-site code.

### Gaps
- No published Orin Nano/Orin Nano Super multi-stream DeepStream 1080p count was found (the NVIDIA performance page lists only AGX Orin/Thor).
- No benchmark for YOLOX or RT-DETR specifically on Pi 5 + Hailo or on an N100 was found.
- No price was found for Intel N100/N305 mini PCs in India, or for used GPU desktops in Ahmedabad (check Amazon.in/OLX).
- It is not confirmed whether UC's recorder is an analogue DVR or an IP NVR, or whether it supports multiple RTSP sub-streams concurrently.

---

## 7. Outdoor open ground (GICT): pole cameras vs solar/battery wireless ground sensors; hybrid architectures and reconciliation

### Takeaway
For scattered open-ground parking without painted bays, ground sensors are a poor fit. They need fixed bays, coring and batteries, and independent data shows 86%-class accuracy and failures from metal and batteries. Pole- or building-mounted cameras viewing from high angles are the best-evidenced outdoor technology (PKLot/CNRPark/Gachon: 95–99% with site training; weather barely matters). Sensors are the fallback only for a few marked faculty 4W bays out of camera sight. Hybrid best practice from industry is ANPR at entries/exits for identity and totals, plus bay-level detection for location, with disagreements resolved conservatively. The literature gives no formal reconciliation algorithm.

### Cited Findings
- Outdoor camera accuracy: PKLot/CNRPark cross-lot 95.3–99.2% and >98% across sunny/overcast/rainy pairings — [arXiv 2308.08192](https://arxiv.org/pdf/2308.08192). Gachon aerial-view YOLOv8n: precision 0.991, recall 0.975 — [PMC12656557](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/).
- Camera height matters: the low camera across the street (MIT "Museum" site) had frequent occlusion, and nights reduced accuracy — [arXiv 1902.07401](https://ar5iv.labs.arxiv.org/html/1902.07401). SNU-SPS 1–3 m cameras got recall 0.56 — [arXiv 2208.08220](https://ar5iv.labs.arxiv.org/html/2208.08220).
- Ground sensors: vendor claims ≥99% with IP68 housings and 3–10 year batteries (vendor) — [Semtech/MOKO](https://www.semtech.com/resources/customer-stories/lora-powered-smart-parking-brings-precision-occupancy-management-to-three-continents); [Nwave](https://docs.helium.com/network-iot/devices/ready-to-use/nwave/nps310sm). Independent: SFpark about 86% — [arXiv 2203.13976](https://arxiv.org/pdf/2203.13976). Magnetic interference — [Parking Today](https://parkingtoday.com/article/big-ben-on-technology). Metal grate false reads and programme stopped at battery end-of-life — [RFID Journal](https://www.rfidjournal.com/?p=73858).
- Magnetometer-only sensors have a "much shorter battery life" disadvantage (industry article) — [Parksmart India blog](https://www.parksmart.in/parksmart-blogs/smart-parking-sensors) **[low authority]**.
- LoRaWAN sensor unit price about $119–270 (MOKO LW009), i.e., roughly ₹10k–24k at ₹85–90/USD before duty, plus gateway and installation — [MOKO store](https://store.mokosmart.com/?p=747); [EmbeddedWorks](https://embeddedworks.net/product/sens1086).
- Indian on-street sensor deployments: NDMC Delhi sensors "giving major headaches" — [NewsBytes](https://www.newsbytesapp.com/news/delhi/delhi-s-air-pollution-chokes-parking-slot-sensors/story). Amritsar LoRaWAN PoC used only 6 sensors; the ROI claim (about 10×) is the vendor's own — [Smart Cities Council](https://www.smartcitiescouncil.com/article/see-how-amritsar-curbs-illegal-car-parking-menace-and-reduce-traffic-congestion); [PR Newswire (SenRa/PNI)](https://www.prnewswire.com/in/news-releases/senra-and-pni-bring-smart-parking-solutions-to-india-689699821.html).
- Hybrid patterns in industry: the Hikvision guidance camera combines per-bay status + in-bay ANPR (≥99.5% vendor claim) in one device — [DS-TCP140-B datasheet](https://assets.hikvision.com/prd/normal/all/doc/m000035452/DS-TCP140-B_Datasheet_20240428.pdf). An Indian proposal pairs entry/exit ANPR with per-slot ground detectors and a control-centre server — [Cybercinatics (NIUA)](https://smartnet.niua.org/sites/default/files/smart_parking_cybercinatics_pvt_ltd.pdf). Utrecht uses per-place optical sensors with facility-level guidance signs — [LumiGuide](https://dutchcycling.nl/participants/lumiguide/).
- Systems that flag uncertain outputs (OcpDet discards about 20% of low-confidence predictions) effectively implement an "unknown" state — [arXiv 2208.08220](https://ar5iv.labs.arxiv.org/html/2208.08220).

### Inferences
- **GICT 4W (scattered, unmarked):** bay-level "exact location" first needs **marked bays** (paint or wheel stops). Without them, "slot" is undefined for any technology. Then use 1–2 high pole or building cameras per area (≥6–8 m height to cut occlusion), solar or PoE powered, running the same edge stack as UC. Use ground sensors only for a handful of reserved faculty bays the cameras cannot see.
- **GICT 2W (open ground):** marked 2W bays + high overhead view (LumiGuide model), or area counts from ANPR/line-crossing at access points.
- **Reconciliation rule set (writer's proposal, not from literature):**
  1. Per bay, "free" requires the primary sensor (camera, or ultrasonic where installed) to show empty for the confirmation window **and** no secondary source contradicting it (second camera view, crop classifier).
  2. Any disagreement leads to "occupied" (fail-safe), plus a flag for review.
  3. Floor totals from ramp ANPR/line counts are compared with the sum of bay states every minute. A persistent mismatch above a threshold (e.g., 2 vehicles for 5 min) marks the zone "degraded" on the gate board rather than showing exact numbers.
  4. Unseen bays stay grey ("not monitored"), never inferred.
- **Heat/monsoon:** cameras in IP66/67 housings with sunshades are routine. Battery sensors in 45 °C asphalt and waterlogged ground are the bigger risk (battery chemistry derating, flooding), but no measured data was found (see Gaps).

### Gaps
- No measured field data on sensor or camera performance at 45 °C ambient or in Indian monsoon flooding was found. Vendor IP68 and temperature ratings were not extracted.
- No INR price for solar pole-camera kits or LoRaWAN gateways in India was found.
- No published formal fusion/reconciliation algorithm for camera + sensor + ANPR parking systems was found. The rules above are design proposals.
- Ahmedabad University GICT layout (bay marking, mounting points, power) is unknown pending photos (per CONTEXT pending list).
