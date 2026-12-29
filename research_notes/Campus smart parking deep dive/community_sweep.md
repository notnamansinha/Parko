# Community sweep: what practitioners, hobbyists and students learned building live parking occupancy, vehicle counting and availability boards

Research date: 2026-11-28. Scope: community and maker channels that round 1 (`UC basement smart parking plan\prior_art_open_source.md`) could not reach, especially Reddit, Hacker News, YouTube, maker sites, Roboflow/Kaggle, GitHub issues, and Indian sources. Items already in round 1 (Frigate flicker thread, Lot Vulture HA thread, UNSW trial, IITH pilot, Walker Consultants, Supervision LineZone bugs, NVIDIA forum line-crossing threads, ESP32-HUB75 library) are not repeated except where a new source adds something.

Source-type tags used below: **[Reddit]** post or comment, **[HN]** Hacker News, **[YT]** YouTube, **[GH]** GitHub repo/issue/discussion, **[Maker]** Hackster/CircuitDigest/Arduino forum/dev.to, **[Vendor]** vendor docs, **[News]**, **[Gov]** government report, **[Acad]** paper or thesis.

Evidence grading used throughout:
- **Deployment**: ran on a real site with real traffic, and the source gives a duration.
- **Field test**: real site or real footage, short or undated.
- **Demo**: tutorial clip, model lot, drone/top-down footage, or a single video.

Reposts count once. Labellerr's Reddit post, YouTube video and GitHub notebook are one source. Lot Vulture's Show HN, Reddit comments, Frigate discussion and HA thread are one source. FREEDOM TECH's re-uploads are one source.

How Reddit was read: reddit.com blocked every direct route (details in Q0). All Reddit content below came from the public **Arctic Shift** Reddit archive API (`https://arctic-shift.photon-reddit.com/api/...`). Each item is cited by its canonical reddit.com permalink, built from the post and comment IDs the archive returned.

---

## Q0. Which community channels were reachable, and what did each yield? (channel log)

### Takeaway
Reddit was reachable for the first time, but only through the Arctic Shift archive, and only for some subreddits.
- **Rich:** r/computervision. It had about 30 parking threads from 2021–2026 with blunt practitioner comments.
- **Useful but thinner:** r/esp32, r/frigate_nvr and r/ahmedabad.
- **Timed out repeatedly:** r/homeassistant, r/india and r/developersIndia, among others.

Hacker News is almost empty on this topic. YouTube was readable by parsing the result pages directly, and it is all demos. GitHub (via `gh`) gave the most concrete failure reports. Kaggle, Hackster detail pages, Roboflow dataset pages, Medium and LinkedIn were effectively unreachable.

### Cited Findings
Channel-by-channel log. "OK" means content was retrieved and used.

| Channel | Method tried | Result |
|---|---|---|
| Reddit, direct | WebFetch on `www.reddit.com/.../search.json` and `old.reddit.com/...search` | **Failed**: "unable to fetch from www.reddit.com / old.reddit.com" |
| Reddit, direct | curl with a generic UA | **Failed**: HTTP 403 (JSON) and 302 (old.reddit) |
| Reddit, built-in browser | own tab, navigate to reddit.com | **Failed**: "reddit.com is not allowed due to safety restrictions" |
| Reddit, WebSearch | `site:reddit.com ...`, three phrasings | **Failed**: zero reddit.com results again |
| Reddit, PullPush archive | API | **Refused**: rate-limit message saying it does not serve agents. Respected, not retried. |
| Reddit, Arctic Shift archive | `posts/search?subreddit=X&title=parking` and `comments/search?link_id=` | **OK** for r/computervision, r/esp32, r/ahmedabad and r/frigate_nvr; r/Indian_Academia returned 0 posts. **Timed out** ("Timeout. Maybe slow down a bit", HTTP 422) for r/homeassistant, r/india, r/developersIndia, r/IOT, r/raspberry_pi, r/embedded, r/MachineLearning, r/arduino, r/selfhosted, r/homeautomation and r/bangalore, even with narrower date windows and 1.5–4 s pacing. |
| Hacker News | Algolia API: 7 story queries (title-restricted) and 16 comment queries, plus item trees | **OK, but thin**: one Show HN with 2 points and 0 comments (Lot Vulture), one 2023 Show (Parkerr), a 2019 Mask R-CNN thread, and a handful of anecdotes. |
| YouTube | WebSearch `site:youtube.com` | **Failed**: no YouTube results |
| YouTube | curl the results page and parse `ytInitialData`; watch pages parsed for `publishDate` and description | **OK**: 6 queries, 7 videos inspected |
| Hackster.io | WebSearch, then WebFetch | Search snippets only; detail pages returned **HTTP 403** |
| Hackaday.io | WebSearch | One unrelated project (a driver-side ESP32 parking assist) |
| Instructables / Arduino Project Hub | WebSearch | No pages returned; only SunFounder/Hackster look-alikes |
| Electronics For You (India) | WebSearch | Startup profiles only (Parkobot, ParkMate); no build write-ups |
| Circuit Digest (India) | WebSearch | ESP32-CAM parking projects, all cloud-API dependent |
| Kaggle | WebSearch `site:kaggle.com` | **Failed**: no kaggle.com results |
| Roboflow Universe | WebFetch | **HTTP 403** |
| Roboflow Universe | built-in browser | Search results page **OK**. Individual dataset pages **hung** (30–45 s timeouts), so licences were not read. |
| GitHub | `gh search repos/issues`, GraphQL discussions | **OK** |
| Medium / LinkedIn | WebSearch | **No results** from either domain |
| dev.to | WebSearch | One promotional post |
| Shodhganga | WebSearch | Two theses, neither a campus deployment |
| Adversarial searches | 6 run (listed below) | **OK**: findings used in Q1–Q3 |

The six adversarial searches:
1. "smart parking sensors failed city India app shows free slots wrong"
2. "parking guidance system inaccurate complaints sensors green light occupied"
3. "camera parking detection false positives night headlights shadows occupancy flicker real deployment"
4. "smart parking sensors removed OR abandoned OR scrapped city pilot failed batteries vandalism"
5. "India smart parking project sensors stolen damaged ... display failed"
6. "Ahmedabad AMC smart parking ... not working"

### Inferences
- The Reddit evidence below is therefore **skewed toward r/computervision**: CV practitioners and vendors. The home-automation crowd (r/homeassistant) and Indian developer subreddits remain unread. Round 1's Home Assistant community-forum coverage partly substitutes for r/homeassistant.
- HN's near-silence is itself a signal. Even the most complete open-source parking app of 2026 (Lot Vulture) drew 2 points and no discussion. There is no HN-visible community running these systems in production.

### Gaps
- r/homeassistant, r/india, r/developersIndia, r/Indian_Academia (0 hits) and r/IOT were not read. A human with a logged-in browser could search them directly.
- Kaggle dataset metadata and Roboflow dataset licences were not retrieved.
- No Medium or LinkedIn write-up by an Indian smart-parking startup or college team was found by search. That does not prove none exist.

---

## Q1. What accuracy and uptime did real builds achieve, over how long, and what broke?

### Takeaway
No community source reports a long-running (multi-month) camera occupancy build with a measured per-bay error rate. The only "running for months" community claim is a QR-code alert system, not detection.

