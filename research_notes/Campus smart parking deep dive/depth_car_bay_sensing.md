# Car-bay sensing alternatives for UC basement B-1/B-2 (~96 faculty car bays): existing CCTV, extra cheap IP cameras, DIY per-bay sensors, commercial sensors, and multi-modal fusion

Depth locus L4 of the "Campus smart parking deep dive" (see `audit_evidence.md` §D.4). Research date 2026-11-28. Written for the report writer, who will not do more research. `query.md` was re-read before finishing. This note covers every L4 key question plus the task's extra items: option (b) RTSP/PoE checks, the DIY node design, "something else", measured DIY accuracy, and a committed position.

**Evidence tags** (same legend as the audit):
- **[M]** measured, peer-reviewed or field test with ground truth. **[M-abs]** means only the abstract was read.
- **[V]** vendor or datasheet claim.
- **[L]** marketplace or retail listing (asking price, undated unless stated).
- **[F]** forum or maker anecdote.
- **[S]** seen only in a search-engine summary; the page was not opened.
- **[E]** this researcher's estimate or assumption.
- **[D]** arithmetic derived from tagged inputs (shown).
- **[1st]** carried over from first-round notes (`occupancy_detection_tech.md`, `vendor_pricing_india.md`) or the audit, with the original URL.

₹/USD = 93.5 (audit C30).

**Method log (provenance of the search itself):**
- **Scholarly first.**
  - OpenAlex API was queried 6 times: ultrasonic parking occupancy; ToF/LiDAR parking; fusion/comparison; magnetometer vehicle detection; two title look-ups.
  - The Semantic Scholar API returned **HTTP 429** (rate-limited).
  - The MDPI site returned **403**, so its articles were read on PMC instead.
  - The Indonesian journal (journal.uhamka.ac.id) failed with **ECONNRESET** on all four attempts, so those two papers are abstract-only, via OpenAlex.
- **Datasheets and application notes.** The following were read in full, as PDFs saved by the fetch tool and then rendered:
  - TI SLAA911;
  - the Carlo Gavazzi CarPark 3 trouble-shooting guide;
  - the ST VL53L1X datasheet DS12385 Rev 8, ranging-performance pages.
- **Retail.** Robu, Probots, Evelta, Robocraze, Hubtronics, IndiaMART, Moglix, Flipkart, DigiKey India and Mouser India, mostly through search summaries [L/S]. Probots' TF-Luna page was opened directly; Robu product pages returned **403**.
- **Forums.** Home Assistant, the Arduino forum, MySensors, the ST community and the TP-Link community.
- **Reddit.** Tried three ways, all failed:
  - `old.reddit.com/.../search.json`: the tool refused the domain ("unable to fetch");
  - `www.reddit.com/.../search.json`: refused the same way;
  - two `site:reddit.com` web searches: no Reddit threads came back.
  - **No Reddit content was retrieved.**
- **Adversarial searches** (≥2 required; 6 run):
  - "JSN-SR04T false readings unreliable problems"
  - "LD2410 detect parked car static vehicle mmWave garage"
  - "ultrasonic parking guidance sensor false vacant motorcycle high vehicle pickup truck failure"
  - "VL53L1X cover window dust smudge crosstalk false short distance"
  - "LD2450 stationary target disappears"
  - "thermal camera parking occupancy … parked car cools to ambient"
- **Search budget hit.** Partway through, the session's shared web-search budget ran out (tool message: "limit: 200 WebSearch calls per turn, shared by every agent"). Three planned searches were not run: TI IWR6843 parking radar, VL53L5CX parking prior art, and ESP32/RS-485 module retail prices. Those items are marked [E] or listed under Gaps.

**Site facts used in the arithmetic.** These come from the coordinator's floor-plan analysis (`floor_plan_analysis.md`, 2026-11-28), which is based on the ArchDaily B-1/B-2 plans and sections; its tags are kept.
- **Bay count:** **96 car bays** = B-1 49 (C0 5, C1 16, C2 14, C3 14) + B-2 47 (including a 3-bay B2-C0).
- **Bay geometry:** all bays are **90°, 2.48 m × 5.0 m**.
- **Clear height to the hollow-core slab soffit:** **≈3.4–3.5 m (B-1), ≈3.35–3.45 m (B-2)**. CGDCR requires ≥2.8 m to the lowest beam or slab soffit.
- **Columns:** round, about 0.7 m, on an alternating **10.8 m / 4.5 m** grid. Each 10.8 m span holds a 4-bay group; each 4.5 m span holds a single bay.
- **Aisles:** north 7.9 m, south 5.9 m, 5.2 m in front of the lift lobby, C3 pockets 4.7 m (B-1) and 5.7 m (B-2).
- **Proposed new cameras:** about **13 aisle-facing car-bay cameras per level (≈26 in total)**, mounted at 2.8–3.0 m, 7–8 m across the aisle, one per 10.8 m span.
- **Blind bays:** existing along-aisle CCTV resolves only about 3–5 bays per side. Bays likely needing a per-bay sensor even with the new cameras: **≤ ~16 expected (ceiling 26)**. These are the C3 pockets (4 + 4), B1-C0 (5), B2-C0 (3), and column-flanked singles if graded "partly seen".

**My own assumptions [E]:**
- If a ToF sensor needs to be within range, it is mounted on a drop rod at about 2.4–2.7 m.
- An ultrasonic sensor can sit at the soffit (≈3.4 m).
- Car roof heights 1.4–1.9 m; scooter seat about 0.75–0.8 m.

---

## 1. Independent accuracy evidence and failure modes for commercial overhead ultrasonic PGS

### Takeaway
No independent audit of overhead ultrasonic parking-guidance accuracy was found. Every number for it is a vendor claim (95–98% to >99.9%), and the one sensor-vs-vision study comparing the two was readable only as an abstract. The vendor documents are useful for failure modes. Ultrasonic PGS breaks when:
- the sensor is not mounted mid-bay over the car;
- it is too high, or near pipes, ducts or lamps;
- it is uncalibrated;
- it suffers crosstalk;
- its controller loses sync, in which case the status sticks "always occupied or always empty".

The claim that overhead ultrasonic is the "lowest-risk 'no approximation' technology" (W5) stays **unproven**. It is plausible in an enclosed basement, but only a site trial can show it.

