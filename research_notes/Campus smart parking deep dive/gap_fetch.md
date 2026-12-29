# Gap-fetch: evidence for critic findings (2026-11-28)

Role: GAP-FETCH researcher. Inputs read: `query.md` (no number plates; open source fine), `critic_dialectic.md` (D1–D17), `critic_depth.md` (P1–P24, all internal arithmetic, no fetch needs), `critic_width.md` (W1–W20), `critic_instruction.md` (I1–I25, all internal). The report was **not** edited.

**Budget:** 25 of 25 web calls used (9 searches, 16 fetches). Eight fetches failed:
- hikvision.com pages rendered empty (×2)
- the cambuy.de DS-TCPC06-EP datasheet (HTTP 410)
- the NVD HTML page (empty; the NVD API worked)
- the first CERT-In FAQ URL (404)
- DEPwD (connection refused)
- the NIUA copy of the 2021 Harmonised Guidelines (over 10 MB)
- web.archive.org (blocked for this fetcher)

Two PDFs that WebFetch could not parse (Ke et al.; CERT-In FAQs) were saved automatically by the harness and read page by page as images. All fetched content was treated as data.

**Tags:** [official] = government or standards body, read. [measured] = peer-reviewed field result, read. [vendor claim] = manufacturer page. [snippet] = search-result extract only, page not opened. [derived] = arithmetic from the cited inputs. [background] = not fetched this pass.

---

## D5 — Ceiling fisheye cameras for indoor car-bay occupancy

### What was found
- **Hikvision DS-TCP506 (5 MP fisheye parking camera).** The product page snippet calls it "applicable to the underground parking lot and other low illumination scenes". It detects up to 12 spaces "in dual-channel mode" [vendor claim, snippet].
- **Hikvision DS-TCPC06 (12 MP fisheye parking camera).** The Czech and other product pages give "up to 16 parking spaces status detection in dual-channel mode" [vendor claim, snippet]. A Hikvision brochure says fisheye parking cameras are used primarily in underground car parks [snippet].
- **Dahua IPC-EB81242-PD (WizMind fisheye).** Advertises parking-space status detection for up to 12 spaces, with no accuracy figure [vendor claim, snippet].
- **Mounting height drives the space count.**
  - Hikvision's non-fisheye DS-TCP140-B (1.3 MP) is rated for 2.3–2.8 m mounting and 1–2 spaces per camera. Its datasheet notes that viewing distance should exceed mounting height [vendor datasheet, snippet].
  - Hikvision's iDS-TCR204-E parking-detection datasheet (product type not confirmed) tabulates maximum spaces by mounting height: **5 at 3 m**, 15 at 6 m, 25 at 9 m, 40 at 12 m [vendor datasheet, snippet].
  - So vendors' 12–16-space maxima almost certainly assume mounts well above UC's ≈2.9–3.3 m.
- **Measured accuracy: none found.** No independent or vendor-published accuracy figure exists for any ceiling-fisheye parking product. The only near hit is a 2021 ICCE paper on a fisheye camera with an embedded AI processor, which reports a peak recognition rate of 94.48%; its site (indoor or outdoor) is unclear [snippet]. An NYCU paper describes ceiling-mounted wide-angle cameras looking straight down in an indoor car park, but the snippet carries no figures [snippet].
- **Indian price: not found** for any Hikvision or Dahua parking fisheye.
  - UK retail for the DS-TCPC06-EP is £509 (ertech.co.uk) [listing, snippet].
  - A generic CP Plus 5 MP fisheye (not a parking product) lists at ₹12,500 on IndiaMart [listing, snippet].
- **Not searched (budget):** Axis and Uniview fisheye parking guidance.

### Derived check against UC
- **Geometry.** A fisheye at aisle centre, flush to a 3.3 m soffit or hung at 2.9 m, sees bay floors 3–8 m to each side at about 42–70° from vertical. That is far steeper than the across-aisle camera's 10–17° below horizontal [derived].
- **Pixel density.** A 12 MP equidistant fisheye (≈3,000 px image circle) gives roughly 350–400 px across and along a 2.5 × 5 m bay at 8 m offset. That is enough for occupancy, but the vehicles are heavily distorted [derived, assumes equidistant projection].
- **Unit count.**
  - At the vendors' maxima (12–16 per unit), 96 bays need 6–8 units.
  - At UC's low mount, the height table suggests far fewer spaces per unit, so plan on **≈12–16 units** until a trial shows otherwise [derived].