Practitioners who do this commercially say the same three things:
- **Camera angle, not weather, dominates.** Real CCTV sits at 3–8 m on a shallow angle, and accuracy "drops off a cliff".
- **Errors are not random.** The same far or occluded bays fail every frame.
- **Accuracy needs continuous upkeep.** One vendor calls it "a full time DevOps team job".

The reported failures are:
- night misses and alert spam;
- stationary cars flickering in and out of detection;
- straddling vehicles making bay states flap;
- sensors fooled by leaves and dirt, or glued sensors falling off;
- software stalls that go unnoticed for long periods.

### Cited Findings

**Practitioner testimony on achievable accuracy (r/computervision, 2025–2026)**
- **DINO-backbone occupancy detector** (Sep 2026, score 422, 20 comments). The author built it for "real-world security cameras which tend to have lower angles and lots of obstructions".
  - The author reports a per-spot accuracy of 97.5% on a hard validation set, rising to **99.09%** with procedural Blender synthetic data. Training ran on a 16 GB RTX 5060. — [Reddit post 1wg6of9](https://www.reddit.com/r/computervision/comments/1wg6of9/); [author comment p9rwaze](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/p9rwaze/)
  - The author on YOLO-plus-IoU baselines: "the accuracy drops off a cliff once you get to any capture at an angle". They note that surveillance cameras sit "about 10-30 feet" up, angled flat. — [comment p9rvfkn](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/p9rvfkn/)
  - A reply on what 99% means in practice: "on a 200 spot lot you are wrong on about two spots in every single frame". Those errors are "the same handful of far end occluded spots failing over and over". The commenter asks for errors broken out by distance and occlusion, and for how often the whole count is exact. — [comment p9y374s](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/p9y374s/)
  - Another reply: "Yolo false positives will flood the zone." — [comment p9u4ylw](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/p9u4ylw/)
  - The author on non-vehicle objects: a person standing in a bay is counted vacant, and other objects are "non deterministic". — [comment pay2ad7](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/pay2ad7/)
  - Classification: **field test** on held-out cameras, with no duration.
- **"Outdoor parking lot occupancy detection, how reliable is it in real world conditions?"** (Jun 2026). Top reply: "In real life the problem is mostly not rain or shadows, but camera angle."
  - Cameras are "3-8m above ground looking at a shallow 5-15 degrees angle". Detection "works okay for unobstructed side view with each camera observing 6-10 spots max".
  - Clients are "often reluctant/unable to change camera positions or add more cameras".
  - Sources: [Reddit post 1u7qe13](https://www.reddit.com/r/computervision/comments/1u7qe13/); [comment oschzi3](https://www.reddit.com/r/computervision/comments/1u7qe13/comment/oschzi3/)
- **"Real-world parking occupancy detection from CCTV — how reliable can it actually be?"** (Aug 2026). Reply:
  - Do not trust one-frame overlap. "add hysteresis, and allow an 'unknown/occluded' state instead of forcing every frame to occupied or empty".
  - Before training: "record at least a full week from each camera and build a small failure table". The table covers sun angle, wet ground, headlights, rain, lens dirt, camera shake and partial occlusion.
  - Sources: [Reddit post 1vkv8fq](https://www.reddit.com/r/computervision/comments/1vkv8fq/); [comment p31e5dv](https://www.reddit.com/r/computervision/comments/1vkv8fq/comment/p31e5dv/)
- **Labellerr drone-view YOLO demo** (Nov 2025, score 540, 46 comments; same content as [YouTube CBQ1Qhxyg0o](https://www.youtube.com/watch?v=CBQ1Qhxyg0o)). Classification: **demo** (drone footage). The comments are the valuable part:
  - A vendor of 11 years: "none of the thousands camera views we have been processing ... looks as clean as this video". — [comment nr8f2ku](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nr8f2ku/)
  - Another vendor: viable at "about a 20 cars to 1 camera ratio on average", but "Ongoing performance maintenance is a full time DevOps team job to stay accurate". Trees, big cars and sunlight cause problems. — [comment nrad9dj](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nrad9dj/)
  - A team that abandoned per-spot detection: "treat the parking lot like an occupied volume with a known capacity". They count entries and exits instead. — [comment nr8t3c0](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nr8t3c0/)
  - A company "seeing the indoor stuff for 15 years and the outdoor stuff for about 5" says indoor and outdoor need different solutions in one system. — [comment nrafle2](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nrafle2/)
  - On demo-to-product: "In deep learning it is easy to generate almost good outputs". — [comment nr7w4qo](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nr7w4qo/)
  - On frame rate: "one frame per 15-30 seconds would also do". — [comment nrry61w](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nrry61w/)
  - On classical methods, the claim: ROI-histogram thresholding has been used in factories for 30 years ([comment nrbqpv3](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nrbqpv3/)). The rebuttal: outdoor lots face night, day and weather, which factories with controlled lighting do not ([comment nrcss1v](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nrcss1v/)).
- **Stationary cars give unstable confidence** (Oct 2026 demo): "the confidence is very low for the same stationary object" in some frames and high in others. — [Reddit post 1o85o6e](https://www.reddit.com/r/computervision/comments/1o85o6e/); [comment njsjkmy](https://www.reddit.com/r/computervision/comments/1o85o6e/comment/njsjkmy/)
- **Ultralytics ParkingManagement on users' own footage**:
  - Oct 2025: a team reports it is "not giving the desired output". The replies suggest fine-tuning on their own data. — [Reddit post 1o77ily](https://www.reddit.com/r/computervision/comments/1o77ily/)
  - Mar 2025: another user says on a different video "its just not working". — [Reddit post 1jc48w9](https://www.reddit.com/r/computervision/comments/1jc48w9/)
  - The matching GitHub issue was closed as stale after the maintainer asked "Did you correctly mark the locations of the spots?" — [GH ultralytics#22435](https://github.com/ultralytics/ultralytics/issues/22435) (2025-10-19)
- **Unmarked or overflow lots**: one practitioner "used the same concept for a similar 'open plan' overflow car park in a production system". The concept is detecting cars per row and fitting "ghost cars" into gaps; they say it worked very well. No numbers are given. — [Reddit post zjugmp](https://www.reddit.com/r/computervision/comments/zjugmp/) (Dec 2022); [comment izwx4qa](https://www.reddit.com/r/computervision/comments/zjugmp/comment/izwx4qa/)

**Frigate / Home Assistant field reports (new beyond round 1)**
- Stationary-car false negatives at night: "at night with bad lighting, the detector seems to miss a few times", which leads to alert spam in the morning. The setup was Frigate 0.17 with YOLOv9 on a Coral. — [Reddit r/frigate_nvr 1ro3lum](https://www.reddit.com/r/frigate_nvr/comments/1ro3lum/) (Mar 2026)
- Zone flicker:
  - A user asked for "exit inertia" so a parking-space zone stays occupied through brief occlusion. The maintainer refused to put it in core, because then "a zone would show as occupied even if the object stops being detected". He pointed users to Home Assistant's `for:` duration instead.
  - The user reported "The accompanying car count sensor also moves to zero for a second or two."
  - Source: [GH frigate#10739](https://github.com/blakeblackshear/frigate/issues/10739) (2024-03-29)
- A parked car in a zone was missed by the HA zone sensor because its score fell below the true-positive threshold. Lowering the threshold to 60% fixed it. — [GH frigate#9200](https://github.com/blakeblackshear/frigate/issues/9200) (2024-01-04)
- A "ghost" count stayed at 1 for hours after the camera entered night mode. A Home Assistant restart reset it, and the root cause was never found. — [GH frigate#5311](https://github.com/blakeblackshear/frigate/issues/5311) (2023-01 to 2024-02)
- Lot Vulture's author names the camera-geometry failure: "a tall SUV's box bleeding into an adjacent spot". He also names headlight and tree-shadow flicker.
  - His only GitHub issues are a CSV-export request and a contact request. There are no field bug reports, which suggests few deployments.
  - A local-council lead contacted him (Oct 2026); no deployment is reported.
  - Sources: [GH frigate discussion #24207](https://github.com/blakeblackshear/frigate/discussions/24207); [lotvulture issues](https://github.com/lotvulture/lotvulture/issues); [HN Show HN, 2 pts](https://news.ycombinator.com/item?id=49550503) (2026-09-03)

**Vendor-published edge test (Seeed Studio wiki, updated 2026-10-09)** — [Seeed wiki](https://wiki.seeedstudio.com/solutions/edge-parking-occupancy/). Classification: **bench test**.
- The test used a looped still image of a surface car park, not site footage, and ran for 620 s.
- Throughput: a Jetson Orin Nano ran 6 streams at 1 fps with "0 dropped frames on every stream". p50 latency was 6.5 ms per frame; an RK3588 took 36.6 ms.
- **No accuracy figures.**
- Guidance:
  - "≤ 30 bays" per camera;
  - require about one third box coverage;
  - straddling vehicles make bays "flap";
  - ask for "≥ 30 Lux" at night;
  - a lost stream turns its bays "unknown" after about 10 s instead of repeating the old state.

**Sensor builds (student/maker)**
- **ESP32 capstone, outdoor per-bay ultrasonic** (Nov 2026): HC-SR04 pointing up from the ground.
  - "It worked great in the lab. Outside, rain and dirt messed with it". A leaf on the sensor meant "the app showed the spot as taken for an hour".
  - The team was weighing a waterproof ultrasonic sensor (A02YYUW), a TFmini-S LiDAR or an LIS3MDL magnetometer, on a budget of about $150.
  - The post was removed by an automod and got no answers.
  - Source: [Reddit r/esp32 1xmte2c](https://www.reddit.com/r/esp32/comments/1xmte2c/)
- **ESP32 model-parking build** (Oct 2026), practical replies:
  - "SG90s pull 500mA+ spikes on start and will brown out the S3". Power servos and WS2812B strips from the 5 V buck, not through the ESP32 board. Keep I2C runs to VL53L0X sensors short.
  - "build one complete parking bay using the longest cable run you expect" before adding the rest.
  - Sources: [Reddit r/esp32 1x15uf9](https://www.reddit.com/r/esp32/comments/1x15uf9/); [comment per2bza](https://www.reddit.com/r/esp32/comments/1x15uf9/comment/per2bza/); [comment peuveho](https://www.reddit.com/r/esp32/comments/1x15uf9/comment/peuveho/)
- **Glue-on asphalt sensors** in Philadelphia's Smart Loading Zones pilot (Oct 2022 – Apr 2023; report Dec 2024): the adhesive sensors "failed to stay in place for longer than the first few weeks". They were dropped from evaluation. — [City of Philadelphia report (PDF)](https://phila.gov/media/20250106140146/Pilot-Eval-Report-_Final.pdf) [Gov]

**Why smart-parking deployments end (adversarial)**
- A 2026 survey of about 25 city implementations, plus interviews in 10 cities:
  - hardware durability problems caused premature termination, "especially" for first-generation ground sensors;
  - small isolated pilots are vulnerable to "discontinued funding or defaulting start-ups";
  - goal achievement is "seldom gauged with robust metrics".
  - Source: [arXiv 2602.06517](https://arxiv.org/abs/2602.06517) [Acad]
- Search-snippet level only (pages not opened; older or undated):
  - St. Pete Beach (FL) pulled out 741 bay sensors, citing low app use. — [ABC Action News](https://abcactionnews.com/news/region-pinellas/st-pete-beach-pulling-out-parking-space-sensors-citing-lack-of-use)
  - SFpark sensors were switched off on 2014-01-01 when their batteries reached end of life. — [Parking Today](https://parkingtoday.com/sf-park-is-a-success-failure-neither-both/)
- Hacker News anecdotes:
  - A company hackathon built a security-camera open-space counter that "never went further than the hackathon". — [HN comment 35298371](https://news.ycombinator.com/item?id=35298371) (2023-03-25)
  - On the 2019 Mask R-CNN parking article, a Mask R-CNN user: "I find too many false positives ... Actual available parking spot may not be there." — [HN comment 20281872](https://news.ycombinator.com/item?id=20281872) (pre-2021; for context only)
  - Another commenter flagged cars stopped at a red light being counted as parked. — [HN comment 20282332](https://news.ycombinator.com/item?id=20282332)

**Software that silently stops (long-running reliability)**
- Frigate fails to reconnect to MQTT after a broker restart: it "stays disconnected indefinitely until the Frigate process is restarted". Maintainers attribute it to "an upstream bug in `paho-mqtt`"; the fix is due in 0.19. Duplicates are #24195, #23390 and #22978. — [GH frigate discussion #24807](https://github.com/blakeblackshear/frigate/discussions/24807) (2026-10-26)
- With cameras offline, Frigate's main process grows about "135 MB/day per offline camera". In one case it went from 2.4 GB to 3.6 GB in 5.4 days and pushed the host into swap. — [GH frigate discussion #24001](https://github.com/blakeblackshear/frigate/discussions/24001) (2026-08-15)
- One slow WebSocket client blocked Frigate's inter-process thread and caused 132–360 s recording stalls on every camera. "Frigate never restarts and never goes unhealthy through any of it". The reporter later confirmed a fix that drops slow clients. — [GH frigate discussion #24051](https://github.com/blakeblackshear/frigate/discussions/24051) (2026-08-21)
- RTSP pulls can hang instead of failing: a go2rtc user notes their own app killed ffmpeg when no frames arrived, but go2rtc "keeps hanging forever". (Search snippet.) — [GH go2rtc#762](https://github.com/AlexxIT/go2rtc/issues/762)

**Campus prototypes (classified)**
- **REVA University RACE lab** (Bengaluru; BAI 2022 conference at IIMB):
  - Approach: entry/exit-path cameras, YOLOv4 plus Euclidean-distance tracking, counting vehicles against capacity.
  - Tested accuracy "96.8% to 100%" across frame rates, helped because "vehicle movement is considerably slow in a pathway".
  - **Field test on video; no deployment stated.**
  - Source: [RACE lab page](https://race.reva.edu.in/race-lab/smart-parking-solution-for-multi-building-campus)
- **Iowa State sddec25-09** (2025): Pi 5 + AI HAT + YOLOv8, $500 budget. **Prototype.**
  - ESP32 camera images were too low-resolution "to obtain accurate inference results", so the team bought a USB HD camera.
  - Moving to Azure cost "far exceeded the budget available", so they reverted to a free VM.
  - They grouped spots into "blocks" for robustness.
  - Source: [Design doc (PDF)](https://sddec25-09.sd.ece.iastate.edu/docs/DD%20Sem2.pdf)
- **CSUSB IoTDI 2020 demo**: combined IoT sensors with existing surveillance cameras to count vehicles in a parking structure, with floor-level capacity estimation. — [YT PzsPCZhiXQ4](https://www.youtube.com/watch?v=PzsPCZhiXQ4) (published 2020-04-04)

### Inferences
- The "free only after definitely left" rule meets a hard practitioner fact: errors concentrate on the same far or occluded bays. The UC design should identify those bays during the coverage survey and **label them structurally unmonitored**, not average them into a headline accuracy figure. Reporting needs two numbers: false-free rate per bay, and the share of time the gate count is exactly right.
- The HN comment about a car stopped at a red light, plus the Frigate flicker reports, mean that **"occupied" also needs a dwell time**, not only "free". In a basement, cars manoeuvring into a bay sweep across neighbouring bays. The machine should therefore be asymmetric but two-sided: short dwell (seconds) to mark occupied, long confirmed-empty (tens of seconds, never while occluded) to mark free, plus an explicit UNKNOWN state.
- Every detector stack seen here, including Frigate after years of development, has failure modes that **do not trip health checks**: MQTT silently disconnected, ffmpeg hung, a WebSocket stall. Health has to be measured end-to-end. Examples: last-frame timestamp per stream, last-publish timestamp per bay, and a board heartbeat. Health must not rest on process liveness.
- Per-bay floor sensors fail in mundane ways: a leaf, dirt, adhesive failure, batteries. That supports the round-1 lean toward reusing cameras for UC's covered basement. Any sensor used should be ceiling-mounted and wired, not floor-mounted.

### Gaps
- **No community source gives a measured multi-week false-free rate for low-angle basement CCTV.** The best numbers (97.5–99.09% per spot) come from a hobbyist's held-out validation set, not live operation.
- No source reports uptime percentages for any community-built occupancy system.
- The vendor comments ("11 years", "15 years indoor") are unverifiable self-descriptions by anonymous commenters.

---

## Q2. What did people use for the live board and real-time updates, and what went wrong?

### Takeaway
Community builds push state over:
- **MQTT** (Lot Vulture, Frigate, ESP32 maps);
- **hosted realtime databases** (Firebase, Supabase);
- **plain REST polling** (every few seconds up to every 5 minutes);
- **cloud vision APIs** (CircuitDigest).

What went wrong:
- MQTT clients that silently never reconnect;
- one slow WebSocket consumer stalling a whole server;
- cloud costs exceeding a student budget;
- cloud-API round trips measured in "seconds".

The only documented public-board failure at scale is Indian. In Chandigarh, municipal LED occupancy screens at paid lots were dead, frozen or wrong. Maintenance ownership, not technology, was the failure.

### Cited Findings
**Transport choices seen in community builds**
- MQTT out of the box, publishing per-spot occupancy events: Lot Vulture. — [GH frigate discussion #24207](https://github.com/blakeblackshear/frigate/discussions/24207)
- Firebase plus React for a university motorcycle-parking monitor on Raspberry Pi (Thai computer-engineering thesis, academic year 2563 BE, about 2020; YOLOv5 + MobileNet SSD). — [GH newlesk/Motorcycle-Parking-Detection-System](https://github.com/newlesk/Motorcycle-Parking-Detection-System)
- Supabase behind a QR-scan web page with no app install, for an Ahmedabad housing society's parking alerts. The author says it has been "running for a few months" and "costs less than ₹2 per house per month". — [Reddit r/ahmedabad 1vxy0up](https://www.reddit.com/r/ahmedabad/comments/1vxy0up/) (Aug 2026; score 58, 40 comments) [**Deployment**, but alerting, not detection]
- Redis cache plus a Flask camera gateway plus an Angular web app. The README recommends one image per 5-space frame every 15–20 s. — [GH DeepParking/DeepParking](https://github.com/DeepParking/DeepParking) (2018; abandoned)
- REST ingestion endpoints (`POST /api/update_camera`, `/api/update_entry_exit`) on Laravel/MySQL with a React front end, for a campus app combining CV, GPS reports and garage entry/exit counts. — [GH nvnj/UTSAFindMySpot](https://github.com/nvnj/UTSAFindMySpot) (Oct 2025; hackathon scale)
- Polling: an earlier Iowa State senior project used one Pi camera plus **two existing campus security cameras**, and polled "camera feeds for updated images of our tracked lots (Lot 31 and Lot 33) every 5 minutes". (Search snippet only; page not opened.) — [Iowa State project synopsis](https://seniord.cs.iastate.edu/2024-Jan-09/). The 2025 Iowa State design sends results to its server over HTTP. — [sddec25-09 design doc](https://sddec25-09.sd.ece.iastate.edu/docs/DD%20Sem2.pdf)
- Cloud vision APIs: CircuitDigest's ESP32-CAM and Raspberry Pi parking projects send a JPEG to the CircuitDigest Cloud API and display filled/empty counts.
  - The ESP32-CAM version captures on a push button (June 2026). — [CircuitDigest project](https://circuitdigest.com/microcontroller-projects/esp32-cam-parking-space-detection-system-using-circuitdigest-cloud) [Maker]
  - The companion promotional post says results come back "Within seconds" and reports no accuracy. — [dev.to](https://dev.to/david_thomas/i-let-a-raspberry-pi-find-empty-parking-spaces-for-me-3h8g)
- Zero-dependency SVG dashboard fed by YOLO11n virtual-line in/out counts (campus vehicle statistics). — [GH shenyicong/Campus-Vehicle-Statistics-System](https://github.com/shenyicong/Campus-Vehicle-Statistics-System) (MIT, Nov 2026)

**What went wrong with real-time plumbing**
- MQTT reconnect bug, offline-camera memory growth, and slow-WebSocket stall: see Q1 ([#24807](https://github.com/blakeblackshear/frigate/discussions/24807), [#24001](https://github.com/blakeblackshear/frigate/discussions/24001), [#24051](https://github.com/blakeblackshear/frigate/discussions/24051)).
- Frigate's zone count drops to zero "for a second or two" during brief misses, and the maintainers will not smooth it in core. — [GH frigate#10739](https://github.com/blakeblackshear/frigate/issues/10739)
- A student team's cloud cost overran: "the cost far exceeded the budget available". — [Iowa State design doc](https://sddec25-09.sd.ece.iastate.edu/docs/DD%20Sem2.pdf)

**LED boards (P10 / HUB75 on ESP32/ESP8266), forum evidence**
- Heavy flicker when showing static, non-scrolling values on a P10 driven by an ESP8266. — [Arduino forum: P10 dimming and brightening issue](https://forum.arduino.cc/t/p10-board-dimming-and-brightning-issue/1320763) (search snippet)
- Brightness control questions with ESP32 + DMD32 on two P10 panels (it worked, but brightness was unclear). — [Arduino forum](https://forum.arduino.cc/t/set-brightness-on-a-p10-led-matrix-with-esp32-dmd32-library/1341800) (search snippet)
- Vendor guidance (not independent): outdoor P10 modules use ambient-light sensors to dim from full brightness in direct sun to "30–40% at night". One single-colour outdoor P10 spec lists -20 °C to 60 °C operation. — [programminginsider P10 buyer's guide](https://programminginsider.com/p10-outdoor-led-display-the-complete-buyers-guide-specs-pricing-selection-2/) (search snippet)

**Public availability boards that failed: Chandigarh (India)**
- Tribune, 2021-09-08:
  - the Municipal Corporation said **80 of 89** paid lots had functional live-occupancy screens and nine did not;
  - earlier screens at some lots "remained non-functional";
  - the contract tied hourly pricing to smart features such as e-ticketing, CCTV and LED occupancy displays.
  - The article does not say how occupancy was computed.
  - Source: [Tribune](https://www.tribuneindia.com/news/chandigarh/now-get-occupancy-info-at-paid-parking-lots-in-chandigarh-before-entry-308270) [News]
- A Times of India investigation (syndicated on inkl; the page returned HTTP 403, so this is from the search snippet and **undated**):
  - many screens were "non-functional and giving wrong information";
  - a Sector 8 board showed almost full when the lot was nearly empty;
  - Sector 35 figures "never changed";
  - a UT transport panel found more than the officially admitted five lots not updating.
  - Sources: [inkl/TOI](https://www.inkl.com/news/paid-parking-across-chandigarh-fact-led-screens-lie); [inkl/TOI follow-up](https://www.inkl.com/news/chandigarh-administration-s-maths-wrong-15-not-5-lots-in-led-screen-mess)

### Inferences
- For UC, the transport choice matters less than three properties every failure above lacked:
  1. **Stale-state detection at the consumer.** The board and web app must blank or show "—" when updates stop.
  2. **Isolation of slow consumers.** Fan-out to hundreds of browsers must never block the detector or state machine; a broker or SSE hub should sit between them.
  3. **Self-healing clients.** MQTT/RTSP reconnect watchdogs, and restarting a process when its frame or publish timestamps go stale.
- Chandigarh shows an institutional failure mode that matches the "cheaper than vendor" requirement in reverse. Contractors were obliged to run screens, but nobody monitored whether the numbers moved. A university build needs a named owner, plus a daily automated check that each board's count changed and agrees with the backend.
- Cloud vision APIs (CircuitDigest-style) conflict with "least latency" and add per-image cost. Every community build that needed real-time used edge inference.

### Gaps
- No community source documents an ESP32 + P10/HUB75 parking board running unattended for months in Indian heat. Watchdog, brown-out, Wi-Fi reconnect and thermal behaviour remain unmeasured (the same gap as round 1).
- How Chandigarh's screens computed occupancy (manual entry, ticket counts or sensors) is not stated in any source found.

---

## Q3. Indian-specific lessons: dense 2W parking, DVR brands, power and heat, theft and vandalism, institutional approvals

### Takeaway
Indian evidence is mostly institutional, not maker-level.
- **Chandigarh:** municipal LED occupancy boards failed in place.
- **Ahmedabad:** the city's earlier "smart" parking facilities lie unused for lack of public response. The city is now tendering AI-camera occupancy across sites holding 35,000+ two-wheeler spaces.
- **Chennai:** moving to edge-AI CCTV analytics after an earlier PPP tender "did not take off".

At the community level, two lessons stand out:
- An Ahmedabad resident notes **basements have no mobile network**, which limits any phone-based flow inside UC's basement.
- Indian CCTV maintenance guidance says **heat and dust** are the main killers of DVRs.

No Indian community source covers dense two-wheeler row detection, sensor theft at a campus, or university approval processes.

### Cited Findings
- **Ahmedabad (Construction World, 2026-09-04):**
  - the C.G. Road flap-lock smart parking (280 cars, over Rs 250 million) opened;
  - earlier smart facilities are "lying unused owing to limited public response".
  - Source: [Construction World](https://www.constructionworld.in/amp/policy-updates-and-economic-news/smart-flap-parking-opens-on-ahmedabad-c.g.-road/96906) [News]
- **Ahmedabad (Gujarat Samachar, 2026-02-18):**
  - Ahmedabad Smart City Development Ltd started a tender in which "AI cameras will be installed at all parking locations to detect real-time occupancy";
  - covered sites hold **35,237 two-wheeler spaces** (on-street 18,774, off-street 14,517, multi-level 1,946);
  - "no such system exists at most parking sites".
  - Its four-wheeler sub-figures (sum 9,398) do not match its headline "more than 12,000 cars".
  - Source: [Gujarat Samachar](https://english.gujaratsamachar.com/news/gujarat/ahmedabad-to-get-fully-digital-ai-based-smart-parking-system-39158072795.html) [News]
- AMC is adding IoT sensors to the earlier smart-lock bays on five roads ([DeshGujarat, 2025-10-11](https://deshgujarat.com/2025/10/11/amc-to-roll-out-smart-parking-system-on-five-major-roads)), and about 700 more smart spaces in Makarba and Science City ([DeshGujarat, 2026-09-02](https://deshgujarat.com/2026/09/02/amc-to-add-700-smart-parking-spaces-in-two-more-areas/)). [News; search snippets]
- **Chennai (DT Next, 2026-11-16):**
  - CUMTA's tender is for "Edge AI-based smart parking and violation enforcement software" on CCTV, covering 2,100 equivalent car spaces and starting in Anna Nagar;
  - edge devices analyse feeds so full streams are not sent to a central server;
  - a 2025 GCC PPP smart-parking tender "did not take off".
  - Source: [DT Next](https://www.dtnext.in/news/chennai/cumta-turns-to-ai-for-smart-parking-system-pilot-soon-in-anna-nagar) [News]
- **Chandigarh LED-board failures**: see Q2 ([Tribune 2021](https://www.tribuneindia.com/news/chandigarh/now-get-occupancy-info-at-paid-parking-lots-in-chandigarh-before-entry-308270); [inkl/TOI](https://www.inkl.com/news/paid-parking-across-chandigarh-fact-led-screens-lie)).
- **No mobile network in basements**: replying to the Ahmedabad society QR-alert system, a resident wrote "in my society there is no network in basement parking". To use the QR flow they would have to climb to the ground floor. — [Reddit r/ahmedabad 1vxy0up, comment p5y1xhe](https://www.reddit.com/r/ahmedabad/comments/1vxy0up/comment/p5y1xhe/) (2026-08-26)
- **Registration and ownership gaps**: the same thread notes cars that are unregistered, owned by guests, or belong to new residents break any owner-lookup flow. That is relevant only if UC ever links vehicles to people, which the no-plates decision avoids. — [Reddit 1vxy0up, comment p5weipn](https://www.reddit.com/r/ahmedabad/comments/1vxy0up/comment/p5weipn/)
- **DVR heat and dust**:
  - An Indian CCTV maintenance guide states "Heat and dust are the number-one killers of recorders in India". It describes overheating as freezing, spontaneous reboots and early disk death. The site's authority could not be verified. — [Studio Matrx guide](https://www.studiomatrx.org/guides/nvr-and-dvr-maintenance-india) (search snippet)
  - IPVM's survey data found heat was the most common reason given for hard-drive failure. — [IPVM](https://ipvm.com/updates/1190) (2012; search snippet)
- **Older Hikvision DVR streams dropping**: a user pulling four RTSP streams from an old Hikvision DVR found a DVR reboot restored them "only for a few minutes", while VLC played them for hours. That points to client-side handling. — [TP-Link community](https://community.tp-link.com/en/home/forum/topic/781882) (search snippet)
- **Two-wheeler theft context (not sensors)**: Bhopal police data showed 173 vehicles stolen from parking spaces in about four months, with recovery around 25%. The report links it to missing CCTV in unpaid lots. — [Free Press Journal](https://www.freepressjournal.in/amp/bhopal/bhopal-173-vehicles-stolen-from-parking-space-in-last-4-months-recovery-rate-stands-at-25) (search snippet)
- **Adoption risk for Indian parking apps**: ParkMate's first launch "crashed because of lack of faith among car owners", and it pivoted to corporate valet. — [Inc42](https://inc42.com/startups/can-parkmate-put-an-end-to-indias-parking-chaos) (search snippet)
- **Ahmedabad public sentiment about automated parking billing**: a high-engagement thread (score 131) on the airport's automated exit complains of being charged after queuing at the exit within the "first 10 minutes are free" window. — [Reddit r/ahmedabad 1od3ypg](https://www.reddit.com/r/ahmedabad/comments/1od3ypg/) (Oct 2025)
- **Crowd-sourced alternative**: a resident manually mapped "100+ parking spots across Ahmedabad" (score 243). The comments could not be retrieved because the archive timed out. — [Reddit r/ahmedabad 1qkxaa2](https://www.reddit.com/r/ahmedabad/comments/1qkxaa2/) (Jan 2026)
- **Indian student work on 2W parking found on GitHub/Roboflow** is management software or detection datasets, not field-tested occupancy (see Q4).

### Inferences
- **Basement connectivity:** if phones have no signal in B-1/B-2, users will see the web app before entering, not inside. That makes the **gate board the primary interface**. It also means the in-basement network (edge PC ↔ DVR ↔ board) must be wired or on its own Wi-Fi, not cellular.
- **Adoption:** Ahmedabad's unused smart facilities and St. Pete Beach's removal for low app use both show that value must be visible **without an app**. Gate board first, web app second.
- **Heat:** DVR heat and dust failures in Indian conditions mean the analytics PC should **not depend on DVR uptime alone**. It should log stream health, and the team should ask facilities about DVR placement and ventilation and a UPS. Power-cut behaviour was not documented by any source found; it is an inference from the heat/HDD guidance.
- **Market direction:** Ahmedabad's own tender (AI cameras for real-time occupancy across 35k two-wheeler spaces) and Chennai's edge-AI CCTV tender show Indian cities moving to camera analytics, not floor sensors. A UC open-source build could serve as a reference and benchmark against what AMC's vendor delivers.

### Gaps
- No Indian community source reports detection accuracy for **densely parked two-wheelers** in rows.
- No source covers CP Plus/Dahua DVR behaviour specifically under Indian load, or measures RTSP latency.
- No Indian maker or student account covers sensor **theft or vandalism** on a campus.
- No source describes an Indian university's **approval process** (IT/security sign-off for CCTV reuse, data policy).
- r/india, r/developersIndia and r/Indian_Academia could not be searched (Q0).

---

## Q4. Reusable code, datasets, designs, and whether an Indian university team already did this

### Takeaway
**No Indian university has published a running camera-occupancy system with a public board.** The nearest Indian items are:
- a REVA University paper tested on video;
- an IIIT Bhopal IoT demo video;
- KSCST/IRJET student synopses;
- many 1–90-star student repos.

The reusable pieces from this sweep are:
- a motorcycle **row-calibration** design (Parkit, MIT);
- an MIT campus **line-counting** repo with an honest real-video evaluation;
- several **two-wheeler parking datasets** on Roboflow Universe of up to about 11.7k images (licences unverified);
- Seeed's MIT-style edge **pipeline guidance** (bays ≤30 per camera, "unknown" on stream loss).

YouTube content is all demo or tutorial. Several popular parking tutorials put their code behind a paywall.

### Cited Findings
**Reusable code and designs (GitHub)**
- **fikriaf/UPJ-Parking-Detection ("Parkit")**: MIT, created 2025-11-11, last push 2026-02-21, 1★.
  - Motorcycle detection (README says YOLOv12/YOLOv8), with "Parking Row Calibration" and empty-space calculation per row. FastAPI backend, admin plus public UI, DroidCam/IP cameras.
  - This is the only open repo found that models **two-wheeler rows** rather than bays. It is a demo with no field metrics.
  - Source: [GH](https://github.com/fikriaf/UPJ-Parking-Detection)
- **shenyicong/Campus-Vehicle-Statistics-System**: MIT, created 2026-11-07, 11★, has CI.
  - YOLO11n ONNX detection, IoU tracking, virtual-line in/out counting, hour/day reports, and an SVG dashboard comparing parking demand with supply.
  - Honest limitation in the README: the v1 training set has "96.6% of images have one box", so multi-vehicle scenes merge and "distant vehicles are missed". The team uses a fixed real-world regression set rather than val mAP.
  - Includes `tools/calibrate_line.py` and `tools/eval_count_video.py`.
  - Source: [GH README.en.md](https://github.com/shenyicong/Campus-Vehicle-Statistics-System)
- **DeepParking/DeepParking** (2018, 50★, no licence, abandoned): indoor-garage design guidance.
  - "No more than five parking spots should be visible for any single captured frame".
  - "Estimated cost for 100-car garage: $150" (an unverified claim).
  - Source: [GH](https://github.com/DeepParking/DeepParking)
- **fetchai/carpark_agent** (Apache-2.0, 2019–2020): Raspberry Pi camera counting free spaces. Runs on a Pi 4; on a Pi 3 it "struggles a little". — [GH](https://github.com/fetchai/carpark_agent)
- **Supervision PolygonZone occupancy fraction** (fraction of a zone covered by detections, using masks or rasterised boxes): requested 2026-09-01, still unmerged as of 2026-11-07. Useful for "how full is this 2W row". — [GH supervision#2524](https://github.com/roboflow/supervision/issues/2524)
- **Indian student repos (all demo-grade, none with field data)**:
  - [anil2k/smart-car-parking-yolov5](https://github.com/anil2k/smart-car-parking-yolov5) (93★)
  - [ankit1khare/Smart-Park-with-YOLO-V3](https://github.com/ankit1khare/Smart-Park-with-YOLO-V3) (70★)
  - [prajesdas/Smart-Parking-Space-Detector-using-YOLO-and-OpenCV](https://github.com/prajesdas/Smart-Parking-Space-Detector-using-YOLO-and-OpenCV) (20★)
  - [adarsh-rajj/ParkingManagementSystem](https://github.com/adarsh-rajj/ParkingManagementSystem): "managing the parking of two-wheelers at a university campus" (management software, no CV)
  - [neha-firdous/SMART-PARKING](https://github.com/neha-firdous/SMART-PARKING): 2W vs 4W classification, 2021
  - [Sonam-Angmo2005/Where-Did-I-Park](https://github.com/Sonam-Angmo2005/Where-Did-I-Park): QR-based two-wheeler locator, Nov 2026
- **Other campus repos**:
  - [nvnj/UTSAFindMySpot](https://github.com/nvnj/UTSAFindMySpot) (UTSA, Oct 2025)
  - [rugbyprof/Parking-Lot-Occupancy-Tracking](https://github.com/rugbyprof/Parking-Lot-Occupancy-Tracking) (Midwestern State, 2016–2019, abandoned)

**Datasets (Roboflow Universe search page, read via the built-in browser on 2026-11-28; licences not retrieved)**
- "Two Wheeler Parking Detection", Ramavaths Workspace: **11.7k images**, classes `Moving_Two_Wheeler` and `Parked_Two_Wheeler`. — [Roboflow](https://universe.roboflow.com/ramavaths-workspace-u0qnh/two-wheeler-parking-detection-hteof)
- "Two Wheeler Parking Detection", Sinduja Ramavath's Workspace: 3.2k images, same classes. — [Roboflow](https://universe.roboflow.com/sinduja-ramavath-s-workspace/two-wheeler-parking-detection-m9qse)
- "Two Wheeler Parking Project", Bindus Workspace: 3.59k images, classes `0, 1, 2, Moving_two_wheeler, Parked_Two_Wheeler`. — [Roboflow](https://universe.roboflow.com/bindus-workspace-ekev8/two-wheeler-parking-project)
- Other two-wheeler sets surfaced by search; sizes and licences unverified because pages returned 403:
  - [parking_system_twowheeler](https://universe.roboflow.com/shree-tz8hq/parking_system_twowheeler)
  - [motorcycle_parking_lot (Universitas Gadjah Mada)](https://universe.roboflow.com/universitas-gadjah-mada-uiyyk/motorcycle_parking_lot)
  - [Two wheeler detection](https://universe.roboflow.com/project-dg0wk/two-wheeler-detection-lp3jc) (classes include Indian scooter models such as Activa, Jupiter and Maestro, per the search snippet)
- **Kaggle**: no Indian or two-wheeler parking-occupancy dataset was surfaced (Q0).

**YouTube (all demo or tutorial; dates from watch-page `publishDate`)**
- **IIIT Bhopal Official**, "Smart Parking System | IoT-Based Smart City Project by IIIT Bhopal", 2026-05-07, 11 min, 821 views. The description lists real-time availability, automated entry/exit and pre-booking, and gives **no accuracy or deployment duration**. Classification: **demo**. — [YT pM6JhnGrUBE](https://www.youtube.com/watch?v=pM6JhnGrUBE)
- **Murtaza's Workshop**, "Parking Space Counter using OpenCV Python", 2021-12-26, 676k views. Classical fixed-ROI pixel counting, the dominant hobbyist template. **Demo** (one fixed clip). — [YT caKnQlCMIYI](https://www.youtube.com/watch?v=caKnQlCMIYI)
- **FREEDOM TECH**, "Real-time parking spot detection using YOLOv8", 2023-03-28, about 26k views. Code is sold via a paywall, with a "For Indian users: Pay directly via GPay" note. **Demo.** — [YT Y4pgAOcM3y0](https://www.youtube.com/watch?v=Y4pgAOcM3y0)
- **Ultralytics**, "How to Build a Parking Management System with Ultralytics YOLO26", 2026-04-23, about 1.8k views. Official tutorial; **no accuracy claim**. — [YT hsimB10D6Y0](https://www.youtube.com/watch?v=hsimB10D6Y0)
- **Arman Laliwala**, "AI Parking Management System | Parking Slot Detection...", 2025-10-28. Manual four-click slot annotation via `cv2.setMouseCallback` saved to JSON. **Demo.** — [YT kEMwHJqnm-0](https://www.youtube.com/watch?v=kEMwHJqnm-0)
- **Dr. Priyanto Hidayatullah**, "Empty Parking Spot Detection", 2026-08-30, 22 s clip, "You don't need sensors..." **Demo.** — [YT e_BH1E6uP20](https://www.youtube.com/watch?v=e_BH1E6uP20)
- **Labellerr AI**, "Fine-Tune YOLO for Car Parking Monitoring", about Nov 2025. Drone footage; same source as Reddit 1p8u9mw. — [YT CBQ1Qhxyg0o](https://www.youtube.com/watch?v=CBQ1Qhxyg0o)

**Indian college / university papers and synopses (classified)**
- **REVA RACE lab** (Bengaluru): entry/exit camera counting, "96.8% to 100%" on test video, no deployment. — [RACE lab](https://race.reva.edu.in/race-lab/smart-parking-solution-for-multi-building-campus)
- **Canara Engineering College** (KSCST 49th series): YOLO slot detection with reservation; synopsis only. — [KSCST PDF](https://kscst.org.in/spp/49_series/49s_spp/Exhibition_Synopsis/223_49S_BE_2386.pdf)
- **VES Mumbai "SmartPark AI"** (IRJET): YOLOv5 on CCTV with booking; paper only. — [Issuu/IRJET](https://issuu.com/irjet/docs/smartpark_ai)
- **Manipal University Jaipur** (proposal):
  - entry display counters plus RFID, sensors and cameras;
  - notes the university lacked marked bike-parking infrastructure.
  - Source: [Scribd](https://www.scribd.com/document/687456922/SSRN-id3563377-1) (search snippet)
- **Shodhganga** has two theses:
  - outdoor parking detection with SalNet+CNN — [handle 10603/327913](https://shodhganga.inflibnet.ac.in:8443/jspui/handle/10603/327913);
  - a Firefly-algorithm parking-search optimiser — [handle 10603/318513](https://shodhganga.inflibnet.ac.in:8443/jspui/handle/10603/318513).
  - Neither is a campus deployment.

### Inferences
- The Roboflow "Parked_Two_Wheeler / Moving_Two_Wheeler" datasets are the closest public data to UC's student rows, and they also encode the moving-versus-parked distinction the state machine needs.
  - Licence, source images (Indian? CCTV angle?) and label quality must be checked by a human before use, since dataset pages would not load here.
  - Expect domain gap. The DINO author found real images with augmentation did most of the work and synthetic data added about 1.6 points. UC will still need its own annotated basement frames.
- Parkit's "row calibration" plus the "ghost car per row" idea ([zjugmp](https://www.reddit.com/r/computervision/comments/zjugmp/comment/izwx4qa/)) gives a concrete, open design for **two-wheeler rows**:
  1. calibrate each row's usable length in the image;
  2. detect parked bikes along it;
  3. report free capacity as "approximately N more" with an error band.
  This avoids per-bike slots.
- Because no Indian university has published a live system, UC's ground-truth method and accuracy results would themselves be a useful open contribution. This matches the open-source decision.

### Gaps
- Licences, image sources and label quality of the Roboflow two-wheeler parking sets: unverified.
- Whether IIIT Bhopal's system is deployed beyond the video: unknown (description only).
- No Kaggle dataset could be checked.

---

## Q5. Committed position: lessons the UC design must absorb

### Takeaway
Ten lessons, with confidence levels, follow from this community sweep combined with round 1. The strongest are four:
- camera geometry caps achievable accuracy, and errors cluster on specific bays;
- per-bay state must be a hysteresis machine with an explicit UNKNOWN state;
- stale data must never reach the gate board;
- long-running software fails silently unless health is measured end-to-end.

### Cited Findings
1. **Camera geometry, not the model, sets the ceiling. Survey and cap bays per camera.**
   - Practitioners: CCTV at 3–8 m on a 5–15° angle works for "6-10 spots max" in an unobstructed side view ([Reddit oschzi3](https://www.reddit.com/r/computervision/comments/1u7qe13/comment/oschzi3/)).
   - YOLO-plus-IoU accuracy "drops off a cliff" at oblique angles ([Reddit p9rvfkn](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/p9rvfkn/)).
   - Seeed: ≤30 bays per camera ([Seeed](https://wiki.seeedstudio.com/solutions/edge-parking-occupancy/)). DeepParking (indoor): ≤5 per frame ([GH](https://github.com/DeepParking/DeepParking)).
   - **Confidence: high.** Independent practitioners agree, as does round 1's UNSW placement finding.
   - **What would overturn it:** a published low-angle basement deployment showing above 99% per-bay accuracy with 20+ bays per camera.
2. **Errors cluster on the same far or occluded bays.** Label them "unmonitored" at survey time instead of averaging them. Report false-free rate per bay and exact-count rate. — [Reddit p9y374s](https://www.reddit.com/r/computervision/comments/1wg6of9/comment/p9y374s/).
   - **Confidence: medium-high.** One detailed practitioner comment, consistent with the angle evidence.
   - **What would overturn it:** UC pilot data showing errors spread randomly across bays.
3. **Per-bay state machine: two-sided dwell, long confirmation before "free", and an explicit UNKNOWN or OCCLUDED state.** Detectors flicker on stationary cars, and Frigate refuses to smooth in core.
   - Evidence: the hysteresis and unknown-state advice ([Reddit p31e5dv](https://www.reddit.com/r/computervision/comments/1vkv8fq/comment/p31e5dv/)); the low-confidence stationary-car flicker ([Reddit njsjkmy](https://www.reddit.com/r/computervision/comments/1o85o6e/comment/njsjkmy/)); Frigate's count drops to 0 "for a second or two" ([GH frigate#10739](https://github.com/blakeblackshear/frigate/issues/10739)); night misses ([Reddit 1ro3lum](https://www.reddit.com/r/frigate_nvr/comments/1ro3lum/)).
   - **Confidence: high.**
   - **What would overturn it:** nothing plausible. Only the tuning values are open.
4. **Stale means unknown, everywhere, and the gate board must show it.**
   - Seeed turns bays "unknown" about 10 s after stream loss ([Seeed](https://wiki.seeedstudio.com/solutions/edge-parking-occupancy/)).
   - Chandigarh's screens were frozen ("never changed") or wrong ([inkl/TOI](https://www.inkl.com/news/paid-parking-across-chandigarh-fact-led-screens-lie); [Tribune](https://www.tribuneindia.com/news/chandigarh/now-get-occupancy-info-at-paid-parking-lots-in-chandigarh-before-entry-308270)).
   - **Confidence: high.**
5. **Assume software will fail silently, and monitor end-to-end freshness, not process liveness.**
   - MQTT never reconnects ([#24807](https://github.com/blakeblackshear/frigate/discussions/24807)).
   - A slow WebSocket client stalls every camera while the system reports healthy ([#24051](https://github.com/blakeblackshear/frigate/discussions/24051)).
   - Memory grows with offline cameras ([#24001](https://github.com/blakeblackshear/frigate/discussions/24001)).
   - ffmpeg/go2rtc hangs instead of exiting ([go2rtc#762](https://github.com/AlexxIT/go2rtc/issues/762)).
   - **Confidence: high.**
6. **Fan-out to web users must be isolated from the detection pipeline.** A slow consumer must never block state computation (same #24051 evidence). Scale the web tier separately, through a broker or SSE hub.
   - **Confidence: medium-high.** The evidence comes from Frigate's architecture, which is analogous to UC's, not identical.
7. **Two-wheelers: row or zone capacity plus ramp counts, not per-bike slots.**
   - No community or academic source shows field accuracy for dense parked two-wheelers (Q3/Q4 gaps; round 1 Q4).
   - The open row-calibration design ([Parkit](https://github.com/fikriaf/UPJ-Parking-Detection)) and the "ghost car per row" production anecdote ([Reddit izwx4qa](https://www.reddit.com/r/computervision/comments/zjugmp/comment/izwx4qa/)) support the row approach.
   - Candidate training data: [Roboflow Parked_Two_Wheeler sets](https://universe.roboflow.com/ramavaths-workspace-u0qnh/two-wheeler-parking-detection-hteof).
   - **Confidence: medium.**
   - **What would overturn it:** a UC pilot showing per-bike detection at or above 99% in the W-rows.
8. **Floor-mounted per-bay sensors are the fragile option. Prefer the existing cameras. If sensors are added, mount them on the ceiling and wire them.**
   - An HC-SR04 was fooled by rain, dirt and a leaf ([Reddit 1xmte2c](https://www.reddit.com/r/esp32/comments/1xmte2c/)).
   - Glued sensors fell off within weeks ([Philadelphia](https://phila.gov/media/20250106140146/Pilot-Eval-Report-_Final.pdf)).
   - First-generation ground-sensor durability ended deployments ([arXiv 2602.06517](https://arxiv.org/abs/2602.06517)).
   - **Confidence: medium-high.** The evidence is outdoor; a covered basement is gentler.
9. **The gate board is the primary interface in India's basements. Make value visible without an app.**
   - There is no mobile network in basement parking ([Reddit p5y1xhe](https://www.reddit.com/r/ahmedabad/comments/1vxy0up/comment/p5y1xhe/)).
   - Ahmedabad smart facilities are unused for lack of public response ([Construction World](https://www.constructionworld.in/amp/policy-updates-and-economic-news/smart-flap-parking-opens-on-ahmedabad-c.g.-road/96906)).
   - Sensors were removed for low app use ([ABC Action News](https://abcactionnews.com/news/region-pinellas/st-pete-beach-pulling-out-parking-space-sensors-citing-lack-of-use)).
   - **Confidence: medium.** UC's own basement signal has not been verified.
10. **Budget operations, not just build.** Accuracy upkeep is ongoing ("a full time DevOps team job", [Reddit nrad9dj](https://www.reddit.com/r/computervision/comments/1p8u9mw/comment/nrad9dj/)). Pilots die from funding loss and unmeasured goals ([arXiv 2602.06517](https://arxiv.org/abs/2602.06517)). Chandigarh boards rotted under contract ([inkl/TOI](https://www.inkl.com/news/paid-parking-across-chandigarh-fact-led-screens-lie)).
    - Plan for a named owner, a weekly audit, recalibration whenever a camera is touched, and the "week of recordings plus failure table" step before go-live ([Reddit p31e5dv](https://www.reddit.com/r/computervision/comments/1vkv8fq/comment/p31e5dv/)).
    - **Confidence: medium.** Vendor anecdotes and a city survey.

### Inferences
- These lessons do not change the round-1 architecture: DVR → restreamer → edge detector → per-bay state machine → MQTT/SSE → board and web app. They add hard requirements:
  - **a survey-time "unmonitored bay" label;**
  - **an UNKNOWN state end-to-end, through to the board;**
  - **freshness-based health checks with auto-restart;**
  - **slow-consumer isolation;**
  - **an ops owner and an audit routine.**
- The strongest falsifiable claim for the UC pilot is lesson 2 (errors cluster). If UC's first week of recordings shows errors concentrated on a few bays, the "unmonitored bay" approach is validated and the headline accuracy on monitored bays can be honest.

### Gaps
- None of the 10 lessons rests on a multi-month field study of low-angle basement CCTV. That evidence does not exist in any channel reached, and UC's pilot would be the first to produce it.
- The Indian lessons (basement signal, DVR heat, adoption) rest on one Reddit comment, a low-authority maintenance guide, and news reports. UC should verify on site: phone signal on B-1/B-2, DVR location and temperature, and UPS coverage.