### Cited Findings
- **Vendor accuracy tiers [V].** Houston Systems' India blog (13 Jan 2026, read in full by the audit) gives sensor-based guidance "High (95–98%)" and camera-based "Very High (98%+)". Its ₹2,500–6,000 per slot is *all-inclusive*: detection hardware, LED indicators, signboards, software, controllers, cabling, installation and commissioning. — [Houston Systems blog (Blogspot mirror)](https://boombarrierprice.blogspot.com/2026/01/car-parking-guidance-system-camera.html) [1st/audit]
- **Other vendor claims [V/S]:**
  - A marketplace listing for an Ebopark YD-UDF10 ultrasonic detector states accuracy ">99.9%", vertical mounting "2~3m (Recommended: 2.5m)" and RS485 at 9600 bps.
  - Elefine's split-type detector mounts at the "middle top of parking space (height 1.0m~3.5m)", with the indicator placed separately in front of the space.
  - Both come from a search summary only. — [madeinchina listing](https://www.madeinchina.com/mall/show-Buy-RS485-9600BPS-ABS-Ultrasonic-Detector_1109928.html); [Elefine](https://www.elefinetech.com/elefine-parking-ultrasonic-sensor-with-red-green-light-for-parking-guidance-system/)
- **Gavazzi SBPSUSL datasheet [V, 1st]:** 40 kHz, mounting 2.0–4.0 m, response 3–4 s with 8-measurement filtering, MTBF 70,000 h. — [Mouser datasheet](https://www.mouser.com/datasheet/2/1032/SBPSUSL_eng-1806076.pdf)
- **Gavazzi CarPark 3 trouble-shooting guide, Rev. 4, 17/09/2021 [V], read in full.** This is the best primary source on how ultrasonic PGS fails. — [Gavazzi CP3 trouble-shooting guide](https://www.gavazziautomation.com/fileadmin/images/PIM/MANUALS/ENG/CP3_Trouble-shooting%20guide_ENG.pdf)
  - **Placement.** The overhead sensor must be "in the middle of the parking bay above the car", at 2.0–4.0 m. Mounting it "in the lane" is shown as wrong. The lane-mounted 45° variant (SBPSUSL45) must sit at **2.2–2.4 m** and has a detection depth of only 1.5 m.
  - **Obstacles.** Ceiling pipes, beams, lamps, fans and ducts must be at least 20 cm from the overhead sensor or at most 65 cm thick. For the 45° sensor the rule is at least 2.5 m away or at most 30 cm thick, and lateral obstacles at least 1 m away. Otherwise the sensor must be dropped on a pipe at least 5 cm below the obstacle.
  - **Off-position parking.** For bays deeper than 5 m, "wheel-stoppers are suggested" so cars do not park too far from the sensor.
  - **After-commissioning problems listed:**
    - "The sensor needs to be calibrated" when it stays green;
    - unstable response, which needs filter tuning;
    - bays narrower than 2.5 m need a parameter change;
    - crosstalk is fixed by re-addressing;
    - if the controller's sync is lost, "the status is always 'occupied' or always 'empty'".
  - **Wiring.** Three single-core 1.5 mm² wires. One mis-wiring order means "The sensor will burn out" (all LEDs white or off when the bus voltage drop is exceeded).
- **TI SLAA911 application note (Aug 2019) [V], read in full:**
  - It recommends mounting the transducer face-down on the ceiling above the bay for indoor lots.
  - It notes that car spaces are 2.3–2.75 m wide and motorcycle spaces 1.2 m, and says "TI recommends to use a transducer that has a narrow field of view." The transducers tested had 80°×35° and 3°×3° directivity.
  - A car was detected with the sensor 0.5 m and 1 m above it, and "the sensor was able to detect a motorcycle at a distance of 1 m".
  - It gives the speed of sound as 331 + 0.6·T m/s and recommends interval sampling (about 10 ms per burst) to save power.
  - No accuracy statistics are given. — [TI SLAA911](https://ti.com/lit/pdf/slaa911)
- **MaxBotix [V]:**
  - The ParkSonar-EZ gives a "True/False" stall signal, at US$34.44 on the page (US$24.95 on its product-line page).
  - For range-output models, "Sensor firing should be controlled to eliminate cross talk."
  - The HRXL-MaxSonar-WR "can detect vehicles to ~5 meters" (US$126.44).
  - No accuracy figure is given. — [MaxBotix parking garage applications](https://maxbotix.com/pages/parking-garage-applications)
- **Only study comparing sensor and vision [M-abs]:**
  - A 2025 empirical comparison of ultrasonic and computer-vision occupancy monitoring found ultrasonic more consistent in **enclosed** areas and vision better in open, visually dynamic settings, and recommended hybrids. — [Jurnal Sistem dan Teknologi Informasi 2025, article 19969](https://journal.uhamka.ac.id/index.php/sistekinfo/article/view/19969) (abstract via OpenAlex; full text failed to load)
  - A 2026 campus system fusing ultrasonic with YOLOv8 on a Raspberry Pi 4 reports about 96–97% precision/recall/F1 (about 96.8% accuracy) and a response time of about 1.8 s. The abstract does not separate the ultrasonic-only error rate. — [Jurnal Sistem dan Teknologi Informasi 2026, article 23359](https://journal.uhamka.ac.id/index.php/sistekinfo/article/view/23359)
- **Indirect motorcycle and noise caveats [V/S].** Automotive parking-assist manuals warn that ultrasonic may miss "thin or low objects" and that motorcycle engine noise or same-frequency sources can disrupt detection. These are car-mounted systems, not PGS. — [Honda OM](https://techinfo.honda.com/rjanisis/pubs/OM/AH/AT902323IOM/enu/details/131247047-575770.html); [Mazda manual](https://www.mazdausa.com/static/manuals/2026/mazda3/contents/65330100.html); [Volvo support](https://volvocars.com/uk/support/car/xc90/15w46/article/35c4915d897694dac0a8015132093883)
- **Adversarial search result.** The search "ultrasonic parking guidance sensor false vacant motorcycle high vehicle pickup" returned **no** documented false-vacant field cases for PGS. That means no evidence either way; it is not evidence of absence.

### Inferences
- **How a single-point overhead sensor can show false "free"** [E, mechanism]. A car in the bay always returns an echo or reflection nearer than the floor, so the sensor's dangerous error is not "car present but reads floor". It is **the beam missing the vehicle**. That happens with:
  - a two-wheeler or small car parked toward one end or side;
  - a sensor knocked or rotated by a tall vehicle so it now points at the aisle floor;
  - a mounting point forced off-centre by ducts, which Gavazzi's obstacle rules make likely in a services-heavy basement.
- **How it shows false "occupied"** (the safe direction): pedestrians, a trolley or cones under the sensor, neighbour crosstalk, wide beams catching adjacent cars, and condensation.
- **High vehicles** (SUVs, roof carriers) are *closer* to the sensor and only fail if they enter the sensor's blind zone. Open-bed pickups and convertibles still read about 0.8–1.0 m above the floor, which is well above an "empty floor" band [E].
- **Temperature is irrelevant to occupancy** [D]. With TI's formula, c(25 °C) = 346 m/s and c(45 °C) = 358 m/s. An uncompensated sensor at 2.7 m therefore under-reads by 2.7 × (1 − 346/358) ≈ 9 cm (3.4%). The roof-to-floor gap is about 1.4–1.9 m.
- **Expected vendor-sensor failures** [D on V]. At Gavazzi's 70,000 h MTBF and a constant failure rate, 96 sensors × 8,760 h/yr ÷ 70,000 h ≈ **12 failures per year**, about one a month. Any design must turn a silent or dead sensor into grey/occupied, never free.

### Gaps
- No independent (municipal, academic or operator) audit of ultrasonic PGS accuracy with false-vacant rates was found. That includes no Indian mall or airport audit.
- The two Indonesian papers could only be read as abstracts (site reset).
- No source quantifies the share of false-free events caused by off-centre parking or 2W-in-car-bay for overhead ultrasonic.

---

## 2. How well DIY per-bay sensors detect a parked car, and how they fail (ultrasonic, ToF/LiDAR, mmWave, magnetometer)

### Takeaway
No published field measurement of a **DIY** ultrasonic or ToF parking sensor with ground truth was found. The evidence is datasheets plus maker anecdotes.

**Ranking for UC, from physics and datasheets:**
1. **Narrow-beam ranging (ToF) or a well-sealed ultrasonic sensor is usable.** Use TF-Luna-class LiDAR, VL53L5CX multizone ToF, or the A02YYUW ultrasonic. Each needs careful mounting height, a floor fingerprint, and "no-return = unknown".
2. **The bare VL53L1X is marginal at UC's heights** for dark cars and dark floors. Its datasheet range on a 17% grey target is 80 cm minimum and 170 cm typical.
3. **JSN-SR04T is unreliable** (erratic echoes, ~75° beam).
4. **LD2410/LD2450 mmWave are human-presence radars.** There is no evidence they hold a *static* car, and the LD2450 is reported "good for moving targets, sucks for static".
5. **Magnetometers must be on or in the floor, and fail on neighbours and high-chassis vehicles.** Single-sensor accuracy is only 90.8% guaranteed in a measured study.

### Cited Findings
**Time-of-flight / LiDAR**
- **VL53L1X datasheet DS12385 Rev 8 [V]**, read on pp. 20–22. Test conditions: long mode, 100 ms timing budget, full 27° field of view, no cover glass, 23 °C.
  - Dark-room maximum distance:
    - white 88%: min 260 cm, typ 360 cm;
    - grey 54%: min 220 cm, typ 340 cm;
    - grey 17%: min **80 cm**, typ **170 cm**;
    - ranging error ±20 mm.
  - Under ambient light of 50 kcps/SPAD ("sunny day from behind a window"), grey 17% falls to 114 cm typical; at 200 kcps/SPAD, to 68 cm. "Usual office lighting is around 5 kcps/SPAD."
  - With a 4×4 ROI, grey 17% reaches only 45 cm.
  - Operating temperature −20 to 85 °C.
  - Average power is 20 mW maximum at 10 Hz. — [VL53L1X datasheet (copy)](https://www.makerguides.com/wp-content/uploads/2024/10/VL53L1X-Datasheet.pdf)
- **ST/Pololu [V]:** short mode reaches about 130 cm and is "most immune" to ambient light; minimum ranging distance is 4 cm; field of view 27°, reducible by ROI. — [Pololu VL53L1X carrier](https://www.pololu.com/product/3415)
- **Dark targets [F/V]:**
  - A VL53L4CD aimed at a car underside could not see it. A retired ST engineer answered "it stands to reason that dark, non-reflective surfaces are going to be problematic." He noted that black plastic underbody shields are partly transparent at 940 nm, and suggested a longer timing budget or the VL53L1X. — [ST community](https://community.st.com/imaging-sensors-49/vl53l4cd-not-able-to-detect-dark-surface-155570)
  - A VL53L1X user saw accuracy loss on dark clothing [S]. — [ST community](https://community.st.com/imaging-sensors-49/vl53l1x-accuracy-issue-with-dark-clothing-should-i-switch-to-vl53l5cx-155003)
- **Dust and cover window [V/S].** ST AN5231 says smudges raise crosstalk, and that in dusty environments "the two-glass adapter option is the ONLY working solution". Crosstalk degrades short-range linearity and creates false targets unless calibrated. — [ST AN5231 (SparkFun mirror)](https://cdn.sparkfun.com/assets/learn_tutorials/7/8/4/an5231-cover-window-guidelines-for-the-vl53l1x-longdistance-ranging-timeofflight-sensor-stmicroelectronics.pdf); [ST community thread](https://community.st.com/imaging-sensors-49/vl53l1x-with-cover-glass-needs-calibration-162352)
- **TF-Luna [V]:**
  - Operating range 0.2–8 m at 90% reflectivity and **0.2–2.5 m at 10% reflectivity**, indoors (0 klux) and outdoors (90 klux).
  - Ambient-light immunity 70 klux.
  - The datasheet's footnotes contain a copy-paste error, but the table values are consistent. — [TF-Luna A05 datasheet (Waveshare)](https://files.waveshare.com/upload/c/c3/SJ-GU-TF-Luna_A05_Datasheet.pdf); [Benewake A05 PDF](https://en.benewake.com/uploadfiles/2025/04/20250430174501874.pdf)
  - Benewake's page gives accuracy "± 6 cm @ (0.2 ~ 3 m)" and power "≤ 0.35 W". — [Benewake TF-Luna](https://en.benewake.com/TFLuna/index.html)
  - Probots lists FoV 2°, 1–250 Hz, UART/I²C, −20 to 60 °C. — [Probots TF-Luna](https://probots.co.in/benewake-tf-luna-lidar-distance-sensor-8m-uart.html)
- **VL53L5CX [V/S]:** an 8×8 multizone ToF, "up to 400 cm", diagonal field of view 63–65° (ST pages differ). — [ST VL53L5CX](https://www.st.com/en/imaging-and-photonics-solutions/vl53l5cx.html)
- **Maker practice [F]:**
  - ESPHome has VL53L1X community components. One blog says VL53L1X still needs an external component in ESPHome [S, single source]. — [esphome VL53L1X presence sensor (GitHub)](https://github.com/JannickBlmndl/esphome_VL53L1X_presence_sensor); [m5k10/vl53l1x_sensor](https://github.com/m5k10/vl53l1x_sensor)
  - A VL53L0X parking project uses a fixed 400 mm threshold, quotes "±3%", and warns against floor mounting because the sensor sees the undercarriage [S]. — [Sparking sensor calibration doc](https://www.mintlify.com/JuakoTm/Sparking/hardware/sensor-calibration)

**Ultrasonic (DIY)**
- **A02YYUW (DFRobot SEN0311 / DYP-A02YY) [L/V]:** 3–450 cm, 3 cm blind zone, UART, IP67, 3.3–5 V. There is also an RS-485-output DYP-A02YY4W variant at Robu. — [Evelta listing](https://evelta.com/a02-ip67-waterproof-ultrasonic-distance-sensor-3-450cm-3cm-blind-zone/); [Robu DYP-A02YY4W RS485](https://aws.robu.in/product/ultrasonic-sensor-dyp-a02yy4w-v2-0-output-rs485-measuring-range-3-450cm). The DFRobot wiki (beam angle) returned 404, so the beam angle is unknown.
- **JSN-SR04T [F]:**
  - Every v3.0 unit one user bought jumped between about 23 cm and the true 200 cm. — [NewPing issue #63](https://bitbucket.org/teckel12/arduino-new-ping/issues/63/jsn-sr04t-v30-inconsistent-readings)
  - An oscilloscope showed the echo jumping intermittently to a false minimum; the beam is reported as about 75° or more. — [MySensors forum](https://forum.mysensors.org/post/108042)
  - Users report sensitivity to supply voltage and metal cases; boards sold under the same name differ. — [MySensors](https://forum.mysensors.org/post/101261); [MySensors](https://forum.mysensors.org/post/100596)
- **Home Assistant garage practice [F]:**
  - The common build is an HC-SR04 or ultrasonic sensor with a distance threshold. One user's car slightly backed out read as "no car", and an automation then closed the garage door. Advice was to debounce, or to use position rather than a threshold [S]. — [HA community](https://community.home-assistant.io/t/ideas-wanted-detect-presense-of-a-car-in-my-garage/160093)
  - Another user hangs a Sharp IR distance sensor over the spot ("very simple connections and basically no coding"). A ToF build had faults from loose Dupont connectors until soldered. — [HA community 724008](https://community.home-assistant.io/t/how-to-reveal-the-presence-of-a-car-in-the-garage/724008)
  - Arduino-forum advice for multi-spot parking is one overhead ranger per space; a single sensor covering several spaces is harder. A separate thread notes ultrasonic "doesn't so easily" tell a person from a car. — [Arduino forum 924709](https://forum.arduino.cc/t/system-to-detect-if-cars-are-parked-in-slots/924709.md); [Arduino forum 1343521](https://forum.arduino.cc/t/solved-vehicle-detection-in-parking-garage/1343521)

**mmWave (LD2410 / LD2450)**
- **LD2410 [V/F]:**
  - It reports stationary versus moving energy in 0.75 m distance gates, with an 8 m maximum. The vendor markets it for static *human* bodies ("sitting and lying").
  - Users report losing static presence beyond 4–5 m, or even at 1 m after a few minutes.
  - No test of a parked car was found. — [ld2410 library](https://github.com/eried/ld2410); [LD2410B datasheet](https://cdn.shopify.com/s/files/1/0792/0959/5187/files/ld2410B_Radar_Datasheet.pdf); [HA thread](https://community.home-assistant.io/t/best-mmwave-presence-sensors-for-static-non-moving-detections/811151)
- **LD2450 [F]:** "good for moving targets, sucks for static"; a person moving little loses the track. — [HA LD2450 thread](https://community.home-assistant.io/t/having-issues-with-hlk-ld2450-only-see-moving-targets-no-presence/1004773)
- **TI static-vehicle case [V/S].** A TI radar design guide calls the case where the sensor, car and pedestrian are all static "the most challenging detection case". The tested setup is a bumper-mounted vehicle radar (AWR1843AOP class), not a ceiling-mounted bay sensor. — [TI TIDUF00](https://www.ti.com/document-viewer/lit/html/TIDUF00/GUID-280AB44E-85AE-4451-81DA-2B5D7E880F3A)

**Magnetometer**
- **Lou et al. 2019 (Sensors 19(10):2348) [M]:**
  - Single-magnetic-sensor detector guaranteed accuracy is "only 90.8%".
  - Fusing it with wireless signal strength gave 99.66% and 99.62% at 1 Hz, over 589 + 539 real events with three cars (Shanghai roadside).
  - Failure causes named: "nonstandard" parking in neighbouring spaces, adjacent-lane traffic, and a **dead zone between the axles of high-chassis SUVs, MPVs and pickups**. — [PMC6566233](https://pmc.ncbi.nlm.nih.gov/articles/PMC6566233/)
- **Magnetometer + UWB fusion [M-abs].** An IoT fusion design reached 98.81% at 1 Hz, with UWB used only when the magnetic signal is ambiguous. The abstract gives no single-sensor numbers. — [IEEE IoT J 2020, doi:10.1109/jiot.2020.2992431](https://doi.org/10.1109/jiot.2020.2992431)
- **MEMS magnetometer comparison (Sensors 2021) [M]:**
  - Among RM3100, FXOS8700, LIS3MDL and MLX90393, "The RM3100 sensor was the best in all important areas."
  - Beyond about 1 m a passing vehicle's response risks being buried in sensor noise; 0.5 m more distance cost 3–8 dB SNR.
  - QMC5883L and HMC5883L were **not** tested. — [PMC7796006](https://pmc.ncbi.nlm.nih.gov/articles/PMC7796006)
- **Field programmes [S]:**
  - The SFpark evaluation as cited in a 2019 paper: time-accuracy radar 98%, infrared 92%, magnetometer 81%, image recognition 77% (secondhand). — [arXiv 1902.07401](https://arxiv.org/pdf/1902.07401)
  - A USDOT truck-parking test reported magnetometer false-positive rates as high as 21% at one site, improved by reprogramming. This came from a search summary; the exact ROSAP report was not opened, so attribution between these two is uncertain. — [ROSAP dot/9488](https://rosap.ntl.bts.gov/view/dot/9488/dot_9488_DS1.pdf); [ROSAP dot/31706](https://rosap.ntl.bts.gov/view/dot/31706/dot_31706_DS1.pdf)
  - SFpark magnetometer about 86%; metal grate false reads; NDMC Delhi sensor dust failures [1st]. — [arXiv 2203.13976](https://arxiv.org/pdf/2203.13976); [RFID Journal](https://www.rfidjournal.com/?p=73858); [NewsBytes](https://www.newsbytesapp.com/news/delhi/delhi-s-air-pollution-chokes-parking-slot-sensors/story)

### Inferences
**Geometry at UC** [D, using the assumptions in the preamble; sensor at 2.7 m]:

| Sensor | Footprint at the floor (2.7 m) | Notes |
|---|---|---|
| TF-Luna (2°) | ≈ 2 × 2.7 × tan 1° = **9 cm** spot | Precise, but can miss a 2W or a short car parked off-centre |
| VL53L1X (27°) | ≈ 2 × 2.7 × tan 13.5° = **1.3 m** | Fits inside a 2.5 m bay |
| VL53L5CX (≈63° diagonal) | ≈ **3.3 m** diagonal; each of the 64 zones ≈ 0.29 m | Covers the whole bay, and can mask neighbour zones in software |
| JSN-SR04T (~75°) | ≈ **4.1 m** | Wider than the bay, so it sees neighbours and pillars |

**Range sufficiency** [D on V]:
- Car roof at 0.8–1.3 m, floor at 2.7 m. On the VL53L1X datasheet (17% grey, dark room), a dark roof at 1.3 m is inside "typical" (170 cm) but outside "minimum" (80 cm). A darkish floor at 2.7 m may return **no target**.
- TF-Luna's 10%-reflectivity spec (2.5 m) covers any roof at ≤1.3 m. The floor at 2.7 m relies on floor reflectance above 10%; most concrete is likely, but **this is unverified**.
- Lowering the sensor to about 2.4 m (still above an SUV roof by ≥0.5 m) brings every roof within VL53L1X's minimum spec.
- The VL53L5CX's per-zone range on dark targets is not in hand (Gap). It is in the same family, so assume similar or worse per zone.

**At UC's real soffit height (≈3.35–3.5 m, floor-plan analysis)** [D on V]:
- A sensor fixed directly to the slab sees roofs at 1.5–2.1 m and the floor at about 3.4 m.
  - That is beyond VL53L1X's typical range for dark targets (170 cm).
  - It is beyond TF-Luna's 10%-reflectivity spec (2.5 m) for a dark floor.
  - It is near the VL53L1X/VL53L5CX "up to 4 m" limit even for bright targets.
- **So any ToF option needs a drop rod of about 0.7–1.0 m** (+₹150–300/bay [E]).
- **The A02YYUW ultrasonic (3–450 cm)** and Gavazzi-class vendor ultrasonics (2.0–4.0 m) can sit at the soffit with no drop rod. This is a real installation advantage for ultrasonic at UC.

**Footprints at a soffit mount (3.4 m)** [D]:
- VL53L1X 27°: ≈ 1.6 m.
- JSN-SR04T ~75°: ≈ 5.2 m, i.e. about two bays wide, so it is ruled out.

**Narrow-bay setting.** UC bays are **2.48 m** wide, just under the 2.5 m at which Gavazzi's guide says a narrow-bay parameter must be set. Any ultrasonic, DIY or vendor, must be configured or tested for narrow bays.

**Decision logic any DIY ranging node must use** [E]. At commissioning, record each bay's empty-floor distance and signal strength (the "floor fingerprint"). Then classify each reading:

| Reading | State |
|---|---|
| Within ±10 cm of the floor, with signal strength in the learned band | **Empty** |
| At least 0.4 m nearer than the floor | **Occupied** |
| No return, weak signal, saturation, an in-between distance, a changed floor distance (sensor knocked), or a stale heartbeat | **Unknown** (shown grey or occupied) |

This turns ToF's main weakness, *no return on dark surfaces*, into a safe "unknown" instead of a false "free".

**Off-centre parking and a 2W in a car bay are the residual false-free modes of any single-point sensor.**
- **Multizone VL53L5CX:** occupied if any central zone reads short.
- **Two single-point sensors per bay:** the same OR rule.
- **The camera:** the best complement, because it sees the whole bay.

**Not recommended for UC:**
- **mmWave LD2410/LD2450.** They are built and tuned for human micro-motion; no evidence they hold a parked car.
- **Magnetometers.** Overhead mounting (2.4–2.7 m) is far beyond the ~1 m range at which vehicle signatures are buried in noise (PMC7796006), so they would have to sit on or in the floor. That means driving over them, cutting the floor or using batteries plus radio, and suffering neighbour and high-chassis effects (90.8% single-sensor).

### Gaps
- No ground-truth field test of a DIY ultrasonic or ToF overhead parking sensor (false-free rate, latency) was found anywhere. This was searched in scholarly databases and maker forums; Reddit was unreachable.
- VL53L5CX per-zone maximum range on 17% targets was not retrieved, and no VL53L5CX parking prior art was searched (budget ran out).
- The A02YYUW beam angle is unknown (DFRobot wiki 404).
- The TI IWR6843 parking-occupancy demo (static vehicles in predefined spaces) was not retrieved (budget ran out).
- The NIR reflectance of UC's floor finish and of dark car paints at 940 nm is unmeasured. It needs a 10-minute on-site test with a TF-Luna and a VL53L1X.

---

## 3. DIY node design and cost per bay (MCU, bus, power, cabling, enclosure, LED, labour)

### Takeaway
The robust, cheap topology is **a wired multi-drop RS-485 bus plus 24 V DC along each row**:
- one small node per bay (or per two bays), carrying the ranging sensor and a red/green LED;
- one Ethernet gateway per zone (8–12 for UC).

Per-bay PoE, Wi-Fi and LoRa are worse. PoE costs about ₹3.9–7.6k per bay in connectivity alone. Wi-Fi still needs power cabling and adds event loss. LoRa in underground parking needs multi-hop mesh.

All-in DIY cost (parts + cabling + gateways + labour + 10% spares + a ToF drop rod for UC's 3.35–3.5 m soffit) comes to:

| Node | Per bay | 96 bays |
|---|---|---|
| VL53L5CX | ≈ ₹2.7–5.4k | ≈ ₹2.6–5.2 lakh |
| A02YYUW ultrasonic (soffit mount, no drop rod) | ≈ ₹3.5–6.2k | ≈ ₹3.4–5.9 lakh |
| TF-Luna | ≈ ₹4.0–7.2k | ≈ ₹3.9–6.9 lakh |

That is **₹2.6–6.9 lakh** for 96 bays, roughly *cost parity* with the vendor's all-inclusive ₹2.5–6k per slot claim, not "3–10× cheaper".

### Cited Findings
**Sensor prices [L], all incl. GST unless noted:**
- A02YYUW: ₹1,698 at Robu; ₹1,449 ex-GST at Evelta; ₹2,076 at Robocraze; ₹2,406 at Robotools [S]. — [Robu (st.robu.in)](https://st.robu.in/?p=1356222); [Evelta](https://evelta.com/a02yyuw-waterproof-ultrasonic-distance-sensor-3-450cm-uart-ip67); [Robocraze](https://robocraze.com/products/dfrobot-a02yyuw-waterproof-ultrasonic-distance-sensor)
- TF-Luna:
  - Probots ₹2,118 (₹1,794.92 + GST, out of stock; page opened);
  - IndiaMART ₹1,990;
  - Indian Hobby Center ₹2,299;
  - Mouser India ₹2,328.57 [S]. — [Probots](https://probots.co.in/benewake-tf-luna-lidar-distance-sensor-8m-uart.html); [Indian Hobby Center](https://indianhobbycenter.com/products/tf-luna-micro-lidar-8m-distance-sensor)
- VL53L1X: generic board ₹164 (Zbotic) to ₹574 (Flyrobo) to ₹854 (Robocraze 7Semi); Robu M5Stack unit ₹1,215; Holybro ₹2,193 [S]. — [Robu M5Stack ToF unit](https://robu.in/product/m5stack-time-of-flight-distance-unit-vl53l1x); [Robocraze 7Semi](https://robocraze.com/products/vl53l1x-tof-distance-sensor-breakout-with-4-meter-range-7semi)
- VL53L5CX breakout: ₹760 at Robocraze; the ST chip is US$9.92 [S]. — [Robocraze SmartElex VL53L5CX](https://robocraze.com/products/smartelex-vl53l5cx-tof-image-sensor)
- JSN-SR04T: ₹185–499 (IndiaMART, Zbotic, Hubtronics) [S]. — [Zbotic](https://zbotic.in/product/jsn-sr04t-water-proof-intergrated-ultrasonic-ranging-module/); [Hubtronics](https://hubtronics.in/generic/jsn-sr04t-2.0-ultrasonic-sensor?page=48)

**Ethernet MCUs [L]:**
- WT32-ETH01: ₹890 (IndiaMART Mumbai) to ₹1,410 (Hubtronics, ₹1,194.92 + GST).
- Olimex ESP32-POE: ₹2,048 (Lion Circuits). ESP32-POE-ISO-16MB-IND: ₹2,881 (DigiKey India). Olimex list price is €24.95.
- [S] — [Hubtronics WT32-ETH01](https://hubtronics.in/wired-communication/wt32-eth01); [DigiKey India](https://www.digikey.in/en/products/detail/olimex-ltd/ESP32-POE-ISO-16MB-IND/22584906); [Olimex](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/)

**PoE switch [L]:**
- TP-Link TL-SG1016PE (16-port, 8 PoE+): ₹8,299–9,369 (one outlier ₹25,035).
- TL-SF1008P: ₹2,650–3,365, but only 4 PoE ports.
- [S] — [Moglix TL-SG1016PE](https://www.moglix.com/tp-link-16-ports-gigabit-easy-smart-poe-switch-with-8-ports-poe-plus-tl-sg1016pe/mp/msn75dqjdovd92); [Variety Infotech](https://varietyinfotech.com/product/tp-link-tl-sg1016pe-16-port-easy-smart-poe-switch-with-8-port-poe/)

**RS-485 facts [V]:**
- A standard driver drives 32 unit loads; 1/8-UL transceivers allow 256 nodes. Failsafe biasing can add up to 20 UL (TI's example: maximum 96 devices with 1/8-UL parts).
- TI's RS-485 intro lists a 4,000 ft (≈1,220 m) maximum cable at 100 kbps. — [ADI AN-960](https://www.analog.com/en/resources/app-notes/an-960.html); [TI SLLA272D](https://www.ti.com/document-viewer/lit/html/SLLA272D/GUID-872846E2-2C0A-4C81-B9A5-28A65B509234); [TI RS-485 intro](https://erg.abdn.ac.uk/users/Gorry/eg3576/resources/RS485-intro-TI.pdf)

**LoRa underground [S]:** an underground-parking field study found packet delivery "varies remarkably at different locations of the same level". Most devices needed **three hops** to reach the gateway, i.e. mesh only. — [FHNW report](https://irf.fhnw.ch/bitstreams/6254d41a-fa09-4819-aed5-3136a8ce3281/download); [Aalborg underground-garage path-loss model](https://vbn.aau.dk/ws/files/254248471/Undergroundparking.pdf)

**Cabling and labour (India):**
- Installed cabling + conduit ₹40–120 per metre (2026 guide); Cat6 with termination ₹25–60 per metre [V blog]. — [studiomatrx IP CCTV cost](https://www.studiomatrx.org/guides/ip-cctv-cost-india); [studiomatrx CCTV install cost](https://www.studiomatrx.org/guides/cctv-installation-cost-india)
- A 305 m Cat6 box is ₹6,299 (D-Link listing, Faridabad; a Zebronics CCA box is also ₹6,299) [L/S]. — [IndiaMART Cat6](https://m.indiamart.com/impcat/cat-6-cable.html); [Zebronics](https://zebronics.com/products/zeb-c4pcat6cca-305m)
- Gujarat minimum wage, skilled, building maintenance, Zone I: ₹534.50 per day from 1 Apr 2026 (₹474 basic + ₹60.50 special allowance), via the WageIndicator aggregator, not the gazette [S]. — [WageIndicator](https://wageindicator.org/en-in/ai/work-in-india/minimum-wage/16912-gujarat/16945-maintenance-of-buildings-and-construction-and-maitenance-of-runways/)

**Vendor wiring reference [V].** Gavazzi uses a 3-wire bus (POW, D−, D+) at 27/28 V DC with a separate RS-485 for displays. — [Gavazzi CP3 guide](https://www.gavazziautomation.com/fileadmin/images/PIM/MANUALS/ENG/CP3_Trouble-shooting%20guide_ENG.pdf)

### Inferences
**Recommended node** [E]:
- **Electronics:** ESP32 (or any cheap MCU), the ranging sensor, an RS-485 transceiver (1/8 UL, failsafe), a 24 → 5 V buck converter, a red/green LED driven by the *fused* state from the server (not the local reading), and an IP54/65 ABS enclosure.
- **Cabling:** a 4-core cable (24 V, GND, A, B) daisy-chained along the row.
- **Zone gateway:** one per zone (WT32-ETH01 or ESP32-POE plus a 24 V PSU) polls the nodes in time slots. Slotted polling also prevents acoustic crosstalk between neighbouring ultrasonic sensors, which MaxBotix says requires "controlled" firing.
- **Bus timing** [D/E]: 12 nodes × about 4 ms per poll at 115.2 kbps ≈ 50 ms per cycle, so the bus is never the latency bottleneck.

**Power check** [D/E]:
- About 1 W per node × 12 nodes = 12 W, i.e. 0.5 A at 24 V.
- 1.0 mm² copper is about 18 mΩ/m, so a 40 m run (80 m loop) ≈ 1.45 Ω, giving about 0.7 V drop even with all load lumped at the far end. That is negligible against 24 V.
- 96 nodes total about 100 W, against Gavazzi's similar bus architecture.

**Per-bay cost, ₹** [D, with [E] lines flagged]:

| Line | VL53L5CX node | A02YYUW node | TF-Luna node | Dual (L5CX + A02YYUW) |
|---|---|---|---|---|
| Sensor(s) [L] | 760 | 1,698 | 1,990–2,328 | 2,458 |
| Common electronics [**E**: ESP32 350–550, RS-485 60–150, buck 60–150, enclosure 150–350, LED 100–300, connectors/mount 150–300] | 870–1,800 | 870–1,800 | 870–1,800 | 870–1,800 |
| **Node subtotal** | **1,630–2,560** | **2,568–3,498** | **2,860–4,128** | **3,328–4,258** |
| Cable + conduit share: about 6 m/bay × ₹40–120/m [V blog] | 240–720 | 240–720 | 240–720 | 240–720 |
| Zone gateway + PSU + LAN drop: ₹4.4–8.9k [**E**] × 8–12 zones ÷ 96 | 370–1,110 | 370–1,110 | 370–1,110 | 370–1,110 |
| Labour: 0.2–0.4 person-day/bay [**E**] × ₹535–1,200/day (minimum wage [S] to market rate [E]) | 107–480 | 107–480 | 107–480 | 107–480 |
| Spares, 10% of node | 163–256 | 257–350 | 286–413 | 333–426 |
| Drop rod/bracket to about 2.5 m (soffit 3.35–3.5 m; ToF only) [**E**] | 150–300 | 0 (soffit mount) | 150–300 | 150–300 |
| **All-in per bay** | **≈ ₹2,660–5,426** | **≈ ₹3,542–6,158** | **≈ ₹4,013–7,151** | **≈ ₹4,528–7,294** |
| **× 96 bays** | **₹2.55–5.21 L** | **₹3.40–5.91 L** | **₹3.85–6.86 L** | **₹4.35–7.00 L** |
| **× 16 blind/pocket bays only** | ₹0.43–0.87 L | ₹0.57–0.99 L | ₹0.64–1.14 L | ₹0.72–1.17 L |

Gateway count: zones C0–C3 on two levels give 8 zones. UC's long north rows (about 91 m) may need 1–2 more gateways.

- **One node serving two adjacent bays** (two sensors on short leads) saves one set of common electronics per pair: about ₹300–700 per bay [E].
- **Per-bay PoE instead of RS-485** [D] adds per node:
  - WT32-ETH01 ₹890–1,410 or ESP32-POE ₹2,048–2,881;
  - a PoE port ≈ ₹8,299–9,369 ÷ 8 = ₹1,037–1,171;
  - a home-run cable of about 30–50 m × ₹25–60/m = ₹750–3,000.
  - That is ≈ ₹2.7–7.1k per bay for connectivity alone, so it is rejected for per-bay nodes and kept for zone gateways.
- **Wi-Fi nodes** still need mains or 24 V power at every bay, so they save only the data pair. They add reconnect gaps (stale data has to be shown grey) and depend on unknown basement Wi-Fi coverage. Rejected for the authoritative path.
- **LoRa** is rejected for the same reasons plus multi-hop underground (FHNW study).
- **Fire and safety** [E, unsourced]: use LSZH 4-core cable in conduit or tray. Never fix to sprinkler pipework. Keep Gavazzi-style clearances (≥20 cm from ducts and lamps). Get Estate/fire-officer sign-off.
- **CCA cable** [E]: the cheapest "Cat6" boxes are copper-clad aluminium (CCA), which is poor for PoE runs. Specify solid copper for any PoE camera runs.

### Gaps
- The ESP32 dev board, RS-485 module, buck converter, IP65 enclosure and LED prices are **estimates**; the retail searches were blocked by the search budget. Verify on Robu, Probots or Hubtronics, and replace the "common electronics" line.
- No sourced installation rate per ceiling node in a basement (person-hours) was found. 0.2–0.4 person-day/bay is an estimate to be timed during the pilot.
- No NBC/fire-officer norm for low-voltage cabling in Indian basements was retrieved.
- No source on whether vendor PGS controllers expose open data (Modbus or API) for integration.

---

## 4. Existing CCTV vs extra cheap IP cameras: RTSP, PoE, coverage, cost per bay, accuracy

### Takeaway
**(a) Existing CCTV.** About ₹0 per bay in hardware (edge box excepted, L3). Accuracy is high only for bays the low, aisle-length view sees fully, and it degrades sharply for far and occluded bays (OcpDet low-camera recall 0.56) [1st].

**(b) Dedicated cheap PoE IP cameras.** ₹2.2–4.7k each, with RTSP/ONVIF confirmed on listings for CP Plus, TP-Link VIGI, Hikvision value domes, and Tapo (Wi-Fi only). The floor-plan analysis lays out ≈26 across-aisle cameras for UC's 96 bays (≈3.7 bays each). At that density they cost **₹1.11–2.15 lakh, about ₹1.2–2.2k per bay all-in**. That is cheaper per bay than any per-bay sensor, and they also see two-wheelers in car bays. But they are the **same modality** as CCTV (shared lighting and model failure modes), so they give *viewpoint* diversity, not *physics* diversity.

### Cited Findings
- **CP Plus 2 MP IP dome** (CP-UNC-DA21L3C-Q / DA21PL3): ₹2,200–2,700 per unit on IndiaMART. Listings cite RTSP and ONVIF Profile S/G/T, and PoE (12 V or PoE, 2 W) [L/S]. — [IndiaMART CP-UNC-DA21L3CQ](https://m.indiamart.com/proddetail/cp-plus-cp-unc-da21l3cq-2mp-network-ir-dome-camera-2857395604512.html); [Flipkart CP-UNC-DA21PL3](https://www.flipkart.com/cp-plus-cp-unc-da21pl3-security-camera/p/itmc5bce3a086dd1)
- **TP-Link VIGI C230I (3 MP, 2.8 mm dome):** ₹2,999 (Flipkart) to ₹4,399 (Moglix). The C230I Mini 4 MP is ₹4,699 incl. GST. The Moglix spec lists RTSP [L/S]. — [Flipkart VIGI C230I](https://www.flipkart.com/tp-link-c230i-2-8mm-security-camera/p/itm20af6d98bb7ab); [Moglix C230I Mini](https://www.moglix.com/tp-link-vigi-c230i-mini-4mp-28mm-dome-network-camera/mp/msn153vg7l8yk3); [TP-Link VIGI 3rd-party RTSP FAQ](https://www.tp-link.com/lk/support/faq/4181/)
- **Hikvision DS-2CD1323G0E-I (2 MP value dome):** ₹2,450 + ₹441 GST (L&T-SuFin). No Prama price was found for the DS-2CD1123G0E-I [L/S]. — [L&T-SuFin](https://lntsufin.com/product/hikvision-cctv-cameras-ds-2cd1323g0e-i-dome-2-mp-upto-30-m-2-8-mm/16691-339)
- **Tapo (Wi-Fi):**
  - TP-Link says wired-power Tapo cameras support RTSP and ONVIF, but "the Tapo Camera only supports Profile S", and a separate camera account is required [V/S].
  - A C200 v5 owner reports ONVIF broke after firmware 1.1.4 [F].
  - No PoE. — [Tapo FAQ 34](https://tapo.com/faq/34); [TP-Link community](https://community.tp-link.com/en/home/forum/topic/755144)
- **Installation** [L/F]: per-camera installation ₹300–600 (IndiaMART listings); a NoBroker forum answer gives IP-camera installation at ₹2,350–5,300. — [IndiaMART CCTV installation](https://m.indiamart.com/impcat/cctv-installation-services.html); [NoBroker forum](https://www.nobroker.in/forum/how-much-does-it-cost-to-install-cctv-cameras)
- **Coverage benchmark from Hikvision guidance cameras** [V, 1st]: 1.3 MP covers 1–2 spaces, a 4 MP covers 3, a dual-lens 4 MP covers 6. Space-status accuracy claim ≥99.99% [S]. Camera-based guidance is ₹6–12k per slot (Houston blog). — [Hikvision infographic](https://www.hikvision.com/content/dam/hikvision/uk/marketing-portal/product-infographic/HIK_Parking-Guidance-Solution_Infographic-1.pdf); [DS-TCP140-B datasheet](https://assets.hikvision.com/prd/normal/all/doc/m000035452/DS-TCP140-B_Datasheet_20240428.pdf)
- **Camera accuracy evidence** [1st]:
  - Same-lot fixed views 95–99.9% (PKLot/CNRPark).
  - Low 1–3 m cameras across lots: recall 0.56 (OcpDet).
  - Indoor garage (Angle Lake) >95% [S].
  - Compound occlusion (a large vehicle hiding a distant bay) is the hardest underground case (simulation). — [arXiv 2208.08220](https://ar5iv.labs.arxiv.org/html/2208.08220); [arXiv 2311.08410](https://arxiv.org/pdf/2311.08410); [par.nsf.gov 10092486](https://par.nsf.gov/servlets/purl/10092486)
- **Indonesian campus hybrid** [M-abs]: YOLOv8 ~96–97% plus ultrasonic, 1.8 s response. — [article 23359](https://journal.uhamka.ac.id/index.php/sistekinfo/article/view/23359)

### Inferences
**Coverage per dedicated camera, from UC's real layout** [E/D]:
- The floor-plan analysis proposes looking **across** the aisle from 2.8–3.0 m height, 7–8 m standoff, one camera per 10.8 m span (a 4-bay group plus the adjacent single). A 2.8 mm (~100°) lens at D = 7.7 m and ±40° covers about 13 m of row.
- That gives **≈13 cameras per level, ≈26 for 96 bays**, i.e. ≈3.7 bays per camera. Two of them are needed for the 5.2 m lift-lobby standoff.
- This supersedes my generic 3–4-bays-per-camera estimate, but agrees with it and with Hikvision's 3 bays for 4 MP.
- **The existing along-aisle CCTV** resolves only about 3–5 bays per side before tall vehicles hide the rest (floor-plan analysis). It is therefore *not* a viable primary camera witness for most UC bays. Treat it as a supplementary view for near-camera bays.

**Per-camera all-in** [D]:
- camera ₹2,200–4,699;
- a PoE port ₹1,037–1,171;
- 30 m Cat6 at ₹25–60/m = ₹750–1,800;
- install ₹300–600.
- Total **₹4,287–8,270**.

**At UC's ≈26 cameras** [D]: 26 × ₹4,287–8,270 = **₹1.11–2.15 lakh**, i.e. **₹1,161–2,240 per bay**. Add edge decode capacity: L3 sizing for about 26 more streams, best decoded at low fps or keyframe-only. The camera count can drop to about 22 if the coverage survey shows existing CCTV already covers some spans.

**Where the dedicated camera wins over a ranging sensor:**
- It sees the whole bay, so it catches off-centre cars and a two-wheeler parked in a car bay.
- It gives a ground-truth record of roofs from above, with no plates if mounted steeply (aligned with no-ANPR).
- Its cost per bay is lower.

**Where it loses:**
- Correlated failure with the existing CCTV under basement lighting loss or IR mode, and under shared detector bugs.
- More decode load.
- Departure latency like other cameras (seconds, not about 1–2 s).

**Tapo-class Wi-Fi cameras are not recommended** for the authoritative path: Wi-Fi in the basement, ONVIF firmware regressions, and no PoE.

### Gaps
- The existing UC camera inventory (count, positions, recorder type) is still pending, so the existing-CCTV "grade A" share is unknown.
- No measured accuracy for cheap steep-angle IP cameras on Indian basement bays was found. Same-lot benchmarks and vendor claims are the only proxies.
- PoE support on the specific CP Plus SKU varies by suffix. Confirm before purchase.

---

## 5. Installation and maintenance in a finished Indian basement

### Takeaway
Installation risk is in the **ceiling**: ducts, sprinkler pipes, beams and cable trays decide whether a sensor can be mid-bay, and Gavazzi's own guide spends most of its pages on this. Maintenance is dominated by three things:
- **dead or knocked sensors**: at a vendor MTBF of 70,000 h, about 12 failures a year across 96 sensors;
- **ToF window dust**, since ST says the two-glass adapter is the only option in dust;
- **re-calibration after any re-mounting.**

Cameras need re-polygoning when bumped. Every design needs automated health checks that force grey.

### Cited Findings
- **Gavazzi obstacle and placement rules** (§1 above): drop pipes when obstacles are near; wheel-stoppers for bays deeper than 5 m. Calibration, filter tuning and crosstalk re-addressing appear as routine after-commissioning tasks. — [Gavazzi CP3 guide](https://www.gavazziautomation.com/fileadmin/images/PIM/MANUALS/ENG/CP3_Trouble-shooting%20guide_ENG.pdf)
- **MTBF** 70,000 h (vendor) [V, 1st]. — [Gavazzi SBPSUSL](https://www.mouser.com/datasheet/2/1032/SBPSUSL_eng-1806076.pdf)
- **ToF dust** [V/S]: smudges raise crosstalk; two-glass adapter in dust. — [ST AN5231](https://cdn.sparkfun.com/assets/learn_tutorials/7/8/4/an5231-cover-window-guidelines-for-the-vl53l1x-longdistance-ranging-timeofflight-sensor-stmicroelectronics.pdf)
- **Ahmedabad dust** PM10 about 100 µg/m³ (CONTEXT, from campus note) [1st].
- **India field failures** were dust- and battery-driven: NDMC Delhi imported sensors stopped detecting once dust settled [S, 1st]. — [NewsBytes](https://www.newsbytesapp.com/news/delhi/delhi-s-air-pollution-chokes-parking-slot-sensors/story)
- **Vendor AMC proxy:** ₹65 per car bay per month (Surat 2018 bidder proposal) [S, 1st]. — [SSCDL iPARK pre-bid](https://www.suratsmartcity.com/Documents/Tenders/SSCDL_iPARK_RFP_01_2018_PP.pdf)
- **Connector reliability** in maker builds: loose Dupont leads caused intermittent ToF readings until soldered [F]. — [HA community 724008](https://community.home-assistant.io/t/how-to-reveal-the-presence-of-a-car-in-the-garage/724008)

### Inferences
**Five-year maintenance comparison** [D/E]:

| | DIY | Vendor |
|---|---|---|
| Failures | Assume ≈ 12 node failures/yr (the vendor MTBF, likely optimistic for DIY) | Covered by AMC |
| Cost per failure | ₹1.6–4.1k node + 1 h labour | — |
| Cleaning | ≈ 96 × 4 cleanings/yr × 3 min ≈ 19 h/yr [E] | Covered by AMC |
| Spares, recalibration, firmware | Student/technician time (unpriced) | Covered by AMC |
| **Five-year total** | **≈ ₹1.0–2.6 L** | Surat proxy 96 × ₹65 × 60 = **₹3.74 L** (+ GST) |

**Health monitoring** every DIY node and camera needs [E]:
- heartbeat at 1 Hz, with no heartbeat for more than 5 s → grey;
- floor-fingerprint drift (sensor knocked) → grey plus a maintenance ticket;
- signal-strength drift (window dust) → cleaning ticket;
- camera frozen, black or shifted → grey (L3 owns the methods).

**UC-specific install constraints** [E]:
- The basement roof is a **hollow-core slab** (floor-plan analysis). Fixings into hollow-core planks must avoid the prestressing strands and use cavity-type anchors. Get structural or Estate sign-off on the fixing method before drilling 96+ holes.
- An alternative is to clamp the nodes to an existing cable tray or a new unistrut run along each row. One strut per 10.8 m span also carries the RS-485 cable.

**Install sequencing** [E]:
1. Survey ceilings bay by bay (photo plus laser-distance reading, about 2 min/bay) before buying hardware.
2. Classify each bay as "mid-bay mount OK", "drop pipe needed" or "offset only".
3. Bays marked "offset only" get a multizone sensor or a camera as primary.

### Gaps
- No field failure-rate data for any DIY ranging node.
- No Indian AMC quote for 80–120 car bays.
- No ceiling survey of UC exists. This is a new pending item: ducts, sprinklers, trays, beam depth and clear height per zone C0–C3.

---

## 6. Fusion for true independence: what it buys, what it costs, the cheapest independent second witness, and a gap-filling rule

### Takeaway
The audit is right that detector + crop classifier + reference-empty on one frame are **one witness**. A truly independent second witness needs different **physics** or at least a different **viewpoint and hardware**.

**The cheapest independent second witness for a camera-graded bay is a per-bay overhead ranging node:**
- DIY about ₹2.7–5.4k/bay with VL53L5CX on a drop rod, ₹3.5–6.2k with soffit-mounted ultrasonic;
- or a vendor ultrasonic sensor if it can be bought for ≤₹3–3.5k all-in with open data.

A dedicated camera is cheaper (₹1.2–2.2k/bay at UC's ≈26-camera layout) but only viewpoint-independent.

**Correlation, not individual accuracy, sets the false-free floor.** Two 99%-accurate witnesses give 0.1 false-free per 1,000 if independent, but 2.1 per 1,000 at a modest error correlation of 0.2 [D, illustrative].

Fusion costs:
- a higher grey/false-occupied share (about the sum of each witness's miss rate);
- latency equal to the *slower* witness, unless the fast sensor is used to "arm" the camera.

### Cited Findings
- **Measured fusion gains are all magnetometer-based and outdoor** [M/M-abs]:
  - magnetic alone ≈ 90.8% guaranteed → 99.62–99.66% with RF fusion (1,128 events) — [PMC6566233](https://pmc.ncbi.nlm.nih.gov/articles/PMC6566233/);
  - magnetometer + UWB → 98.81% — [IEEE IoT J 2020](https://doi.org/10.1109/jiot.2020.2992431).
- **Ultrasonic + YOLO campus hybrid** about 96.8%; "hybrid approach reduces false detections from occlusion and lighting changes" (abstract paraphrase) [M-abs]. — [article 23359](https://journal.uhamka.ac.id/index.php/sistekinfo/article/view/23359)
- **Sensor vs vision complementarity** [M-abs]: ultrasonic is more consistent in enclosed areas, vision better in open dynamic scenes; hybrid recommended. — [article 19969](https://journal.uhamka.ac.id/index.php/sistekinfo/article/view/19969)
- **Vendor latency references** [V, 1st]: Gavazzi 3–4 s (8-measurement filter); LumiGuide optical sensors check each place "each minute". — [Gavazzi](https://www.mouser.com/datasheet/2/1032/SBPSUSL_eng-1806076.pdf); [LumiGuide](https://dutchcycling.nl/participants/lumiguide/)
- **No published formal camera + ranging-sensor fusion rule** for parking with a stated false-free rate was found (also a first-round gap).

### Inferences
**Illustrative AND-rule false-free arithmetic** [D/E]. "Free" is declared only if both witnesses say empty.

- **Formula:** P(both wrong) = pA·pB + ρ·√(pA(1−pA)·pB(1−pB)).
- **p** = per-free-declaration probability that a witness says "empty" while the bay is occupied.
- **ρ** = error correlation.
- The p values are assumptions, not measurements.

| pA (camera) | pB (sensor) | ρ = 0 (independent) | ρ = 0.05 | ρ = 0.2 | ρ = 0.5 |
|---|---|---|---|---|---|
| 1% | 1% | 0.10 / 1,000 | 0.60 / 1,000 | 2.08 / 1,000 | 5.05 / 1,000 |
| 0.5% | 0.5% | 0.025 / 1,000 | 0.27 / 1,000 | 1.02 / 1,000 | — |
| 2% | 0.5% | 0.10 / 1,000 | 0.59 / 1,000 | 2.08 / 1,000 | — |

- **What the table means.** Moving from ρ ≈ 0.2 (two vision witnesses sharing lighting and model bugs) to ρ ≈ 0.05 (vision + acoustic/optical ranging with different geometry) is worth more than halving either witness's error rate. This is the quantitative case for *modality* diversity.
- **Where camera and ranging-sensor errors stay correlated** [E]:
  - a 2W parked at the edge of a car bay. The sensor misses it, and a car-only camera classifier might too; fix by including the 2W class in the detector.
  - system-level faults: a stale clock, a fusion-service bug, the same edge box. These must be handled by watchdogs and heartbeats, not by redundancy.
  - power or lighting loss: cameras go dark and sensor nodes on the same circuit die. Fail-safe to grey, and put sensor-bus PSUs on UPS.
- **What fusion costs in availability** [E]. A truly free bay is held grey or occupied whenever *either* witness misses it. If the camera wrongly says occupied 2% of the time and the sensor 1%, about 3% of free-bay time is withheld. This is acceptable under "can't approx errors", but it should be a signed cap (L1).
- **What fusion costs in latency** [E]:
  - The ranging sensor sees a departure in about 1–3 s (10 Hz, 1–2 s debounce; Gavazzi's commercial filter is 3–4 s).
  - The camera, at 1–2 fps with an N-frame window, is the slow witness (first-round estimate 6–15 s).
  - **Design:** the sensor's occupied→empty edge triggers full-rate decoding of that one camera stream and a short camera confirmation window of about 3–5 s. Fused free latency ≈ 4–6 s, versus 6–15 s for camera alone.
  - This also lets steady-state cameras run keyframe-only, which eases L3's decode budget (audit §A.3.3).
- **Disagreement handling.** Any disagreement → occupied/grey, flag raised, and the disagreement logged. That log doubles as a **continuous automated auditor** (L1 Q6), because it captures every event where one witness alone would have declared a false free. That is far more events than manual DVR review.

**Gap-filling rule by coverage-survey grade** [E]. Grade = the share of sampled frames, including evening peak, in which **the best camera view** sees the whole bay unoccluded. "Best camera view" means the proposed across-aisle camera (floor-plan analysis), or the existing CCTV where it already gives an across-aisle view.

| Grade | Definition | Witness 1 | Witness 2 | Free requires |
|---|---|---|---|---|
| **A** | ≥95% of frames fully seen | Across-aisle camera (detector + crop classifier) | Per-bay ranging node (strict contract); or, under a signed single-witness contract, none / existing CCTV where it sees the bay | Both empty + both healthy |
| **B** | Seen partly, or occluded 5–50% of the time; e.g. column-flanked singles, lift-lobby bays at 5.2 m standoff | Per-bay ranging node | Camera when visible; move or add a camera if occluded >5% of the time (otherwise the bay sits grey while occluded) | Both empty + both healthy |
| **C** | Not seen, or occluded >50%; expected ≤16 bays: C3 pockets 4 + 4, B1-C0 5, B2-C0 3 | Per-bay ranging node | Pocket- or wall-mounted camera if a mount exists; else a dual-physics node (ultrasonic + ToF) | Both empty + both healthy |

**UC cost tiers using this rule** [D]:

| Tier | Contents | Calculation | Capex |
|---|---|---|---|
| **Tier 1, single-witness + grey** | 26 across-aisle cameras + ranging nodes on the ≤16 grade-C bays | ₹1.11–2.15 L + ₹0.43–0.99 L | **≈ ₹1.5–3.1 L** |
| **Tier 2, strict two-witness on every bay (recommended under "can't approx errors")** | 26 cameras + ranging nodes on all 96 bays (VL53L5CX low end to A02YYUW high end) | ₹1.11–2.15 L + ₹2.55–5.91 L | **≈ ₹3.7–8.1 L** |
| **Tier 2, with two bays per node** | As Tier 2, saving ₹300–700/bay × 96 (₹0.29–0.67 L) | — | **≈ ₹3.4–7.4 L** |

**Two-witness coverage from existing CCTV alone.** Where it already sees a bay, the existing along-aisle CCTV is a *viewpoint-diverse* second camera at ₹0. It can replace the sensor only if the lead accepts viewpoint diversity, which carries a higher correlated risk (shared lighting and model).

- **Dual-physics node as a fallback second witness.** One node carrying ultrasonic + ToF is a fallback where neither camera option is possible. It has different physics (sound vs 940 nm light, so dark paint and dust affect them differently), but the same viewpoint, so off-centre and 2W misses stay correlated. It costs ≈ ₹4.5–7.3k/bay and should be used only for isolated bays, such as a C3 pocket with no camera mount.

### Gaps
- No measured joint-failure rate or ρ for camera + overhead ranging sensor in parking. It must come from the UC trial (§9) and L1.
- No published fusion window optimisation (latency vs false-free curve) for camera + sensor.

---

## 7. "Something else": per-bay indicators, thermal, RFID/BLE, floor loops, radar, other ideas

### Takeaway
- **Per-bay red/green LEDs are worth it** as an add-on to the sensor node, at about ₹100–300 extra DIY versus ₹3,499 as a separate commercial indicator. They give in-aisle guidance without phones in a basement where signal is unknown. They must show the *fused server state*, with a defined failure colour.
- **Thermal is unsuitable:** parked cars cool to ambient, and detection drops as they do.
- **RFID and BLE tags** need a device in every car, creating identity, which conflicts with the no-identity decision.
- **Floor loops** need slab saw-cutting and undercount 2W.
- **Commercial-grade static-vehicle radar** (TI IWR6843 class) is an unverified option.
- **A ceiling 2D LiDAR scanning a row** is an untested idea.

### Cited Findings
- **Commercial LED parking light indicator:** ₹3,499 per piece (IndiaMART, The Parking Scout) [L, 1st]. Gavazzi's SBPSUSL has built-in RGB LEDs visible through 360° [V/S]. — [IndiaMART The Parking Scout](https://m.indiamart.com/theparkingscout/parking-sensor-system.html); [Gavazzi SBPSUSL45](https://www.gavazzi.no/wp-content/uploads/sbpsusl45.pdf)
- **Thermal** [M]: "detection rates of the detectors reduced with diminishing of heat in the vehicles" (thermal-camera parking study, 2019). A patent notes that a parked car's whole body converges to a similar heat signature after a while [V/S]. — [SciTePress 2019, Parking Occupancy Detection using Thermal Camera](https://scitepress.org/Papers/2019/77268/); [US patent 12330574](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12330574)
- **In-car beacons and Wi-Fi presence** in maker garages need a device per car (an ESP8266 at about $2 per car; iBeacons) [F]. — [HA community 724008](https://community.home-assistant.io/t/how-to-reveal-the-presence-of-a-car-in-the-garage/724008)
- **Loops** [1st]: loops "have problems with motorcycles in groups or staggering". Detectors cost ₹1,500–3,550 (Ahmedabad sellers listed). — [FHWA TMG 2022](https://www.fhwa.dot.gov/policyinformation/tmguide/tmg_2022/traffic-data-collection.cfm); [IndiaMART loop detectors](https://m.indiamart.com/impcat/loop-detector.html)
- **Static-vehicle radar:** a TI parking-radar demo reportedly places reflections from up to 4 stationary vehicles into predefined spaces [S; document not opened, and the follow-up search was blocked by the budget].
- **Guidance value:** the evidence on intelligent guidance vs conventional capacity utilisation exists, but is L6's locus. — [Sustainable Cities & Society 2021, doi:10.1016/j.scs.2021.103152](https://doi.org/10.1016/j.scs.2021.103152)

### Inferences
**Indicator semantics** [E]:

| State | LED |
|---|---|
| Fused free | green |
| Occupied | red |
| Unknown or grey | amber or off |
| Lost contact with the server for more than 5 s | blink amber, never stays green |

This keeps the in-aisle LEDs, the app and the gate board on one authority (C19). Board and app consistency stays with L6/L7.

**Ceiling 2D LiDAR scanning a row** [E, untested]. One rotating 2D LiDAR (RPLIDAR/LD06 class) could profile the heights of 6–10 bays in a plane across their fronts. That means far fewer nodes, but it has a moving-part lifetime and its own occlusion; not researched further. Worth a bench test only if ceiling cabling per bay is refused.

**Overall:** none of the "something else" options beats camera + ranging sensor for UC.

### Gaps
- No price or retrieval of the TI IWR6843 parking-radar design (budget). Its static-vehicle claim is unverified.
- No price for MLX90640/AMG8833 thermal arrays was retrieved (not pursued, given the cooling evidence).

---

## 8. Side-by-side comparison per bay (~96 car bays at UC)

### Takeaway
Ranked on the lead's criteria (false-free first, then latency, then long-run cost):

| Rank | Design | Cost for 96 bays | Comment |
|---|---|---|---|
| 1 | **≈26 across-aisle cameras + per-bay ranging node on every bay** (modality-diverse 2-witness, fastest departure) | ≈ ₹3.7–8.1 L + edge box | **Best fit** |
| 2 | **≈26 across-aisle cameras + nodes only on ≤16 grade-C bays** (single witness elsewhere; existing CCTV adds a ₹0 viewpoint-diverse view where it sees) | ≈ ₹1.5–3.1 L | **Cheapest compliant** if the lead signs single-witness + grey |
| 3 | Vendor ultrasonic PGS on all bays + the same 26 DIY cameras | ₹2.4–5.8 L claimed all-in + ₹1.1–2.2 L + ≈ ₹3.7 L AMC | Integration and data access unknown |
| 4 | Existing CCTV alone (colleague's plan) | ≈ ₹0 + edge | Along-aisle views resolve only 3–5 bays per side, so most bays are grey |
| 5 | Vendor camera guidance | ₹5.8–11.5 L | Expensive; plates must be disabled |
| — | Magnetometers / mmWave | — | Not suitable indoors |

### Cited Findings
Inputs are the tagged figures in §§1–7:
- Houston blog ₹2,500–6,000/slot (sensor) and ₹6,000–12,000/slot (camera) [V] — [blog](https://boombarrierprice.blogspot.com/2026/01/car-parking-guidance-system-camera.html)
- Surat AMC ₹65/bay/month [S] — [SSCDL](https://www.suratsmartcity.com/Documents/Tenders/SSCDL_iPARK_RFP_01_2018_PP.pdf)
- MOKO LoRaWAN geomagnetic unit US$119–270 [L, 1st] — [MOKO store](https://store.mokosmart.com/?p=747)
- Retail sensor, camera and switch listings as cited in §§3–4.

### Inferences
**Comparison table** (per bay unless stated). Accuracy entries are qualitative, with evidence tags; no option has a measured false-free rate in a basement.

| Option | Capex per bay (₹) | Capex for 96 bays | Accuracy evidence | Departure → free latency | Wiring / power | Maintenance | Main failure modes |
|---|---|---|---|---|---|---|---|
| (a) Existing CCTV + detector + crop classifier | ≈ 0 (+ edge share, L3) | ≈ ₹0 + edge box | 95–99.9% same-lot outdoor [M]; low-camera recall 0.56 [M]; indoor >95% [S] | 6–15 s [E, 1st] | none new | re-polygon after camera moves; annotation | far/occluded bays, compound occlusion, IR night, glare; a single witness |
| (b) Dedicated cheap PoE IP camera across the aisle (≈3.7 bays each, ≈26 cameras per floor-plan layout) | 1,161–2,240 [D] | ₹1.11–2.15 L | steep-view same-lot ≈ 98–99%+ [M proxy]; Hikvision ≥99.99% [V/S] | 6–15 s, or about 3–5 s when armed [E] | 1 Cat6 PoE per camera | same as (a) | correlated with (a) on lighting and model; decode load |
| (c1) DIY VL53L5CX node + LED (drop rod) | 2,660–5,426 [D/E] | ₹2.55–5.21 L | none measured; datasheet range margins [V] | 1–3 s [E] | RS-485 + 24 V per row | window dust; knocked sensor | dark roof or floor no-return (→ unknown); limited per-zone range |
| (c2) DIY A02YYUW ultrasonic node + LED | 3,542–6,158 [D/E] | ₹3.40–5.91 L | none measured; "consistent in enclosed areas" [M-abs] | 1–3 s [E] | RS-485 + 24 V | low (IP67) | beam misses an off-centre 2W or small car; crosstalk (slot polling) |
| (c3) DIY TF-Luna node + LED (drop rod) | 4,013–7,151 [D/E] | ₹3.85–6.86 L | none measured; 2.5 m at 10% reflectivity [V] | 1–3 s [E] | RS-485 + 24 V | window dust | 9 cm spot misses an off-centre object → needs 2 per bay or camera fusion |
| (c4) DIY mmWave LD2410/LD2450 | ~₹300–1,500 sensor [S/E] | — | no evidence for a static car; "sucks for static" [F] | — | — | — | static car invisible → **reject** |
| (c5) DIY magnetometer (QMC5883L/RM3100) | low parts cost [E] | — | single-sensor 90.8% guaranteed [M]; SFpark 81–86% [S] | event-driven | floor-mounted: drive-over or coring | battery/radio if wireless | neighbour interference, SUV dead zone, rebar → **reject indoors** |
| (d1) Vendor ultrasonic PGS (sensor + LED + install + software) | 2,500–6,000 [V, all-in] | ₹2.40–5.76 L + AMC ₹3.74 L / 5 yr [D] | 95–98% to >99.9% claims [V] | 3–4 s (Gavazzi filter) [V] | vendor bus | AMC; ≈ 12 failures/yr at 70k h MTBF [D] | same as DIY ultrasonic, plus calibration/sync faults [V] |
| (d2) Vendor camera guidance (Hikvision-type) | 6,000–12,000 [V] | ₹5.76–11.52 L | ≥99.99% claim [V/S] | "immediately" [V] | vendor PoE | licences | in-bay ANPR must be disabled (privacy) |
| (d3) Vendor LoRaWAN geomagnetic | ≈ 11,100–25,200 (US$119–270 × 93.5) [L/D] + gateway | ₹10.7–24.2 L | ≥99% claims [V] vs independent 81–86% [S] | event-driven | battery | battery swaps; LoRa underground multi-hop [S] | as (c5) → **reject** |
| (e1) **Fusion, Tier 2: (b) ≈26 across-aisle cameras + (c1/c2) node on all 96 bays** | ≈ 3,800–8,400 | **≈ ₹3.7–8.1 L** [D] (≈ ₹3.4–7.4 L with two bays per node) | depends on ρ (§6) | ≈ 4–6 s with sensor-armed camera [E] | RS-485 rows + 26 PoE cameras | combined | correlated residue: edge-parked 2W; system faults |
| (e2) Fusion, Tier 1: (b) ≈26 cameras + nodes on ≤16 grade-C bays; existing CCTV as a free extra view where it sees | ≈ 1,600–3,300 | **≈ ₹1.5–3.1 L** [D] | single witness on ~80 bays (camera; plus viewpoint-diverse CCTV where present) | 6–15 s (camera bays); 1–3 s + camera (C bays) | 26 PoE cameras + short RS-485 runs | camera-dominated | lighting/model common-mode on camera-only bays |

**Arithmetic** [D]:
- **(e1):** cameras 26 × ₹4,287–8,270 = ₹1.11–2.15 L, plus nodes on 96 bays ₹2.55 L (VL53L5CX low) to ₹5.91 L (A02YYUW high). Total = **₹3.66–8.06 L**.
- **(e2):** cameras ₹1.11–2.15 L, plus 16 nodes × ₹2,660–6,158 = ₹0.43–0.99 L. Total = **₹1.54–3.14 L**.
- The edge box and the gate board are excluded (L3/L6).

### Gaps
- Real per-bay grades are unknown until the coverage survey.
- The ≤16 grade-C bays (ceiling 26) and ≈26 cameras come from a drawing-based analysis, not a site survey.
- Vendor all-in figures are one vendor's indicative ranges, not quotes (L5).

---

## 9. 8-bay adversarial trial design (resolves C9/C10/W5 on UC data)

### Takeaway
Before buying 96 nodes, instrument **8 bays** (3 grade A, 3 grade B, 2 grade C) with all three candidate ranging sensors plus one overhead camera for **4 weeks passive plus 2 scripted half-days**. Pick the bays from the floor-plan categories:
- one 4-bay group behind a stair core, seen only from the north aisle (grade A from the north camera);
- one column-flanked single bay;
- one lift-lobby bay at the 5.2 m standoff (grade B);
- two C3-pocket or C0 bays (grade C).

Pair the test with **one prototype across-aisle camera** (2.8–3.0 m high, 7–8 m standoff) covering the 4-bay group plus single, so the camera layout is validated at the same time. This measures, on UC's floor and cars:
- per-sensor false-free and false-occupied rates;
- the camera ↔ sensor error correlation ρ;
- departure latency.

Hardware cost is about ₹20–35k [D/E].

### Cited Findings
- **Sample sizes:** zero failures in n events bounds the rate at ≈ 3/n (95%); ≈ 3,000 free events are needed to show ≤1/1,000 [A]. — `audit_evidence.md` §A.3.2 (local file)
- **Known adversarial cases** from sources:
  - off-position cars in deep bays (wheel-stoppers) and obstacles [V] — [Gavazzi CP3](https://www.gavazziautomation.com/fileadmin/images/PIM/MANUALS/ENG/CP3_Trouble-shooting%20guide_ENG.pdf);
  - motorcycle detection at 1 m [V] — [TI SLAA911](https://ti.com/lit/pdf/slaa911);
  - dark surfaces [F/V] — [ST community](https://community.st.com/imaging-sensors-49/vl53l4cd-not-able-to-detect-dark-surface-155570);
  - high-chassis vehicles (magnetometer) [M] — [PMC6566233](https://pmc.ncbi.nlm.nih.gov/articles/PMC6566233/);
  - a person under the sensor (ultrasonic can't tell a person from a car) [F] — [Arduino forum](https://forum.arduino.cc/t/solved-vehicle-detection-in-parking-garage/1343521).

### Inferences
**Bill of materials** [D/E]:
- 8 test nodes, each with TF-Luna (₹2,118) + A02YYUW (₹1,698) + VL53L5CX (₹760) + ESP32 + RS-485 ≈ ₹5.5–6.4k per node → ≈ ₹44–51k with three sensors on every bay.
- Cheaper variant: three sensors on 4 bays and two on the other 4 ≈ ₹20–35k.
- Plus 2 PoE cameras (₹2.2–4.7k each) and one gateway.

**Logging** [E]:
- Every sensor at 10 Hz, with raw distance and signal strength.
- The existing CCTV detector output per bay.
- The overhead camera at 2 fps, used as ground truth. The roof view keeps plates out of frame, and frames are reviewed only around state changes.

**Scripted adversarial cases, each repeated ≥5 times on ≥3 bays** [E]:
1. Black car and white car.
2. SUV/MUV with roof rails or a carrier.
3. Hatchback parked 1 m short of the wall, and 40 cm off-centre laterally.
4. **A scooter or motorcycle parked in a car bay**, at the centre and at the front edge.
5. A person standing still under the sensor; a person walking through an empty bay.
6. Car doors or boot open; a cardboard box or cone in an empty bay.
7. Slow reverse-out with pauses (tests the debounce).
8. A large SUV in the adjacent bay (crosstalk and occlusion).
9. A dust film on the ToF window (talc smear).
10. Sensor bracket rotated 10° (knock simulation).
11. Bus disconnect; gateway reboot; edge-box restart. All must go grey, never free.
12. Evening peak with headlights (camera side).

**Metrics** [E]:
- False-free per free declaration, per witness and fused.
- False-occupied/grey share.
- p50/p95 latency from wheels-out (ground truth) to free (each witness and fused).
- ρ, estimated from the joint error table.
- Node uptime.

**Go/no-go** [E; L1 sets the final numbers]:
- Zero fused false-free in all scripted cases.
- Passive fused false-free consistent with the signed contract. With about 8 bays × 3–6 events/day × 20 days ≈ 480–960 free events [E], the trial can show ≤1/100–1/300, not 1/1,000. The disagreement log then continues as the automated auditor at full scale.
- Fused p95 latency ≤ 8 s.
- Grey share ≤ 3%.

**Choose the production sensor by the trial:**
- VL53L5CX if it ranges the UC floor and dark roofs reliably at the mounting height;
- else TF-Luna (two per bay, or with the camera);
- else A02YYUW.

### Gaps
- UC car-bay turnover (free events per bay per day) is unknown (an audit pending item).
- Permission for a temporary ceiling install and an overhead ground-truth camera is needed from Estate and Security.

---

## 10. Committed position (recommended car-bay sensing design for UC, generalisation, cost, confidence, what would overturn it)

### Takeaway
**Recommend: "camera + ranging sensor, both must agree" on all ~96 UC car bays.**

1. **Witness 1 (camera):** the floor-plan layout of **≈26 cheap PoE IP cameras** (CP Plus, VIGI or Hikvision value domes, ₹2.2–4.7k, RTSP/ONVIF). They are mounted 2.8–3.0 m high, look across the aisle at 7–8 m, one per 10.8 m span, ≈3.7 bays each. The existing along-aisle CCTV is used wherever it already sees a bay, as a free extra view. The detector + crop classifier includes the 2W class, so a scooter in a car bay is caught.
2. **Witness 2 (physics-diverse):** a **per-bay overhead ranging node** on an RS-485 + 24 V row bus, with a red/green/amber LED showing the fused state.
   - Options: soffit-mounted A02YYUW ultrasonic (no drop rod at UC's 3.35–3.5 m), or a VL53L5CX/TF-Luna ToF on a drop rod to about 2.5 m.
   - The 8-bay trial picks between them.
   - A vendor ultrasonic sensor is the alternative if quoted ≤₹3–3.5k/slot all-in with open data and low AMC.
3. **Grade-C bays** (expected ≤16: C3 pockets, B1-C0, B2-C0) get a ranging node plus a pocket or wall camera where a mount exists; otherwise a dual-physics node.
4. **"Free"** = both witnesses empty + both healthy. Any disagreement, no-return or staleness → occupied/grey.
5. **Latency:** the sensor's departure edge arms a short camera confirmation, giving about 4–6 s [E].
6. **Cost:** ≈ **₹3.7–8.1 lakh capex for Tier 2** (two witnesses on all 96 bays), or ≈ ₹3.4–7.4 L with two bays per node. Add about **₹1.0–2.6 L** of 5-year DIY node maintenance. The edge box and gate board are excluded.
   - **Fallback Tier 1** (single witness + grey on ~80 bays, nodes only on grade-C bays): ≈ **₹1.5–3.1 L**.

**Confidence:**
- **Medium** on the architecture: the physics diversity argument plus the audit's independence finding.
- **Low-to-medium** on the specific sensor and on accuracy: no measured DIY basement data exists, hence the 8-bay trial gates the purchase.
- **Medium** (±40%) on cost: listings plus estimates.

### Cited Findings
- Witness independence problem — audit C3/W14 [A] (`audit_evidence.md`).
- Vendor all-in per-slot pricing [V] — [Houston blog](https://boombarrierprice.blogspot.com/2026/01/car-parking-guidance-system-camera.html).
- Placement and failure modes of overhead ultrasonic [V] — [Gavazzi CP3](https://www.gavazziautomation.com/fileadmin/images/PIM/MANUALS/ENG/CP3_Trouble-shooting%20guide_ENG.pdf).
- ToF range limits [V] — [VL53L1X DS12385](https://www.makerguides.com/wp-content/uploads/2024/10/VL53L1X-Datasheet.pdf); [TF-Luna A05](https://files.waveshare.com/upload/c/c3/SJ-GU-TF-Luna_A05_Datasheet.pdf).
- Magnetometer limits [M] — [PMC6566233](https://pmc.ncbi.nlm.nih.gov/articles/PMC6566233/); [PMC7796006](https://pmc.ncbi.nlm.nih.gov/articles/PMC7796006).
- mmWave static weakness [F] — [HA LD2450](https://community.home-assistant.io/t/having-issues-with-hlk-ld2450-only-see-moving-targets-no-presence/1004773).
- Camera RTSP/PoE prices [L] — §4 links.
- Thermal cooling [M] — [SciTePress 2019](https://scitepress.org/Papers/2019/77268/).

### Inferences
**Why this design and not the alternatives:**
- **"YOLO via cameras or sensors or both?"** Both, for car bays.
  - Cameras alone cannot give a physically independent second witness and are slow to confirm departure.
  - Sensors alone miss off-centre objects and 2W-in-car-bay, and provide no evidence trail.
  - Combined, each covers the other's dominant false-free mode: the camera covers geometry misses, the sensor covers occlusion and lighting misses. Error correlation is low because the physics differ (§6).
- **Cheaper than the vendor in the long run?** Only modestly, and only through AMC.
  - At capex, DIY sensors are near parity with the vendor's claimed all-in price: ₹2.6–6.9 L vs ₹2.4–5.8 L for 96 bays.
  - Five-year comparison of like-for-like two-witness designs (both include the same 26 DIY cameras at ₹1.1–2.2 L) [D]:

    | Design | Capex | 5-year maintenance | 5-year total (+ GST on both) |
    |---|---|---|---|
    | DIY Tier 2 | ₹3.7–8.1 L | ₹1.0–2.6 L | **≈ ₹4.7–10.7 L** |
    | Vendor ultrasonic + DIY cameras | ₹3.5–7.9 L | ₹3.7 L AMC | **≈ ₹7.2–11.6 L** |

  - A vendor *single-witness* ultrasonic system alone is ≈ ₹6.1–9.5 L over 5 years.
  - DIY's other gains: data ownership, open-source fusion, no lock-in, and reuse across sites.
  - The pitch to the lead must **not** claim "3–10× cheaper" for the sensor layer.
- **Cheapest compliant variant** if budget binds: Tier 1, ≈ ₹1.5–3.1 L. That is 26 cameras + nodes on ≤16 grade-C bays, with the existing CCTV as a ₹0 viewpoint-diverse view where it sees. It accepts a single witness (plus grey) on about 80 bays, so the lead must sign a single-witness contract.

**How it generalises:**
- **Indoor basements at other sites:** identical (the BK building, if it has a basement).
- **Open ground (GICT, SAS) has no ceiling,** so overhead nodes do not transfer, and in-ground magnetometers or LoRa are poorly evidenced (81–90.8% single-sensor; dust and battery failures in India). Use instead:
  - high-mounted cameras with **two viewpoints** per bay group (viewpoint diversity);
  - optionally, a **post- or bollard-mounted horizontal ToF** at each marked bay head as a physics-diverse witness [E, untested];
  - painted bays first (first-round finding).
- **The fusion service, state machine, LED semantics and RS-485 node firmware are site-independent.** Only the witness mix changes per site.

**What would overturn this:**
1. **The 8-bay trial** shows the ranging sensor's false-free rate is not materially below the camera's, or that ρ (camera ↔ sensor) ≥ 0.3. The second witness would then not buy enough: switch to (a) + (b) plus a longer window.
2. **Written vendor quotes** come in at ≤₹3,000/slot all-in with LEDs, open Modbus/API data, and AMC ≤ ₹30/bay/month. Then buy vendor sensors as witness 2.
3. **The coverage survey** (with the prototype across-aisle camera) shows ≥95% of bays are grade A, *and* the lead signs a single-witness contract with a grey budget. Then drop to Tier 1, with nodes only on grade-C bays: ≈ ₹1.5–3.1 L instead of ₹3.7–8.1 L.
4. **Estate or fire safety** refuses ceiling cabling, or the ceiling survey shows ducts or trays over most bay centres. Then use (b) dedicated cameras plus the existing CCTV.
5. **The UC floor or dark roofs** return no ToF signal at the achievable mounting height. Then switch the node to A02YYUW ultrasonic (acoustic, unaffected by colour).
6. **Car-bay turnover is so low** that the latency benefit of sensors is irrelevant to the lead. Then (a) + (b) is enough on cost.

### Gaps
- Every accuracy number for DIY sensors in a basement is still unmeasured. This position is a design hypothesis gated by §9.
- The vendor figure is one blog's indicative range (L5 must obtain ≥2 written quotes for about 96 bays, including the data-access clause).
- The ESP32, RS-485, enclosure and LED part prices, and the per-node install labour, are estimates.
- Reddit was not retrievable (tool-blocked).
- Three planned searches (TI parking radar, VL53L5CX parking prior art, module prices) were not run because the shared web-search budget was exhausted. A follow-up session can close them.
