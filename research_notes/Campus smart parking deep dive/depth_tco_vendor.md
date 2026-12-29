# Depth locus L5: Vendor vs DIY total cost of ownership (5 and 10 years) for live parking availability at Ahmedabad University

Prepared 2026-11-28. Scope: audit locus D.5 ("Vendor quotes and 5-year TCO with a real BOM"), audit weak claims W1–W4 and contradictions C4, C10, C15, C22.

**Ground rules**
- `query.md` was re-read before finishing. The relevant requirements are "cost effective in the longer run ensuring it's cheaper than what the vendor can provide", no number plates, open source allowed, multi-site, and "check vendor price".
- Evidence tags follow the audit legend: [M] measured, [F] forum, [V] vendor claim, [L] marketplace listing, [S] search snippet only (page not read), [C] colleague's PDF, [E] this note's assumption, [D] derived arithmetic. **[O]** is added here for official council or government documents read in full.
- All money is INR. 1 lakh (L) = ₹1,00,000.
- FX rates:
  - ₹93.5/USD: the rupee was 93.49 on 19 Nov 2026 ([Deccan Herald](https://www.deccanherald.com/business/rupee-slides-8-paise-to-9349-against-us-dollar-in-early-trade-4223624)) [S].
  - ₹125/GBP: 123.99–125.76 on 13 Nov 2026 ([Business Recorder](https://www.brecorder.com/trends/indian-forex)) [S].
- Prices were accessed on 2026-11-28 unless stated.
- **Base case (from `floor_plan_analysis.md`, measured from the drawings):**
  - UC = **96 car bays** (B-1 49, B-2 47) and **about 304 two-wheeler (2W) places** (range 245–355; B-1 122, B-2 182).
  - Sensing layout per level: **about 12–13 across-the-aisle car-bay camera views plus about 8–10 2W count views**.
  - **3 ramp counting points** in total.
  - **At most about 16 car bays** may need per-bay sensors as a fallback.
  - The edge box is likely to sit in the **68 m² G.10 BMS/Security/Hub Room** next to the ramp mouth.
  - Bay count is a parameter (49 / 96 / ~200).
- **The model is a reproducible Python script** with every line item. Its scratchpad copy is `D:\DevCaches\UserTemp\claude\a31e7d8bf94f43ba\cc04221d-9dfa-441d-8ade-dc67e12dd82c\scratchpad\tco_model_v2.py`, which is session-temporary. The arithmetic is restated below.

---

## Q1. What do vendors actually charge? Indian all-in per-slot quotes, tender BOQs, global per-space SaaS, and AMC %

### Takeaway
- **Only one Indian per-slot price exists**, from the Houston Systems blog:
  - sensor guidance ₹2,500–6,000 per slot;
  - camera guidance ₹6,000–12,000 per slot;
  - hybrid ₹5,000–10,000 per slot.
- **That price is all-inclusive**: signboards, software, controllers, cabling, installation and training. Only two-wheeler counting may legitimately be added on top.
- **No Indian tender BOQ with a per-bay PGS rate was found** (GeM, CPPP, AAI, smart cities, IIT/NIT).
- **Official overseas contracts and list prices are far higher** per bay. The evidence comes from Boroondara, Palo Alto/INDECT, Walter P Moore and AppyWay G-Cloud.
- **Per-camera SaaS does not fit UC's geometry.** Parkinto's $69/camera/month on UC's roughly 25 car-bay views comes to about ₹97 lakh over 5 years.
- **AMC evidence clusters at 5–10% of capex per year:**
  - Indian CCTV tenders: 5% minimum, escalating to 6–8%;
  - Boroondara 9.5%;
  - Palo Alto ≤7.8%;
  - Seattle 7%.
- **Outliers:**
  - licences at 20%;
  - one Bengaluru estimate at about 20%;
  - battery-sensor systems also need about 35% of capex as a sensor replacement at year 5.

### Cited Findings

**Indian integrators and marketplaces**
- **Houston Systems blog** (13 Jan 2026, read in full on its mirror) [V]: "Automated (sensor-based)" ₹2,500–6,000, "Camera-based" ₹6,000–12,000, "Hybrid" ₹5,000–10,000 per slot.
  - Its "Cost Breakdown: What You're Actually Paying For" lists detection hardware, LED indicators and digital signboards, central guidance software, controllers/networking/cabling, installation/testing/commissioning, and training.
  - Caveat: "Indicative ranges; final pricing varies by project size and features."
  - Facility averages: Hospital ₹2,500–6,500, IT Park ₹3,000–7,000, Airport ₹7,000–12,000.
  - It gives no AMC figure and no GST statement.
  - Source: [Blogspot mirror](https://boombarrierprice.blogspot.com/2026/01/car-parking-guidance-system-camera.html)
- **IndiaMART "system" listings never state a slot count** [L]. Prices seen: Coldwire ₹5,300; Solinvo ₹10,000; Dynamics Enterprises ₹26,500; Hitechno ₹90,000; ParkX ₹2,95,300 ("excluding all taxes"); Scarlet ₹3,00,000; The Parking Scout ₹3,20,000. Parkomate (ultrasonic indoor, Mumbai) shows no price. Source: [IndiaMART PMS category](https://m.indiamart.com/impcat/parking-management-system.html); [ParkX](https://www.indiamart.com/proddetail/parkx-parking-guidance-system-2853484379991.html); [Parkomate](https://m.indiamart.com/parkomatesolutions-mumbai)
- **Retail parts per bay** [L]: an ultrasonic sensor at ₹4,000–7,500 plus an LED indicator at ₹3,499 makes **₹7,500–11,000 per bay before installation**, above the blog's all-in range. Source: first-round [vendor_pricing_india.md §1](../UC%20basement%20smart%20parking%20plan/vendor_pricing_india.md)
- **Counting-only turnkey** [L]: ₹10,00,000 "excluding taxes" for 2W and 4W counting plus display. Source: [IndiaMART ID Tech](https://m.indiamart.com/proddetail/automatic-vehicle-counting-systems-solution-23321993197.html?pos=2)
- **Video-counting licence** [L]: ₹35,000 per camera (3 lanes), one-time, "AMC/Updates @20% after 1 Yr". Source: [IndiaMART Intellinet of Things](https://m.indiamart.com/intellinetofthings/video-analytics.html)

**Indian tenders: searched, nothing rate-bearing at per-bay level**
- **Concessions and civil works only:**
  - Chennai Airport car-park concession: estimate ₹1,60,45,675 (Nov 2022) [S];
  - AAI Jaipur AVDGS ₹2.12 cr, which is aircraft docking, not cars [S].
  - Source: [TenderDetail aggregator](https://www.tenderdetail.com/Indian-tender/smart-parking-system-tenders); [AAI car-park NIT](https://www.aai.aero/system/files_force/tender/CarparkNIT.pdf?download=1)
- **DDA Bhikaji Cama Place MLCP** (432 cars, about ₹40 cr EPC) includes a "Parking Guidance and Management System" with no separate price [S]. Source: [The Hans India](https://www.thehansindia.com/news/cities/new-delhi/delhi-l-g-opens-rs-40-crore-multi-level-parking-at-bhikaji-cama-place-1141835)
- **Puducherry Smart City MLCP tender** bundles a PGS (LED signage plus app) inside a mechanised-parking package with a ₹20 lakh EMD [S]. Source: [PSCDL tender](https://pondicherrysmartcity.in/admin/tender/20210204110812461342318.pdf)
- **IIT Guwahati LAN BOQ** (NIT dated 18 Dec 2024; read; rates left blank for bidders) uses CPWD wording: "Supplying and drawing of UTP 4 pair CAT 6 LAN Cable in the existing surface/ recessed Steel/ PVC conduit". It notes "Quoted rate should be inclusive of all Taxes." [O]. Source: [IITG BOQ](https://iitg.ac.in/pdf/7aa99d4e59fde9ab3e1331949111aff9.pdf)

**Overseas official contracts and list prices**
- **City of Boroondara, Kew Junction PGS** (agenda 27 Aug 2018, read in full) [O]. It uses an in-ground sensor per bay plus dynamic signs. Source: [Boroondara agenda 7.2](https://www.boroondara.vic.gov.au/sites/default/files/2018-08/7.2.%20%20Contract%202018-110%20Parking%20Guidance%20System%20-%20Kew%20Junction.pdf)
  - Capex AUD 538,042, including "installation of sensors, dynamic information signage, power connection and staff training".
  - O&M AUD 51,224 a year, **9.5% of capex** [D], covering app hosting, sensor and signage maintenance and modem comms. "It is exclusive of sensor battery replacement."
  - "Sensors have a 5 year battery life and will require full replacement". That costs about AUD 190,500, **35% of capex** [D].
  - Seven bids, including Smart Parking Ltd and Telstra.
  - For 80 deck spaces "the concrete slab depth was found to be too thin" for sensors, so entry/exit loop counting was used instead. This matters for basement slabs.
  - The bay count is not public.
- **City of Palo Alto, INDECT camera PGS** (staff report 9 Aug 2021, read in full) [O]. Source: [Palo Alto staff report 11680](https://www.cityofpaloalto.org/files/assets/public/agendas-minutes-reports/reports/city-manager-reports-cmrs/2021/id.-11680.pdf)
  - Design-build cost $2,241,310 for 3 garages, plus up to $224,131 in change orders.
  - Ongoing "service, maintenance, and online hosting" is about **$175,000 a year** for 4 garages, ≤7.8% of the 3-garage capex [D].
  - Each ceiling sensor can "show the status of up to six parking spaces".
  - "license plate recognition capabilities that can be enabled later". This conflicts with UC's no-plates rule unless contractually disabled.
  - "Number of Proposals Received: 1", after 34 consultants were contacted, and a standardisation exemption was used. This is a lock-in signal.
- **Walter P Moore** (consultant, 31 Mar 2021) [consultant/V]. Source: [FacilitiesNet](https://www.facilitiesnet.com/facilitiesmanagement/article/parking-facility--19195)
  - Space-by-space guidance "$450 to $650 per each parking space", i.e. ₹42,075–60,775 per bay [D].
  - Count systems "can run approximately $20,000 per lane", and above 2,000 spaces they "sometimes must calibrate twice a day".
- **AppyWay, UK G-Cloud 14 pricing document 2024-5** (read) [O-list]. Source: [G-Cloud 14 pricing PDF](https://assets.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-14/documents/707288/494381627933114-pricing-document-2024-04-29-1628.pdf)
  - Bay sensor £200 each (up to 199 units), £185 (200–500), £160 (500+); base station £3,000.
  - Sensor API £90 per unit per year (up to 199 units).
  - "all pricing excludes VAT"; "Installation of Hardware additional available service".
- **Parkinto camera SaaS** (blog 24 Aug 2026, 2026 price list) [V-list]. Source: [Parkinto business case](https://parkinto.ai/parking-occupancy-detection-cost-business-case/)
  - "$69 / camera / month"; statistics add-on $89 per site per month.
  - Coverage "typically 25–35 outdoor spaces" per camera, "about 100 at most, with an ideal viewpoint".
  - Cameras and installation are budgeted separately.
- **Smart Parking Ltd contracts** (search summaries only) [S]. Source: [Parking.net Wellington](https://www.parking.net/parking-news/wellington-parking-sensors)
  - Cardiff: about £900k, 5-year monthly-paid contract, 3,300 sensors, so about £54.5 per sensor per year = ₹6,818 per bay per year [D].
  - Wellington: NZ$1.4 M over 5 years for 3,000 sensors, about NZ$93 per sensor per year [D].
- **SFpark running cost**: about $10 per sensor per month (academic) [S]. Source: [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S2212012218301072)
- **Parquery, Cleverciti, Nwave**: no public per-space price. Nwave is "custom and quote-based"; Cleverciti sells through Sourcewell contract 120423-CLVR (pricing behind a login). Source: [FitGap Nwave](https://us.fitgap.com/products/047136/nwave-technologies); [Sourcewell](https://sourcewell-mn.gov/cooperative-purchasing/120423-CLVR)
- **US DOT**: ultrasonic sensors cost "$300 to $500 per space, depending on local labor costs", i.e. ₹28,050–46,750 per bay. Source: [USDOT ITS JPO](https://www.itskrs.its.dot.gov/2020-sc00464)

**AMC / O&M**
- **SPMCIL India Security Press CCTV tender (Mar 2023)**: CAMC "should not be less than minimum 5% of the CAPEX cost of material", and CAMC is counted in evaluation [S]. Source: [SPMCIL tender](https://ispnasik.spmcil.com/wp-content/uploads/2023/03/014-Fair-tender-for-CCTV-30.03.23-2.pdf)
- **One aggregator-listed Indian CCTV tender**: CAMC 6% / 7% / 8% of equipment cost in post-warranty years 1–3 [S]. Source: [Tender18](https://www.tender18.com/all-india-tenders/keyword-tenders/cctv-surveillance-equipment-tenders)
- **Seattle PGS**: maintenance "7% of the hardware capital costs" plus "0.25 full time equivalent" staff [S; direct fetch 403]. Source: [USDOT ITS](https://www.itskrs.its.dot.gov/2008-l00456)
- **Bengaluru smart-parking plan**: ₹40 cr capex with ₹8 cr a year maintenance, i.e. 20% [S; fetch 403]. Source: [Deccan Herald](https://www.deccanherald.com/india/karnataka/smart-parking-facility-717443.html)
- **Licence AMC** 20% (Intellinet) [L]. **Colleague**: "10–15% annual maintenance" [C]. **Surat**: ₹65 per car bay per month, from a 2018 bidder proposal, not an award [S].

### Inferences
- **Planning bands used:**
  - AMC 5% / 10% / 15% of capex per year after a 1-year warranty;
  - 10-year refresh 0% / 15% / 35% of capex (35% = Boroondara's battery replacement).
  - Surat's ₹65 per bay per month is ₹74,880 a year at 96 bays, 13–31% of the Houston capex. That is above every official percentage, so it was dropped.
- **₹2,500 per slot all-in is a best case.** It sits below Indian retail parts (₹7.5–11k per bay) and far below official overseas contracts (₹28–61k per bay) [D]. It is not credible without a written quote.
- **Camera SaaS priced per camera is wrong for basements.** The floor-plan layout covers 96 bays with about 25 views (about 3.8 bays per view), against 25–100 outdoors.

### Gaps
- No written Indian quote and no awarded per-bay PGS rate. W1's confirmation test (two quotes plus one BOQ within ±30%) is unmet.
- Bay counts for Boroondara and Palo Alto are not public.
- No Parquery or Cleverciti price. Bosch's sensor was not researched.
- The SPMCIL and Bengaluru figures come from search summaries.

---

## Q2. Labour: installation rates, Ahmedabad day rates, and who maintains the system after students graduate

### Takeaway
- **Installation labour is modest:**
  - CPWD-style rates are about ₹49 per metre to supply and draw Cat6 through conduit, and about ₹53 per metre for 20 mm PVC conduit (2014–2018 Delhi schedules).
  - An Ahmedabad electrician costs about ₹825 a day and a helper about ₹600.
  - The 28-camera floor-plan layout (about 1,380 m of cable) costs about ₹74k to install at market labour rates, or about ₹1.9 L at escalated CPWD contractor rates.
- **Operations after hand-over is the cost that decides the comparison:**
  - 0.1 FTE of a ₹30k/month IT person = ₹36k a year;
  - Seattle-style 0.25 FTE = ₹90k a year.

### Cited Findings
- **CPWD DSR (E&M) 2018, item 1.53**, Cat6 "in existing … conduit": ₹49 per metre for one run, ₹82 for two runs [S]. The 2013 edition had ₹31 per metre [S]. Source: [DSR E&M 2018 copy](https://civil.amitkumarsachin.com/wp-content/uploads/2022/08/Delhi_Schedule_of_Rates-ELECTRIC-2018.pdf); [CPWD DSR E&M 2013](https://www.cpwd.gov.in/Publication/DSR_EnM2013.pdf)
- **CPWD DSR E&M 2014, item 1.21.1**: 20 mm medium-class PVC conduit, surface or recess, ₹53 per metre; 25 mm ₹65; 20 mm steel ₹121 [S, unofficial copy]. Source: [Scribd DSREnM14](https://www.scribd.com/document/351469758/DSREnM14-pdf)
- **CPWD DSR 2023** is the current edition (Oct 2023); its E&M Cat6 rate was not found [S]. Source: [InfraLens guide](https://infralens.in/knowledge/dsr-2023-complete-guide-civil-em-walkthrough)
- **InfraLens Ahmedabad labour** (page "updated 24 Oct 2026"; values "inferred from brand premium", so an estimate): electrician ₹825/day (₹700–950), helper ₹600 (₹500–700). Source: [InfraLens Ahmedabad](https://infralens.in/prices/labour/ahmedabad)
- **Gujarat minimum wage, 1 Apr–30 Sep 2026**: skilled, Zone I ₹474 + ₹60.50 VDA = **₹534.50 a day**. This is a legal floor [S]. Source: [ComplianceBook](https://compliancebook.in/minimum-wages-gujarat/); [notification copy](https://rajconjnd.com/wp-content/uploads/2026/09/gujarat-minimum-wages-01-04-2026-to-30-09-2026.pdf)
- **IT-support pay in Ahmedabad** [S]. Source: [Payscale](https://payscale.com/research/IN/Job=Support_Engineer%2C_Information_Technology_(IT)/Salary/320a0a58/Ahmedabad); [Indeed](https://in.indeed.com/explorer/it-support-jobs-ahmedabad,-gj); [Hyring](https://hyring.com/jobseeker-toolkit/salary/it-support-engineer-salary-in-ahmedabad)
  - Payscale ₹2.33–2.53 L a year;
  - Indeed ₹22,448 a month;
  - Hyring median CTC ₹3.7 L a year (≈ ₹30.8k a month).
- **Seattle PGS**: 0.25 FTE plus 7% hardware maintenance [S]. **Walter P Moore**: count systems need daily calibration labour [consultant].
- **Adversarial search**: no documented campus parking system abandoned after its student builders left was found. That is not proof of safety. Source: [search incl. Stanford arXiv 1712.02741](https://arxiv.org/html/1712.02741)

### Inferences
- **Install model** [D/E]:
  - Team-day ₹1,425; assumed output about 60 m of conduit plus cable a day and about 6 camera mounts a day [E].
  - Mid case: about ₹25 per metre of conduit material plus team-days.
  - High case: CPWD all-in (₹49 + ₹53 per metre) × 1.3 escalation [E], which includes the cable.
- **Cable lengths** [E]: 40 m average per camera (PoE switches placed per level), 2 × 80 m uplinks to G.10, 100 m to the gate board, and 8 m per bay sensor.
  - Layout D2b: 28 × 40 + 160 + 100 = 1,380 m.
  - Mid-case install = 1,380 × ₹25 + 28 team-days × ₹1,425 = ₹34,500 + ₹39,900 = **₹74,400**.
  - High-case install = 1,380 × ₹102 × 1.3 (₹1,82,988) + 5 team-days of mounting × ₹1,650 (₹8,250) = **₹1.91 L**.
- **Ops-labour bands:**
  - low ₹15k a year (about 2.5 hours a week of existing IT staff);
  - mid ₹36k (0.1 FTE at ₹30k a month);
  - high ₹90k (0.25 FTE, the Seattle ratio).
- **Who maintains after graduation:**
  1. **Estate/IT owner, a few hours a week**, ₹15–36k a year: the base case.
  2. **Local CCTV integrator CAMC on hardware only**, at 5–8% of hardware capex a year (SPMCIL floor, aggregator escalation). That is ₹10.6–17k a year for D2b mid. Software stays with IT, the student club and the public repo.
  3. **Paid freelancer or integrator re-engineering at hand-over**: ₹1.5 L one-off [E, unsourced].
  4. **Student-club succession**: ₹0 cash, highest risk.

### Gaps
- No 2023+ CPWD or Gujarat SOR E&M rates (a 30% escalation is assumed).
- No Ahmedabad integrator AMC rate card or freelancer rate.

---

## Q3. Real BOMs for the DIY architectures (UC base case)

### Takeaway
- Five DIY variants were costed. One-time cost (mid), including 10% spares, installation, commissioning and 10–20% contingency:

| Variant | What it is | One-time (mid) |
|---|---|---|
| D1 | Existing CCTV only | ₹1.27 L |
| D2a | + 12 cameras (9 gap + 3 ramp) | ₹2.76 L |
| D2b | The floor-plan layout: 25 car-bay + 3 ramp cameras; 2W counts on existing CCTV | **₹4.36 L** |
| D2c | Full dedicated: 46 cameras including 18 for 2W counts, 2 edge boxes | ₹6.49 L |
| D3 | D2b + ultrasonic fallback on 16 bays | ₹5.16 L |

- **Hardware is about half of each total.** Installation, commissioning and contingency are the rest.

### Cited Findings: price provenance (accessed 2026-11-28)

| Item | Price used | Seller / source | GST | Install |
|---|---|---|---|---|
| 2 MP IP bullet camera, Hikvision DS-2CD1023G2-LIU | mid ₹2,800 (low ₹2,450; high ₹3,080) | Moglix "₹2,799 (incl. of all taxes)", MRP ₹7,299 ([Moglix](https://www.moglix.com/hikvision-2mp-28mm-fixed-network-bullet-camera-ds-2cd1023g2-liu/mp/msn19z2je8j853)). IndiaMART ₹2,450 / ₹2,650 ([IndiaMART](https://m.indiamart.com/proddetail/hikvision-ds-2cd1023g2-liu-f-2-mp-smart-hybrid-light-fixed-bullet-network-camera-2855341686430.html)). DS-2CD1023G0E-I ₹3,080 ([IndiaMART](https://m.indiamart.com/proddetail/ds-2cd1023g0e-if-hikvision-2mp-network-bullet-camera-22691946548.html)) [L] | Moglix incl.; IndiaMART unstated | Excl. |
| 8-port PoE switch, TP-Link LS108GP (8 PoE, 62 W) | ₹3,450 | mdcomputers offer price, MRP ₹6,999; stock varies ([mdcomputers](https://mdcomputers.in/product/tp-link-desktop-network-switch-ls108gp)) [L] | Retail | Excl. |
| 8-port PoE+ switch, TL-SG1008PE (high) | ₹9,995 | Moglix, incl. taxes ([Moglix](https://www.moglix.com/tp-link-8-ports-gigabit-desktop-rackmount-switch-with-8-ports-poe-plus-tl-sg1008pe-v1/mp/msnpkepzom2d9g)) [L] | Incl. | Excl. |
| Non-PoE switch, TL-SG1008D (D1) | ₹1,760 | mdcomputers ([link](https://mdcomputers.in/product/tp-link-desktop-switch-tl-sg1008d)) [L] | Retail | – |
| Cat6 UTP, 305 m box (D-Link) | low ₹7,400; mid ₹8,525 | IndiaMART ₹7,400 / ₹8,200 / ₹8,525 ([IndiaMART](https://m.indiamart.com/maheshwariinfotech)). Retail ₹12,059 (Moglix, incl.) to ₹12,100 (mdcomputers). GeM ₹4,950–8,625 ([Moglix](https://www.moglix.com/d-link-305m-multi-cat-6-cable-box/mp/msno5wnw8xqr51); [mdcomputers](https://www.mdcomputers.in/product/d-link-meters-roll-ncb-c6ugryr-305)) [L] | Mixed | Excl. |
| Edge, IT-lent PC | ₹0 | Colleague: "lent by IT — no purchase" [C] | – | – |
| Edge, refurbished Dell OptiPlex i5-8th gen (Quick Sync) | ₹16,500–21,999 (D1 mid ₹19,000; D2 low ₹16,500) | Amazon via tracker ₹16,500 (3060 SFF, 8 GB/512 GB); Eazypc 7060 ₹18,999–21,999 ([PriceHistory](https://pricehistoryapp.com/product/renewed-dell-optiplex-3060-sff-intel-core-i5-8500-8gb-ddr4-windows-10-pro-na-integerated-graphics); [Eazypc](https://eazypc.in/product/dell-optiplex-7060-sff-desktop-pc-i5-8th-gen)) [L] | Unstated | – |
| Edge, ASUS NUC 14 Essential N150 barebone | ₹13,490–20,900 (PC Studio ₹17,500 incl. taxes; primeabgb ₹18,776; mdcomputers ₹20,900) **+ RAM/SSD ₹5–8k [E]** → mid ₹24,000 | ([primeabgb](https://www.primeabgb.com/online-price-reviews-india/asus-nuc-14-essential-intel-processor-n150-16gb-ddr5-ram-512gb-ssd-mini-pc-rnuc14mnk1500000/); [mdcomputers](https://mdcomputers.in/product/asus-nuc-14-essential-mini-pc-rnuc14mnk1500000); [National PC](https://nationalpc.in/barebone/asus-nuc14-essential-kit-nuc14mnk-b-n150-processor)) [L] | Mixed | – |
| Edge, Jetson Orin Nano Super (high case) | ₹33,000 (IndiaMART) to ₹49,999–54,999 (ThinkRobotics); with an SSD [E] → ₹58,000 | ([IndiaMART](https://m.indiamart.com/proddetail/nvidia-jetson-orin-nano-super-ipc-2200-on-computers-2855704346562.html); [ThinkRobotics](https://thinkrobotics.com/blogs/product-reviews-buying-guides/jetson-orin-nano-price-complete-buying-guide-for-ai-robotics-development); Robu out of stock ([Robu](https://robu.in/product/nvidia-jetson-orin-nano-super-developer-kit))) [L] | Mixed | – |
| UPS, APC BX1100C-IN 1100VA | ₹6,600–6,990 | APC India eshop sale ₹6,600 (list ₹10,100); Estorewale ₹6,990 ([APC eshop](https://eshop.se.com/in/shop-by-category/ups.html?p=3); [Estorewale](https://estorewale.com/product/apc-back-ups-1100va-bx1100c-in)) [L] | Retail | – |
| P10 outdoor RGB module, HUB75, 32×16, 1/4 scan | ₹1,149 (×6 = ₹6,894) | Hubtronics ₹973.73 + GST ([Hubtronics](https://hubtronics.in/1831?tag=RGB+Led)) [S, first-round] | Incl. | – |
| P4 indoor 64×32 module | ₹1,635 | Hubtronics ₹1,386 + GST ([Hubtronics](https://hubtronics.in/P4-256x128-2121?tag=LED+panel)) [L] | Incl. | – |
| ESP32-DevKitC-VE | ₹829 | Robu "(Incl. GST). In stock" ([Robu](https://st.robu.in/product/espressif-esp32-devkitc-ve-development-board)) [L] | Incl. | – |
| 5 V 40 A PSU | generic ₹1,049 (Hubtronics, ₹888.98 + GST); Mean Well LRS-200-5 ₹2,399 + GST = ₹2,831 | ([Hubtronics](https://hubtronics.in/ac-dc-converter-modules/1888); [Electronicscomp](https://electronicscomp.com/lrs-200-5-mean-well-power-supply-200w-5v-40a)) [L] | As stated | – |
| Commercial outdoor board, 6×4 ft, P6, with a 4 m pole (high case) | ₹34,999 | Parkmont (Pune), IndiaMART (first-round) ([IndiaMART](https://m.indiamart.com/impcat/parking-display.html)) [L] | Unstated | Excl. |
| Commercial indoor counter (high case) | ₹8,000 | Dezire / Tsled, IndiaMART (first-round) [L] | Unstated | Excl. |
| Ultrasonic bay sensor, DFRobot A02YYUW (IP67, UART) | ₹1,698 | Robu "including GST" (stock status conflicting); Evelta DYP equivalent ₹1,449 + GST; Robocraze ₹2,076 ([Robu](https://st.robu.in/?p=1356222); [Evelta](https://evelta.com/a02-ip67-waterproof-ultrasonic-distance-sensor-3-450cm-3cm-blind-zone/); [Robocraze](https://robocraze.com/products/dfrobot-a02yyuw-waterproof-ultrasonic-distance-sensor)) [L] | Incl. | Excl. |
| Electricity | ₹4.60/kWh | Torrent Ahmedabad LT schedule w.e.f. 1 Jun 2024, 460 paise/unit [S]. GERC FY 2026-27: "no change in the scheduled tariff rates" for Torrent Ahmedabad [S] ([GERC 2024 schedule](https://gercin.org/wp-content/uploads/2019/08/Tariff-Schedule-of-TPL-D-A-w.e.f-01.06.2024.pdf); [DeshGujarat](https://deshgujarat.com/2026/03/25/gerc-unveils-fy-2026-27-power-tariff-in-gujarat-no-base-rate-hike-more-rebates-for-smart-meters-solar-hours/)) | n/a | – |
| Hosting | ₹0 (campus VM) / ₹600/month (campus self-host) / ₹1,590/month (VPS + Cloudflare) | First-draft report backend table (internal; locus L7 verifies) | Mixed | – |
| Domain | ₹0 (subdomain of the university's domain) [E] | – | – | – |

**Unsourced small lines [E]:**
- mounts ₹300 / 500 / 800 per camera;
- IP65 board enclosure ₹3–8k;
- N150 RAM + SSD ₹5–8k;
- UPS battery ₹2,500 every 3 years;
- bay-node enclosure ₹300–600;
- outdoor-site kit (pole, surge protection, enclosure) ₹50k per site;
- commissioning and validation labour ₹20k–150k, sized from the audit's 50–100 person-hours of ground truth plus annotation at ₹200–400 an hour;
- electricity: about 100 W per edge site including boards (₹4,000 a year) plus about 5 W per camera (43.8 kWh × ₹4.60 ≈ ₹200 a year).

### Inferences: mid-case BOMs (UC) [D]

**Shared lines**
- DIY gate board ₹16,554: 6 × P10 ₹6,894 + ESP32 ₹829 + Mean Well ₹2,831 + enclosure ₹5,000 [E] + misc ₹1,000 [E].
- DIY indoor floor board ₹5,148 each: 2 × P4 ₹3,270 + ESP32 ₹829 + PSU ₹1,049.

**D1. Existing CCTV only** (Phase 1; zero basement cabling; uncovered bays shown grey)
- Hardware ₹54,410:
  - refurbished i5 PC ₹19,000;
  - UPS ₹6,800;
  - LAN switch ₹1,760;
  - gate board ₹16,554;
  - 2 indoor boards ₹10,296.
- Other one-time:
  - spares ₹5,441;
  - gate power and network run ₹10,200 (100 m × ₹102);
  - commissioning ₹40,000;
  - contingency 15% = ₹16,508.
  - **One-time ₹1,26,559.**
- Recurring ₹49,182 a year: hosting ₹7,200, power ₹4,000, ops ₹36,000, LED ₹1,149, UPS battery ₹833.
- Caveat from the floor-plan note: security cameras that look *along* aisles reliably separate only about 3–5 bays per side. D1's coverage may therefore be small.

**D2a. + 12 new cameras** (9 gap-fill + 3 ramp; optimistic, if existing CCTV covers most bays)
- Hardware ₹1,36,525:
  - N150 ₹24,000;
  - cameras ₹33,600;
  - 2 PoE switches ₹6,900;
  - 3 Cat6 boxes ₹25,575 (740 m);
  - mounts ₹6,000;
  - 2 UPS ₹13,600;
  - boards ₹26,850.
- Install ₹39,875; commissioning ₹50,000; spares ₹13,652; contingency ₹36,008.
- **One-time ₹2,76,060.** Recurring ₹53,424 a year.

**D2b. Floor-plan layout** (about 12–13 across-aisle car-bay views per level = 25 + 3 ramp = 28 cameras; 2W row counts from existing CCTV)
- Hardware ₹2,13,275:
  - N150 ₹24,000;
  - cameras ₹78,400;
  - 4 PoE switches ₹13,800;
  - 5 Cat6 boxes ₹42,625 (1,380 m);
  - mounts ₹14,000;
  - 2 UPS ₹13,600;
  - boards ₹26,850.
- Install ₹74,400; commissioning ₹70,000; spares ₹21,328; contingency ₹56,850.
- **One-time ₹4,35,853.**
- Recurring ₹57,968 a year: hosting ₹7,200, power ₹9,600, ops ₹36,000, camera failures 3% = ₹2,352, LED ₹1,149, UPS ₹1,667.

**D2c. Full dedicated layout** (25 car + 18 2W + 3 ramp = 46 cameras; 2 edge boxes; 3 UPS)
- **One-time ₹6,48,534**, including cameras ₹1,28,800, 7 Cat6 boxes (2,100 m), install ₹1,13,775 and commissioning ₹90,000.
- Recurring ₹67,913 a year.
- This is the case if the existing CCTV is unusable or IT refuses RTSP access.

**D3. D2b + per-bay ultrasonic fallback on 16 car bays** (the pocket and C0-type bays; a second, independent modality)
- Node ₹2,864: A02YYUW ₹1,698 + half an ESP32 ₹415 + enclosure ₹400 [E] + 8 m cable ₹264 + PSU share ₹87.
- 16 nodes = ₹45,824, plus ₹178 per bay to install.
- **One-time ₹5,15,553.** Recurring ₹60,259 a year (sensor failures 5% = ₹2,291).

**Phasing (C15 resolved)**
- **Phase 1 = D1** (≈ ₹0.5–1.3 L; no basement cabling).
- **Phase 2 adds only the D2b camera spans** that the coverage survey grades "not seen". D2a is the optimistic and D2b the pessimistic end.
- **Phase 3 adds D3 nodes** only for bays that still fail the precision contract.

**Edge sizing caveat (locus L3)**
- 28–46 streams on one N150 box is unverified. Swapping to a Jetson adds about ₹34k per box; that is the high case.

**Optional 2W per-place exactness (locus L2's decision)**
- The floor-plan note keeps 2W count-only. If revisited, overhead per-place cameras would cost about ₹1.6–1.8 L more [D/E].

### Gaps
- Existing camera inventory and coverage. This decides where reality falls between D1, D2a and D2b.
- Sourced prices for enclosures, mounts, RAM/SSD and UPS batteries. Each is under 5% of the total.
- Whether PoE and power exist in the basement.

---

## Q4. 5-year and 10-year TCO tables: vendor vs DIY (UC: 96 car bays, about 304 2W, 3 ramp points)

### Takeaway
**With the floor-plan sensing layout (D2b), DIY beats a mid-priced vendor ultrasonic PGS (V1 mid) by only about ₹1.4 L over 5 years and ₹2.1 L over 10 years (about 16–17%):**

| | DIY D2b mid | Vendor V1 mid (incl. GST) |
|---|---|---|
| 5 years | ₹7.3 L | ₹8.6 L |
| 10 years | ₹10.5 L | ₹12.6 L |

- **The margin is larger only if existing CCTV covers most bays:**
  - D2a: 5-yr ₹5.4 L / 10-yr ₹8.4 L, saving about ₹3.2 L / ₹4.2 L;
  - D1: ₹3.7 L / ₹6.5 L.
- **DIY loses to the vendor's best case** (₹2,500/slot, 5% AMC: ₹3.6 L / ₹4.4 L) in every dedicated-camera variant.
- **DIY wins clearly** against camera PGS (V2), the ₹10 L counting turnkey (V3), and per-camera or per-sensor SaaS (V4).
- **On a like-for-like full scope** (car slots + 2W row counts + ramps), D2c mid ₹9.9 L / ₹13.8 L vs vendor ₹19.9 L / ₹29.1 L. That vendor figure uses a proxy price for 2W row counting.

### Cited Findings
- Inputs are the Q1–Q3 sources.
- Vendor per-slot prices are all-inclusive (Houston). AMC follows the Q1 bands. Vendor lines get +18% GST. DIY lines are mostly GST-inclusive retail.
- **Vendor 2W/ramp counting add-on, 3 points:**
  - low: 3 loop detectors × ₹1,800 + 100 m loop cable × ₹120 = ₹17,400 (4W only; FHWA: loops struggle with motorcycles);
  - mid: 3 × (₹35,000 licence + ₹2,800 camera) = ₹1,13,400;
  - high: 3 × ₹1,10,000 AVCC = ₹3,30,000.

**Vendor (₹ lakh)**

| Option | Case | Capex ex-GST | 5-yr ex-GST | **5-yr incl. GST** | 10-yr ex-GST | **10-yr incl. GST** |
|---|---|---|---|---|---|---|
| V1 ultrasonic PGS + counting | low (₹2,500/slot, 5% AMC) | 2.57 | 3.09 | **3.64** | 3.73 | **4.40** |
| | mid (₹4,250, 10%, 15% refresh) | 5.21 | 7.30 | **8.61** | 10.69 | **12.61** |
| | high (₹6,000, 15%, 35% refresh) | 9.06 | 14.50 | **17.11** | 24.46 | **28.87** |
| V2 camera PGS + counting (plate reading must be disabled) | low ₹6,000 / mid ₹9,000 / high ₹12,000 | 5.93 / 9.77 / 14.82 | 7.12 / 13.68 / 23.71 | **8.40 / 16.15 / 27.98** | 8.60 / 20.04 / 40.01 | **10.15 / 23.64 / 47.22** |
| V3 counting-only, **no slot location** | low: components ₹1,64,399 (3 licences + 3 cameras + Parkmont board + 2 counters; AMC ₹23,970/yr) | 1.64 | 2.60 | **3.07** | 3.80 | **4.49** |
| | mid: ID Tech turnkey ₹10 L, 10% AMC / high 15% | 10.00 | 14.00 / 16.00 | **16.52 / 18.88** | 19.00 / 23.50 | **22.42 / 27.73** |
| V1-full: V1 + 18 2W row-count views priced at the vendor licence + camera (₹37,800 each; proxy [D/E]) | low / mid / high | 9.38 / 12.02 / 15.86 | – | **13.28 / 19.85 / 29.95** | – | **16.05 / 29.07 / 50.54** |
| V4a Parkinto camera SaaS, 25 car-bay views ($69/camera/month = ₹1,61,288/month) | – | – | 96.77 | **114.19** | 193.54 | **228.38** |
| V4b sensor-as-a-service (Cardiff-derived ₹6,818 per bay per year) | 96 bays | – | 32.73 | – | 65.45 | – |
| V4c AppyWay UK list (96 sensors + base station + API; excludes installation and tax) | 96 bays | 27.75 | 81.75 | – | 135.75 | – |

**DIY (₹ lakh; labour included; 10-yr includes edge replacement at year 6, half the gate board, half the sensors, and in the high case all cameras)**

| Option | Case | One-time | Recurring/yr (of which labour) | **5-yr TCO** | **10-yr TCO** |
|---|---|---|---|---|---|
| D1 existing CCTV only | low / mid / high | 0.52 / 1.27 / 2.75 | ₹20,982 / ₹49,182 / ₹1,15,062 (₹15k / 36k / 90k) | **1.57 / 3.72 / 8.51** | **2.68 / 6.46 / 15.02** |
| D2a + 12 cameras | low / mid / high | 2.07 / 2.76 / 4.92 | ₹25,098 / ₹53,424 / ₹1,19,404 | **3.33 / 5.43 / 10.89** | **4.81 / 8.43 / 17.98** |
| **D2b floor-plan layout, 28 cameras** | low / mid / high | 3.29 / **4.36** / 7.32 | ₹29,474 / **₹57,968** / ₹1,24,083 | **4.77 / 7.26 / 13.52** | **6.47 / 10.48 / 21.35** |
| D2c full dedicated, 46 cameras | low / mid / high | 4.90 / 6.49 / 10.93 | ₹39,230 / ₹67,913 / ₹1,34,179 | **6.86 / 9.88 / 17.64** | **9.21 / 13.84 / 27.10** |
| D3 = D2b + 16 bay sensors | low / mid / high | 3.91 / 5.16 / 8.56 | ₹31,474 / ₹60,259 / ₹1,27,340 | **5.48 / 8.17 / 14.92** | **7.48 / 11.73 / 23.23** |
| **Risk-adjusted** (mid + 0.25 FTE ₹90k/yr + ₹1.5 L freelancer rework + 8%/yr integrator hardware CAMC) | D2a-R / D2b-R / D3-R | – | – | **10.07 / 12.14 / 13.20** | **16.31 / 18.91 / 20.50** |

**What each option delivers**

| Option | Car slot location | Per-bay in-basement LEDs | 2W | Gate board | Plates |
|---|---|---|---|---|---|
| V1 | yes | yes | floor counts via ramp points | yes | no |
| V2 | yes | yes | counts | yes | yes (disable) |
| V3 | no | no | counts | yes | no |
| D1 | only bays existing CCTV sees; others grey | no | row counts if existing views allow | yes | no |
| D2b | yes | no | row counts on existing CCTV + exact per-floor ramp counts | yes | no |
| D2c | yes | no | dedicated row-count views + ramp counts | yes | no |
| D3 | yes, two modalities on the 16 hardest bays | no | as D2b | yes | no |

### Inferences
- **Cost per car bay per year, 10-yr** [D]:

| Option | ₹ per car bay per year |
|---|---|
| D1 | 673 |
| D2a | 878 |
| D2b | 1,091 |
| D3 | 1,222 |
| D2c | 1,442 |
| V1 mid | 1,314 |

- **The vendor's price is very sensitive to its AMC rate.** V1 at the mid per-slot price (₹4,250) but only 5% AMC is ₹6.02 L (loop counting) or ₹7.38 L (video counting) over 5 years. That is at or below D2b mid's ₹7.26 L. The AMC % in a written quote matters as much as the per-slot price.
- **Per-bay in-basement LEDs are the one feature DIY lacks.** Adding them at retail (₹3,499 per bay [L]) adds about ₹3.4 L and would erase DIY's margin at UC. Locus L6 should decide whether floor boards are enough.
- **DIY's clear wins are structural:**
  - no per-camera or per-sensor subscription (V4 is about 4.5–13× D2b over 5 years: ₹32.7–96.8 L vs ₹7.26 L);
  - camera PGS costs ≥ ₹8.4 L;
  - 2W rows are included at no licence cost (V1-full ≈ 2× D2c);
  - no plate-capable hardware and no single-vendor lock-in (Palo Alto's one-bid outcome).

### Gaps
- Vendor GST treatment is unknown, so incl. GST is assumed.
- Whether the university can recover input GST is not researched. Education services are largely exempt [E], so GST is treated as a real cost.

---

## Q5. Sensitivity, break-even, and the risk-adjusted view

### Takeaway
- **Break-even vendor price:** DIY D2b mid beats the vendor only if the vendor's written all-in quote exceeds about **₹3,400/slot at 10% AMC** (with video counting) or about **₹5,200/slot at 5% AMC** (with loop counting) over 5 years. At 10 years the figures are ₹3,300 and ₹6,200. The Houston range (₹2,500–6,000) straddles these.
- **Labour break-even:** DIY D2b stays cheaper than vendor mid only while ops labour is ≤ about **₹63k a year** (5-yr) or **₹57k a year** (10-yr), about 0.2 FTE.
- **Scale:**
  - **B-1 alone:** DIY is dearer than vendor mid.
  - **UC:** DIY is about 16% cheaper.
  - **Campus:** DIY is about 19–21% cheaper.
- **Paid support erases the margin.** With a paid integrator and a 0.25 FTE technician (D2b-R), DIY costs **₹12.1 L / ₹18.9 L**, against vendor mid's **₹8.6 L / ₹12.6 L**.

### Cited Findings
- Camera failure: 1.5–3% a year for commercial IP cameras ([Irongate blog](https://irongate-3re.pages.dev/blog/009-failure-rate-reliability/), vendor [V]). One IPVM user saw about 5% over 3 years for Hikvision [F] ([IPVM forum](https://ipvm.com/forums/video-surveillance/topics/failure-rate)). Service life is 5–10 years [V/F] ([IPVM lifecycle](https://ipvm.com/forums/video-surveillance/topics/video-surveillance-infrastructure-life-cycle)).
- NDMC's imported bay sensors failed under Delhi dust [S] ([NewsBytes](https://www.newsbytesapp.com/news/delhi/delhi-s-air-pollution-chokes-parking-slot-sensors/story)). This motivates the 15–30% sensor-failure stress cases.

### Inferences (all [D] from the model)

**1. Break-even vendor all-in price per slot** (V1 incl. GST equals the DIY option)

| DIY (mid) | vs V1 low terms (5% AMC, loops): 5-yr / 10-yr | vs V1 mid terms (10% AMC, video counting): 5-yr / 10-yr |
|---|---|---|
| D1 | ₹2,559 / ₹3,750 | ₹1,167 / ₹1,599 |
| D2a | ₹3,815 / ₹4,948 | ₹2,244 / ₹2,447 |
| **D2b** | **₹5,157 / ₹6,198** | **₹3,395 / ₹3,331** |
| D3 | ₹5,828 / ₹6,962 | ₹3,969 / ₹3,871 |

**2. Break-even DIY ops labour per year** (vendor incl. GST; negative = the vendor is cheaper even at zero labour)

| DIY (mid) | vs V1 low: 5-yr / 10-yr | vs V1 mid: 5-yr / 10-yr | vs V2 low: 5-yr / 10-yr |
|---|---|---|---|
| D1 | ₹34,402 / ₹15,475 | ₹1,33,776 / ₹97,561 | ₹1,29,557 / ₹72,965 |
| D2a | ₹260 / −₹4,216 | ₹99,635 / ₹77,869 | ₹95,415 / ₹53,273 |
| D2b | −₹36,243 / −₹24,740 | ₹63,132 / ₹57,346 | ₹58,913 / ₹32,750 |
| D3 | −₹54,474 / −₹37,292 | ₹44,901 / ₹44,794 | ₹40,681 / ₹20,198 |

The first draft's "₹16,000–22,000 a month labour headroom" is wrong. Against vendor mid it is about ₹5k a month for D2b and about ₹8k a month for D2a.

**3. Bay-count sensitivity** (₹ lakh, mid DIY; vendor incl. GST)

| Scenario | V1 low 5-yr / 10-yr | V1 mid 5-yr / 10-yr | D2b mid 5-yr / 10-yr (one-time) | D2b-R 5-yr / 10-yr |
|---|---|---|---|---|
| B-1 only: 49 car bays; 13 bay + 2 ramp cameras; 2 count points | 1.96 / 2.36 | 4.69 / 6.87 | **5.54 / 8.58** (2.83) | 10.20 / 16.50 |
| Whole UC: 96; 28 cameras; 3 points | 3.64 / 4.40 | 8.61 / 12.61 | **7.26 / 10.48** (4.36) | 12.14 / 18.91 |
| Campus, 4 sites: ~200 car bays [E] (UC 96 + GICT ~40 + SAS ~33 + BK ~30); 44 cameras incl. 16 outdoor [E]; 3 edge boxes; 4 gate boards; 3 outdoor-site kits; 9 points; ops 0.2 FTE | 7.82 / 9.45 | 19.66 / 28.79 | **15.97 / 22.64** (10.34) | 24.23 / 38.00 (0.5 FTE) |

- B-1 alone does not justify DIY: fixed costs dominate.
- DIY's saving over vendor mid grows with scale: about ₹1.4 L at UC → ₹3.7 L at campus over 5 years, and ₹2.1 L → ₹6.2 L over 10 years.
- **Each additional site costs about ₹2.0 L one-time and about ₹18k a year** for DIY. Vendor cost scales per bay. Open ground would need geomagnetic or in-ground sensors and Boroondara-style battery replacement, so vendor low is unlikely to hold outdoors.

**4. Labour and hardware-failure sensitivity** (D2b mid, UC)

| Ops labour per year | 5-yr (camera failure 3% / 10%) | 10-yr (3% / 10%) |
|---|---|---|
| ₹0 | 5.46 / 5.73 | 6.88 / 7.43 |
| ₹15,000 | 6.21 / 6.48 | 8.38 / 8.93 |
| **₹36,000 (base)** | **7.26** / 7.53 | **10.48** / 11.03 |
| ₹90,000 (0.25 FTE) | 9.96 / 10.23 | 15.88 / 16.43 |
| ₹1,80,000 (0.5 FTE) | 14.46 / 14.73 | 24.88 / 25.43 |

- For D3, per-bay sensor failure at 5% / 15% / 30% a year gives 5-yr ₹8.17 / ₹8.40 / ₹8.74 L and 10-yr ₹11.73 / ₹12.19 / ₹12.88 L.
- **Labour dominates; hardware failure is second-order.**

**5. Risk-adjusted view.** When students leave and the university pays for 0.25 FTE, a ₹1.5 L re-engineering job and integrator hardware CAMC:
- **D2b-R ₹12.1 L (5-yr) and ₹18.9 L (10-yr)**, i.e. ₹3.5 L and ₹6.3 L *more* than vendor mid.
- DIY is cheaper in the long run only with a named in-house owner at ≤ about 0.15–0.2 FTE.

**6. Grant effect.** If an SSIP PoC grant (≤ ₹2.5 L, see Q6) funds part of the capex, D2b mid's cost to the university falls to **₹4.76 L (5-yr) and ₹7.98 L (10-yr)**. Against vendor mid that saves ₹3.9 L and ₹4.6 L.

### Gaps
- Real vendor quotes.
- Real existing-camera coverage.
- Bay counts and layouts at GICT, SAS and BK.
- No measured ops-hours from a comparable DIY deployment.

---

## Q6. Funding angles (brief)

### Takeaway
- **Gujarat SSIP 2.0 is the best fit.** It offers proof-of-concept or prototype grants of up to about ₹2.5 L per student project, routed through the institution; AU's VentureStudio lists SSIP.
- The policy window ends **March 2027**, so the team should apply before then.
- AICTE IDEA Lab (2026–27) is institution-level money with unconfirmed eligibility.
- No MeitY campus-infrastructure grant was found.

### Cited Findings
- SSIP 2.0 PoC/prototype support is up to ₹2.5 L per project for higher and technical education students. The policy runs Jan 2022 – Mar 2027 [S; aggregator, consistent with university pages]. Source: [echai.ventures](https://echai.ventures/explore/funding/gujarat-student-startup-and-innovation-policy); [NID call](https://nid.edu/getNewsevents/inviting-applications-for-proof-of-concept-poc-grant-under-ssip-20); [DeshGujarat launch](https://deshgujarat.com/2022/01/05/gujarat-govt-launches-new-startup-and-innovation-policy-for-2002-2027-period)
- The official GR is a scanned PDF and was not parsed. Source: [SSIP 2.0 GR](https://www.ssipgujarat.in/datafiles/SSIP%202.0%20GR.pdf)
- AU VentureStudio has an SSIP funding page. It returned 403, so this rests on the search listing [S]. Source: [AU VentureStudio SSIP](https://ahduni.edu.in/academics/schools-centres/venturestudio-beta/programs/funding-programs/ssip)
- IITRAM: SSIP funds "any individual student or group of students", "within the specified limits", subject to a "Competent Committee" [O]. Source: [IITRAM SSIP](https://iitram.ac.in/ssip)
- AICTE's 2026–27 schemes are IDEA Lab, GOC, MODROBS and Margdarshan [S]. Source: [Careers360](https://news.careers360.com/aicte-four-schemes-2026-27-idea-lab-goc-modrobs-margdarshan-education-labs-research-engineering-technical-colleges)
- AICTE's Clean & Smart Campus award is recognition only [S]. Source: [AICTE](https://aicte.gov.in/node/300)

### Inferences
- An SSIP PoC framed as an "open-source, privacy-first campus parking availability" prototype could fund Phase 1 plus a large part of Phase 2 hardware. Q5 shows its effect on TCO.
- **SSIP does not pay for recurring operations**, so the ops owner is still required.

### Gaps
- The exact per-project cap, eligible expense heads, AU's internal deadlines and any successor policy after March 2027.
- AU's AICTE status for IDEA Lab.
- iDEX and MeitY schemes were not researched in depth.

---

## Q7. Corrections to the first draft and to audit weak claims W1–W4 (C4, C10, C15, C22)

### Takeaway
The first draft had four errors:
- it double-counted the vendor price;
- it inflated the bay count;
- it used the costliest, weakest maintenance proxy;
- it omitted DIY labour, spares, contingency, commissioning, the camera count the floor plan actually needs, and any horizon beyond 5 years.

Corrected, "DIY 3–10× cheaper" becomes **about 1.2× cheaper than vendor mid** with the floor-plan camera layout. It is up to about 2.3× cheaper if existing CCTV covers most bays, and **not cheaper than a best-case vendor quote**.

### Cited Findings
- **W1 / C4**: the Houston per-slot price includes boards, software, controllers, cabling and installation [V] ([mirror](https://boombarrierprice.blogspot.com/2026/01/car-parking-guidance-system-camera.html)). The first draft added ₹0.76–1.9 L of boards and ₹0.5–1.75 L of software on top.
- **W2 / C22**: ₹65 per bay per month is a 2018 bidder suggestion [S]. Official O&M runs 7.8–9.5% a year (Palo Alto, Boroondara) [O], and the Indian CCTV CAMC floor is 5% [S].
- **W3**: there are 96 car bays and about 304 2W places, measured from the drawings (`floor_plan_analysis.md`). The first draft assumed 120 and 400. Ramp counting points are 3, not 4.
- **W4**: DIY needs about 25 across-the-aisle car-bay cameras, not "₹12–64k of extra cameras" (`floor_plan_analysis.md` §6). Labour is the dominant recurring term (Q2, Q5).
- **C10**: Houston prices camera guidance above sensors per slot [V]. INDECT covers 6 bays per sensor [O]; Parkinto 25–100 per camera outdoors [V]. The colleague's "video below sensor cost per bay" [C] holds for DIY cameras, not for vendor camera PGS.

### Inferences

**Corrected 5-year UC figures**

| | First draft | Corrected |
|---|---|---|
| Vendor V1 mid | ₹14.63 L ex-GST | ₹7.30 L ex-GST / ₹8.61 L incl. GST |
| DIY | ₹1.37–5.03 L | ₹3.72 L (D1 mid) – ₹7.26 L (D2b mid) – ₹9.88 L (D2c mid), labour included |

**Status of each audit claim**
- **W1**: neither confirmed nor overturned. The break-even table in Q5 now states which quote overturns DIY.
- **W2**: replaced by % AMC bands with official anchors.
- **W3**: replaced by the measured counts.
- **W4**: overturned. DIY mid is ₹3.7–9.9 L over 5 years, not ₹1.37–5.03 L.

### Gaps
- See Q1 and Q5.

---

## Q8. Committed position

### Takeaway
**The cheapest reliable option at UC is a phased DIY build:**
1. Start with D1 on the existing CCTV: ≈ ₹1.3 L one-time and no basement cabling.
2. Run the coverage survey.
3. Add only the across-the-aisle camera spans (D2a → D2b) and, for the hardest bays, ultrasonic nodes (D3) that the survey and the precision contract require.
4. Put the edge box in G.10.
5. Hand it to a named Estate/IT owner at about 0.1 FTE.

**Expected cost vs vendor mid** (V1 mid, ultrasonic, incl. GST: ₹8.6 L at 5 years, ₹12.6 L at 10 years):

| Horizon | DIY expected cost | Saving vs vendor mid |
|---|---|---|
| 5 years | ₹5.4–8.2 L | ₹0.4–3.2 L (5–37%) |
| 10 years | ₹8.4–11.7 L | ₹0.9–4.2 L (7–33%) |

- **Most likely point:** with the floor-plan layout, D2b mid saves **₹1.4 L (16%)** at 5 years and **₹2.1 L (17%)** at 10 years.
- **Campus (~200 car bays, assumed):** D2b ₹16.0 L vs ₹19.7 L (saves ₹3.7 L) at 5 years; ₹22.6 L vs ₹28.8 L (saves ₹6.2 L) at 10 years.
- **Like-for-like full scope** (car slots + 2W rows + ramps): DIY D2c ₹9.9 L vs about ₹19.9 L (5-yr), using a proxy vendor price for 2W rows.
- **DIY decisively beats** camera PGS, counting turnkeys and per-camera or per-sensor SaaS.

**Confidence**
- About **55%** that DIY beats a real written vendor ultrasonic quote at UC by ≥ ₹1 L over 10 years.
- About **80%** that it beats camera PGS, turnkey counting and SaaS.
- About **85%** that it is cheaper at campus scale *if* an in-house owner exists.
- Reason for the low first figure: the vendor side rests on one blog plus overseas official contracts, with no Indian quote or BOQ. The DIY side rests on retail listings, drawing-based camera counts and labour assumptions.

### Cited Findings
- All figures are from Q1–Q5 (sources inline there) and `floor_plan_analysis.md` (bay counts, camera layout, G.10 room).

### Inferences: what would overturn this position
1. **A written all-in quote for 96 car bays plus 3 ramp counting points** below about **₹3,400/slot at 10% AMC** or **₹5,200/slot at 5% AMC** makes the vendor cheaper than D2b over 5 years. At 10 years the thresholds are ₹3,300 and ₹6,200. Even ₹4,250/slot at 5% AMC (₹6.0–7.4 L over 5 years) ties or beats D2b.
2. **DIY ops labour above about ₹60k a year** (≈ 0.2 FTE), or no staff owner, so that the D2b-R case applies. The vendor is then cheaper at both horizons.
3. **Existing CCTV being unusable for the 2W rows as well** (D2c), *with* the lead accepting vendor-style 2W ramp counts only. DIY D2c (₹9.9 L) then costs more than V1 mid (₹8.6 L).
4. **The lead requiring per-bay in-basement LEDs**, which only vendor PGS includes. That adds about ₹3.4 L to DIY and erases the UC margin.
5. **A DIY pilot failing the precision contract (locus L1)**. Cost is moot if DIY cannot meet "free only when definitely free".

**Decisive next steps (user actions):**
- get ≥2 written quotes with per-slot price, counting, AMC %, AMC escalation and GST itemised (an IndiaMART ultrasonic PGS seller and a Hikvision/Prama Gujarat partner);
- obtain the existing-camera inventory and run the coverage survey;
- name the staff owner;
- file an SSIP PoC application before March 2027.

### Gaps
- **Reddit**: attempted. A search for parking-guidance cost threads returned no Reddit results, and a direct `old.reddit.com` fetch was refused by the fetch tool. No forum price evidence was used.
- **Adversarial searches run**, with what they found:
  - "parking guidance system hidden costs maintenance sensor replacement": Seattle's 7% + 0.25 FTE, and vendor data-hosting fees.
  - "smart parking project cost overrun India sensors not working": NDMC dust failures, Bengaluru's 20%/yr maintenance, Chandigarh in limbo.
  - "university campus parking sensor system abandoned maintenance after students graduated": no documented case.
  - Also from the documents read: Boroondara's 35% battery replacement and thin-slab fallback, and Palo Alto's single bidder and dormant plate-reading capability.