- **Camera capex is not lower.**
  - Generic 5 MP fisheyes: 12–16 × ₹12.5k ≈ ₹1.5–2.0 L.
  - Hikvision 12 MP parking fisheyes: about ₹0.55 L each if UK retail carries over, so ₹3.3–9 L for 6–16 units.
  - 26 across-aisle cameras: 26 × ₹2.2–4.7k ≈ ₹0.57–1.22 L.

  What fisheyes save is roughly 10–20 PoE ports, a few hundred metres of cable and some streams. Each 5–12 MP stream, however, costs about 2–6× the decode pixels of a 2–4 MP stream, so the decode saving may vanish [derived].
- **Failure domain.** One unit covers two facing rows, so the failure domain doubles.
- **Two further constraints.**
  - Vendor parking fisheyes are closed guidance products. Whether their per-space state is available over an open API was not verified.
  - The Hikvision KEV history (W1) and India's CCTV certification regime (D17) apply to them too.

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://www.hikvision.com/pl/products/parking-management/parking-guidance/parking-guidance-cameras/ds-tcp506 | 2026-11-28 | vendor page (snippet; page rendered empty) |
| https://www.hikvision.com/cz/products/ITS-Products/Parking-Guidance/Parking-Guidance/ds-tcpc06 | 2026-11-28 | vendor page (snippet) |
| https://assets.hikvision.com/prd/normal/all/doc/m000035452/DS-TCP140-B_Datasheet_20240428.pdf | 2026-11-28 | vendor datasheet (snippet) |
| https://assets.hikvision.com/prd/normal/all/doc/m000063435/iDS-TCR204-E_Datasheet_20250509.pdf | 2026-11-28 | vendor datasheet (snippet) |
| https://www.dahuasecurity.com/bd/products/All-Products/Network-Cameras/WizMind-Panoramic-Series/Fisheye-Series/IPC-EB81242-PD | 2026-11-28 | vendor page (snippet) |
| https://www.ertech.co.uk/ds-tcpc06-ep.html | 2026-11-28 | retail listing (snippet) |
| https://m.indiamart.com/proddetail/cpplus-5mp-network-ir-fisheye-camera-2854046866773.html | 2026-11-28 | retail listing (snippet) |

