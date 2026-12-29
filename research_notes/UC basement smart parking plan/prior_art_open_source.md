# Prior art: open-source and community work on camera/sensor parking occupancy, CCTV vehicle counting, and live availability displays

Research date: 2026-11-27. GitHub star counts, licences and last-push dates were pulled live from the GitHub API (`gh api repos/...`) on 2026-11-27 unless stated otherwise. "Last push" is the last commit to any branch, so it shows whether a repo is alive. It says nothing about quality.

Scope note: partway through the research, the project lead decided that **no number plates will be read**. ANPR-from-CCTV prior art is therefore descoped. The few ANPR items already collected are reduced to a one-paragraph reference in Q6. The UNSW campus trial (Q3) is kept because its entry/exit **counting** lessons carry over directly. A new Q7 covers open-source **line-crossing counters by class and direction**, as requested.

---

## Q1. Best GitHub projects (2020–2026) for parking-space occupancy from video: approach, licence, activity, accuracy, hardware

### Takeaway
Nothing open-source and permissively licensed delivers a production-grade, deployment-proven "bay occupancy from CCTV" system. The building blocks are mature and permissively licensed: Supervision PolygonZone (MIT), Frigate zones (MIT), YOLOX (Apache-2.0), and go2rtc/MediaMTX (MIT). The two most complete turnkey options both carry licence traps. Ultralytics ParkingManagement is AGPL-3.0 and has no temporal smoothing. Lot Vulture is source-available under a PolyForm-Shield-derived non-compete licence, and its GPU engine is commercial. Academic repos (PKLot/CNRPark/ACPDS classifiers) report 95–99% accuracy on benchmarks, but most are unmaintained or unlicensed.

### Cited Findings

