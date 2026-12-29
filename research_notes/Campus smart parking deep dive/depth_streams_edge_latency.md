# L3 depth locus: existing CCTV stream engineering, edge-compute sizing and the end-to-end latency budget

Prepared 2026-11-28 for the "Campus smart parking deep dive" (Ahmedabad University; UC basement B-1/B-2 first, then GICT open ground, BK in HL and SAS).

**Scope:**
- Audit locus L3 (`audit_evidence.md` §D.3), covering contradictions C7, C8, C11, C12, C16 and C20 and weak claims W9–W13.
- The coordinator's extra questions: recorder limits, decode economics, ramp fps, inference, central vs edge, latency budget, fan-out and VLAN, and power.

**Evidence-tag legend** (the same as the audit's):

| Tag | Meaning |
|---|---|
| [M] | Measured, independent or peer-reviewed |
| [V] | Vendor or vendor-run, including measured-by-vendor |
| [F] | Forum or field anecdote |
| [L] | Marketplace listing |
| [S] | Seen only in a search-engine extract; the page itself was not read |
| [C] | Colleague's PDF |
| [E] | This researcher's estimate |
| [D] | Arithmetic derived from tagged inputs |
| [A] | This researcher's reading; verify before relying on it |

Every number below carries one of these tags. Arithmetic is shown inline.

---

## Q0. Method, provenance and search log (read this first)

### Takeaway
The official and vendor sources were good:
- the NVIDIA Jetson Orin spec table;
- three Intel "Edge Software Device Qualification" (ESDQ) reports with measured decode channel counts on an N97, a Core Ultra 5 125U and an i7-13700TE;
- 2025 Hikvision Turbo HD DVR, Dahua XVR and CP Plus DVR datasheets read directly.

What is missing:
- No independent, published glass-to-glass latency measurement exists for Hikvision, Dahua or CP Plus recorders.
- No measured N100 decode-channel figure was found.
- Reddit could not be retrieved by any route.

### Cited Findings
- **Reddit was attempted twice and failed.** A `WebSearch` restricted to `reddit.com` returned "domains not accessible to our user agent". A `WebFetch` of `https://old.reddit.com/r/frigate_nvr/search.json?...` returned "unable to fetch from old.reddit.com". No Reddit content was used. Mirror hits (redlib) appeared in search results but were not used as evidence. — (tool outcomes, 2026-11-28)
- **The WebSearch budget for this turn was exhausted** after about 45 searches (a shared limit of 200 per turn across agents). The last two planned searches (MQTT LAN latency; India mobile-network latency) were not run. Those latency stages are therefore [E] and are flagged in Q12. — (tool outcome)
- **IPCamTalk could not be read.** It returned HTTP 403 on every fetch (the Hik-Connect K1 thread, the Dahua latency post), so IPCamTalk claims below are [S].
- **Other blocked pages:**
  - The Hikvision legacy PDF host failed DNS.
  - The Intel ESDQ landing page now redirects to a 404.
  - The Torrent Power GERC PDFs failed TLS verification.
- **Adversarial searches run (all four that the audit suggested):**
  - "Jetson Orin Nano multiple RTSP streams decode bottleneck"
  - "Hikvision DVR RTSP latency seconds delay"
  - "go2rtc added latency restream"
  - "N100 quicksync how many 1080p streams frigate"
  - Each surfaced counter-evidence, cited in Q2, Q3 and Q9.
- **No personal names, emails or university identifiers were used in any query.** All fetched content was treated as data.

### Inferences
- Because no recorder-latency measurement exists publicly, the on-site stopwatch test (Q13) is the *only* way to put a number on the "DVR buffering" stage. This is not a research gap that more searching would close.

### Gaps
- Reddit practitioner opinion (r/frigate_nvr, r/homeassistant, r/hikvision, r/computervision) is still missing. Next route: a human opens old.reddit.com in a browser.
- MQTT LAN latency and Indian 4G/5G RTT were not searched (budget exhausted).

---

## Q1. What do the likely UC recorders actually deliver? (main vs sub-stream, codecs, session and bandwidth limits, GOP, Hik-Connect, ONVIF)

### Takeaway
On every *analog-class* recorder family (Hikvision Turbo HD, Dahua XVR, CP Plus UVR), even the 2025 models, the sub-stream is capped at **WD1/D1/CIF**:
- WD1 is 960×576;
- D1 is 704×576;
- CIF is 352×288.

Sub-streams sometimes run at only 1–7 fps. That is too coarse for far bays and two-wheelers, so analytics will usually need the **main stream**.

The binding limits are the recorder's **total network bandwidth** (Dahua XVR 64 Mbps out; Hikvision Turbo 128 Mbps total) and **Security's own mobile viewing**. The nominal "128 remote connections" is not the constraint.

The main-stream frame rate is often already low on budget DVRs (CP Plus and Dahua at 15 fps on most channels). Hikvision 16-channel DVRs run 1080p at 25 fps, which is the expensive case to decode.

### Cited Findings

**Hikvision Turbo HD analog DVR (2025 datasheet, iDS-7216HUHI-M2/P, V4.71.000, 11 Feb 2025), read directly [V]**
- Sub-stream: "WD1/4CIF/CIF@25 fps (P)/30 fps (N)".
- Main stream: "8 MP@8 fps/…/4 MP@15 fps/…" and "1080p/720p/WD1/4CIF/VGA/CIF@25 fps (P)".
- Codecs: "H.265 Pro+/H.265 Pro/H.265/H.264+/H.264".
- Video bitrate: "32 Kbps to 10 Mbps".
- Network: "Total Bandwidth 128 Mbps"; "Remote Connection 128"; protocol list includes "Hik-Connect" and "ONVIF".
- One 1 GbE port.
- Consumption: "≤ 20 W (without HDD)".
- Source: [Hikvision datasheet PDF](https://assets.hikvision.com/prd/normal/all/doc/m000058150/Datasheet-of-iDS-7216HUHI-M2_P_V4.71.000_20250211.pdf)

**Older Hikvision Turbo HD DVRs (DS-7200HUHI-K2 series, 2021) [V/S]**
- Remote connections "32 64 128" by channel count.
- Sub-stream WD1/4CIF/CIF@25 fps.
- Source: [Datasheet DS-7200HUHI-K2 V4.25](https://descargas.fiesa.com.ar/descargas/Hikvision/Manuales/Datasheet-of-DS-7200HUHI-K2_V4.25.000_20210224.pdf); [Hikvision US DS-72xxHUHI-Kx](https://us-legacy.hikvision.com/sites/default/files/data_sheet/ds-72xxhuhi-kx_080520na_0.pdf)
- A Hikvision Vietnam page says analog channels support "H.265/H.264 for the sub-stream" [S]. — [hikvision.vn](https://hikvision.vn/?p=7472)

**Dahua XVR5108HS-I3 (current product page) [V]**
- Sub stream: "D1/CIF@(1 fps–15 fps);".
- Main stream: channels 1–2 4M-N/1080p up to 25/30 fps, but "others 4M-N/1080p@(1 fps–15 fps)".
- Codecs: "AI Coding; Smart H.265+; H.265; Smart H.264+; H.264".
- RTSP and "ONVIF 24.06 (Profile T; Profile S; Profile G)".
- "outgoing bandwidth: 64 Mbps".
- The page states no user-connection limit.
- Source: [Dahua XVR5108HS-I3](https://www.dahuasecurity.com/products/HDCVI-Recorders/5MP-Value1080p-Series/XVR5108HS-I3=V3)

**CP Plus CP-UVR-0801E1-CV4 (8-ch 1080N DVR datasheet), read directly [V]**
- Main Stream: "the 1st channel 1080N/720P(1~25/30fps), others 1080N/720P(1~15fps)".
- Sub stream: "CIF/QCIF (1~7fps)".
- "Bit Rate 32 kbps–4096 kbps per channel".
- Codecs: "Instastream/H.265/H.264+/H.264". ONVIF logo present.
- Mobile apps: iCMOB/gCMOB.
- Source: [CP Plus datasheet](https://cpplusworld.com/prodassets/datasheet/CP-UVR-0801E1-CV4.pdf)
- Other CP Plus sheets give sub-streams of 960H at 1–15 fps (UVR-0801L1-4KV2) and "Max User Access 128 users" [S]. — [CP-UVR-0801L1-4KV2](https://cpplusworld.com/prodassets/datasheet/CP-UVR-0801L1-4KV2.pdf); [CP-UVR-1601L2-4KI2](https://www.cpplusworld.com/prodassets/datasheet/CP-UVR-1601L2-4KI2.pdf)

**Hikvision IP NVR (DS-7616NI-K2 class) [L/S]**
- "Incoming Bandwidth 160 Mbps and Outgoing Bandwidth 160 Mbps"; "Remote connection: 128". Sources are a tender document and a Newegg listing.
- The 4G variant drops to 80 Mbps out and 32 connections.
- Source: [Hikvision DS-7616NXI-K2/16P(E) datasheet](https://assets.hikvision.com/prd/normal/all/doc/m000170624/DS-7616NXI-K2-16PE_Datasheet_20250716.pdf); [Hikvision MY DS-7616NI-K2/4G](https://www.hikvision.com/my/products/IP-Products/Network-Video-Recorders/Special-Series/ds-7616ni-k2-4g)

**Session limits in practice [F/S]**
- An IPCamTalk user with a DS-7616NI-Q2 NVR found no documented maximum and no setting for it.
- A use-ip forum post says a camera datasheet listed **six simultaneous connections**, and every main-stream viewer (DVR, iVMS, Hik-Connect, browser) counts toward it.
- Source: [IPCamTalk](https://ipcamtalk.com/goto/post?id=620174); [use-ip forum](https://forum.use-ip.co.uk/forum/goto/post?id=44899)

**Hik-Connect conflict [S]**
- The IPCamTalk warning for the K1 platform (DS-7204/7208HGHI-K1, HiLook 104G/108G-K1): Hik-Connect opens the sub-stream, and an RTSP/iVMS pull of the main stream can make Hik-Connect viewing fail ("hardware limitation"). The page returned 403, so this is snippet-only.
- Hikvision's FAQ: the main stream is what the recorder writes to HDD, and the sub-stream is for remote and mobile viewing.
- Source: [IPCamTalk K1 thread](https://www.ipcamtalk.com/threads/hikvision-ds-7204hghi-k1-7208hghi-k1-hilook-104g-k1-108g-k1.58690); [Hikvision FAQ](https://us-legacy.hikvision.com/en/faq)

**GOP / I-frame interval**
- Changing the main-stream I-frame interval changes Security's recordings.
- Selecting H.264+/H.265+ greys out the I-frame-interval field because the codec manages it [F/S]. One guide recommends an I-frame interval of 50 for Hikvision and OEMs [F/S].
- Source: [securitycamcenter.com](https://securitycamcenter.com/i-frame-interval-security-camera-systems/); [Blue Iris forum](https://www.bensoftware.com/forum/discussion/comment/10349/)
- Hikvision's H.265+ white paper (snippet) [S]:
  - "I-frames pop up every few seconds";
  - H.265+ uses a background-frame plus refresh (R-)frame structure, where R-frames serve random access;
  - average bitrate is "about 32.4%" of H.265.
- Dahua's Smart H.265+ uses a *dynamic* GOP that inserts I-frames on scene change [S].
- Source: [Hikvision H.265+ technical article](https://www.hikvision.com/hk/newsroom/latest-news/2017/h-265--takes-video-surveillance-to-the-4k-era)

**Frigate camera docs (first-round note) [V-community]**
- Hikvision RTSP paths `/Streaming/Channels/101` (main), `102` (sub), `103` (third).
- Dahua `subtype=0/1`.
- H.265 on both streams can cause green or failed frames. The fix is H.264 or transcoding.
- Frigate suggests "I-frame interval equal to fps" for stability.
- Source: [Frigate camera-specific docs](https://docs.frigate.video/configuration/camera_specific)

### Inferences
- **The C8 "DVR vs NVR" question changes the design, but the datasheets now bound both cases [A]:**
  - *If UC is analog (Turbo HD / XVR / UVR):* the main stream is 1080p@25 (Hikvision) or 1080N/1080p@15 (CP Plus, Dahua non-first channels). The sub-stream is ≤WD1 and possibly ≤7 fps.
  - *If UC is an IP NVR:* camera sub-streams are set per camera and are often 640×360–720p (camera-dependent; not verified here). Main streams may be 2–4 MP at 25 fps, which is the heaviest decode case.
- **The DVR's network budget is the real "session limit" [D].**
  - 20 main streams × 4 Mbps (CP Plus per-channel cap) = 80 Mbps. That is 63% of a Hikvision Turbo DVR's 128 Mbps "total bandwidth".
  - On a Dahua XVR, 64 Mbps outgoing means roughly 16 × 4 Mbps main streams at most.
  - Pulling every channel's main stream could therefore starve Security's remote viewing. go2rtc's single session per channel is mandatory, not optional.
- **Ask Security to make no stream setting changes in Phase 1 except, at most, the sub-stream I-frame interval.** Sub-stream changes don't touch recordings, but they may affect Hik-Connect smoothness. Main-stream I-frame changes alter recording storage (shorter GOP means more bitrate) and need Security sign-off.
- **"+" codecs (H.264+/H.265+/Smart H.265+) make keyframe cadence unpredictable.** For keyframe-only sampling (Q3), the analytics stream should be plain H.264/H.265 with a fixed I-frame interval. Whether ffmpeg flags Hikvision R-frames as keyframes is unknown; test it in Q13.

### Gaps
- UC's actual recorder make, model and firmware (pending inventory B). Everything above is a family envelope.
- No CP Plus or Dahua document states how many concurrent RTSP sessions the DVR serves, or what its mobile apps pull.
- Hikvision IP-camera sub-stream maxima were not re-verified (first-round only).
- No source confirms whether Hikvision Turbo DVR web UIs expose an I-frame-interval field on analog channels.

---

## Q2. What RTSP/glass-to-glass latency has been measured, and what do restreamers (go2rtc/MediaMTX) and GOP length add?

### Takeaway
No vendor publishes recorder latency, and no controlled measurement exists for Hikvision, Dahua or CP Plus DVRs. User reports cluster around **1–3 s on a LAN** with ordinary players, and up to 10–15 s in bad setups [F].

Axis's whitepaper attributes most of that to the *client's play-out buffer* ("even up to several seconds") [V]. An analytics client that disables buffering avoids that buffer.

Restreamers copy packets without re-encoding. The only measured restream numbers are for WebRTC output (about 40–200 ms) [S/F], not RTSP-to-RTSP. Treat the DVR stage as **unknown, probably 0.3–1.5 s [E]**, and measure it on day one.

### Cited Findings
**Axis whitepaper on latency components [V]** — [Axis whitepaper](https://whitepapers.axis.com/en-us/latency-in-live-network-video-surveillance)
- Camera processing and encoding "can be under 50 ms" but is "more commonly a few hundred ms".
- Capture is up to 33.3 ms at 30 fps.
- Frame buffers add up to about 33–40 ms.
- A LAN adds "only a few ms".
- The decoder must "buffer at least one frame".
- HDMI transfer adds about 10 ms; monitor refresh 17–20 ms.
- The client receive buffer is where "the latency is most affected, even up to several seconds".
- Its one worked example measured about 160 ms end to end.

**Hikvision via RTSP, forum reports [F/S]**
- About "1-2 second delay" on a LAN.
- "2-3 seconds" in a Home Assistant thread.
- A monitoring-service forum says Hikvision is "10-15 seconds" against about 5–6 s for Dahua/Amcrest, blaming the playing device.
- Sources: [HA thread p.3](https://community.home-assistant.io/t/why-are-ip-cameras-so-slow-in-frontend/194953?page=3); [HA thread p.2](https://community.home-assistant.io/t/why-are-ip-cameras-so-slow-in-frontend/194953?page=2); [Monocle forum](https://forum.monoclecam.com/post/731)

**go2rtc [V-project claim]**
- The README claims "zero-delay for many supported protocols (lowest possible streaming latency)".
- It transcodes "only if necessary via FFmpeg"; MIT licence. — [go2rtc README](https://github.com/AlexxIT/go2rtc)
- The Frigate restream docs say "Some cameras only support one active connection" and the feed "is copied from the original video feed directly to avoid re-encoding". — [Frigate restream docs](https://docs.frigate.video/configuration/restream)

**MediaMTX [S, unverified]**
- One write-up measured about 40 ms (WebRTC) and about 772 ms (LL-HLS) on a LAN.
- A Pi 5 comparison found about 200 ms via WebRTC against "1.3-1.4 seconds" for VLC playing the RTSP output, which is mostly player buffering.
- Sources: [computingforgeeks](https://computingforgeeks.com/?p=180693); [Hackster Pi 5 latency comparison](https://www.hackster.io/eugene-tkachenko/comparing-video-stream-latencies-raspberry-pi-5-camera-v3-6c0ee4)

**Adversarial: latency that grows over time [F]**
- A Home Assistant user saw go2rtc/Frigate delay grow "up to 20 seconds".
- The same thread notes HA used HLS, while the WebRTC card showed no delay after restart.
- So the viewing path, not go2rtc's restream, was the suspect. — [HA thread](https://community.home-assistant.io/t/20s-delay-between-two-cameras-reolink-frigate-go2rtc/628075)

**Adversarial: a misconfigured analytics pipeline [F]**
- On a Jetson Orin NX with 8 RTSP feeds and DeepStream 7.1 + YOLO11, a user saw about 15–20 s from source to output.
- The NVIDIA moderator called the `batched-push-timeout` value "wrong" and recommended 1,000,000/max_fps (40,000 for 25 fps).
- Source: [NVIDIA forum](https://forums.developer.nvidia.com/t/jetson-orin-nx-16gb-deepstream-7-1-ultralytics-yolo11-20-25-second-latency-between-the-source-rtsp-feeds-and-the-processed-output/352357)

**Prior measured end-to-end figures (first-round sources)**
- SJSU: about 10 s Pi→TX2 transmission delay [M].
- A Pi-4-class inference p50 of 195 ms, p95 about 400 ms [M].
- Sources: [SJSU/first-round prior-art note](https://github.com/blakeblackshear/frigate) (see `prior_art_open_source.md`); [PMC12656557](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/)

**Stopwatch method caveats [F/S]**
- IPVM's camera-latency test used a stopwatch. Commenters noted that 1/10-s granularity allows about 3 frames of error and recommended 1/100 s.
- Source: [IPVM report 4278](https://ipvm.com/reports/4278)

### Inferences
- **How GOP enters latency [A]:**
  - With *full decode*, GOP length adds latency only at (re)connect: the decoder waits up to one GOP for the first keyframe (2 s at a GOP of 50 at 25 fps).
  - With *keyframe-only sampling*, the sample interval equals the GOP. The extra delay before an event is first seen averages GOP/2 and is at most one GOP. That is 0.5/1 s for a 1 s GOP, or 1/2 s for a 2 s GOP.
- **The colleague's mock "Updated 5 s ago" [C] and the report's "DVR 0.5–2 s" [E] are both unmeasured.** Since forum reports of seconds are dominated by player buffers, an analytics consumer will likely see 0.3–1.5 s from the DVR [E].
- That consumer is FFmpeg/GStreamer with `-fflags nobuffer -flags low_delay` / `rtspsrc latency=0`, TCP transport and frame-age logging.
- Even 1.5 s is small next to the free-confirmation window (Q12).

### Gaps
- No published measured latency for any Hikvision, Dahua or CP Plus DVR. It must be measured (Q13).
- No isolated measurement of go2rtc's added delay for RTSP→RTSP.
- No data on analog DVR encode latency (camera to DVR encoder).

---

## Q3. Decode economics: keyframe-only decoding, hardware decode capacity (Jetson, Intel Quick Sync, AMD, CPU, Pi 5), and whether the colleague's "8 GB desktop" claim holds

### Takeaway
1. **Jetson Orin Nano decode is officially 11 × 1080p30 H.265**, about 330 frames/s of 1080p [V].
2. **Intel's N-series and Core iGPUs decode several times more in measured Intel ESDQ runs** [V, measured by an integrator]:
   - N97: **42 × 1080p30 H.265**;
   - Core Ultra 5 125U: 54;
   - i5-12400 (reference): 55;
   - i7-13700TE: 104.
3. **Keyframe-only decoding** (`-skip_frame nokey` in FFmpeg, `skip-frames=2` on Jetson's `nvv4l2decoder`) cuts decode work by roughly 10× [E] at a 1 s GOP. It makes 20+ bay cameras cheap on *any* of these boxes.
4. **The colleague's "8 GB desktop handles 10–20 streams at 1–2 fps" holds under stated conditions:** an Intel iGPU, or keyframe-only/sub-stream ingest, plus small models. It **does not hold** for CPU-only full-rate decode of 1080p main streams, or once 10–15 fps ramp cameras are added to an older iGPU.

### Cited Findings

**NVIDIA official spec table, Jetson Orin [V]**
- The Orin Nano decode row is "1x 4K60 (H.265) 2x 4K30 (H.265) 5x 1080p60 (H.265) 11x 1080p30 (H.265)".
- Encode is "1080p30 supported by 1-2 CPU cores", i.e. no NVENC.
- The adjacent rows give "18x 1080p30 (H.265)" (Orin NX 16 GB, matching the datasheet as quoted on the NVIDIA forum) and 22–23× for AGX Orin.
- Orin Nano Super / 8 GB: 67 TOPS, "7W - 15W - 25W".
- Source: [NVIDIA Jetson Orin specs](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/); [NVIDIA forum, Orin NX 18×1080p30](https://forums.developer.nvidia.com/t/orin-nx-16gb-nvdec-capacity-for-4x-2560x1440-h-265-streams-and-super-mode-impact/380328)
- *Page caveat:* the table is flattened, and the row-to-module mapping is the fetch tool's inference. The 11× row is consistent with the Orin Nano datasheet extract that the audit found.

**NVIDIA staff [V]**
- "Maximum frequency of NVDEC is same in different power modes." So the Super mode does **not** raise decode capacity.
- The scaling rule they gave: 4K30 capacity covers 4 × 2560×1440 at 20 fps.
- On the Orin Nano: "There is no hardware encoder in Orin Nano".
- Sources: [NVIDIA forum 380328](https://forums.developer.nvidia.com/t/orin-nx-16gb-nvdec-capacity-for-4x-2560x1440-h-265-streams-and-super-mode-impact/380328); [NVIDIA forum 373569](https://forums.developer.nvidia.com/t/high-cpu-usage-on-orin-nano/373569)

**Adversarial: Jetson in practice [F/S]**
- An Orin Nano with 6 RTSP sources showed "NVDEC fluctuates 8-86% (bursty…)". [NVIDIA forum 373569](https://forums.developer.nvidia.com/t/high-cpu-usage-on-orin-nano/373569)
- An Orin Nano 8 GB DeepStream user could not go past 14 streams [S]. [NVIDIA forum](https://forums.developer.nvidia.com/t/cant-able-able-run-more-than-12-stream-in-deepstream/233718)
- On Orin AGX/NX with JetPack 6, the 9th RTSP stream in one process crashed (host1x channel error). NVIDIA's workaround was to "create multiple processes" [S]. [NVIDIA forum 337237](https://forums.developer.nvidia.com/t/orin-agx-jetpack-6-nvdec-limitation/337237)

**Jetson keyframe/reference-only decode [V]**
- DeepStream's `nvv4l2decoder` supports `skip-frames` (1 = reference only; 2 = key frames only).
- NVIDIA staff: "In theory, the skip-frames=2 will result in lower overall load." No measurement was given.
- Source: [NVIDIA forum 313661](https://forums.developer.nvidia.com/t/h265-decoding-reference-only-frames-to-reduce-load/313661)

**FFmpeg keyframe-only [F/S]**
- An FFmpeg trac answer: "-skip_frame nokey" decodes only keyframes, whereas the select filter "works after decoding so all frames have to be decoded". [FFmpeg trac #2656](https://trac.ffmpeg.org/ticket/2656)
- Caveat [S]: for some H.264 open-GOP streams it keeps only IDR frames (4 keyframes vs 45 I-frames in one ticket). [FFmpeg-trac #8820](https://lists.ffmpeg.org/pipermail/ffmpeg-trac/2020-July/055327.html)
- A Node-RED user on a Pi 4 ran `-skip_frame nokey -i <rtsp> -vsync 0 -f image2pipe` at "around some 10%" CPU on a low-resolution test stream [F].
  - A 4K@15 user abandoned multi-stream I-frame extraction.
  - The thread's advice: "Always better to use the lower resolution/fps stream".
  - Source: [Node-RED forum](https://discourse.nodered.org/t/high-cpu-usage-when-extracting-i-frames-from-an-rtsp-stream/64034)
- Frigate always decodes full streams (for motion detection), so it cannot use keyframe-only mode. [Frigate CPU troubleshooting](https://docs.frigate.video/troubleshooting/cpu)

**Intel ESDQ measured decode, iGPU, "max number of streams decoded at 30 FPS" [V, measured by Premio with Intel's ESDQ tool]**
- **Intel N97 (Alder Lake-N, UHD):**
  - "h265 | 2Mbps | 1080p@30 | N/A | 42". SoC about 8.3 W during the test.
  - "h264 | 4Mbps | 1080p@30 | N/A | 33".
  - Reference i5-12400: 55 / 43.
  - Source: [Premio ESDQ report, N97](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/CT-DAL01/report_2025-09-19_15-20-21.html)
- **Intel Core Ultra 5 125U:**
  - 1080p30 H.265: 54. H.264: 39.
  - 4K30 H.265: 25.
  - About 15 W SoC.
  - Source: [Premio ESDQ report, 125U](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/BCO-500-MTL-125U/BCO-500-MTL-125U.html)
- **i7-13700TE (UHD 770):**
  - 1080p30 H.265: 104. H.264: 83.
  - Reference i7-1360P: 108 / 87.
  - Source: [Premio ESDQ report, 13700TE](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/RCO-6000-RPL/report_2025-09-19_15-07-33.html)
- **Benchmark definition [S]:** "max number of streams that can be decoded at 30 FPS". The landing page has since moved (404). [Intel ESDQ AI Box](https://www.intel.com/content/www/us/en/developer/articles/technical/edge-software-device-qualification-aibox.html)

**Intel N100 [F]**
- No ESDQ decode figure was found.
- A Jellyfin hardware-acceleration benchmark gist on an N100 (jellyfin-ffmpeg 7.0.2):
  - qsv-hevc 1080p→1080p *transcode* ran about 56 fps with one worker; qsv-h264 about 88 fps;
  - cpu-hevc 1080p about 4.9 fps.
  - These are transcodes (decode + scale + encode), so they are *lower bounds* on decode.
  - Source: [gist (Jellyfin HWA benchmark on N100)](https://gist.github.com/mrkz/e85c39fcce0c79c75cb42629ce53deee)
- HA users report "many users run frigate on intel celeron n100 with 8-10 cameras" [F]. [HA forum](https://community.home-assistant.io/t/frigate-is-using-more-than-90-cpu/665276)

**Adversarial: Intel iGPU stability [F]**
- Several N100/N150 users on Home Assistant OS report VAAPI/QSV acceleration dropping to 0% ("It constantly shows 0% usage") after about 2 hours, needing a reboot.
- The leads were the Frigate 0.15 ffmpeg-7 change, the QSV preset, or ffmpeg 5.0. No maintainer confirmed a root cause.
- Separately, Frigate notes that the bundled `intel_gpu_top` reports 0% on Alder Lake-N even when decode works.
- Sources: [HA thread](https://community.home-assistant.io/t/vaapi-on-n100-stops-working-after-2-hours-requires-reboot/844954); [Frigate discussion #16609](https://github.com/blakeblackshear/frigate/discussions/16609)

**Frigate hardware-decode docs [V-community]**
- VAAPI handles both H.264 and H.265, and there is a separate `preset-intel-qsv-h265`.
- "Frigate can utilize modern AMD integrated GPUs … using VAAPI" (needs `LIBVA_DRIVER_NAME=radeonsi`).
- Jetson: "the Orin Nano has no video encoder" but the image "will still allow hardware decoding".
- The docs give no camera counts for any decoder.
- Source: [Frigate video decoding](https://docs.frigate.video/configuration/hardware_acceleration_video)

**Raspberry Pi 5 [S]**
- H.264 decode is software-only ("there's only a hardware decoder for HEVC (H.265)"). An HEVC stateless V4L2 driver was being upstreamed in 2025–26.
- Sources: [Jeff Geerling](https://www.jeffgeerling.com/blog/2024/can-raspberry-pi-5-handle-4k/); [LKML HEVC driver patch](https://lkml.iu.edu/2602.3/07799.html)

### Inferences

**Decode capacity table (1080p-equivalent frames/s). Use ≤60% for sizing [D]:**

| Device | H.265 1080p30 streams | ≈ fps of 1080p | 60% budget | Tag |
|---|---|---|---|---|
| Jetson Orin Nano / Nano Super | 11 | 330 | ~200 | [V] official |
| Jetson Orin NX 16 GB | 18 | 540 | ~320 | [V] official |
| Intel N97 iGPU | 42 (H.264: 33) | 1,260 (990) | ~750 | [V] measured |
| Intel N100 iGPU | not measured. Estimate ≈ N97 × (750 MHz ÷ 1.2 GHz max GPU clock) ≈ 26 | ≈ 790 | ~470 | [E] ([A]: verify the clocks on ark.intel.com) |
| Intel Core Ultra 5 125U | 54 (39) | 1,620 (1,170) | ~970 | [V] measured |
| Intel i5-12400 (UHD 730) | 55 (43) | 1,650 (1,290) | ~990 | [V] ESDQ reference |
| Intel i7-13700TE / i7-1360P | 104–108 (83–87) | ~3,100 | ~1,900 | [V] measured / reference |
| Raspberry Pi 5 | H.265 hardware only; H.264 runs on the CPU | — | not recommended for >4 streams | [S] + [E] |
| CPU-only x86 | no measurement found | — | benchmark | Gap |

- **Keyframe-only cost model [E]:**
  - Decoded frames per second = cameras ÷ GOP seconds. An I-frame costs roughly 2–3× a P-frame to decode (an assumption: I-frames carry all intra data).
  - So 20 cameras at a 1 s GOP ≈ 20 I-frames/s ≈ 40–60 "1080p-P-equivalent" fps.
  - Full decode of the same 20 × 1080p25 = 500 fps.
  - That is a **≈ 8–12× reduction**.
- **Keyframe-only resolves the audit's §A.3.3 conflict** ("transitioning bays at 2–5 fps" vs keyframe-only):
  - At a 1 s GOP, keyframe-only already gives 1 sample/s per camera.
  - A 6–10 s free-confirmation window then sees 6–10 samples, so no dynamic switch to full decode is needed.
  - At the Hikvision default GOP of about 50 (2 s) it gives 0.5 sample/s: 3–5 samples in a 6–10 s window, which is weaker.
  - **Request:** a 1 s I-frame interval on the stream used, or accept 0.5 fps.
- **Where the colleague's claim holds:** it holds on decode if the 8 GB desktop is an Intel CPU of 7th generation or later (HEVC 8-bit Quick Sync) with the iGPU enabled [A]. Even 20 full-rate 1080p25 H.265 main streams (500 fps) sit at about 30% of an i5-12400-class iGPU.
- **Where it holds regardless of CPU:** it holds with keyframe-only or sub-stream ingest. Decode drops to 20–135 fps (see Q11), which is plausible on any modern 4-core CPU [E; must be benchmarked].
- **Where it fails:**
  - CPU-only full-rate decode of 10–20 × 1080p25 H.265 (250–500 fps of HEVC in software). The N100 CPU transcoded HEVC 1080p at only ~4.9 fps; the encode dominates that figure, but it warns against software HEVC [F].
  - Any box where inference (Q4) rather than decode becomes the bottleneck once ramps are added.
- **RAM: 8 GB is enough [D].**
  - A 1080p NV12 surface is 1920×1080×1.5 ≈ 3.1 MB.
  - About 16 surfaces per stream ≈ 50 MB per stream, so 20 streams ≈ 1 GB.
  - Models take 0.1–0.5 GB; OS and services 1–2 GB.
- **Jetson process layout:** run at most ~8 decode streams per process, or one process per camera group, to avoid the host1x failure reported at the 9th stream.

### Gaps
- No measured `-skip_frame nokey` decode throughput (fps or CPU%) for N × 1080p H.265 RTSP on any device.
- Whether `-skip_frame` works with FFmpeg's QSV decoders (`hevc_qsv`) or only with native decoders plus VAAPI hwaccel is unknown. Test it.
- No published Orin Nano **H.264** decode stream count was found on the NVIDIA page (H.265 rows only).
- No N100 ESDQ report; no AMD (Ryzen iGPU VCN) multi-stream measurement; no CPU-only software-decode fps per core for 1080p HEVC.
- Mini-PC prices for 12th/13th-gen i5 and Core Ultra in India were not found. N150 16 GB listings are ₹31,999 [L/S] ([Smartprix](https://www.smartprix.com/computers/mini-type)); imported Beelink N150 units ₹48–50k [L/S] ([Ubuy](https://www.ubuy.co.in/productde/IEUUENZ5M-beelink-eq12-business-mini-pc-intel-4-core-n100-processor-16gb-ddr5-500g-ssd-4k-dual-hdmi2-0-2-4g-5g-wifi-usb-3-0-type-c-dual-gigabit-ethernet)); used mini PCs ₹11–30k [L/S] ([TechEnclave](https://techenclave.com/market/price-guide/complete-computer-systems/mini-pcs-nucs-barebones)).

---

## Q4. Inference throughput: YOLO26/YOLO11/RF-DETR/D-FINE small models on these devices (TensorRT, OpenVINO, Hailo); crops vs full frames

### Takeaway
- **The Jetson Orin Nano Super is the inference winner per rupee.**
  - YOLO26s TensorRT FP16 runs at 7.17 ms (≈139 img/s); INT8 at 5.25 ms [V, excluding pre/post].
  - RF-DETR-Base runs at 14.8 ms FP16 [V].
- **Intel iGPUs are much slower at inference.**
  - N97: 29 img/s for YOLOv8s INT8.
  - i5-12400 (reference): ≈48 img/s.
  - Core Ultra 5 125U: 68 img/s, plus an NPU.
  - i7-1360P (reference): ≈102 img/s.
  - All [V].
- **Hence the trade-off:** Intel decodes 4–5× more than the Orin Nano, while the Orin Nano infers about 3–5× more than the N-series.
- **Bay occupancy at 1 fps is light** (20 inferences/s for 20 cameras). **Ramp cameras at 10–15 fps are what load the accelerator.**

### Cited Findings
- **Ultralytics, Jetson Orin Nano Super (Ultralytics 8.4.33, 640 px, inference only) [V]:** — [Ultralytics Jetson guide](https://docs.ultralytics.com/guides/nvidia-jetson/)
  - YOLO26n: TensorRT FP16 4.57 ms (mAP 0.480), INT8 3.80 ms.
  - YOLO26s: FP16 7.17 ms (mAP 0.565), INT8 5.25 ms (mAP 0.547).
  - Inference time "does not include pre/post-processing".
  - The guide has no YOLO11 rows.
- **Third-party Orin Nano Super, YOLOv8n MAXN_SUPER (first-round) [M-F]:** about 225 FPS TRT FP16; about 286 FPS INT8. — [jetson-orin-nano-benchmarks](https://github.com/hokwangchoi/jetson-orin-nano-benchmarks)
- **Adversarial [F]:** one user saw weak YOLO11n TensorRT performance on the Orin Nano Super. — [NVIDIA forum 318862](https://forums.developer.nvidia.com/t/low-performance-jetson-orin-nano-super/318862)
- **RF-DETR [S/V]:**
  - RF-DETR-Base on the Orin Nano Super: TensorRT FP16 14.83 ms; Embedl INT8 11.77 ms. GPU compute only, measured with trtexec. [Embedl RF-DETR base](https://huggingface.co/embedl/rf-detr-base)
  - RF-DETR-Nano on the Orin NX 16 GB, 384 px FP16: 7.6 ms (132 img/s), and 6.0 ms with MAXN SUPER on JetPack 7.2. [Roboflow blog](https://blog.roboflow.com/rf-detr-for-the-edge/); [Roboflow DeepStream](https://blog.roboflow.com/rf-detr-nvidia-deepstream/)
- **Intel ESDQ, OpenVINO INT8 on iGPU (throughput, img/s) [V, measured]:**
  - N97: YOLOv8s 29.28 (reference i5-12400: 47.7); YOLOv5s 51.6. Package power about 12 W.
  - Core Ultra 5 125U: YOLOv8s 67.7; YOLOv5s 171 (GPU) and 114 (NPU).
  - i7-13700TE: YOLOv8s 49.6 (reference i7-1360P: 102).
  - Sources: [N97](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/CT-DAL01/report_2025-09-19_15-20-21.html); [125U](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/BCO-500-MTL-125U/BCO-500-MTL-125U.html); [13700TE](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/RCO-6000-RPL/report_2025-09-19_15-07-33.html)
- **Intel ESDQ full pipelines (decode + YOLOv5s-416 + compose), N97 [V]:**
  - 8 AI channels at 1080p@20–30 with YOLOv5s; 3 channels with YOLOv5m.
  - Adding an EfficientNet-B0 classifier per detection cut the i7-13700TE from 9 to 2 channels (Smart NVR at 20 fps).
  - Source: same reports as above.
- **Frigate inference table [V-community]:** — [Frigate hardware](https://docs.frigate.video/frigate/hardware)
  - "Intel N100 | ~ 15 ms | s-320: 30 ms" (MobileNetV2, YOLOv9-s at 320). The N100 "can only run one detector instance".
  - Iris Xe: YOLOv9 t-320 6 ms, s-320 8 ms, RF-DETR 320-n 33 ms.
  - Intel NPU: s-640 30 ms, RF-DETR 320-n 40 ms.
  - Hailo-8L: YOLOv9-tiny-320 18 ms; YOLOv6n ~11 ms. Hailo-8: YOLOv6n ~7 ms.
  - Jetson: "typically 20-40 ms for most models" under Frigate.
- **Pi 5 + Hailo (first-round) [V]:** about 5.4 fps per stream at 12 streams (Seeed). Pi 5 CPU-only YOLO26n NCNN 67 ms, YOLO26s 173 ms. — [Ultralytics: Jetson vs Pi 5](https://www.ultralytics.com/blog/jetson-vs-raspberry-pi-5)

### Inferences

**UC inference load (illustrative: 20 bay cameras at 1 fps plus 3 ramp cameras at 12 fps) [D]**
- 20 + 36 = **56 inferences/s** at 640 px.
- **Orin Nano Super** (YOLO26s FP16): 56 × 7.17 ms = 0.40 s/s, about **40% of the GPU**. Add roughly 30–50% for pre/post [E], giving about 55–60%. Mixing YOLO26n on the ramps (4.57 ms) drops that to about 31%.
- **N97/N100 iGPU** (YOLOv8s INT8, 29/s): **fails** at 56/s. It fits only with nano models at 416 px and 1 fps bays (about 20–30/s).
- **i5-12400 iGPU** (≈48/s): marginal.
- **Core Ultra 5 / i7-1360P class:** fits, at 68–102/s plus the NPU.

**Crops vs full frames [E]**
- Full-frame detection at 1 fps per bay camera (20/s) is cheap.
- Cropping each bay polygon (padded) to a 224 px classifier batch adds a second, low-cost witness. For example, 100 bays × 1 fps = 100 crops/s at ~1–2 ms each, batched.
- Batching raises throughput on TensorRT and OpenVINO (throughput mode).
- The ESDQ "detector + classifier" collapse (9 → 2 channels) happened at 20 fps with a per-object classifier. At 1 fps the same cost is about 20× lower.

**Ramp inference**
- Run a nano model on a *cropped ramp ROI* (e.g., 640×640 cut from the 1080p frame, no downscale) at 10–12 fps.
- That costs about 3 × 12 × 4.6 ms = 0.17 s/s on the Orin Nano [D].

**Model choice (C20)**
- Every candidate family has a measured or vendor latency on Jetson: YOLO26, RF-DETR, YOLOv8.
- On Intel, RF-DETR-n runs at 33–40 ms at 320 px (Iris Xe / NPU).
- D-FINE has no device numbers anywhere, so treat it as a bake-off candidate only if it exports cleanly to TensorRT or OpenVINO.

### Gaps
- No independent benchmark of YOLO26-S, RF-DETR-S or D-FINE-S on an N100, or on any Hailo device. No D-FINE TensorRT or OpenVINO edge numbers at all.
- The vendor numbers exclude pre/post-processing and Python overhead. Measure end-to-end ms per frame on the chosen box.
- No measured used-GPU-desktop (GTX 1650/RTX 3060) multi-stream figures were gathered in this pass.

---

## Q5. Ramp counting at 10–15 fps: dwell time, tracker needs, dedicated ramp cameras vs DVR channels, per-stream cost (C12, W9)

### Takeaway
At realistic basement speeds, a vehicle stays in a ~5 m field of view for **0.6–2.3 s**. Common trackers need **2–3 consecutive frames** before a track gets an ID.

So **2 fps fails**: 1–4 frames per crossing. **≥10–12 fps** gives a safe 7–27 frames.

Ramp cameras should be **dedicated IP cameras pulled directly** (not via the DVR), set *at the camera* to 12–15 fps, plain H.264 or H.265, with a GOP of 1 s. Each costs about 12–15 1080p-fps of decode, roughly 4–5% of an Orin Nano's NVDEC.

### Cited Findings
- Roboflow `trackers` defaults [V]: `minimum_consecutive_frames` = **3 (SORT), 2 (ByteTrack), 3 (OC-SORT)**; "Before reaching this threshold, tracks are assigned tracker_id of -1"; `lost_track_buffer` = 30. — [trackers API](https://trackers.roboflow.com/develop/api/trackers/)
- AS/NZS 2890.1 (2004) [S]: in covered and multi-storey car parks, traffic "mostly travels at 30 km/h or less" (speed-hump guidance). — [AS/NZS 2890.1 copy](https://images.carexpert.com.au/app/uploads/2023/04/Australian-Car-Park-Standard-Document-AS-NZS-28901-2004.pdf)
- HETRA (first-round) needs 3 frames to confirm a track [M]. Its open-road counting undercounted bikes (~93%). — see `audit_evidence.md` C12/C13.
- Colleague's PDF [C]: extra cameras cost ₹3k–8k each.

### Inferences

**Dwell [D]**, for a field of view of length L = 5 m along the ramp:

| Speed | Time in view | Frames at 2 fps | 5 fps | 10 fps | 12 fps | 15 fps |
|---|---|---|---|---|---|---|
| 8 km/h (2.2 m/s) | 2.25 s | 4 | 11 | 22 | 27 | 34 |
| 15 km/h (4.2 m/s) | 1.2 s | 2 | 6 | 12 | 14 | 18 |
| 30 km/h (8.3 m/s; the AS/NZS upper case) | 0.6 s | 1 | 3 | 6 | 7 | 9 |

- With 3-frame activation plus at least one frame on each side of the counting line, the 30 km/h case needs ≥10 fps.
- Two-wheelers riding side by side also need extra frames to separate them.
- **Recommendation: 12 fps.**

**Decode and inference cost per ramp camera [D]**
- 12 fps × 1080p ≈ 12 fps of the Orin Nano's 330 (3.6%).
- Inference about 12 × 4.6 ms = 55 ms/s (YOLO26n), about 5.5% of the GPU.

**Dedicated camera vs existing DVR channel**
- *Existing DVR channel.* It works only if the camera already looks down the ramp at a steep angle and the main stream is ≥12 fps. Hikvision 1080p@25 qualifies; CP Plus and Dahua "others ≤15 fps" barely do.
  - Full decode is needed, which adds load on the DVR's shared bandwidth.
  - The field of view was chosen for security, not for counting.
- *Dedicated camera* [C price ₹3–8k + PoE + cabling, E].
  - It gives a steep top-down view and settings we control (fps, GOP, H.264, no "+" codec).
  - It bypasses the DVR's bandwidth limits and does not interfere with Security.
  - Preferred.
- Ramp cameras do not need to be recorded by Security, but Security may want them added to the recorder as well. An IP channel on a hybrid DVR is acceptable; analytics should pull from the camera directly.
- **UC has 3 counting points** (floor-plan analysis [A]): the B1↔B2 ramp head on B-1 (flat floor), the B1↔B2 ramp foot on B-2, and the Ground line on the ramp's lower third.
  - Both ramps are one lane each way, with mixed 2W and 4W traffic.
  - The ramp cost at 12 fps is 3 × 12 = 36 decoded fps and ≈ 36 inferences/s [D].
  - The B1↔B2 gradient is about 12% (≈1:8.2) [A]. Vehicles may run slower going up and faster going down, so size on the 30 km/h case.
  - Source: [floor_plan_analysis.md §4](C:\Users\Naman Sinha\Desktop\Parking\research_notes\Campus smart parking deep dive\floor_plan_analysis.md)

### Gaps
- UC's actual ramp geometry, speeds and lane count (pending: site visit). Replay one ramp clip at 2/5/10/12/15 fps and count misses (audit L3 test).
- No measured 2W directional counting accuracy in low-speed garages (that belongs to locus L2).

---

## Q6. HDMI multiview fallback if RTSP is refused (C16)

### Takeaway
An HDMI capture of the recorder's live-view mosaic is a **weak plan B**:

| Output | Split | Per-tile resolution [D] |
|---|---|---|
| 1080p | 4-way | 960×540 |
| 1080p | 9-way | 640×360 |
| 1080p | 16-way | 480×270 |
| 4K output (if the DVR has it) | 16-way | 960×540 |

A ₹1.5k 4K-capable capture device is unlikely [E]. The approach is also fragile: guards can change layouts, and OSD overlays and tours get in the way.

A second recorder output, or RTSP for selected channels only, is the better ask.

### Cited Findings
- The 2025 Hikvision Turbo DVR has an "HDMI Output 1-ch, 4K (3840 × 2160)/30Hz … 1920 × 1080/60Hz" and a separate VGA output ("HDMI/VGA simultaneous output"). — [Hikvision iDS-7216HUHI-M2/P datasheet](https://assets.hikvision.com/prd/normal/all/doc/m000058150/Datasheet-of-iDS-7216HUHI-M2_P_V4.71.000_20250211.pdf)
- The CP Plus CP-UVR-0801E1-CV4 offers "Video Display Split 1/4/8/9" and has 1 HDMI and 1 VGA. — [CP Plus datasheet](https://cpplusworld.com/prodassets/datasheet/CP-UVR-0801E1-CV4.pdf)
- Axis: HDMI transfer adds about 10 ms, and display refresh 17–20 ms [V]. — [Axis whitepaper](https://whitepapers.axis.com/en-us/latency-in-live-network-video-surveillance)

### Inferences
- **The best fallback is the secondary output** (VGA or the second HDMI), *if* Security lets the analytics PC own it. Set it to a fixed 4-way layout of the most important cameras and capture at 1080p, giving 960×540 per tile ≈ WD1 [D].
- **Coverage [D]:** a 16-camera site would need 4 such outputs, or a rotating layout. Rotation makes the sampling interval equal to the dwell per layout, which is unacceptable for the "free" latency.
- **Added latency [E]:** the DVR's local decode plus render (~100–300 ms), plus a USB UVC MJPEG capture (~50–150 ms). That is comparable to RTSP, so latency is not the problem; resolution and fragility are.

### Gaps
- No measurement of DVR HDMI-path latency or capture-stick latency was found. No 4K capture-device price in India.

---

## Q7. Camera-health and drift detection (freeze, black, shift) and its CPU cost

### Takeaway
Health checks are cheap compared with detection. They should run on every sampled frame, because a frozen stream that keeps showing an *empty* bay is the most dangerous "false free" fault.

### Cited Findings
- First-draft report sources:
  - UNSW cameras "went black and needed reboots" [M]. [UNSW](https://www2.ee.unsw.edu.au/~hhabibi/pubs/conf/19wowmom.pdf)
  - Fixed cameras drift slowly and suddenly, so polygons go stale [V-patent]. [US 9756248](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9756248)
- Recorders burn an OSD clock into the main and sub streams (Hikvision/CP Plus list OSD "Camera title, Time…") [V]. — [CP Plus datasheet](https://cpplusworld.com/prodassets/datasheet/CP-UVR-0801E1-CV4.pdf)

### Inferences
Recommended checks per frame, cheapest first [E]:
1. **Frame age:** the RTSP packet timestamp against the edge clock (chrony). Alarm if it exceeds 2× the GOP.
2. **Frozen video:** the OSD clock region is unchanged across two samples one second apart. A tiny ROI difference check costs microseconds.
3. **Black, grey or IR-switch frames:** the mean and variance of luminance.
4. **Decode errors:** FFmpeg/GStreamer error counters.
5. **Shift:** ORB feature match of fixed structures (pillars, paint) against the reference image every N minutes. This costs about 10–30 ms per check on a CPU [E].

On any failure, the camera's bays go **grey/unknown**, never free.

### Gaps
- No benchmark or paper on tamper/shift-detection cost was retrieved in this pass (search budget).

---

## Q8. Central campus inference server vs one edge box per site (bandwidth, failure domains, cost, ops) for 4+ sites

### Takeaway
**Edge box per CCTV network island** (normally one per recorder/VLAN, i.e. per site), with **central aggregation of events only**.

Hauling video centrally is feasible on a 1 GbE campus backbone. But it adds no accuracy, enlarges the failure domain to the whole campus, puts RTSP on inter-building links that IT must open, and still hits each recorder's outgoing-bandwidth cap.

### Cited Findings
- Recorder outgoing caps:
  - Dahua XVR 64 Mbps [V] ([Dahua](https://www.dahuasecurity.com/products/HDCVI-Recorders/5MP-Value1080p-Series/XVR5108HS-I3=V3));
  - Hikvision Turbo 128 Mbps total [V] ([Hikvision](https://assets.hikvision.com/prd/normal/all/doc/m000058150/Datasheet-of-iDS-7216HUHI-M2_P_V4.71.000_20250211.pdf));
  - Hikvision NVR 160 Mbps out [L/S] ([Hikvision](https://assets.hikvision.com/prd/normal/all/doc/m000170624/DS-7616NXI-K2-16PE_Datasheet_20250716.pdf)).
- Bitrates:
  - ESDQ test streams are 1080p H.265 at 2 Mbps and H.264 at 4 Mbps [V];
  - the CP Plus per-channel maximum is 4,096 kbps [V];
  - Hikvision allows up to 10 Mbps [V].
- Campus geography: UC–GICT about 124 m, UC–SAS about 180 m, and HL (BK) about 345 m across a public road. — [CONTEXT.md](C:\Users\Naman Sinha\Desktop\Parking\CONTEXT.md)

### Inferences

**Bandwidth [D]**

| Site | Cameras × bitrate | Load |
|---|---|---|
| UC | 20–30 × 2–4 Mbps | 40–120 Mbps |
| 4 sites | ~25 cameras each × 4 Mbps | ≈400 Mbps into one central server |
| BK/HL | — | needs a point-to-point radio across the road anyway |

- Edge to core: events only, about kbps (JSON deltas, per-bay heartbeats).

**Failure domains [A]**
- Central: one server or switch fault blanks every site (all grey).
- Edge: a fault blanks one site, and its gate board can still run from the site-local MQTT broker (first-draft design).

**Cost [E]**
- Edge: 4 boxes × ₹35–50k ≈ ₹1.4–2.0 lakh.
- Central: one GPU server, about ₹1–1.5 lakh [E, unsourced], plus inter-building network work and a single point of failure.
- Comparable capex. Edge wins on resilience and IT acceptance; central wins on fleet operations (one box to patch).

**Recommendation for 4+ sites**
- Standardise one edge image (go2rtc + ingest + inference + state machine + MQTT) on identical boxes.
- Neighbouring small sites on the same CCTV VLAN (e.g., GICT if wired to UC's network) can share a box when the Q11 calculator says it fits.
- Fleet tooling belongs to L7.

**Placement at UC [A]**
- Put the edge boxes, the site MQTT broker and the gate-board controller in **G.10 (BMS / Security Centre / Hub Room, 68 m²)** on the ground floor. It sits next to the ramp mouth, so cable runs to the Ground-line camera and the gate board are short.
- G.10 is the likely home of the DVR and network hub (floor-plan analysis; the cross-section also shows an upper-level "Security Centre", which still needs confirming).
- For a full build-out, use one PoE switch per basement level, uplinked to G.10, and one box per level (Q11).

### Gaps
- Campus backbone topology, VLANs and inter-building fibre (IT). Whether GICT and SAS cameras share UC's recorder or network.
- Which "Security Centre" actually holds the DVR (ground-floor G.10 or the upper-level room).

---

## Q9. Stream fan-out (go2rtc/MediaMTX) so Security is unaffected; network isolation (VLAN) and IT acceptance

### Takeaway
Pull **exactly one RTSP session per channel** from the recorder into go2rtc on the edge box. Every internal consumer (detector, debug viewer, health checker) reads from go2rtc.

- Use the stream type Security's mobile app does *not* use where possible.
- Never change recorder settings without Security's sign-off.
- Put the edge box on the CCTV VLAN with **read-only, IP-restricted credentials**.
- Allow **outbound-only** event traffic to the core.

### Cited Findings
- **Frigate:** "Some cameras only support one active connection"; go2rtc restreams "without having to make two separate connections to the camera"; the feed "is copied … to avoid re-encoding" [V-community]. — [Frigate restream docs](https://docs.frigate.video/configuration/restream)
- **go2rtc** supports RTSP and ONVIF inputs, and RTSP, WebRTC, MSE, HLS and MJPEG outputs; MIT licence [V]. **MediaMTX** is MIT (first-round) [V]. — [go2rtc](https://github.com/AlexxIT/go2rtc); [MediaMTX](https://github.com/bluenviron/mediamtx)
- **Hik-Connect** uses the sub-stream on K1-class DVRs, and main-stream pulls can break it [S]. — [IPCamTalk K1 thread](https://www.ipcamtalk.com/threads/hikvision-ds-7204hghi-k1-7208hghi-k1-hilook-104g-k1-108g-k1.58690)
- **A joint CISA/FBI/NSA advisory (2024)** recommends grouping devices with similar purposes into the same VLAN, plus DMZ separation [S, official]. Integrator guidance: a dedicated camera VLAN where "only authorized video software systems can reach it", and "a VLAN label is not segmentation" without enforced firewall rules [F/V].
  - Sources: [IC3/CISA joint advisory](https://www.ic3.gov/CSA/2024/241203.pdf); [CISA segmentation infographic](https://www.cisa.gov/sites/default/files/2023-02/22_0816_ec3_ecc-segmentation_508c.pdf); [Check Point blog](https://blog.checkpoint.com/usa/your-vlan-isnt-an-air-gap-six-hard-truths-from-the-new-ci-fortify-guidance/)
- **Lot Vulture HA thread (first-round):** use a go2rtc/Frigate restream "to avoid opening single-connection cameras twice", and an MQTT Last-Will availability topic. — [HA community](https://community.home-assistant.io/t/real-time-parking-driveway-occupancy-from-rtsp-cameras-lot-vulture/1024082)

### Inferences
**IT/Security acceptance package [E]:**
1. A dedicated recorder user with live-view-only rights, restricted to the edge box's IP (Hikvision and CP Plus both have user and IP-filter features. [A]: confirm on the UC model).
2. Edge box NIC 1 on the CCTV VLAN. Firewall: edge→recorder TCP 554 (and 80/443 for the ONVIF probe only during setup). Nothing from the CCTV VLAN to the internet.
3. Edge box NIC 2 (or a routed rule) to the core: outbound MQTT/TLS 8883 or HTTPS only. No inbound ports; remote admin over WireGuard/Tailscale (L7).
4. No video leaves the edge box, and no frames are stored except opt-in debug crops (privacy stance [C]).
5. Pull the sub-stream only if Security confirms Hik-Connect uses it without issue. Otherwise pull the main stream with keyframe-only decoding.
6. A 24-hour soak with Security watching Hik-Connect/iCMOB, as an acceptance test.

### Gaps
- UC's VLAN layout and whether the recorder already has internet egress (for Hik-Connect/P2P), which is itself a risk IT may want closed.

---

## Q10. Power: UPS sizing for edge box + switch, Ahmedabad power-cut patterns, watchdogs and auto-restart

### Takeaway
The edge rack draws about **30–100 W** [D/E]. A **600–1,000 VA line-interactive UPS** gives roughly 20–40 minutes [D], which covers the dips and generator changeover that matter.

Longer outages also take down Security's recorder (unless it has its own UPS), so the correct behaviour is **graceful shutdown and grey/blank displays**, not long autonomy.

Torrent Power reports **99.9% availability** for Ahmedabad (FY26) [V, secondary], which is about **8.8 h a year** of unavailability [D].

### Cited Findings
- **Jetson Orin Nano Super / 8 GB:** power modes "7W - 15W - 25W" [V]. [NVIDIA Jetson Orin specs](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/)
- **Intel N97 box under ESDQ decode and AI loads:** about 8–12 W package [V]. [Premio N97 report](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/CT-DAL01/report_2025-09-19_15-20-21.html)
- **Core Ultra 5 125U:** about 15 W [V]. [Premio 125U report](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/BCO-500-MTL-125U/BCO-500-MTL-125U.html)
- **Hikvision Turbo DVR:** "≤ 20 W (without HDD)" [V]. [Hikvision datasheet](https://assets.hikvision.com/prd/normal/all/doc/m000058150/Datasheet-of-iDS-7216HUHI-M2_P_V4.71.000_20250211.pdf)
- **Torrent Power:** 99.9% power availability for Ahmedabad and Gandhinagar in FY26 [S, via a summary of Torrent's investor presentation]. The company claims "24X7 power availability" [V].
  - The GERC Standard-of-Performance PDFs that should hold SAIDI/SAIFI could not be opened (TLS error).
  - Sources: [Torrent Power investor presentation](https://nsearchives.nseindia.com/corporate/TORNTPOWER_03082026172921_Investor_Presentation.pdf); [Multibagg summary](https://www.multibagg.ai/market-pulse/articles/torrent-power-bhiwandi-losses-fy26-ppt-cmw3br24w000k2mphw7jweeul); [GERC SoP FY25-26](https://gercin.org/wp-content/uploads/2026/04/Annual_SoP-for-FY-25-26-for-TPL-DAhmedabad-Surat.pdf)
- **Planned multi-hour maintenance outages** do occur in Ahmedabad (Torrent notice, June 2025) [S]. [DeshGujarat](https://new.deshgujarat.com/2025/06/11/torrent-power-outage-scheduled-in-several-parts-of-ahmedabad-on-june-13-14)
- **Adversarial (stability):** Intel iGPU decode dropping to 0% after about 2 hours on N100/N150 HAOS setups [F]. [HA thread](https://community.home-assistant.io/t/vaapi-on-n100-stops-working-after-2-hours-requires-reboot/844954)

### Inferences

**Load [D/E]**

| Item | Draw |
|---|---|
| Edge box | 15–25 W |
| 8-port PoE switch with 3–4 ramp/gap cameras (~5–7 W each) | 25–40 W |
| Switch base | ~10 W |
| **Total** | **≈ 50–75 W** |

- The gate board is separate (about 10 W per P10 module, from the audit's 2 A at 5 V). It needs its own supply at the gate.

**Runtime [D]**
- A typical 600 VA unit has one 12 V 7 Ah battery: 84 Wh nominal, about 50 Wh usable (60%).
- 50 Wh ÷ 75 W ≈ 40 min; ÷ 50 W ≈ 60 min.
- A 1,000 VA unit with 2 × 7 Ah roughly doubles this.

**Watchdogs and recovery [E]**
- BIOS "power on after AC loss".
- Hardware watchdog (`/dev/watchdog` on Jetson; Intel TCO).
- systemd `Restart=always` plus `WatchdogSec` for the ingest and inference services.
- Docker `restart: unless-stopped`.
- Per-stream reconnect with exponential back-off.
- UPS USB to NUT, for a graceful shutdown at ~20% battery.
- An MQTT Last-Will so a dead edge marks the site **grey** on the app and blanks the board.
- An auto-recovery test (pull the plug, check that it returns to green within ~3 min) is part of acceptance.

**UC-specific [A]**
- The ground-floor plan puts a "UPS/Battery Room" and the "Main LT Panel" next to G.10. Ask Campus Operations for a circuit on the building UPS/DG-backed bus. Then the edge needs only a small local UPS (≈600 VA) for graceful shutdown and to ride through changeover.
- Basement PoE switches also need backed power, or the cameras go dark during a cut. The state machine must then grey those bays (frame-age check, Q7).
- Source: [floor_plan_analysis.md §4](C:\Users\Naman Sinha\Desktop\Parking\research_notes\Campus smart parking deep dive\floor_plan_analysis.md)

**Intel-specific**
- Pin a known-good FFmpeg/driver version.
- Add a "decode engine alive" metric. If the GPU decode silently falls back to CPU, the box should alarm before frame age degrades.

### Gaps
- Whether UC's basement and Security room are on a DG set or a central UPS (Campus Operations).
- The actual SAIDI/SAIFI for Navrangpura feeders.

---

## Q11. Sizing calculator and per-site rule (cameras × stream type × fps → box)

### Takeaway
Size on **two numbers**: decode load D (1080p-equivalent fps) and inference load I (inferences/s). Pick a box whose 60% budget covers both.

**Update for the full UC build-out** (≈40–46 views + 3 ramp points, per the floor-plan analysis):
- With dedicated cameras set to 2 fps at source, decode is easy (≈130–150 1080p-fps), and **inference (≈82/s) is the binding limit**.
- **Size UC as two Orin Nano Super boxes (one per level) or one Orin NX 16 GB, in G.10.** A single Orin Nano Super fits only with INT8 and nano models.
- The 20-channel scenarios below cover Phase 1 on existing CCTV.

For UC, with 20 bay channels and 3 ramp cameras:
- The **Orin Nano Super fits** whenever bays are ingested **keyframe-only or from the sub-stream**, or from budget DVRs whose main streams are ≤15 fps.
- It **fails** only for full-rate 1080p25/4 MP main-stream decode. That case needs an Intel Core-class iGPU box (or an Orin NX for up to ~10 more streams).

### Cited Findings
- Capacities as cited in Q3 and Q4:
  - Orin Nano 330 fps [V]; Orin NX 540 [V].
  - N97 1,260 / 990 [V]; Core Ultra 5 125U 1,620 / 1,170 [V]; i5-12400 1,650 / 1,290 [V].
  - Orin Nano Super YOLO26s FP16 ≈139/s [V].
  - N97 YOLOv8s INT8 29/s [V]; Core Ultra 5 125U 68/s (GPU) [V]; i7-1360P 102/s [V].
- Resolution factors relative to 1080p (2.07 MP) [D]:

| Format | Size | Factor |
|---|---|---|
| 4 MP | 2560×1440 | 1.78 |
| 1080N | 960×1080 [A] | 0.50 |
| 720p | — | 0.44 |
| WD1 | 960×576 | 0.27 |
| D1 | 704×576 | 0.20 |
| CIF | — | 0.05 |

### Inferences

**Formula [D]**
- D = Σ_bay (r × f_eff × k) + Σ_ramp (r × f_ramp), where:
  - f_eff = source fps (full decode), or 1/GOP_s (keyframe-only);
  - k = 1 for full decode, 2.5 for keyframe-only (I-frame weight, [E]).
- I = N_bay × f_sample + N_ramp × f_ramp (+ crops ÷ batch efficiency).
- Box fits if D ≤ 0.6 × decode capacity and I ≤ 0.6 × inference capacity (after pre/post overhead).

**UC scenarios** (20 bay channels; 3 ramp cameras at 1080p, 12 fps) [D]:

| # | Ingest scenario | D (1080p-fps) | Orin Nano (330) | Orin NX (540) | N97 (1,260) | i5-12400 / Ultra 5 (~1,600) |
|---|---|---|---|---|---|---|
| S1 | Hikvision main 1080p25, **keyframe-only**, GOP 1 s: 20×1×1×2.5 + 36 | 86 | 26% ✓ | 16% ✓ | 7% ✓ | 5% ✓ |
| S1b | Same, GOP 2 s (default ~50): 20×0.5×2.5 + 36 | 61 | 18% ✓ | ✓ | ✓ | ✓ |
| S2 | Hikvision **sub-stream WD1@25** full decode: 20×0.27×25 + 36 | 171 | 52% ✓ (≤60%) | 32% ✓ | 14% ✓ | 11% ✓ |
| S3 | Hikvision **main 1080p25 full decode**: 500 + 36 | 536 | 162% ✗ | 99% ✗ | 43% ✓ | 33% ✓ |
| S4 | 16-ch Hikvision **main 4 MP@15** full: 20×1.78×15 + 36 | 570 | ✗ | ✗ | 45% ✓ | 35% ✓ |
| S5 | CP Plus **1080N@15** main full: 20×0.5×15 + 36 | 186 | 56% ✓ (tight) | ✓ | ✓ | ✓ |
| S6 | IP NVR, cameras **4 MP@25** main full: 20×1.78×25 + 36 | 926 | ✗ | ✗ | 73% ✗ (>60%) | ≈57% ✓ (borderline) |

**Inference (all scenarios):** I = 20 × 1 + 3 × 12 = 56/s.

| Box | Load | Verdict |
|---|---|---|
| Orin Nano Super (139/s s-model; ~95/s after +45% pre/post [E]) | ≈ 59% | ✓ |
| N97/N100 (29/s) | — | ✗ unless bays are nano/416 px and ramps are deferred |
| i5-12400 (48/s) | — | ✗/marginal |
| Core Ultra 5 (68/s GPU + NPU) | — | ✓ (split ramps to the NPU) |
| i7-1360P class (102/s) | — | ✓ |

**UC full build-out (coordinator update, 2026-11-28)**

The sibling floor-plan analysis proposes the following [A, from `floor_plan_analysis.md` §6, measured off the ArchDaily plans]:
- about **12–13 car-bay views plus about 8–10 two-wheeler count views per level**, i.e. **≈ 40–46 views across B-1 and B-2** if all were dedicated cameras;
- plus **3 ramp counting points** at 10–15 fps: the B1↔B2 ramp head on B-1, its foot on B-2, and the Ground line;
- the likely DVR and edge location is **G.10, the "BMS / Security Centre / Hub Room" (68 m²)**, next to the ramp mouth and to the "UPS/Battery Room".

Source: [floor_plan_analysis.md](C:\Users\Naman Sinha\Desktop\Parking\research_notes\Campus smart parking deep dive\floor_plan_analysis.md); [ArchDaily ground-floor plan](https://images.adsttc.com/media/images/6474/8988/3d39/be5c/ba41/28d1/large_jpg/001-ground-floor-plan-3.jpg?1685359006).

Sizing for 46 views + 3 ramp cameras at 12 fps [D]:

| # | Scenario | D (1080p-fps) | I (inf/s) | One Orin Nano Super | Two Orin Nano Super (one per level) | One Orin NX 16 GB | Intel Core-class |
|---|---|---|---|---|---|---|---|
| F1 | **New dedicated IP cameras**, set *at the camera* to 2 fps, GOP 1 s, plain H.265; full decode: 46×2 + 36 | 128 | 46×1 + 36 = 82 | D 39% ✓; I: 82 × 7.17 ms = 59% + pre/post → ✗ (>60%) with s-models everywhere. ✓ only with INT8 and nano models on 2W/ramps (≈35% + overhead ≈ 50%) | ✓ (each ≈ 23 views + 1–2 ramps: D ≈ 64, I ≈ 41/s ≈ 30% + overhead) | D 24% ✓; I ✓ (≈2× Nano TOPS: 157 vs 67 [V], scaling [E]) | D ✓; I: needs i7-1360P/Core Ultra class (68–102/s) **and** nano models |
| F2 | Same cameras, keyframe-only at 1 s GOP: 46×2.5 + 36 | 151 | 82 | D 46% ✓; I same as F1 | ✓ | ✓ | ✓ / I as F1 |
| F3 | Views taken from the existing DVR's **main 1080p25, full decode**: 46×25 + 36 | 1,186 | 82 | ✗ | ✗ (593 each) | ✗ | Only the i7-13700TE class at 38% ✓; i5-12400 / Ultra 5 at ≈ 72–74% ✗. Two boxes needed |

**What this changes [A]:**
- **Inference, not decode, becomes the binding limit** once cameras are dedicated and configured at the source to low fps.
  - 2 fps at the camera removes the need for keyframe tricks altogether.
  - Many IP cameras allow 1–2 fps main streams [E, verify on the chosen model].
- A single Orin Nano Super is **over budget** for the full build-out with s-models. It fits only with INT8 everywhere, nano models on the 2W and ramp views, and 2W count views sampled at 0.5 fps (2W counts are not latency-critical).
- **Two Orin Nano Super boxes (one per level), or one Orin NX 16 GB, fit with headroom.**
  - Two boxes also give a per-level failure domain: a dead box greys one level, not the whole basement.
  - The B1↔B2 head counter (B-1 box) and foot counter (B-2 box) stay on different boxes, which keeps them independent as the floor-plan note intends.
- **The existing recorder cannot absorb 46 new cameras for Security's recording anyway:**
  - the 2025 Hikvision Turbo DVR accepts "8-ch (up to 24-ch)" IP inputs "each up to 4 Mbps" [V];
  - CP Plus takes "8+2 channels" IP [V];
  - Dahua "Max 12 channels IP camera inputs" [S].
  - If Security wants these cameras recorded, that needs a separate NVR (an L5 cost line). Analytics should pull from the cameras directly via go2rtc, not via the recorder.
  - Sources: [Hikvision iDS-7216HUHI-M2/P](https://assets.hikvision.com/prd/normal/all/doc/m000058150/Datasheet-of-iDS-7216HUHI-M2_P_V4.71.000_20250211.pdf); [CP Plus](https://cpplusworld.com/prodassets/datasheet/CP-UVR-0801E1-CV4.pdf); [Dahua XVR5108HS search extract](https://www.dahuasecurity.com/uk/products/HDCVI-Recorders/WizSense-Series/XVR5108HS-I2)
- **LAN [D/E]:**
  - 46 cameras at 2 fps, 1080p H.265 ≈ 0.3–1 Mbps each [E] ≈ 15–46 Mbps.
  - Even at 25 fps × 2–4 Mbps that is 92–184 Mbps, fine on GbE uplinks.
  - The constraint is **PoE cable length.** B-2's far end to G.10 likely exceeds 100 m of cable (the building is ~95 m long, plus two levels) [A]. So there should be one PoE switch per level in the basement, with a fibre or copper uplink to G.10. Cabling is an L4/L5 cost item.

**Per-site rule (proposed)**
1. Bays must be ingested keyframe-only (GOP ≤ 2 s, plain codec) or from a ≥WD1 sub-stream. Then **Orin Nano Super** handles ≤ ~40 bay channels plus ≤ 4 ramp cameras [D: D ≈ 40×2.5 + 48 = 148; I ≈ 40 + 48 = 88/s ≈ 63% before pre/post, so tight; cap at ~30 channels with ramps].
2. If bays need full-rate main-stream decode above about 8 × 1080p25 (≈200 fps): **Intel Core-class (UHD 730/770, Iris Xe or Core Ultra)** with OpenVINO, using nano models for ramps.
3. Open-ground sites (GICT) with only a few new IP cameras (≤8) fit any box. Pick the same model as UC for fleet uniformity.

### Gaps
- The I-frame weight k = 2.5 is an estimate; the day-one benchmark measures it.
- The pre/post overhead (45%) is an estimate.
- N100 capacity is extrapolated.

---

## Q12. End-to-end latency budget (measured where possible): what is achievable for "occupied" and for "free"?

### Takeaway
With 1 fps sampling, the pipeline (camera → DVR → RTSP → decode → inference → MQTT → app/board) costs **about 1–3 s** [mixed V/F/E].

The **confirmation windows are design choices that dominate**:
- "Occupied" can be shown in **≈ 3–5 s p95** [E].
- "Free" takes **N_free + ≈ 2–3 s**. With N_free = 10 s (L1 decides N from data), that is **≈ 12–13 s p95** [E].

Hardware choice changes this by well under 0.5 s. The only big hardware-side lever is the sampling interval (keyframe-only at a 2 s GOP adds up to 2 s).

### Cited Findings
- **Camera processing/encode:** under 50 ms to "a few hundred ms" [V]. Capture up to 33 ms. LAN a few ms. One-frame decoder buffer. Client buffer "up to several seconds" if not disabled. — [Axis whitepaper](https://whitepapers.axis.com/en-us/latency-in-live-network-video-surveillance)
- **Hikvision RTSP to players:** 1–3 s typical, up to 10–15 s in bad setups [F/S]. — [HA thread](https://community.home-assistant.io/t/why-are-ip-cameras-so-slow-in-frontend/194953?page=3); [Monocle forum](https://forum.monoclecam.com/post/731)
- **Restream:** go2rtc claims "zero-delay" [V]. MediaMTX WebRTC was measured at about 40–200 ms [S].
- **Inference:** YOLO26s 7.17 ms (Orin Nano Super, excluding pre/post) [V]. Pi-4-class pipeline p50 195 ms [M] ([PMC12656557](https://pmc.ncbi.nlm.nih.gov/articles/PMC12656557/)).
- **Commercial reference points (first-round):**
  - Carlo Gavazzi ultrasonic bay sensors use a 3–4 s filter [V].
  - LumiGuide checks its places "each minute" [V].
  - SJSU measured about 10 s transmission [M].
  - All per `audit_evidence.md` C11.
- **A misconfigured pipeline can add 15–20 s** (DeepStream `batched-push-timeout`) [F]. — [NVIDIA forum](https://forums.developer.nvidia.com/t/jetson-orin-nx-16gb-deepstream-7-1-ultralytics-yolo11-20-25-second-latency-between-the-source-rtsp-feeds-and-the-processed-output/352357)
- **Tracker activation:** 2–3 frames (ByteTrack/OC-SORT defaults) [V]. — [trackers API](https://trackers.roboflow.com/develop/api/trackers/)

### Inferences

**Per-stage budget for a bay event (1 fps keyframe-only, 1 s GOP; Orin Nano or Intel box; site-local MQTT; cloud or campus core)**

| # | Stage | Best evidence | p50 | p95 | Tag |
|---|---|---|---|---|---|
| 1 | Exposure + camera/DVR encode | Axis: <50 ms to a few hundred ms; analog DVR encode unmeasured | 0.15 s | 0.4 s | [V]+[E] |
| 2 | Recorder buffering + RTSP send (LAN) | No measurement; forum 1–3 s is mostly player buffer | 0.3 s | 1.0 s | [E], **measure** |
| 3 | go2rtc restream | "zero-delay" claim; WebRTC 40–200 ms measured | 0.02 s | 0.1 s | [V]/[S]/[E] |
| 4 | Sampling wait (keyframe-only, GOP 1 s) | Arithmetic: wait uniform 0–1 s | 0.5 s | 0.95 s | [D] |
| 5 | Decode (1-frame buffer + HW decode) | Axis 1-frame buffer; HW decode ms | 0.05 s | 0.1 s | [V]+[E] |
| 6 | Inference + pre/post + polygon test | 7–15 ms (vendor) + Python overhead | 0.05 s | 0.15 s | [V]+[E] |
| 7a | **Occupied** confirmation (2 of 3 samples at 1 fps) | Design | 2.0 s | 3.0 s | design |
| 7b | **Free** confirmation (N_free s of consecutive empty, plus a second witness) | Design; L1 sets N | N | N + 1 s | design |
| 8 | MQTT publish (LAN) to site broker → gate board ESP32 | Not searched (budget) | 0.01 s | 0.1 s | [E] |
| 9 | Board render (HUB75 refresh at hundreds of Hz) | — | 0.02 s | 0.05 s | [E] |
| 10 | Edge → core (Ahmedabad → campus VM or Mumbai cloud) + fan-out (SSE/WS) | L7 to verify RTT | 0.1 s | 0.4 s | [E] |
| 11 | Client render (PWA on 4G/5G; basement signal unknown) | — | 0.1 s | 0.5 s | [E] |

**Totals [D, summing the p50 column; adding the p95 column is conservative]**
- **Gate board, "occupied":** stages 1–6 + 7a + 8–9 ≈ 0.15 + 0.3 + 0.02 + 0.5 + 0.05 + 0.05 + 2.0 + 0.01 + 0.02 ≈ **3.1 s p50**. p95 ≈ **5.7 s** (conservative sum).
- **Web app, "occupied":** add stages 10–11. About **3.3 s p50**, ≤ **6.6 s p95**.
- **Gate board, "free":** ≈ 1.1 s (stages 1–6) + N_free + 0.03 s. **N = 5 s gives about 6–8 s; N = 10 s gives about 11–13 s.** The app adds about 0.2–0.9 s.
- **Ramp/floor-total event (12 fps full decode, 3-frame activation, line crossing):** stages 1–3 + about 0.25 s activation + crossing + stages 5–6 + 8 ≈ **0.8–2 s** to the gate board [E]. Per CONTEXT, this may show "vehicle left level X" quickly, but it never gates "free".

**What would cut latency further**
- A 1 s GOP instead of 2 s saves ~0.5 s p50.
- Full decode at 2–5 fps on the sub-stream instead of keyframe-only saves ~0.3–0.4 s but costs about 3–7× the decode.
- Shortening N_free trades directly against false-free (L1).
- A second modality (ToF/ultrasonic) on a bay could cut N_free if L1 shows that independent agreement allows a shorter window.
- **Faster hardware will not help.**

### Gaps
- Stage 2 is unmeasured for every recorder family. It is the first number to capture on site.
- Stages 8, 10 and 11 were not searched (budget). L7 owns the RTT measurement.
- N_free is undetermined (L1).

---

## Q13. Day-one on-site benchmark script spec, and the yes/no on the borrowed 8 GB PC

### Takeaway
**Conditional YES for Phase 1:** the borrowed 8 GB PC suffices for the shadow pilot (bay cameras at 1 fps, plus at most 1–2 ramp cameras on a nano model) **if**:
- it is an Intel Core of 7th/8th generation or later with a working iGPU (Quick Sync H.265 plus OpenVINO GPU), **or**
- the bays can be ingested keyframe-only or from a ≥WD1 sub-stream.

It is a **NO** for full-rate main-stream decode on CPU only, and for the full ramp load on an older iGPU.

The first hour on site decides which case applies.

### Cited Findings
- The test methods and parameters come from the sources above:
  - stopwatch method (IPVM, Axis);
  - FFmpeg `-skip_frame nokey`/`-vsync 0` (Node-RED, FFmpeg trac);
  - Jetson `skip-frames=2` (NVIDIA forum);
  - Intel ESDQ-style "max streams at 30 fps" (Premio reports);
  - Frigate preset names for QSV/VAAPI (Frigate docs);
  - Hik-Connect conflict (IPCamTalk [S]).
- Sources: [IPVM](https://ipvm.com/reports/4278); [Axis](https://whitepapers.axis.com/en-us/latency-in-live-network-video-surveillance); [Node-RED](https://discourse.nodered.org/t/high-cpu-usage-when-extracting-i-frames-from-an-rtsp-stream/64034); [NVIDIA forum](https://forums.developer.nvidia.com/t/h265-decoding-reference-only-frames-to-reduce-load/313661); [Premio N97](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/CT-DAL01/report_2025-09-19_15-20-21.html); [Frigate decode docs](https://docs.frigate.video/configuration/hardware_acceleration_video)

### Inferences
**Day-one script spec.** Everything is read-only. Nothing is stored except numbers and timestamps; no frames are kept. Security is present.

1. **Inventory (10 min).**
   - Record: recorder model, firmware, analog/IP; per-channel main/sub resolution, fps, codec (flag any "+" codec), bitrate, I-frame interval.
   - Record "Remote connection" and bandwidth settings, plus the Online Users page.
   - Record the PC's CPU and iGPU model: `lscpu`; `vainfo` (shows H.265 profiles); `clinfo` or `ov` device list.
2. **Stream probe (10 min).**
   - `ffprobe -rtsp_transport tcp` on `/Streaming/Channels/101` and `102` (or Dahua `subtype=0/1`) for every channel.
   - Then `ffprobe -select_streams v -show_entries frame=key_frame,pict_type,pts_time -read_intervals %+20`: measure the actual keyframe interval and check that "+" codecs give regular keyframes.
3. **Latency (15 min).**
   - A ms-resolution stopwatch (1/100 s) on a phone in front of one camera.
   - Film it next to: (a) the DVR HDMI live view; (b) `ffplay -fflags nobuffer -flags low_delay -rtsp_transport tcp`; (c) the same via go2rtc; (d) the pipeline's log of frame arrival time.
   - 10 samples each. Report median and p95 per hop.
4. **Decode capacity (15 min).**
   - For N = 1, 4, 8, 16, all channels, run `ffmpeg -hwaccel vaapi|qsv … -f null -` in parallel: full decode, then with `-skip_frame nokey -vsync 0`.
   - Log achieved fps per stream, CPU%, GPU video-engine % (use a working `intel_gpu_top`, or `tegrastats` on a Jetson) and decode errors.
   - Pass criterion: ≤60% utilisation at the target load.
5. **Inference (10 min).**
   - `benchmark_app` (OpenVINO, GPU and NPU) or `trtexec` (Jetson) for YOLO26n/s and the RF-DETR-n/s exports at 416 and 640, batch 1/4/8.
   - Then an end-to-end Python loop with pre/post, giving ms per frame.
6. **Coexistence (with Security).**
   - Open the go2rtc single sessions for all channels.
   - Confirm that Hik-Connect/iCMOB live view and playback still work, and that recording continues.
   - Check the recorder's outgoing bandwidth against its cap.
7. **Soak (24–72 h, unattended).**
   - Track reconnect count, frame-age histogram (p95 ≤ 1.5 s target), decode-engine liveness (alarm if hardware decode falls to 0%), and memory growth.
   - Pass: no Security complaints, no stream loss longer than 10 s without a grey state.

**Decision rule after day one**
- If the measured scenario is S1, S1b, S2 or S5 (Q11), the borrowed PC runs Phase 1, and the Orin Nano Super is a valid production box.
- If it is S3, S4 or S6, Phase 1 runs on the borrowed PC only if its iGPU passes step 4. Production then needs an Intel Core-class box.

### Gaps
- The PC's model is unknown (pending item from the audit).
- Security's willingness to change the I-frame interval or codec is unknown.

---

## Q14. Committed position (edge hardware, stream strategy, latency budget)

### Takeaway

**Stream strategy (high confidence)**
- One go2rtc session per recorder channel.
- Bays ingested **keyframe-only from the main stream at 1 sample/s**: ask for a 1 s I-frame interval and plain H.264/H.265 on the analytics stream. Fall back to the sub-stream if it is ≥WD1 and Security agrees.
- **Dedicated ramp IP cameras at 12 fps**, pulled directly and not via the DVR.
- Health checks on every sample. Grey on any doubt.

**Edge hardware (medium confidence)**
- **Phase 1:** the borrowed IT PC (₹0), gated by the day-one benchmark.
- **Production, one box per CCTV island:** **Jetson Orin Nano Super 8 GB** (≈₹30–50k [L]), *provided* the benchmark confirms a keyframe-only or sub-stream ingest scenario (S1, S1b, S2, S5).
  - In those scenarios it uses ≤26–56% of NVDEC and ≈40–60% of the GPU for 20 bay channels plus 3 ramp cameras.
- **Full UC build-out** (≈40–46 dedicated views + 3 ramp points; floor-plan analysis):
  - Use **two Orin Nano Super boxes, one per level**, in G.10, with dedicated cameras set to 2 fps and a 1 s GOP at the source. Alternatively, one Orin NX 16 GB.
  - The limit is inference (≈82 inferences/s), not decode (≈130–150 1080p-fps).
  - A single Orin Nano Super fits only with INT8, nano models on the 2W and ramp views, and 0.5 fps 2W sampling.
  - Analytics pulls from the new cameras directly. The existing recorder can't take 40+ extra IP channels; Security recording of them would need its own NVR.
- **Otherwise** (full-rate main-stream decode is unavoidable: S3, S4, S6): an **Intel Core-class mini-PC** (Core Ultra 5 or 13th-gen i5/i7 with Iris Xe/UHD 770), whose measured decode is 1,600–3,100 1080p-fps, running OpenVINO with nano models on ramps.
- **Do not buy N100/N97 boxes** for sites with ramp counting: their iGPU inference (~29 img/s, YOLOv8s INT8) is the binding limit.

**Latency budget (medium confidence; stage 2 unmeasured)**
- "Occupied" ≈ 3 s p50 / ≤6 s p95.
- "Free" ≈ N_free + 1–2 s, i.e. ≈ 11–13 s at N_free = 10 s.
- Floor-total ramp events ≈ 1–2 s.
- Compute is under 5% of the budget; the confirmation window is the lever.

### Cited Findings
- Orin Nano NVDEC "11x 1080p30 (H.265)" [V]. [NVIDIA](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/)
- N97 "h265 … 1080p@30 … 42" decode; YOLOv8s INT8 29.28 img/s [V]. [Premio N97](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/CT-DAL01/report_2025-09-19_15-20-21.html)
- Core Ultra 5 125U: 54 × H.265 1080p30; YOLOv8s 67.7 img/s [V]. [Premio 125U](https://premio.blob.core.windows.net/premio/uploads/resource/intel-esq-edge-system/metro-ai/BCO-500-MTL-125U/BCO-500-MTL-125U.html)
- YOLO26s FP16 7.17 ms on the Orin Nano Super [V]. [Ultralytics](https://docs.ultralytics.com/guides/nvidia-jetson/)
- Analog-DVR sub-streams ≤WD1 [V]. [Hikvision 2025](https://assets.hikvision.com/prd/normal/all/doc/m000058150/Datasheet-of-iDS-7216HUHI-M2_P_V4.71.000_20250211.pdf); [Dahua](https://www.dahuasecurity.com/products/HDCVI-Recorders/5MP-Value1080p-Series/XVR5108HS-I3=V3); [CP Plus](https://cpplusworld.com/prodassets/datasheet/CP-UVR-0801E1-CV4.pdf)
- Jetson `skip-frames=2` keyframe-only decode exists [V]. [NVIDIA forum](https://forums.developer.nvidia.com/t/h265-decoding-reference-only-frames-to-reduce-load/313661)

### Inferences

**How the audit's contradictions resolve**
- **C7 (colleague vs report vs NVIDIA):** all three are partly right.
  - The colleague's desktop works under keyframe-only or sub-stream ingest, or with an Intel iGPU.
  - The report's Jetson works only with keyframe-only or sub-stream ingest.
  - NVIDIA's limit bites only for full-rate main streams.
- **C8 (DVR or NVR):** the hardware choice now waits on this one fact.
- **C11 (latency):** the budget is now staged, with only stage 2 unmeasured.
- **C12 (ramp fps):** 12 fps is derived from dwell time and tracker activation, not asserted.
- **C16 (HDMI multiview):** plan B only.
- **C20 (model):** all candidates run on both platforms except D-FINE (no data).

**Overturn conditions**
1. **Keyframe-only fails or is erratic on UC's recorder.** For example, H.265+ R-frames aren't flagged as keyframes, Security refuses plain codecs or GOP changes, and the sub-stream is below WD1 or Hik-Connect breaks. Then switch production to the Intel Core-class box.
2. **The day-one stopwatch shows stage 2 ≥ 3 s.** Then the latency promise must be renegotiated, or analytics moved to direct camera RTSP (if IP) or dedicated cameras.
3. **The UC camera count exceeds ~30 channels per box, or ramps exceed 4.** Then split across two Orin Nano boxes or go to an Orin NX or Intel Core box. The floor-plan analysis's ≈46 views already triggers this for the full build-out, hence the two boxes.
4. **Measured Orin Nano end-to-end inference** (with pre/post, DETR model) exceeds about 25 ms per frame at 56/s. Then use YOLO26n on ramps, or Orin NX.
5. **A measured N100/N150 ESDQ inference result** ≥ 60 img/s for an s-model would reopen the cheap-Intel option.

**Confidence:** about 0.65 that the Orin Nano Super is the right production box for UC; about 0.85 that the stream strategy is right; about 0.6 on the latency totals (stage 2 and the network stages are unmeasured).

### Gaps
- Everything hinges on the camera inventory (pending B) and the day-one benchmark. No further web research can substitute for them.
- India prices for Intel Core Ultra / 13th-gen mini PCs were not found (L5 should price them).
