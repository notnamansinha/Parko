# Cite-check: Campus smart parking deep dive.md

Method: each sampled binding was traced to the notes by URL and key phrase; derived numbers were recomputed. No primary-source fetches were needed (the notes carried the quotes). All 237 distinct report URLs were checked for presence in the notes and all appear.

Verdicts: S = supported, P = partial (wording or tag fixed), U = unsupported, M = misquoted.

| # | Report location | Claim | Source cited | Verdict | Fix |
|---|---|---|---|---|---|
| 1 | Exec summary | 96 car bays, about 304 two-wheelers | ArchDaily B-1/B-2 plans | S | none |
| 2 | Exec | 2,995 audits, zero errors, 95% gives 1/1,000 | Hanley and Lippman-Hand; Clopper-Pearson | S (2.9957/2995 = 0.001) | none |
| 3 | Exec | 1.8 wrong frees per week at 1/500 | derived (150 x 6 x 1/500) | S | none |
| 4 | Exec | 3 s occupied, 11-15 s free at N = 10 s | latency table | S (stage sums recomputed: 3.1/5.9 s; N+1.1 / N+3.9 board, N+4.6 app) | none |
| 5 | Exec, Cost | Tier 1 = D3, 8.6-9.7 L vs 8.61 L, parity to 12% dearer | TCO tables | S (9.7/8.61 = 1.127) | none |
| 6 | Exec, Break-even | 4,300-4,900 per slot at 10% AMC | derived | S (4,000 + 0.43-1.53 L x 630 = 4,270-4,960) | none |
| 7 | Exec, Cost | D2b about 16% cheaper before reconciliation | TCO | S (15.7% and 16.9%) | none |
| 8 | Exec | Firestore vs self-host 7-12k a year apart | depth_backend_fleet | S | none |
| 9 | Cost, vendor prices | Houston 2,500-6,000 / 6,000-12,000 / 5,000-10,000 per slot, install included | Houston blog mirror | S | none |
| 10 | Cost | US DOT ultrasonic $300-500 per space | ITS JPO 2020-SC00464 | P: tagged [official] but the note says the page returned 403 and the figure came from a search summary | Tag changed to [snippet] with explanation |
| 11 | Cost | Walter P Moore $450-650 per space | FacilitiesNet | S | none |
| 12 | Cost | Boroondara O&M 9.5%, sensor replacement 35%, loop fallback | Boroondara agenda | S | none |
| 13 | Cost | Palo Alto single bid after 34 consultants; at most 7.8%; plate-reading quote | Palo Alto staff report | S (7.8% is 4-garage opex over 3-garage capex, flagged derived in notes) | none |
| 14 | Cost | Parkinto $69 per camera per month, about 97 L to 1.0 crore over 5 years | Parkinto | S | none |
| 15 | Cost | CAMC at least 5% (SPMCIL); Seattle 7% + 0.25 FTE; 20% licence AMC | SPMCIL, ITS JPO 2008-L00456, IndiaMART | S | none |
| 16 | Cost | Surat bidder Rs 65 per bay per month | vendor_pricing_india | S | none |
| 17 | Cost BOM footnote | Cameras Rs 2,450-3,080; Cat6 Rs 49/m; electrician Rs 825/day; Rs 4.60/kWh | Moglix, CPWD DSR, InfraLens, GERC | S | none |
| 18 | Cost BOM footnote | Rs 30k per month IT post | Hyring | S (3.7 L CTC = 30.8k/month) | none |
| 19 | Cost | Camera failure 1.5-3% a year | Irongate | S | none |
| 20 | Cost reconciliation | Jetson Orin Nano Super Rs 33,000-58,000 | IndiaMART, ThinkRobotics | S | none |
| 21 | Cost reconciliation | Mumbai VPS Rs 1,324/month; +0.43 L over 5 years | Lightsail $12 | S | none |
| 22 | Cost | At Rs 7,500/slot, V1 about 13.8 L; Tier 1 30-38% cheaper | derived | S (recomputed) | none |
| 23 | Cost | SSIP PoC grant up to Rs 2.5 L, to March 2027 | echai, NID, AU VentureStudio | S [snippet] | none |
| 24 | Privacy | Anonymised data "likely to be outside DPDPA's purview" | Cyril Amarchand FAQ | S (verbatim in notes) | none |
| 25 | Privacy | s.7 closed list, no legitimate-interests ground | dpdpa.com s.7 | S | none |
| 26 | Privacy | s.17(2)(b) quoted text | dpdpa.com s.17 | S (quote verbatim in notes) | none |
| 27 | Privacy | Rules notified 13 Nov 2025; Rules 3, 6, 7 (72 h), 8(3), 9 apply about 18 months later | DPDP Rules PDF | S | none |
| 28 | Privacy | 12-month compression unconfirmed; RoD Order 7 Oct 2026 / 13 Mar 2027 | Mondaq; India Briefing | S, tagged [snippet] | none |
| 29 | Privacy | Gujarat Act: 30 days of footage at entry/exit and designated parking; Rs 10,000 then 25,000 a month | PRS Bill 6 of 2022 | S | none |
| 30 | Privacy | Threshold about 1,000 visitors | India TV | S [snippet] | none |
| 31 | Privacy | Ultralytics trained models fall under AGPL-3.0 by default | ultralytics.com/license | S | none |
| 32 | Security | CVE-2021-36260: unauthenticated command injection, CVSS 9.8, CISA KEV 10 Jan 2022 | NVD record | S | none |
| 33 | CERT-In | "all entities in so far as reporting...", "within 6 hours of noticing" (Q24), partial details (Q30) | CERT-In FAQs | S | none |
| 34 | CERT-In | 180-day logs; logs outside India "in a reasonable time" (Q35); NTP Q40/42/43 | CERT-In FAQs | S | none |
| 35 | Security | Mosquitto 2.x requires explicit authentication config | mosquitto.org | S | none |
| 36 | AU facts | 3,785 students, 175 faculty; NIRF 3,924 | AU media; NIRF 2026 | S | none |
| 37 | AU facts | "average May maximum of 45 C" | IMD climatology | P: the note says 45 C is the average of the highest May maximum; average summer maximum is 39 C | Reworded |
| 38 | AU facts | 824 mm rain; 15:00-21:00 thunderstorms | IMD | S | none |
| 39 | AU facts | Google MX records; Entra tenant | Google DNS; Microsoft OIDC | S | none |
| 40 | AU facts | 1 of 11 institutes enforces helmet rule | Ahmedabad Mirror | S [snippet] | none |
| 41 | Capacity | Bays 2.48 x 5.0 m; clear height 3.4-3.5 / 3.35-3.45 m; CGDCR 2.80 m | ArchDaily, CGDCR | S | none |
| 42 | Capacity | CGDCR 40% of utilised FSI; 20,880 m2; 172 equivalent car spaces | CGDCR; floor_plan_analysis | S | none |
| 43 | Capacity | G.S.R. 413(E) of 5 June 2023; two accessible spaces per 25 | PIB; Goa copy | S | none |
| 44 | Precision | FDOT 95.25-97.94% per event, 97.20-99.15% per unit time | UFTI/FDOT 2016 | S | none |
| 45 | Precision | Walker >99.5%; Birmingham >=99% and 95-97% in warranty | Walker; Birmingham | S | none |
| 46 | Precision | Philadelphia airport "about 94%" | Inquirer 2010 | P: it was the operator's own claim | Reworded to attribute it |
| 47 | Precision | 6-9x faster verification than drawing boxes | Papadopoulos CVPR 2016 | S [snippet] | none |
| 48 | Precision | Wald test: 391 clean audits (0.25% vs 1%, 5%/5%) | NIST handbook | S | none |
| 49 | Precision | 17-25 person-hours for 2,995 audits at 20-30 s | derived | S (16.6-25 h) | none |
| 50 | Sensing | OcpDet recall 0.56, low cameras, 6 unseen lots | arXiv 2208.08220 | S | none |
| 51 | Sensing | Angle Lake 95.6% overall, 92.2% weekday indoor, 95.7% average, 6 indoor spaces | Ke et al. | S | none |
| 52 | Sensing | VL53L1X 80 cm min / 170 cm typical; TF-Luna 2.5 m at 10%; ST AN5231 quote | datasheets | S | none |
| 53 | Sensing | Magnetometer 90.8%; LoRaWAN 81-86% independent | Lou 2019; SFpark | S | none |
| 54 | Sensing | Gavazzi MTBF 70,000 h, about 12 failures a year | Mouser datasheet | S (96 x 8760/70000 = 12.0) | none |
| 55 | Sensing | Hikvision fisheye 12/16 spaces claim; GBP 509 | Hikvision; ertech | S [vendor claim, snippet] | none |
| 56 | Sensing | Tier 1 Rs 1.5-3.1 L; Tier 2 Rs 3.7-8.1 L | car-bay analysis | S | none |
| 57 | Two-wheelers | ICCRAIDS MAE 0.9; FishEye8K bike FP 0.65; LumiGuide 40-70 places; 35,237 spaces | various | S | none |
| 58 | Ramps | AS/NZS 2890.1 30 km/h; tracker frames 3/3/2 | AS/NZS; Roboflow | S | none |
| 59 | Edge | 128 Mbps DVR, 63%; Orin Nano 11 x 1080p30; N97 42, 125U 54, 12400 55, 13700TE 104 | datasheets; Premio | S | none |
| 60 | Latency | RTT 19.5 ms; go2rtc zero-delay; DeepStream 15-20 s | cited | S | none |
| 61 | Backend | Lightsail $12; Centrifugo 27 KB/connection; Supabase $2.50/M; PocketBase archived 26 Oct 2026 | cited | S | none |
| 62 | Backend | Firestore listener disconnected over 30 min is re-billed | Firestore billing | P: the note qualifies it "with offline persistence on" | Qualifier added |
| 63 | Backend | Cloudflare 4 h browser TTL default; R2 about $90/month | Cloudflare docs | S (249 M x $0.36 = $89.6) | none |
| 64 | Gate board | 140 mm digit readable 29-50 m; IRC:SP:85 400 mm; 17/35/30 ft per inch | Access Board; MUTCD | S | none |
| 65 | Gate board | P10 module Rs 1,149, >=6,000 cd/m2, IP65; board Rs 46-73k | Eager; Hubtronics | S | none |
| 66 | Gate board | Daktronics board dimmed above 70 C | Daktronics KB | P: the note says the controller exceeded 70 C after a fan failure | Reworded |
| 67 | Web app | Hemmatpour 19.24 / 17.83 / 6.69 min; Seattle -27.9%; TRB 85-90% | cited | S | none |
| 68 | Web app | Green/red tiles 1.08:1; fills 8.3:1 | derived | P: note's tile colours were approximated from the PDF render | Qualifier added |
| 69 | Web app | GSR 586(E): handheld only for navigation | ACMA copy; PIB | S (already tagged "not verified verbatim") | none |
| 70 | Web app | Two-second glance guidance | US DOT | S [snippet] | none |
| 71 | Checklist | YOLO26-S 7.17 ms; RF-DETR 14.8 ms | Ultralytics; Embedl | S | none |
| 72 | Multi-site | NASEM ten minutes twice a day gives 87-122 h/yr, Rs 17-49k | NASEM TPIMS | S (121.7 h; 17.4k-48.7k) | none |
| 73 | Contents | Anchor "window-plus-15-s" for heading "window plus 1-5 s" | internal | S (slugger drops the en dash) | none |

## Totals

Sampled 73 bindings. Supported 67, partial 6 (all fixed), unsupported 0, misquoted 0. Corrections: IMD May temperature wording, US DOT cost tag downgraded to snippet, Philadelphia 94% attributed to the operator, Daktronics detail, Firestore re-bill qualifier, contrast-ratio caveat (rows 10, 37, 46, 62, 66, 68).