**General-purpose frameworks (active, large communities)**
- **Ultralytics `ParkingManagement`** (`ultralytics/ultralytics`): 63,811 stars, **AGPL-3.0**, pushed 2026-11-27. — [GitHub](https://github.com/ultralytics/ultralytics)
  - How it decides occupancy: for each detected box it computes the box centre `(xc, yc)` and calls `cv2.pointPolygonTest(region_polygon, (xc, yc), False)`. A slot counts as filled if any vehicle centre is inside its polygon. It outputs `filled_slots` / `available_slots` (`pr_info = {"Occupancy", "Available"}`). — [parking_management.py source](https://github.com/ultralytics/ultralytics/blob/main/ultralytics/solutions/parking_management.py)
  - Slot polygons are drawn in a tkinter GUI (`ParkingPtsSelection`) and saved as `bounding_boxes.json`. The docs describe **no debounce, hysteresis or frame-count smoothing** and no limitations section. — [Ultralytics parking guide](https://docs.ultralytics.com/guides/parking-management)
  - The only accuracy guidance is a YOLOv8-era blog post. It says camera calibration and environmental factors affect accuracy, and no benchmark figures are published. — [Ultralytics blog](https://www.ultralytics.com/blog/ultralytics-yolov8-for-smarter-parking-management-systems)
- **Roboflow Supervision** (`roboflow/supervision`): 51,742 stars, **MIT**, pushed 2026-11-27. — [GitHub](https://github.com/roboflow/supervision)
  - `PolygonZone` (file `src/supervision/detection/tools/polygon_zone.py`) uses `triggering_anchors` with default `Position.BOTTOM_CENTER`. With several anchors, a detection counts only when *every* anchor is inside. It exposes `current_count` and `current_count_per_class`. — [Supervision source](https://github.com/roboflow/supervision)
  - Roboflow publishes an end-to-end tutorial that trains a detector on empty and occupied spaces and counts availability per frame. — [Roboflow blog: Build a Parking Lot Monitoring System](https://blog.roboflow.com/build-a-parking-lot-monitoring-system/)
- **Frigate NVR** (`blakeblackshear/frigate`): 37,974 stars, **MIT**, pushed 2026-11-27. — [GitHub](https://github.com/blakeblackshear/frigate)
  - Frigate has no built-in "parking spot" feature. The community pattern is one Frigate zone per spot, which gives Home Assistant an occupancy entity and a count entity per zone via MQTT. — [HA community idea thread](https://community.home-assistant.io/t/idea-camera-based-parking-space-occupied-unoccupied-detection/640627); [Frigate HA integration docs](https://docs.frigate.video/integrations/home-assistant)
  - Stationary-object logic: an object becomes "stationary" after it stays in a similar position for `detect -> stationary -> threshold` frames (docs say 10× fps ≈ 10 s; the example and UI show 50). It is then re-checked every `interval` frames (default 50). Motion inside the box restarts detection. Headlights on a parked car do not make it "active". Full occlusion by a passing car is still a common source of wrong IDs. — [Frigate stationary objects docs](https://docs.frigate.video/configuration/stationary_objects)
  - Frigate's "parked cars" guide recommends a *required zone* (e.g., a driveway entrance) so that events are saved only when a car actually entered. — [Frigate guide: Handling parked cars](https://docs.frigate.video/guides/parked_cars)

**Turnkey parking-specific apps**
- **Lot Vulture** (`lotvulture/lotvulture`): 190 stars, last push 2026-09-04.
  - Licence: **"Lot Vulture Source License 1.0.0 (adapted from PolyForm Shield 1.0.0)"**. That makes it source-available with a non-compete clause, not OSI open source. The Community Edition runs CPU inference only; CUDA/DirectML acceleration and a "higher-accuracy AI engine" are in the paid Commercial Edition.
  - Features: a Vue-Konva polygon editor per space, a C++ ONNX Runtime engine (`vulturevision`), **dual-threshold hysteresis** "to prevent headlight/shadow flickering", MQTT/webhook/email alerts, a second-by-second history timeline with snapshots of each state change, and a human-in-the-loop "Improve AI" correction button. It ships as Docker or a Windows .exe.
  - Sources: [GitHub README + LICENSE](https://github.com/lotvulture/lotvulture); [HA community launch thread, 2026-09-05](https://community.home-assistant.io/t/real-time-parking-driveway-occupancy-from-rtsp-cameras-lot-vulture/1024082)
  - No accuracy figures are published. Replies in the HA thread contain no night, occlusion or false-positive results. One reply gave design advice: publish retained per-space topics, publish an **availability topic with MQTT Last Will "so a crashed tool doesn't appear as an empty lot"**, expose debounce and hysteresis timings as settings, and use a go2rtc or Frigate restream "to avoid opening single-connection cameras twice". — [HA community thread](https://community.home-assistant.io/t/real-time-parking-driveway-occupancy-from-rtsp-cameras-lot-vulture/1024082)
- **NVIDIA DeepStream 360° Smart Parking** (`NVIDIA-AI-IOT/deepstream_360_d_smart_parking_application`): 350 stars, MIT, last push 2024-06-27.
  - Status: a **DeepStream 5.0-era sample** whose perception container was last updated on NGC on 2020-09-18. A mirror of the README says the sample "is no longer maintained". — [GitHub](https://github.com/NVIDIA-AI-IOT/deepstream_360_d_smart_parking_application); [NGC container](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/deepstream_360d)
  - A 2019 forum thread reported the sample did not run on DeepStream 4.0/4.0.1, only on 3.0 with a dGPU. — [NVIDIA forum](https://forums.developer.nvidia.com/t/smart-parking-detection/82100)
  - Treat it as **abandoned**: useful only as an architecture reference (perception → Kafka → analytics → UI).

**Academic / dataset-driven repos (PKLot, CNRPark-EXT, ACPDS)**
- **martin-marek/parking-space-occupancy** (ACPDS dataset): 51 stars, **MIT**, last push 2022-10-04.
  - The model takes the whole image plus a list of parking-space quadrilaterals and classifies each space (RoI pooling, "RCNN_128_square").
  - Claims "**98% accuracy on unseen parking lots**".
  - The dataset is 293 images taken with a GoPro Hero 6 at about 10 m height. Weights, training logs and Colab notebooks are provided.
  - Sources: [GitHub README](https://github.com/martin-marek/parking-space-occupancy); [arXiv 2107.12207](https://arxiv.org/abs/2107.12207)
- **Eighonet/parking-research**: 18 stars, **MIT**, last push 2026-06-18. Code for a paper revising deep-learning occupancy methods, with patch-based and intersection-based classification and processed CNRPark, PKLot and other datasets. — [GitHub](https://github.com/Eighonet/parking-research)
- **fabiocarrara/deep-parking**: 109 stars, **no licence file**, last push 2023-08-30. A Caffe reproduction of the mAlexNet "Deep Learning for Decentralized Parking Lot Occupancy Detection" paper (CNRPark-EXT). — [GitHub](https://github.com/fabiocarrara/deep-parking)
  - The SJSU campus paper cites mAlexNet's best-case accuracy as **98.125%**, and notes it "takes 15 seconds to classify 50 slots" on the original embedded hardware. — [SJSU, IEEE ICCC 2018](https://par.nsf.gov/servlets/purl/10092486)
- **wuyenlin/parking_lot_occupancy_detection**: 20 stars, **AGPL-3.0**, last push 2024-07-25. A PyTorch mAlexNet reproduction (CNRPark train/test, cross-dataset to PKLot). — [GitHub](https://github.com/wuyenlin/parking_lot_occupancy_detection)
- **visualbuffer/parkingslot**: 115 stars, no licence, last push 2020-08-11 (**abandoned**). Its README notes that MaskRCNN finds corner slots better, while "YOLO misses a few slots even after it has been specialized to detect only car classes". — [GitHub](https://github.com/visualbuffer/parkingslot)
- **olgarose/ParkingLot** (OpenCV classical): 224 stars, no licence, last push 2021-02-15 (**abandoned**). — [GitHub](https://github.com/olgarose/ParkingLot)
- **computervisioneng/parking-space-counter** (tutorial): 41 stars, MIT, last push 2023-12-18. — [GitHub](https://github.com/computervisioneng/parking-space-counter)
- **nicolezattarin/OpenCV-parking-lot-detection**: 6 stars, MIT, last push 2022-06-07. — [GitHub](https://github.com/nicolezattarin/OpenCV-parking-lot-detection)
- A systematic review covers 66 works on PKLot, CNRPark-EXT and PLds. Most frame occupancy as per-slot patch classification. — [arXiv 2203.06463 (ar5iv)](https://ar5iv.arxiv.org/html/2203.06463)

**Building blocks the colleague's plan already relies on**
- **YOLOX** (`Megvii-BaseDetection/YOLOX`): 10,724 stars, **Apache-2.0**, last push **2025-06-08**, so activity is slowing. — [GitHub](https://github.com/Megvii-BaseDetection/YOLOX)
- **go2rtc** (`AlexxIT/go2rtc`): 14,749 stars, MIT, pushed 2026-11-27. **MediaMTX** (`bluenviron/mediamtx`): 20,785 stars, MIT, pushed 2026-11-27. Both are RTSP restreamers that can fan one DVR connection out to many consumers. — [go2rtc](https://github.com/AlexxIT/go2rtc); [MediaMTX](https://github.com/bluenviron/mediamtx)

### Inferences
- The Ultralytics logic (box centre inside polygon, no time filter) cannot meet the "free only after definitely left" rule as-is. A single missed detection flips a slot to free. Any reuse needs an asymmetric state machine wrapped around it: fast to mark occupied, and slow, multi-frame confirmed before marking free. Lot Vulture's dual-threshold hysteresis is the closest published pattern, and it can be reimplemented without copying its code.
- For a university deployment that may want to keep modifications private or ship a hosted web app, the AGPL items need a deliberate decision: Ultralytics, wuyenlin, and BoxMOT (Q7). AGPL's network clause applies to modified software offered over a network. The MIT/Apache path is YOLOX + Supervision + MIT/Apache trackers + Frigate/go2rtc, and it covers the colleague's design with no copyleft exposure.
- Lot Vulture is the closest "already built" analogue of the colleague's plan: polygons, edge CPU inference, MQTT, history. It is worth trialling on a recorded UC clip as a **benchmark and UX reference**. Its non-compete licence, and GPU acceleration being commercial, make it a poor foundation to build on.
- Bottom-centre anchoring (the Supervision default, and also NVIDIA's, see Q7) is better than box-centre for angled basement views, where a car's box centre can fall inside a neighbouring bay polygon.

### Gaps
- None of the general frameworks (Ultralytics, Supervision, Frigate) publishes per-bay occupancy precision/recall on real CCTV. Accuracy figures come only from academic datasets (PKLot/CNRPark/ACPDS), which are mostly daytime, overhead or outdoor scenes, not low-ceiling basements.
- I could not confirm the NVIDIA 360° parking repo's "archived" badge directly on github.com. The API shows `archived=false`; the "no longer maintained" notice was seen on a mirror.
- Lot Vulture's actual detection accuracy and its CPU throughput per stream are unpublished.

---

## Q2. Community and forum experience: building occupancy from existing CCTV/DVRs; Hikvision/Dahua/CP Plus RTSP gotchas; night/IR; flicker

### Takeaway
The recurring field lessons:
- DVR sub-streams are low-resolution: analog Turbo HD DVRs encode sub-streams at CIF/WD1, roughly 352×288 to 960×576.
- H.265 main streams cause decode and compatibility trouble.
- Connection limits are undocumented or vary by model, so restream through go2rtc/MediaMTX instead of opening many RTSP sessions.
- NVR-style tools (Frigate) model *events*, not *presence*, so parked-car presence flickers and has to be rebuilt as a state machine.

Reddit threads were not reachable through the search tool used. The evidence below comes from IPCamTalk, Home Assistant Community, Frigate GitHub, NVIDIA forums and vendor datasheets.

### Cited Findings

**DVR/NVR stream facts**
- Hikvision RTSP paths are `/Streaming/Channels/101` (main), `102` (sub) and `103` (third stream on higher-end models). Frigate describes the sub-stream as "typically supporting low resolutions only". Newer Hikvision devices may need RTSP/web authentication switched to digest or basic with MD5. — [Frigate camera-specific docs](https://docs.frigate.video/configuration/camera_specific); [RTI Hikvision configuration guide](https://www.rticontrol.com/pub/media/wysiwyg/dealer/technote/RTI_How_to_Configure_Hikvision.pdf)
- Dahua/Amcrest RTSP path is `/cam/realmonitor?channel=1&subtype=0` (main) or `subtype=1` (sub); subtypes 2 and 3 exist on higher-end models. — [Frigate camera-specific docs](https://docs.frigate.video/configuration/camera_specific)
- **CP Plus** (common in India) devices are listed with the same Dahua-style `/cam/realmonitor?channel=…&subtype=…` path. Sources disagree on the port (554 vs 5543 vs 80), so verify on the device. These are third-party community listings, not CP Plus documentation. — [iSpyConnect CP Plus page](https://www.ispyconnect.com/camera/cp-plus); [iSpyConnect CP Plus URL guide](https://www.ispyconnect.com/man.aspx?n=Cp+Plus)
- **Hikvision Turbo HD (analog/HD-TVI) DVR sub-stream resolution**:
  - DS-72xxHQHI-Kx series: sub-stream **WD1/4CIF/CIF**. — [Hikvision datasheet DS-72xxHQHI-Kx](https://us-legacy.hikvision.com/sites/default/files/data_sheet/thd_ds-72xxhqhi-kx_series_091020na.pdf)
  - DS-7300HQHI-SH: WD1 and 4CIF are *non-real-time*; only CIF/QCIF run in real time. — [DS-7300HQHI-SH datasheet](https://www.ipphone-warehouse.com/content/pdf/hikvision/hikvision-ds-7300hqhi-sh-series-data-sheet.pdf)
- **Remote connection limits vary by DVR model**:
  - DS-72xxHTI-Kx: 32 / 64. — [Hikvision datasheet](https://us-legacy.hikvision.com/sites/default/files/data_sheet/thd_dvr_ds-72xxhti-kx_012920na.pdf)
  - DS-7200HQHI-K2: 64 / 128. — [datasheet](https://cdn.shopify.com/s/files/1/0269/1088/3897/files/DS7208HQHIK2.pdf)
  - DS-7204HQHI-K1: 128. — [datasheet](https://www.montersi.pl/instrukcje/ds-7204hqhi-k1-karta.pdf)
- An IPCamTalk user with a Hikvision NVR (DS-7616NI-Q2) found **no documented maximum-connection figure** and no setting for it. Several HA tablets and the iVMS-4500 app were pulling sub-streams at the same time. — [IPCamTalk post](https://ipcamtalk.com/goto/post?id=620174)
- IPCamTalk warning on newer low-end Hikvision DVR platforms (DS-7204HGHI-K1/-7208HGHI-K1, HiLook 104G/108G-K1): the Hik-Connect app uses the sub-stream, so pulling the main stream via iVMS-4200/RTSP can make Hik-Connect display fail. This is described as a hardware limitation of the platform. (From the search snippet; the page returned HTTP 403 to the fetcher.) — [IPCamTalk thread](https://www.ipcamtalk.com/threads/hikvision-ds-7204hghi-k1-7208hghi-k1-hilook-104g-k1-108g-k1.58690)
- Sub-stream frame rate cannot exceed the main stream's. One user reports a 4 MP camera capped its sub-stream at 15 fps, while a 3 MP camera reached 30 fps. — [IPCamTalk post](https://ipcamtalk.com/threads/30fps-sub-stream-on-ds-2cd2042wd-i-and-others.11574/post-111157)

**H.265 and decoding**
- Frigate users report green screens or failures when both main and sub streams are H.265. The fixes reported are switching the camera/channel encoder to H.264, or transcoding in go2rtc (which costs CPU). — [HA community: Reolink cam has no H.264 for Frigate](https://community.home-assistant.io/t/reolink-cam-does-not-have-h264-for-frigate/700275); [Frigate discussion #15198](https://github.com/blakeblackshear/frigate/discussions/15198)
- On IPCamTalk, an older analog **Dahua XVR** owner was told the XVR "doesn't support h.265". Setting the channel encode to H.264 fixed the stream. (Search-snippet attribution; the thread was not opened.) — [IPCamTalk: Dahua RTSP stream troubles](https://www.ipcamtalk.com/goto/post?id=290655)
- Frigate's latency and stability tips: set CBR and an I-frame interval equal to fps (Reolink), and remove `nobuffer` for Blue Iris RTSP sources. — [Frigate camera-specific docs](https://docs.frigate.video/configuration/camera_specific)

**Presence vs events; flicker; night lighting**
- Home Assistant user (May 2026), Frigate at `detect fps: 3`, one car zone: "the car shows for about 2 seconds, then disappears for 2 to 3 minutes". The reply: Frigate "is built around events and objects, not presence", and presence has to be templated around it. — [HA community: Frigate car presence keeps flickering](https://community.home-assistant.io/t/frigate-car-presence-keeps-flickering/1010518)
- One HA config author moved away from Frigate occupancy sensors. Their reason: an occupancy sensor is a level, and "Frigate's tracker loses and reacquires objects constantly". — [GitHub PR, home-assistant-config #748](https://github.com/kylegordon/home-assistant-config/pull/748)
- A brief light flash at night can make Frigate treat a parked car as a *new* object, causing repeat nightly alerts. The fix was tuning the motion "lightning threshold". — [Frigate discussion #17991](https://github.com/blakeblackshear/frigate/discussions/17991)
- A parked bike was "lost" and re-tracked as a new event. The author suppressed notifications for re-found parked vehicles. — [GitHub PR, nixos #298](https://github.com/s1n7ax/nixos/pull/298)
- Users fixed street-parked cars being picked up by adding motion masks. — [HA community: Frigate zone/trigger help](https://community.home-assistant.io/t/frigate-help-for-zone-and-triggers/480658)

### Inferences
- If UC B-1/B-2 is on an **analog/HD-TVI DVR** (likely for Hikvision Turbo HD or CP Plus/Dahua XVR-class gear), the sub-stream will probably be CIF/WD1. That is too coarse for distant bays and for two-wheelers. The main stream (often H.265 at 2–5 MP) will be needed, so budget CPU/iGPU for H.265 decode, or ask IT to set the channels to H.264.
- Open **one** RTSP session per channel into go2rtc/MediaMTX on the edge PC, and fan out from there. This also avoids disturbing the security team's Hik-Connect / CP Plus app viewing, which the K1-platform warning shows can break.
- Treat the detector as noisy evidence feeding a per-bay state machine. Never map "detected this frame" directly to "occupied". The Frigate flicker reports at 3 fps are directly relevant to a 1–2 fps design.
- Night/IR in a basement is less of an issue than outdoors, since lighting is roughly constant. Headlight flashes and IR switching on cameras near the ramps are the documented triggers of false "new object" events.

### Gaps
- **No Reddit threads were retrieved.** The search tool returned no reddit.com results for r/computervision, r/homeassistant, r/frigate_nvr, r/selfhosted, r/india or r/ahmedabad, even with `site:` queries. No Hacker News "Show HN" on parking occupancy was found either. Practitioner opinion from those communities is therefore missing.
- No measured end-to-end latency figure for DVR RTSP streams (Hikvision, Dahua or CP Plus) was found. It needs measuring on site, e.g., by filming a stopwatch through the DVR.
- No CP Plus-specific documentation on concurrent RTSP sessions or sub-stream resolution was found. The Dahua-OEM lineage is suggested by the shared URL scheme but not confirmed by an official source.

---

## Q3. Student/university campus parking projects with real deployments: scale, accuracy, ground truth, longevity, why they failed or succeeded

### Takeaway
The best-documented campus deployment (UNSW, 895 spaces, 23 weeks) shows what breaks in practice:
- camera **placement and angle** dominated accuracy: the exit read rate was 42% vs 85% at entry;
- repositioning was blocked by the cost of new **power and Ethernet**;
- cameras **blacked out** and needed reboots;
- **duplicate events inflated counts**.

Indian campus work (IIT Hyderabad) is a 24-hour pilot, not a long-running service. Most other campus papers are prototypes, with accuracy measured on PKLot/CNRPark-style datasets rather than months of live operation.

### Cited Findings
- **UNSW Sydney field trial (IEEE WoWMoM 2019)**: [paper PDF](https://www2.ee.unsw.edu.au/~hhabibi/pubs/conf/19wowmom.pdf)
  - Setup: a 5-storey campus car park with **895 spaces**, one entry and one exit, and a pair of commercial ANPR cameras (Nedap ANPR Access HD) on a private VLAN. Data ran for **23 weeks** (Jul–Dec 2018).
  - Procurement rationale: they chose a **"sale" model** (own the data, no ongoing vendor service fees).
  - Infrastructure: Estate Management had to supply **new power points and Ethernet** for the cameras.
  - Ground truth: a GoPro video log over **5 weekdays × 5 h (11am–4pm), ~1,400 vehicles**, plus 700 manually inspected images per camera.
  - Measured vs manufacturer claims (manufacturer: 98% capture, 95% read): entry camera captured **94%** and read **85%**; exit camera captured **88%** and read **42%**. The exit camera's poor results were due to "non-ideal placement" and a slight angle, and "re-positioning the exit camera was a nontrivial task due to difficulty (and cost) of provisioning Ethernet port and power outlet for the new position".
  - Error types at entry were dominated by **multiple recognitions of the same vehicle (59.3%)**, which "results in over-counting". At the exit, **moving grass** was detected as objects (34.9% incorrect-locating errors).
  - The entry camera **turned black and stopped collecting** several times and needed reboots (mid-Aug to mid-Dec). The redundant-record rate **rose steeply a few days before each blackout**, which made it a usable early-warning health signal.
  - Privacy: JPEG recording was deliberately disabled except for tuning and ground-truth collection, and the trial had human research ethics approval. Usage was about 950–1,000 cars per weekday, with peak arrivals around 200 cars/hour at 9–10am.
- **San José State University (IEEE ICCC 2018)**: [paper PDF](https://par.nsf.gov/servlets/purl/10092486)
  - Architecture: Raspberry Pi cameras plus an NVIDIA Jetson TX2, connected over a Wi-Fi mesh, with AWS IoT/DynamoDB/Flask behind a Google-Maps web UI. Funding: Cisco/NSF.
  - Slot classifier: a custom 1-conv-layer CNN reports **99.51% accuracy** at **7.11 ms/slot**. The validation set was heavily imbalanced, though: **12,400 empty vs 949 occupied** patches, drawn from CNRPark + PKLot + their own lot.
  - Detector: Tiny-YOLO reached only **mAP 0.27** on the NVIDIA AI City dataset.
  - Latency: about **10 s transmission delay** from Pi to TX2 ("efforts are being put into reducing this delay").
  - Garages: the authors state that **indoor garages with low ceilings make overhead camera networks impractical**, and proposed a rotating LIDAR on a Pi covering **7–8 slots per sensor**.
  - Plates (now descoped): OpenALPR top-1 reached 49.15% on an easy set and 23.26% on a hard set.
- **IIT Hyderabad pilot (2022)**: [IITH newsletter Apr–Jun 2022](https://pr.iith.ac.in/newsletter/download/11/KID%2020220206.pdf); [IITH publication page](https://publications.iith.ac.in/publication/open-air-off-street-vehicle-parking-management-system-using-deep)
  - Setup: an open-air lot with **91 bays**, one camera about **25 m up** on a seven-storey building, a CNN occupancy model, and **24 hours** of recorded video.
  - Results: the hourly occupancy curve matched the expected peaks. The team argued that one high camera beats per-bay sensors for open lots. This is the closest Indian analogue to the GICT open-ground lots.
- **Scientific Reports 2026, "Smart mobility infrastructure: improving campus parking efficiency in real time"**: a camera + Raspberry Pi campus system. The search snippet shows a comparison table with **mAP 85.0% vs 94.2%** and a cost note of "1 camera per 15–20 slots". The full text redirected to a login and was not read, so the deployment duration and ground-truth method are unverified. — [Nature](https://www.nature.com/articles/s41598-026-46053-4); [PMC copy](https://pmc.ncbi.nlm.nih.gov/articles/PMC13179326/)
- **Preference-based campus smart parking**: compared sensor and camera variants and reported about **100% (sensor) vs about 98% (camera)** accuracy in the authors' setting. (Abstract-level only.) — [ResearchGate](https://www.researchgate.net/publication/328192826_A_Preference-Based_Smart_Parking_System_in_a_University_Campus)
- **CSUSB demo**: reused **existing university-police surveillance cameras** to estimate occupancy in a parking structure and published availability on a public website. (Abstract-level only.) — [ResearchGate demo abstract](https://www.researchgate.net/publication/341558470_Demo_Abstract_Building_a_Smart_Parking_System_on_College_Campus)
- **UNSW smart-campus thesis**: found cameras costly, hard to install, and less accurate than a beam counter for occupancy, in a lecture-theatre context. — [arXiv 2111.04085](https://arxiv.org/pdf/2111.04085)
- **Rutgers "UniView"**: a 2020s student proposal for edge-camera campus occupancy that sends metadata instead of video. It is only a proposal; no results were found. — [Rutgers EngExpo](https://engexpo.rutgers.edu/node/277)

### Inferences
- The UNSW lesson applies directly to UC: **camera placement is the dominant accuracy factor, and power plus network at the ideal spot is the dominant cost**. Reusing existing DVR cameras saves that cost but inherits their placement, which was chosen for security, not for bay geometry. The colleague's "coverage survey" step (grading each bay seen / partly seen / not seen) is exactly the right first step.
- UNSW's ground-truth method is a cheap, defensible template: several days of video at peak hours, ~1,400 vehicles, plus manual image audit. It supports the colleague's 15-minute manual-marking plan and adds a video-review alternative.
- "Blackouts preceded by rising duplicate-event rates" argues for building a camera-health monitor (frame freshness, decode errors, event-rate anomalies) from day one, with bays falling back to "not monitored / occupied" when a feed is stale.
- SJSU's 99.51% on a validation set that is 93% "empty" patches shows how benchmark-style accuracy can mislead. UC evaluation should report per-class precision and recall, especially **false-free rate**, the metric the "precision" requirement cares about.

### Gaps
- I found **no campus camera-occupancy deployment documented as running for more than about 6 months**, and none with a post-mortem explaining why it was switched off. Longevity evidence is missing.
- No Indian university reported a long-running live parking system with a public display. The IITH work is a 24-hour study.
- The Scientific Reports 2026 paper's full methods could not be read (paywall/login redirect).

---

## Q4. Indian two-wheeler parking: datasets or projects for detecting and counting densely parked motorcycles/scooters

### Takeaway
I found **no public dataset or project specifically for densely parked two-wheelers in Indian lots**. Available resources are Indian *traffic* detection sets with a motorcycle or two-wheeler class (IDD-derived, DriveIndia, UVH) and small Roboflow parking sets. The literature consistently flags two-wheelers as small, heavily overlapping objects. This supports the colleague's "bikes hide bikes, count-only per row" stance, and suggests UC will need its own annotated data.

### Cited Findings
- **two-wheeler-yolo (Hugging Face)**: about 10,341 images with a single `two_wheeler` class, merged from IDD Detection (about 6,680) and the COCO 2017 motorcycle subset (about 3,661). It is a detection set, not a parking set, and the card notes inconsistent size info. — [HF dataset](https://huggingface.co/datasets/sparshagra51/two-wheeler-yolo)
- **DriveIndia**: 66,986 high-resolution images in YOLO format, 24 traffic classes, Indian roads (traffic, not parking). — [arXiv 2507.19912](https://arxiv.org/html/2507.19912v1)
- **Urban Vision Hackathon dataset**: image annotations and models for Indian traffic (not examined in detail). — [arXiv 2511.02563](https://arxiv.org/pdf/2511.02563)
- **Roadside Parking (Roboflow Universe)**: classes are car, motorcycle and empty space. Collection location and scene density are not stated. — [Roboflow Universe](https://universe.roboflow.com/sibiproject/roadside-parking-o82b1)
- **HETRA**: YOLOv8 + DeepSORT for **class-wise directional counting of 14 categories in Indian traffic**, reporting about **90%** accuracy overall. A per-class two-wheeler figure is not visible in the abstract. — [IJACSA 2026 PDF](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf)
- A 2025 YOLOv8 study on Indian traffic notes that "vehicles overlap extensively, and the small objects such as two-wheelers are more prevalent". — [EAI/IICTDS 2025](https://eudl.eu/pdf/10.4108/eai.19-12-2025.2366263)
- A Kathmandu study uses YOLOv8x + ByteTrack on heterogeneous, non-lane-disciplined traffic, a setting similar to Indian roads. — [NepJOL](https://www.nepjol.info/index.php/injet/article/download/95661/72389/275722)
- Indian campus/college parking projects found so far target cars:
  - KLE Tech Hubballi: YOLOv8 free-space identification with slot numbering and night grayscale. — [SciTePress 2025](https://www.scitepress.org/publishedPapers/2025/136041/pdf/index.html)
  - Canara Engineering College: a YOLO slot-status student project. — [KSCST synopsis](https://kscst.org.in/spp/49_series/49s_spp/Exhibition_Synopsis/223_49S_BE_2386.pdf)
- Datasets on Indian two-wheeler *rider behaviour* (MOTOR, myEye2Wheeler) exist but are not relevant to parked-vehicle detection. — [MOTOR arXiv 2605.22550](https://arxiv.org/pdf/2605.22550); [myEye2Wheeler arXiv 2502.12723](https://arxiv.org/pdf/2502.12723)

### Inferences
- For W1–W6 rows, the realistic reuse path is: fine-tune a detector on IDD/DriveIndia two-wheeler classes, then **fine-tune again on a few hundred annotated UC basement frames**, and report **row-level counts with an error band**, not per-bike slots.
- Counting two-wheelers by **ramp line-crossing** (Q7) is more tractable than counting parked bikes in dense rows. Bikes moving singly through a ramp occlude each other less than parked rows do, though the Indian traffic papers show that two-wheeler tracking is still the weakest class.

### Gaps
- No paper or dataset gives precision/recall for **parked** two-wheelers in dense rows, Indian or otherwise.
- HETRA's per-class (two-wheeler) counting accuracy could not be extracted.

---

## Q5. Live availability display builds: ESP32 + HUB75 / P10 LED parking counters, MQTT/WebSocket driven, outdoor readability, offline fallback

### Takeaway
The display hardware and software are well-trodden. The de-facto library is **ESP32-HUB75-MatrixPanel-DMA** (MIT, 1,658 stars, active), with ESPHome's HUB75 component as a no-code alternative. Small MQTT-fed HUB75 display repos exist. I found **no complete, documented ESP32 + HUB75 parking-counter build with field experience**. Community advice centres on four things: a separate 5 V supply, an explicit offline state via MQTT Last Will/retained messages, periodic count reconciliation, and smoothing to avoid flicker.

### Cited Findings
- **ESP32-HUB75-MatrixPanel-DMA** (`mrcodetastic/…`, formerly `mrfaptastic`): **MIT**, 1,658 stars, pushed 2026-11-27. It is Adafruit-GFX compatible and supports ESP32/S2/S3/P4 with DMA output. — [GitHub](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)
- **ESPHome HUB75 display component**: a DMA-based driver configurable in YAML. — [ESPHome docs](https://esphome.io/components/display/hub75/)
- **hs3city/odessa**: "An IoT display with HUB75 LED panel fed by MQTT", MIT, 2 stars, last push 2025-02-13. A small hackerspace project, useful as a code sample. — [GitHub](https://github.com/hs3city/odessa)
- **aveklan/smart-parking**: ESP32 display showing a map of free and occupied spots fed by IR sensors via Mosquitto MQTT. 1 star, no licence, last push 2023-10-11 (student project). — [GitHub](https://github.com/aveklan/smart-parking); [Hackster write-up](https://www.hackster.io/aveklan/smart-parking-ea58aa)
- **P10 (HUB12-style, common in India) panels**:
  - Power: a 32×16 P10 can draw **up to 2 A** with all LEDs on. Use a separate 5 V ≥2 A supply with a common ground, and do not power the panel from the ESP32. — [GitHub DMDESP32new](https://github.com/xdywza/DMDESP32new)
  - Library: a user could not drive a single-colour P10 from an ESP32 with the DMD32 library, though the same library worked on an Uno. — [Arduino forum](https://forum.arduino.cc/t/how-to-interface-single-color-red-p10-led-module-with-an-esp32/1227199)
- A builder planning a **campus car-count sign** (STM32/ESP32 + P10) was advised that "a way to reset your counter from time to time is needed", because count errors accumulate. — [Arduino forum: sensors to count cars](https://forum.arduino.cc/t/searching-for-sensors-to-count-cars-in-parking-areas/1025914); [Arduino forum: big outdoor LED panels](https://forum.arduino.cc/t/searching-for-big-size-outdoor-led-panels/1025192)
- A UCF senior-design garage system (ESP32-S3 + display units) applied **moving averages to prevent false occupancy updates**. — [UCF SD 2025 conference paper](https://www.ece.ucf.edu/seniordesign/sp2025su2025/g11/Conference_Paper.pdf)
- An MQTT **retained Last-Will** message is used so a device's offline status is visible to subscribers. — [Wokwi example](https://wokwi.com/projects/453040587037896705)
- The same pattern was recommended for Lot Vulture so a crashed backend "doesn't appear as an empty lot". — [HA community thread](https://community.home-assistant.io/t/real-time-parking-driveway-occupancy-from-rtsp-cameras-lot-vulture/1024082)

### Inferences
- **Offline fallback.** The panel should subscribe to a retained `site/uc/availability` topic plus a backend status/LWT topic. If the backend's LWT fires, or no update arrives within N seconds, the board should show "—" or "FULL / ask guard", never a stale free count. This matches the colleague's fail-safe rule ("when unsure, report occupied").
- HUB75 RGB panels are mainly indoor-rated. An outdoor gate board in Ahmedabad sun likely needs **outdoor-rated P10 modules** (often single-colour red or amber, HUB12) or a high-nit RGB outdoor module. Check library support before buying, given the reported DMD32-on-ESP32 problems.

### Gaps
- No source gave measured **outdoor readability**: nits needed in direct Indian sun, viewing distance per pixel pitch, or the thermal behaviour of HUB75/P10 panels in an enclosure at 45 °C ambient. Vendor datasheets would be needed.
- No write-up was found of an ESP32 parking board running unattended for months (watchdog, Wi-Fi reconnection, brown-outs).

---

## Q6. Open-source parking-management backends/apps worth reusing (ANPR descoped)

### Takeaway
No mature, widely adopted open-source parking backend exists. GitHub results are overwhelmingly 1–20-star student projects. The reusable pieces are infrastructure:
- Frigate (MIT) as an RTSP ingest/NVR layer with MQTT;
- go2rtc/MediaMTX for stream fan-out;
- Supervision/trackers for analytics;
- the archived Intel `parking-lot-counter-cpp` and DeepStream 360° parking as architecture references.

The colleague's custom FastAPI + PostgreSQL + SSE backend is not reinventing anything that exists in reusable form. Per the scope change, ANPR prior art is now only a short reference paragraph.

### Cited Findings
- **Lot Vulture**: the only full-stack occupancy app found. It has a Vue UI, polygon editor, history, roles, and MQTT/webhooks, but is **source-available with a non-compete (PolyForm-Shield-derived) licence**. — [GitHub](https://github.com/lotvulture/lotvulture)
- **intel-iot-devkit/parking-lot-counter-cpp**: an Intel OpenVINO reference that tracks vehicles entering and exiting a lot to post available spaces. BSD-3-Clause, 23 stars, **archived**, last push 2023-01-03. — [GitHub](https://github.com/intel-iot-devkit/parking-lot-counter-cpp)
- **NVIDIA DeepStream 360° smart parking**: MIT, an unmaintained DS 5.0 reference (see Q1). — [GitHub](https://github.com/NVIDIA-AI-IOT/deepstream_360_d_smart_parking_application)
- **ParkHub**: describes itself as an OSS self-hosted parking manager (Rust + PHP). Maturity and licence are unverified, and nothing suggests camera integration. — [ParkHub site](https://nash87.github.io/parkhub-site/)
- Student projects such as ParkEase Pro (Python/OpenCV/MySQL; entry/exit, fees, empty-spot detection) have about 1 star. — [ecosyste.ms listing](https://awesome.ecosyste.ms/projects/github.com%2Fkwezi%2Fparkease-pro)
- **ANPR reference (descoped, for the record only)**:
  - Permissively licensed: fast-alpr (MIT, 877 stars, last push 2026-03-16) and fast-plate-ocr (MIT, 819 stars) — [fast-alpr](https://github.com/ankandrew/fast-alpr); [fast-plate-ocr](https://github.com/ankandrew/fast-plate-ocr).
  - Copyleft or stale: OpenALPR (AGPL-3.0, last push 2024-01-11) — [openalpr](https://github.com/openalpr/openalpr). TDiblik/main-gate-alpr (AGPL-3.0, archived, Hikvision camera + YOLOv8 + Tesseract) — [main-gate-alpr](https://github.com/TDiblik/main-gate-alpr).
  - Vendor-tied: the ParkPow / Plate Recognizer repo (MIT utilities around a **commercial** Snapshot/Stream service, including a gate-controller) — [deep-license-plate-recognition](https://github.com/parkpow/deep-license-plate-recognition).
  - Frigate also has built-in LPR (YOLOv9 plate detector + PaddleOCR; needs AVX/AVX2 and ≥4 GB RAM). — [Frigate LPR docs](https://docs.frigate.video/configuration/license_plate_recognition)

### Inferences
- Reuse at the **infrastructure layer** (go2rtc/MediaMTX → detector/tracker → MQTT or Postgres → SSE) rather than adopting any "parking app". Frigate is worth considering only if the team also wants NVR features. Its event model fights the presence semantics needed (Q2).
- MQTT, which every community build converged on, is a natural fan-out bus to the ESP32 boards, while SSE serves the web app. The two can coexist: the backend publishes the same state to both.

### Gaps
- I found no open-source parking backend with documented multi-site, multi-level, per-bay data models and real usage. The data model has to be designed fresh.

---

## Q7. Open-source vehicle line-crossing counters by class (car vs two-wheeler) and direction from CCTV: tools, licences, and real-deployment behaviour

### Takeaway
Three mature options exist:
- **Supervision `LineZone`**: MIT, per-class in/out counts, configurable anchors and a crossing-confirmation threshold;
- **DeepStream `nvdsanalytics`**: line-crossing with direction vectors and class filters;
- **Ultralytics counting solutions** (AGPL).

All depend on a multi-object tracker (ByteTrack, BoT-SORT, OC-SORT: MIT; roboflow/trackers: Apache-2.0; BoxMOT: AGPL). Field reports are consistent: line counters fail through **tracker ID switches** (double or wrong-direction counts), **missed slow or distant objects**, and **ghost counts**. Supervision fixed several count-inflation bugs as recently as Sep–Nov 2026.

Industry guidance says each count point must exceed **99%**, yet a count-accrual system can still drift to about **85% accuracy within 30 days** without recounts. Ramp counting is therefore suitable only as a cross-check with periodic reconciliation, never as the source of truth for "free".

### Cited Findings

**Supervision LineZone** (`roboflow/supervision`, MIT, 51,742 stars, active) — [GitHub](https://github.com/roboflow/supervision)
- Exposes `in_count`, `out_count`, `in_count_per_class` and `out_count_per_class` (keyed by `class_id`), configurable `triggering_anchors`, and `minimum_crossing_threshold` (default 1: "detection needs to be seen on the other side" for N frames).
- Absent tracks are retained for `max_absent_frames = max(30, minimum_crossing_threshold + 1)`. Requires `tracker_id`. (Source file `src/supervision/detection/line_zone.py`.) — [Supervision repo](https://github.com/roboflow/supervision)
- Recent count-correctness bugs:
  - **#2578** (closed 2026-09): LineZone counted detections with `tracker_id = -1` as one shared track, causing "silent count inflation with roboflow/trackers". — [issue #2578](https://github.com/roboflow/supervision/issues/2578)
  - **#3014** (closed 2026-11): a tracker_id repeated within one frame was counted as several observations. — [issue #3014](https://github.com/roboflow/supervision/issues/3014)
  - **#2975** (closed 2026-11): an empty-mask detection anchored at (0,0) produced "phantom LineZone crossings and zone hits". — [issue #2975](https://github.com/roboflow/supervision/issues/2975)
  - **#1838** (open since 2025-05): a user reports in/out counts not updating. — [issue #1838](https://github.com/roboflow/supervision/issues/1838)

**NVIDIA DeepStream Gst-nvdsanalytics** — [DeepStream nvdsanalytics docs](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_plugin_gst-nvdsanalytics.html)
- Line-crossing rule format: `line-crossing-<label>=x1d;y1d;x2d;y2d;x1c;y1c;x2c;y2c` (a direction vector plus the line). Options:
  - `class-id` list (`-1` = all classes);
  - `extended` (line spans the frame);
  - `mode = strict | balanced | loose` (how closely motion must match the direction).
- The plugin also offers ROI filtering, overcrowding and direction detection. All analytics use the **bottom-centre of the bounding box** and need a tracker ID.
- Sample apps: `NVIDIA-AI-IOT/deepstream_python_apps` (Apache-2.0, 1,901 stars, last push 2026-04-01). — [GitHub](https://github.com/NVIDIA-AI-IOT/deepstream_python_apps)
- Field problems reported on NVIDIA's forum (most threads end without a confirmed root cause):
  - **Missed counts** of far-away or slow objects whose boxes move too little. — [thread 183630](https://forums.developer.nvidia.com/t/line-crossing-objects-are-not-counted-properly/183630)
  - **Objects sometimes not counted** when the line is crossed. — [thread 202195](https://forums.developer.nvidia.com/t/objects-not-counted-sometimes-when-line-is-crossed/202195)
  - **Vehicles counted multiple times**. — [thread 241150](https://forums.developer.nvidia.com/t/vehicle-detection-issue-in-deepstream-nvds-analytics/241150)
  - **Ghost counts** (an implausible 3,451 persons). — [thread 253090](https://forums.developer.nvidia.com/t/nvdsanalytics-count-line-ghost-counts/253090)
  - **Wrong-direction counts** when a box changes or the ID switches mid-crossing. — [thread 294466](https://forums.developer.nvidia.com/t/bbox-inaccurate-via-nvdsanalytics/294466)
  - **False increments even in `mode=strict`**. — [thread 319756](https://forums.developer.nvidia.com/t/how-to-resolve-false-line-crossing-counts-in-deepstream-analytics/319756)
  - Only the **first** entry/exit per tracker ID is counted. — [thread 160287](https://forums.developer.nvidia.com/t/how-to-count-line-crossing-multiple-times-for-the-same-tracker-id-object-using-nvdsanalytics/160287)
  - "Very inaccurate line crossing" (the bottom-middle point must cross). — [thread 156703](https://forums.developer.nvidia.com/t/very-inaccurate-line-crossing-feature-in-gst-nvdsanalytics/156703)
- Fixes reported: a patch plus tuning `obj-cnt-win-in-ms`, switching to the NvDCF tracker, and checking fps. From DeepStream 6.3 the plugin source is open but the low-level library is closed. — [thread 276179](https://forums.developer.nvidia.com/t/people-crossing-lines-slowly-are-not-counted-in-deepstream-occupancy-analytics/276179)

**Trackers (the real accuracy bottleneck for line counting)**
- `FoundationVision/ByteTrack`: MIT, 6,836 stars, last push 2024-06-19. — [GitHub](https://github.com/FoundationVision/ByteTrack)
- `NirAharon/BoT-SORT`: MIT, 1,587 stars, last push 2024-08-08. — [GitHub](https://github.com/NirAharon/BoT-SORT)
- `noahcao/OC_SORT`: MIT, 1,165 stars, last push 2026-04-21. — [GitHub](https://github.com/noahcao/OC_SORT)
- `tryolabs/norfair`: BSD-3-Clause, 2,708 stars, last push 2025-04-30. — [GitHub](https://github.com/tryolabs/norfair)
- `roboflow/trackers`: **Apache-2.0**, 4,024 stars, pushed 2026-11-27 (active). — [GitHub](https://github.com/roboflow/trackers)
- `mikel-brostrom/boxmot` (multi-tracker zoo): **AGPL-3.0** per its LICENSE file (the GitHub API reports NOASSERTION), 8,330 stars, pushed 2026-11-20. — [GitHub](https://github.com/mikel-brostrom/boxmot)
- ByteTrack relies on detector quality rather than Re-ID, which balances accuracy and latency. DeepSORT uses appearance Re-ID to reduce ID switches. (Argued in an aerial-traffic review, not tested on two-wheelers.) — [arXiv 2608.07571](https://arxiv.org/pdf/2608.07571)
- An older comparison found YOLOv4/Detectron2/CenterNet + DeepSORT the best combinations for road vehicle counting. It did not include ByteTrack. — [arXiv 2007.16198](https://arxiv.org/pdf/2007.16198)

**How counting holds up in real deployments**
- Parking-consultant guidance:
  - Targets: each in-motion camera **count point should be >99%** accurate over hundreds of events. Even so, an in-motion system "may decline to **around 85% over a 30-day period**" without manual recounts, and errors cancel out "usually no more than 50%" of the time. **Single-space systems** should exceed **99.5%** with **no accumulation**, because errors stay confined to individual stalls.
  - Validation: record several hundred count events per point across times of day, lighting conditions and traffic loads, including pedestrians. Physically recount the facility every few days. Make sure the vendor did not auto-reset counts during the test.
  - Common failure modes: bad installation or calibration of count zones, unusual traffic patterns, high-contrast lighting, and network wiring problems degrading images.
  - Source: [Walker Consultants](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/)
- UNSW (Q3): at the entry point, **59.3% of errors were duplicate detections of one vehicle**, which over-count. Exit capture was only 88%. — [UNSW WoWMoM 2019](https://www2.ee.unsw.edu.au/~hhabibi/pubs/conf/19wowmom.pdf)
- Entrance counters can miss a vehicle, merge two tailgating vehicles into one, or split one into two, which is why occupancy counts drift. This comes from a patent on video-based count resets at truck stops. — [US 9946936](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9946936)
- Fixed parking cameras experience **slow drift** (over a day) and **sudden drift** (minutes to an hour) from mounting, wind and occlusion. Line and polygon positions then go stale. — [US 9756248](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9756248)
- Ultralytics also ships counting "solutions", but under **AGPL-3.0** (same repo). — [GitHub](https://github.com/ultralytics/ultralytics)
- In Indian mixed traffic, YOLOv8 + DeepSORT class-wise **directional** counting across 14 classes reached about **90%**. — [HETRA, IJACSA 2026](https://thesai.org/Downloads/Volume17No7/Paper_25-HETRA_A_Real_Time_Traffic_Detection.pdf)

### Inferences
- **Ramp counters cannot give "free only after definitely left" on their own.** Accrual drift (≈85% at 30 days without recounts) and duplicate or missed counts are documented across consultants, UNSW and the NVIDIA forums. Use ramp counts (cars vs two-wheelers, up/down) to:
  - provide two-wheeler totals per level, where bay-level detection is infeasible;
  - cross-check bay sums;
  - reconcile against bay cameras at quiet times. A **nightly reset or recount** is standard practice, consistent with the Arduino-forum advice in Q5.
- **Ramp-camera settings:** run line-crossing at a **higher fps than 1–2** (e.g., 8–15 fps on the ramp cameras only). Line counters need several observations on each side (`minimum_crossing_threshold`, `obj-cnt-win-in-ms`), and slow or far objects are the documented miss case. Bay cameras can stay at 1–2 fps.
- **Licence-clean stack** for counting: Supervision LineZone (MIT) + ByteTrack/OC-SORT (MIT) or roboflow/trackers (Apache-2.0) + YOLOX (Apache-2.0). Avoid BoxMOT and Ultralytics unless AGPL is acceptable.
- **Pin a recent Supervision release.** The 2026 fixes (#2578, #3014, #2975) mean older versions can silently inflate counts.
- **Make the count line a short segment** across the ramp, with a direction vector (bottom-centre anchor), placed where vehicles move singly. Measure per-point accuracy with the Walker procedure: several hundred events, day/night, with pedestrians, before trusting it.

### Gaps
- No public field study reports **two-wheeler-specific** line-crossing accuracy (Indian or otherwise) on a parking ramp. Nor did any study report how count drift behaves over weeks for an open-source CV counter. The Walker figures are consultant guidance, not peer-reviewed measurement.
- No head-to-head benchmark of ByteTrack vs BoT-SORT vs OC-SORT for **counting** (as opposed to MOTA/HOTA tracking metrics) on low-fps CCTV was found.
- Many NVIDIA forum threads end without root causes, so the frequency of each failure mode is unknown.