### Suggested wording (car-bay options table, new row b2, plus one trial sentence)
> **(b2) Ceiling fisheye over each aisle, covering both facing rows.** Hikvision sells 5 MP and 12 MP fisheye parking cameras "applicable to the underground parking lot", claiming up to 12 and 16 spaces per unit ([DS-TCP506](https://www.hikvision.com/pl/products/parking-management/parking-guidance/parking-guidance-cameras/ds-tcp506), [DS-TCPC06](https://www.hikvision.com/cz/products/ITS-Products/Parking-Guidance/Parking-Guidance/ds-tcpc06)) [vendor claim, snippet]. Dahua makes a similar 12-space claim [vendor claim, snippet]. No measured accuracy has been published for any of them. Hikvision's own height table for a parking-detection camera falls to 5 spaces at a 3 m mount ([iDS-TCR204-E datasheet](https://assets.hikvision.com/prd/normal/all/doc/m000063435/iDS-TCR204-E_Datasheet_20250509.pdf)) [vendor, snippet], so UC's 2.9–3.3 m mounts probably need 12–16 units, not 6 [derived]. The views are steep (≈42–70° from vertical), which cuts neighbour occlusion. The costs are heavy distortion, a two-row failure domain and 5–12 MP streams that are expensive to decode. Camera capex is not lower: ≈₹1.5–2.0 L for generic 5 MP fisheyes (₹12.5k listings) against ≈₹0.6–1.2 L for 26 across-aisle cameras, and the 12 MP parking model retails at £509 in the UK, with no Indian price found [listing, snippet]. *Trial:* hang one generic 5 MP fisheye over one 10.8 m span beside the across-aisle prototype in the 8-bay trial. Fix the camera count only after comparing grey share and false-free on the same bays.

---

## D3 — Multi-month indoor-garage camera accuracy (Ke et al. 2020)

### What was found (full paper read, pp. 8–11)
- **Paper.** R. Ke, Y. Zhuang, Z. Pu, Y. Wang, "A Smart, Efficient, and Reliable Parking Surveillance System with Edge Artificial Intelligence on IoT Devices", *IEEE T-ITS* 2020 (arXiv 2001.00269). Funded by Sound Transit and PacTrans.
- **Setup.**
  - Two IoT camera devices at the Angle Lake parking garage.
  - Sixteen spaces in total: **10 outdoor** (6th floor, roof) and **6 indoor** (3rd floor).
  - Field test from 16 Sep to 15 Dec 2018.
  - An enhanced SSD detector with background-model fallback and SORT tracking.
  - Ground truth: one frame every ten minutes sent to the server.
  - Accuracy = correct detections ÷ total spaces, a per-space snapshot accuracy rather than a per-departure false-free rate.
- **Headline.** "95.6% detection accuracy during the three months" [measured].
- **Indoor floor (Table II).**

  | Indoor (3rd floor) | Day | Night | Average |
  |---|---|---|---|
  | Weekday | **92.2%** | 99.1% | **95.7%** |
  | Weekend | 94.0% | 99.0% | 96.5% |

  By weather, indoor weekday accuracy ranged 89.9–92.6% [measured].
- **Why the indoor floor erred.** "on the third floor the errors were caused more by occlusion". The authors attribute this to "the low ceiling height" and the camera angle. Spaces 503–505 were almost 100%, while 506–508 were partly or fully blocked by neighbouring vehicles [measured].
- **Error direction: the dangerous one for UC.** The detector was tuned for few false positives, so errors were "more likely that an occupied space was recognized as a vacant space" [measured]. That is a false-free.
- **No other multi-month indoor-garage camera accuracy study was found** in this pass. The fisheye search returned none either (see D5).

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://arxiv.org/abs/2001.00269 (abstract) and https://arxiv.org/pdf/2001.00269 (full text, pp. 8–11) | 2026-11-28 | peer-reviewed paper (preprint of IEEE T-ITS 2020) [measured] |

### Suggested wording (insert after the car-bay options-table footnote)
> Indoor evidence is thinner and lower. The only multi-month garage field test found ran an edge SSD detector in Sound Transit's Angle Lake garage for three months in 2018: 95.6% overall, but **92.2% on weekday daytimes on the indoor floor** (95.7% averaged with nights), where "the errors were caused more by occlusion" from the low ceiling and the camera angle ([Ke et al., IEEE T-ITS 2020](https://arxiv.org/abs/2001.00269)) [measured]. Two caveats cut both ways. The metric is per-space snapshot accuracy on only 6 indoor spaces, with one camera looking along them and a 2018 detector, so it is not UC's across-aisle geometry or a per-departure false-free rate. But its errors fell in the dangerous direction: the detector was tuned so that an error was "more likely" an occupied space read as vacant. Outdoor 98–99%+ figures should not be assumed for UC's basement. Until Gate B measures UC's own false-free rate, budget for the case in which camera-only bays miss ≤1/500 and Tier 2 becomes necessary.

---

## D6 — Labour cost of daily count resets (entry/exit counting)

### What was found
**Source:** NASEM, *Guide for Truck Parking Information Management Systems*, ch. 6 "Operating and Maintaining TPIMS" (National Academies Press, 2025) [official, read].

**Why entry/exit counts drift**
- Count errors are added and subtracted with "simple math", and the error "has been found to propagate over time".
- "there is no simple, reliable method other than having humans review and correct counting errors."
- Video analytics are emerging to "check in" and "check out" vehicles virtually.

**Direct occupancy is the contrast case**
- With direct space-occupancy monitoring, "typical errors will correct themselves".
- The lifecycle-cost section plans a manual check "once a week for ten minutes per site".

**Labour and resets for entry/exit counting**
- "an operator will need to spend ten minutes per site twice a day" every day of the week.
- When a manual count differs, the operator must correct it "by manually inputting a correct value".
- Reset frequency "can vary from site to site".
- "As sensor technology improves, the number of resets required will be reduced but likely will not be eliminated."
- Agencies document "the magnitude of required resets".
- Agencies with an operations centre "typically tasked an existing operator".
- No money figures are given ("limited TPIMS-specific lifecycle cost data").

**Not re-fetched (budget):** the US DOT lessons-learned page cited by the dialectic critic (two states needing daily calibration). It remains [snippet].

### Derived for AU
- 20 min a day per site:
  - every day: ≈122 h a year;
  - six-day week: ≈104 h;
  - five-day week: ≈87 h.
- At the TCO note's ₹200–400 an hour, that is **≈₹17–49k a year per counted site** [derived].
- By contrast, an occupancy-monitored site needs ≈9 h a year of checks (≈₹2–3.5k) [derived].

### Suggested wording (insert after "…never 'free' if the last reset failed.")
> Agency experience confirms the drift and puts a labour figure on it. In entrance/exit counting the error "has been found to propagate over time", and "there is no simple, reliable method other than having humans review and correct counting errors". The US truck-parking guide budgets an operator for "ten minutes per site twice a day" every day, against a ten-minute weekly check for sites that monitor occupancy directly ([NASEM TPIMS guide, ch. 6, 2025](https://www.nationalacademies.org/read/28757/chapter/7)) [official]. At AU that is ≈87–122 hours a year per counted site, ≈₹17–49k at ₹200–400 an hour, or guard time that Security must agree to. The ₹18k-a-year per-site figure omits it [derived]. Each open-ground site therefore budgets either a guard tally (two counts a day in the guard app) or a census camera that sees the whole lot and resets the count. On any day the reset is missed, the site shows a band, not a number.

---

## W1 — Security: Hikvision CVE-2021-36260 and MQTT authentication

### What was found
**CVE-2021-36260, from the NVD API record [official]**
- "A command injection vulnerability in the web server of some Hikvision product".
- CVSS 3.1 score **9.8**, vector AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H, meaning it is remotely exploitable with no login and no user action.
- Published 2021-09-22.
- CISA KEV entry:
  - name: "Hikvision Improper Input Validation";
  - **added 2022-01-10**, action due 2022-01-24;
  - required action: "Apply updates per vendor instructions."

**MQTT, from Mosquitto's authentication documentation [official project docs]**
- "In Mosquitto 2.0 and up, you must choose your authentication options explicitly before clients can connect". Older versions allowed anonymous connections by default.
- `per_listener_settings true` lets each listener use its own authentication method.
- Password files are suited to a "relatively small number of fairly static users". They are managed with `mosquitto_passwd` and reloaded with SIGHUP.
- The Dynamic Security plugin (2.0+) manages clients, groups and roles. It can, for example, give anonymous users read-only rights.
- The page says you "should also consider some form of access control".
- TLS, client certificates and ACL-file syntax are only linked from that page (the mosquitto.conf man page). Their details were **not fetched**.

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-36260 | 2026-11-28 | official vulnerability database (incl. CISA KEV fields) |
| https://mosquitto.org/documentation/authentication-methods/ | 2026-11-28 | official project documentation |

### Suggested wording (append to the width critic's W1 insert, replacing its last sentence)
> Before the edge joins Security's network, confirm the recorder and every Hikvision camera run patched firmware. CVE-2021-36260 is an unauthenticated, network-reachable command injection in Hikvision's web server (CVSS 9.8). CISA added it to its Known Exploited Vulnerabilities catalogue on 10 January 2022 with the action "Apply updates per vendor instructions" ([NVD/CISA KEV record](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-36260)) [official]. On the broker, Mosquitto 2.x refuses clients until authentication is configured explicitly ([Mosquitto docs](https://mosquitto.org/documentation/authentication-methods/)) [official]. The site broker therefore runs with `per_listener_settings true`:
> - no anonymous listener;
> - per-device credentials (a password file at this scale, or the Dynamic Security plugin's roles), with the edge's role the only one allowed to publish state topics and the board and app roles subscribe-only;
> - TLS on any listener reachable beyond the edge's own VLAN.
>
> ACL and TLS syntax follow the mosquitto.conf manual (not re-read in this pass).

---

## W2 — CERT-In directions of 28 April 2022: applicability, clocks, logs, 6 hours

### What was found
Source: CERT-In's own FAQs on the directions (May 2022), read in full for Q1–Q43 [official]. Several FAQ answers **soften or correct** the width critic's draft, which says logs must stay "within India" and clocks must use NIC/NPL.

**Applicability**
- Q7: the directions apply to "Service providers, intermediaries, data centres, body corporate", VPS, cloud and VPN providers, and others, and "Government organisations". "Individual citizens are not covered".
- Q25: "body corporate" takes the IT Act s.43A meaning, "any company and includes a firm, sole proprietorship or other association of individuals engaged in commercial or professional activities". Whether a private university such as AU falls under this is **not settled by the FAQ**. It is a legal-cell question.
- **Incident reporting applies regardless.**
  - Q28 and Q31: "applicable to all entities in so far as reporting of a cyber incident is concerned".
  - Q26: "any entity whatsoever, in the matter of cyber incidents".
  - Q10: under Rule 12 of the CERT-In Rules 2013, listed incidents must be reported "by any organization or corporate entity".

**6-hour reporting**
- Q24: report "within 6 hours of noticing the incident or being brought to notice about such incident".
- Q30: partial information is acceptable at first, with the rest "later within reasonable time". The 6-hour criteria include severe DoS, DDoS and intrusion, data breaches or leaks, large-scale or frequent intrusions, and "cyber incidents impacting safety of human beings".
- Q13: the obligation is "neither transferrable nor indemnified".
- Q29: body corporates must designate a Point of Contact.
- Q23: penalties under s.70B(7) are to be used "reasonably and on occasions when the non-compliance is deliberate".

**Logs**
- Q35: "The logs may be stored outside India also" as long as they can be produced to CERT-In "in a reasonable time". This **corrects** the draft's "within India".
- Q37: examples are firewall, IPS, SIEM, web, database, mail and proxy logs, event logs of critical systems, application logs, and SSH and VPN logs. "both successful as well as unsuccessful events shall be recorded". The list is "not exhaustive".
- The 180-day rolling period comes from direction (iv). The width critic read it; it is not restated in the FAQs read here.

**Clocks**
- Q40: "Organisations may use accurate and standard time source other than" NPL and NIC, provided it "conforms to time provided by NTP Servers of NPL and NIC". IST is not required; UTC with the time zone recorded is fine.
- Q42: cloud customers "may continue to use" native cloud time services.
- Q43: configure the NIC or NPL servers as the source in the enterprise NTP server.

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://www.cert-in.org.in/PDF/FAQs_on_CyberSecurityDirections_May2022.pdf | 2026-11-28 | official FAQ (image PDF, read pp. 1–18) |
| https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf | read by width critic | official directions |

### Suggested wording (replaces the width critic's W2 insert)
> CERT-In's April 2022 directions under IT Act s.70B also shape operations ([directions](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf); [CERT-In FAQs, May 2022](https://www.cert-in.org.in/PDF/FAQs_on_CyberSecurityDirections_May2022.pdf)) [official].
> - **Incident reporting binds AU whatever its legal form.** CERT-In says the directions apply "to all entities in so far as reporting of a cyber incident is concerned" (FAQ Q28, Q31). A listed incident must be reported "within 6 hours of noticing" it (Q24), with partial details allowed at first (Q30). The listed incidents include attacks on IoT devices and DoS (Annexure I). The runbook therefore names AU IT's CERT-In point of contact and a 6-hour escalation path.
> - **Logs and clocks may also bind AU.** These duties apply to a "body corporate" in the IT Act s.43A sense (Q25). Whether a private university is one is for the legal cell. They are cheap, so the project adopts them anyway.
>   - Edge, broker, core-access and admin-action logs, successful and failed events alike, are kept for a rolling 180 days (direction (iv); Q37). They may sit outside India if they can be produced to CERT-In "in a reasonable time" (Q35), so the Mumbai core is convenient, not mandatory.
>   - Clocks sync to the NIC or NPL NTP servers, or to a source that conforms to them (Q40, Q43). A cloud host's native time service is acceptable (Q42). The generic `in.pool.ntp.org` is replaced with NIC/NPL servers, configured in chrony on edges and the core [hostnames to confirm with AU IT].

---

## W8 — Accessible parking in India (Harmonised Guidelines 2021)

### What was found
- **The 2021 text itself was not retrieved.** The NIUA PDF exceeded 10 MB, and DEPwD refused the connection, as it did for the width critic. The figures below are the 2016 edition plus snippets about the 2021 edition.
- **Status of the 2021 edition.**
  - MoHUA released the *Harmonised Guidelines and Standards for Universal Accessibility in India 2021*, which supersedes the 2016 barrier-free guidelines. A Ministry of Water Resources circular of 27 Dec 2021 asks that it be adopted in construction and says it is hosted by CPWD and NIUA [official circular, snippet].
  - PIB (Ministry of Social Justice) reports that the guidelines were amended into the RPwD (Amendment) Rules 2023 by notification **G.S.R. 413(E) of 5 June 2023** [official, snippet]. This makes them the RPwD accessibility standard, not merely advisory.
  - Parking is **Section 10.1** of the 2021 edition (Assam GMDA overview) [snippet].
- **Bay size may differ in 2021.** A Delhi government tender accessibility checklist asks whether the accessible bay is **3600 × 6000 mm** [snippet, secondary]. The 2016 edition says 5000 × 3600 mm with a 1200 mm transfer zone (width critic, read). If 6.0 m is the 2021 length, accessible bays may also be longer than UC's drawn bays.
- **2016 edition, §10.1.3–10.1.5 (width critic, read) [official]:**
  - two accessible spaces per 25 car spaces;
  - within 30 m of an accessible entrance or lift;
  - 2400 mm entrance height clearance;
  - International Symbol of Accessibility 1000–1500 mm on the bay;
  - vertical sign at least 2100 mm high.
- **Not fetched (budget):** UGC's 2022 accessibility guidelines for higher-education institutions, and side-wheel adapted-scooter dimensions.

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://tcp.goa.gov.in/wp-content/uploads/2022/07/Harmonised-guidelinesd.pdf | read by width critic | official, 2016 edition |
| https://pib.gov.in/PressReleasePage.aspx?PRID=1932296 | 2026-11-28 | official press release (snippet) |
| https://mowr.nic.in/core/Circulars/2022/Coord._27-12-2021.pdf | 2026-11-28 | official circular (snippet) |
| https://discomm.delhi.gov.in/sites/default/files/discomm/tender/annexure_ii_docx.pdf | 2026-11-28 | Delhi govt tender checklist (snippet, secondary) |
| https://niua.in/intranet/sites/default/files/2262.pdf | 2026-11-28 | official 2021 edition, **not retrieved** (over 10 MB) |

### Suggested wording (replace "(accessible-parking norms were not researched)" and insert after "These are design drawings, not a site count")
> **Accessible bays are a legal input.** India's *Harmonised Guidelines and Standards for Universal Accessibility 2021* (parking in §10.1) superseded the 2016 guidelines and were brought into the RPwD Rules by G.S.R. 413(E) of 5 June 2023 ([PIB](https://pib.gov.in/PressReleasePage.aspx?PRID=1932296)) [official, snippet]. The 2016 edition asks for two accessible car spaces per 25, each at least 5.0 × 3.6 m with a 1.2 m transfer zone, within 30 m of an accessible entrance or lift. It also asks for a 1.0–1.5 m wheelchair symbol on the bay, a sign at least 2.1 m high and 2.4 m height clearance at the car-park entrance ([2016 edition, §10.1](https://tcp.goa.gov.in/wp-content/uploads/2022/07/Harmonised-guidelinesd.pdf)) [official]. A Delhi government checklist based on the 2021 text uses 3.6 × 6.0 m [snippet], so Estate should confirm the 2021 dimensions before marking. For 96 bays that means about eight accessible bays near the lift lobbies, costing roughly four standard bays at 3.6 m wide (96 → about 92) [derived]. They fall where the car-bay analysis found the hardest views. They should be two-witness and never grey, and drop-rod sensors must keep at least 2.4 m clear.

---

## D7 — Polling a CDN-cached JSON snapshot instead of push

### What was found
**Cloudflare caching [official docs]**
- Origin `Cache-Control` is honoured at the edge on the Free plan: Origin Cache Control is on by default, and "Free, Pro and Business customers have this feature enabled by default".
- The docs state **no minimum** for an origin-supplied `max-age`. Values must be integers.
- `stale-while-revalidate` is supported. It is disabled if `s-maxage` is used and ignored when Always Online is on.
- **Gotcha 1: Cache Rules.** The minimum Edge Cache TTL set through Cache Rules is **2 h on Free**, 1 h on Pro and 1 s on Business or Enterprise. A short TTL on Free must therefore come from origin headers, not from a rule.
- **Gotcha 2: browser caching.** For browser caching, Cloudflare "respects whichever value is higher" of Browser Cache TTL and the origin `max-age`, and the default Browser Cache TTL is 4 h. Unless the zone is set to "Respect Existing Headers", or the PWA fetches with `cache: 'no-store'`, browsers would hold a stale snapshot.

**Cloudflare R2 pricing [official]**
- Storage: $0.015/GB-month.
- Class A (writes): $4.50 per million; Class B (reads): $0.36 per million.
- Free tier each month: 10 GB, 1 M Class A, 10 M Class B.
- Egress is free.

**Not fetched:** Firebase Hosting update limits.

### Derived
**Latency**
- Added app staleness is up to W + T + P, where W is the snapshot write interval, T the edge TTL and P the poll interval.
- At W = 2 s, T = 2 s, P = 3 s: up to **+7 s** (mean ≈ +3.5 s).
- At W = 1, T = 1, P = 2: up to +4 s.
- The depth critic's conservative app free-latency p95 at N = 10 s is 14.6 s. Polling therefore takes it to ≈18.6–21.6 s, **breaching a 15 s app contract** [derived]. The gate board is unaffected, because it is on site MQTT.

**Request cost**
- Hundreds of viewers polling every 3 s is about 100 req/s, or ≈259 M requests a month.
- Served uncached from R2, that is ≈$90 a month in Class B reads.
- With the edge cache, origin reads fall to roughly one per TTL per Cloudflare location serving AU, ≈1.3–4 M a month at T = 2 s, inside R2's free 10 M [derived].
- Writing the snapshot to R2 every 2 s is ≈1.3 M Class A a month per site: ≈$19 a month for four sites at 2 s, ≈$5 at 5 s.
- Writing it to the core's own disk behind Cloudflare costs nothing extra [derived].

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://developers.cloudflare.com/cache/concepts/cache-control/ | 2026-11-28 | official docs |
| https://developers.cloudflare.com/cache/how-to/edge-browser-cache-ttl/ | 2026-11-28 | official docs |
| https://developers.cloudflare.com/r2/pricing/ | 2026-11-28 | official pricing |

### Suggested wording (backend table row, and insert before "**Choose the self-hosted core**")
> **Polling-only snapshot (simplest to own).** The core writes one sequence-stamped JSON per site every 1–2 s to its own web server. That server sends `Cache-Control: public, max-age=1, stale-while-revalidate=2`, and Cloudflare honours origin cache headers on the Free plan ("enabled by default"; Cache Rules cannot go below 2 h on Free) ([Cloudflare](https://developers.cloudflare.com/cache/concepts/cache-control/)) [official]. The zone's Browser Cache TTL must be set to "Respect Existing Headers", or the PWA must fetch with `cache: 'no-store'`. Otherwise Cloudflare's 4-hour default wins, because it "respects whichever value is higher" ([Cloudflare](https://developers.cloudflare.com/cache/how-to/edge-browser-cache-ttl/)) [official].
> - **What it removes.** Centrifugo, browser SSE and the 20,000-connection load test. About 100 polls a second are served almost entirely from the edge.
> - **Where the snapshot lives.** Do not serve it uncached from R2: about 259 M reads a month would cost ≈$90 a month at $0.36 per million beyond the free 10 M ([R2 pricing](https://developers.cloudflare.com/r2/pricing/)) [official; derived].
> - **The price is latency.** Write interval, TTL and poll interval add up to 4–7 s. That pushes the app's conservative free p95 from ≈14.6 s to ≈18.6–21.6 s at N = 10 s [derived]. Polling therefore fits only if the app's contract is ≤20 s (the gate board keeps ≤15 s on site MQTT), or if N is shortened on two-witness bays.
>
> Under the ownership rule, pilot polling first. Add push only if users need updates faster than one poll interval.

---

## W13 — AU academic calendar 2026–27 and procurement norms

### What was found
- **Official calendar: not obtained.** web.archive.org is blocked for this fetcher, and ahduni.edu.in pages returned 403 in earlier rounds. No official 2026–27 AU calendar appeared in search.
- **Third-party indications [snippet, unverified]:**
  - AcademicJobs lists New Student Orientation on **20 Jul 2026** and Fall (Monsoon) Semester commencement on **27 Jul 2026**, marked "approximate".
  - IndCareer describes a Monsoon Semester (Aug–Dec) and a Winter Semester (Jan–May). It gives Winter 2026 mid-semester exams of 21 Feb–1 Mar 2026 and end-semester exams of 26 Apr–3 May 2026. The same page says "No time tables available", so it is low reliability.
  - Collegedunia reports UG 2027 pre-registration opening 1 Oct 2026, which is about admissions, not exams.
- **Derived.** If AU keeps a Monsoon Aug–Dec / Winter Jan–May pattern, end-semester exams for Monsoon 2026 most likely fall in **early-to-mid December 2026**, followed by a winter break. The first representative term-time weeks after today (28 Nov 2026) are then probably **mid-January 2027 onwards** [derived from snippets; confirm with the Registrar]. Phase 0 ramp counts and coverage frames taken in December would understate demand.
- **Student handbook.** Search shows it at an ahduni.edu.in path, not S3, which the lead could open in a browser: https://ahduni.edu.in/site/assets/files/27594/studenthandbook2025_aug8_25.pdf [not fetched].
- **Procurement norms for Indian private universities: not fetched (budget).** The General Financial Rules 2017 bind central government bodies, not private universities [background]. AU's own purchase policy (quotation thresholds, committee) must come from AU Accounts or Purchase.

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://www.academicjobs.com/employers/ahmedabad-university/6389/academic-calendar | 2026-11-28 | job-board listing (snippet) |
| https://indcareer.com/ahmedabad-university-ahmedabad/time-tables | 2026-11-28 | aggregator (snippet, low reliability) |
| https://web.archive.org/web/2026/https://ahduni.edu.in/academics/schools-centres/office-of-the-dean-of-students/academic-calendar/ | 2026-11-28 | **failed** (blocked) |

### Suggested wording (replace "The AU academic calendar was not retrieved")
> AU's official 2026–27 calendar could not be retrieved: its pages return 403 to automated fetchers, and the Wayback Machine was unreachable. Third-party listings put Monsoon 2026 commencement at about 27 July 2026 and describe Monsoon (Aug–Dec) and Winter (Jan–May) semesters ([AcademicJobs](https://www.academicjobs.com/employers/ahmedabad-university/6389/academic-calendar)) [snippet, approximate]. Monsoon end-semester exams therefore probably fall in December 2026, followed by a break. The first representative term-time weeks for Phase 0 counts and for Gate B are then likely mid-January 2027 onwards [derived; the Registrar confirms]. AU's purchase policy (quotation thresholds, purchase committee, lead times) is not public. It is a Phase 0 question for Accounts, because central GFR 2017 rules do not bind a private university [background].

---

## D17 — India's CCTV security-testing regime (Essential Requirements, STQC)

### What was found [all snippet; official text not opened]
- MeitY amended the *Electronics and Information Technology Goods (Requirement of Compulsory Registration) Order, 2021* for CCTV cameras on **9 Apr 2024**. The Essential Requirements were notified in the gazette on 6 Mar 2024. STQC labs test cameras against them.
- Deadlines conflict across sources:
  - "mandatory from 9 Apr 2025" (IndiaFilings);
  - the relaxation "ends on 01 April 2026", after which non-conforming CCTV "cannot be legally sold" (Matrix Comsec, a vendor);
  - a Tribune item on a recommended extension;
  - an STQC letter of 18 Dec 2025 to labs (not read).
- Lab capacity is reported as a bottleneck.

### Sources
| URL | Accessed | Type |
|---|---|---|
| https://www.stqc.gov.in/sites/default/files/2024-05/IoTSCS-P01-Procedure-for-CCTV-Testing-Evaluation-and-Certification.pdf | 2026-11-28 | official procedure (snippet) |
| https://www.matrixcomsec.com/stqc-certification-er-compliance-for-cctv-cameras/ | 2026-11-28 | vendor (snippet) |
| https://www.indiafilings.com/learn/stqc-certification-mandatory-for-cctv-products-in-india/ | 2026-11-28 | compliance consultant (snippet) |
| https://www.stqc.gov.in/sites/default/files/2025-12/Letter%20dated%2018.12.2025.pdf | not read | official letter |

### Suggested wording (append to the camera-price footnote)
> Since 2024, CCTV cameras sold in India fall under MeitY's Compulsory Registration Order, with security "Essential Requirements" tested by STQC. Industry sources say sale of non-conforming cameras ended on 1 April 2026 [snippet; confirm on the STQC and BIS registers]. Before ordering, check each camera SKU against the STQC and BIS lists and AU IT's brand policy. Listing prices may be for uncertified stock.

---

## Not fetched (budget exhausted), so these stay as the critics' snippets or open questions
- **W11:** NBC 2016 Part 4 sprinkler clearance, FRLS/LSZH cable, fire-tender access.
- **W19:** MoHUA 2019 bye-law amendment on EV-ready parking; Gujarat GDCR EV provisions.
- **D10:** Hailo-8 M.2 price in India; Frigate Hailo-8 with N100 benchmarks.
- **D13:** SSIP 2.0 GR, proof-of-concept eligible expenditure and asset ownership.
- **D16:** single-colour outdoor P10 brightness and price.
- **W14:** whether AU guards are agency staff (a site question in any case).
- **W8 extras:** the UGC 2022 accessibility guidelines and side-wheel scooter dimensions.
- **D7 extras:** Firebase Hosting limits.
- **D6 extras:** the US DOT TPIMS lessons-learned page (403 for the dialectic critic).
- **D5 extras:** Axis and Uniview fisheye parking products; an official fisheye datasheet with a mounting-height table.
