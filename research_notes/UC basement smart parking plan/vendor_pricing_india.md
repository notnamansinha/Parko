# Commercial smart-parking / parking-guidance / vehicle-counting pricing in India (for a vendor-vs-DIY TCO comparison)

Research date: 2026-11-27. Scope: Indian market, INR. Most figures are seller asking prices on B2B marketplaces (IndiaMART, TradeIndia), vendor blogs, and tender documents. Unless a line says otherwise, a price is **undated, ex-GST (or GST not stated), and excludes installation**. IndiaMART pages were fetched on 2026-11-27 and show the price live on that date, but sellers do not date their prices. No authoritative Indian price list (Hikvision India MRP, Parquery, Park+, Get My Parking) was public.

**Scope change (from the project lead, received mid-research): NO number plates will be read.** ANPR and boom-barrier findings are kept only as a one-line note in section 3. Section 3 covers anonymous entry/ramp counting instead, and the TCO in section 9 uses counting, not ANPR.

---

## 1. Ultrasonic parking guidance systems (PGS) in India: per-bay sensor + LED, controllers, software, boards, installation, AMC

### Takeaway
The only India-specific per-bay figure found is a vendor blog's **₹2,500–6,000 per slot for sensor-based guidance** (installation scope unclear). Marketplace "complete PGS" listings run **₹2.95–3.85 lakh** with no stated bay count. Single bay-level parts are listed at **₹3,499 (LED indicator)** and **₹6,000–7,500 (ultrasonic sensor unit)**. US benchmarks are **$300–500 per space installed**, far above the Indian blog range. No public AMC percentage was found; the only maintenance-fee number is a 2018 Surat bidder's proposal of **₹65 per car bay per month**.

### Cited Findings
**Per-slot / per-bay estimates**
- An Indian integrator (Houston Systems) blog gives guidance-system cost as "Automated (sensor-based) systems: ₹2,500 – ₹6,000 per slot" and "Camera-based systems: ₹6,000 – ₹12,000 per slot". This is a vendor marketing page, the date was not visible, and the page body would not load for a full read (search snippet only). — [Houston Systems blog](https://www.houstonsystems.in/blogs/parking-guidance-system-cost-in-india-camera-based-and-automated)
- One Indian guide puts "basic sensor-based systems" at ₹50,000–₹1.5 lakh per spot. This is an outlier against every other figure and was seen only in a search summary (attribution uncertain, page not opened). — [ghar.tv blog](https://www.ghar.tv/blog/revolutionary-smart-parking-solutions-transform-indias-urban-garage-infrastructure/artid4281)
- A Mumbai exporter lists a parking guidance system at ₹10,000–15,000 per piece + 18% GST. It does not say what one "piece" covers (bay, zone or system). — [The Parking Scout](https://www.theparkingscout.com/parking-sensor.htm)
- US DOT ITS benefit/cost database: installing ultrasonic single-space availability sensors costs "$300 to $500 per space, depending on local labor costs" (2020 entry). — [USDOT ITS JPO](https://www.itskrs.its.dot.gov/2020-sc00464)
- A 2026 review cites about $450–650 per space for bay-level guidance, based on 2021 figures. A US buyers' guide gives $150–350 per space. Both are vendor-adjacent blogs (search summary only). — [entry2exit](https://entry2exit.com/blog/best-parking-guidance-systems/); [Parking Equipment Guide](https://parkingequipmentguide.com/buying-guides/parking-guidance-system-buyers-guide/)
- Chinese wholesale ultrasonic guidance sensors are about US$18–28 per piece (sensor only, no install, display or software). — [Alibaba showroom](https://www.alibaba.com/showroom/ultrasonic-sensor-parking-guidance-system.html)

**Bay-level components (IndiaMART)**
- LED Parking Light Indicator (multi-colour, plastic, "real-time parking occupancy indication"): ₹3,499/piece, The Parking Scout, Mumbai. The same seller lists a Parking HMI touch panel at ₹30,000, an RFID card reader at ₹11,500, and a mobile-app development service at ₹1,00,000/month. — [IndiaMART – The Parking Scout](https://m.indiamart.com/theparkingscout/parking-sensor-system.html)
- Ultrasonic parking sensor (10–24 V DC, 0.3–4.5 m range): ₹7,500/piece, excluding taxes (Chennai seller). — [IndiaMART listing](https://www.indiamart.com/proddetail/ultrasonic-parking-sensor-2851854570097.html)
- Ceiling-style "High Impact Parking Guidance Light Sensor" with 4 ultrasonic sensors: ₹4,000/piece (search summary). — [IndiaMART parking-sensor category](https://m.indiamart.com/impcat/parking-sensor.html)
- Magnetic flush-mount car parking sensor (24 V DC): ₹380/piece (New Delhi). This is not ultrasonic, and it is the kind of in-ground sensor used outdoors. — [IndiaMART listing](https://www.indiamart.com/proddetail/car-parking-sensor-2850950188955.html)
- TradeIndia "Ultrasonic Sensor For Parking Guidance": 24 V, 45° detection angle, red = occupied / green = free. No price ("Get Latest Price"). — [TradeIndia](https://www.tradeindia.com/products/ultrasonic-sensor-for-parking-guidance-794025.html)

**"Complete system" listings (bay count not stated)**
- ParkX Parking Guidance System: ₹2,95,300, "excluding all taxes". Ultrasonic sensors indoors, geomagnetic sensors outdoors, dynamic signage and a mobile app. Bays, controllers and displays are not specified. Seller: Parkxsolution, Moradabad (proprietorship, ≤10 employees). — [IndiaMART ParkX](https://www.indiamart.com/proddetail/parkx-parking-guidance-system-2853484379991.html); a sibling listing at ₹2,80,000 — [IndiaMART ParkX 2](https://www.indiamart.com/proddetail/parkx-parking-management-solution-2853523082373.html)
- Housys Automatic Parking Guidance System (Houston Systems, Greater Noida): ₹3,85,000, "up to 99% detection accuracy", IP67. Housys Intelligent Parking Management Solution: ₹9,50,000. — [IndiaMART parking-management-system category](https://m.indiamart.com/impcat/parking-management-system.html)
- Parking Guidance System, The Parking Scout (Mumbai): ₹3,20,000/piece. — [IndiaMART – The Parking Scout](https://m.indiamart.com/theparkingscout/parking-sensor-system.html)
- Parking Slot Guidance System (Smartpower Automation, Kolkata): ₹95,000. Parking Guidance Management System (Coldwire Technologies, New Delhi): ₹5,300, with ₹5,500 on another portal. — [IndiaMART category](https://m.indiamart.com/impcat/parking-management-system.html); [Aajjo – Coldwire](https://www.aajjo.com/service/coldwire-technologies-private-limited/parking-guidance-management-system-in-delhi-coldwire-technologies-private-limited)
- Scita Solutions (Bengaluru), "QikPark" Parking Guidance System: ₹6,000/piece, "excluding all taxes". The description mentions per-space occupancy sensors, per-space indicators, directional displays and a primary controller, but not which of these the ₹6,000 covers. The seller also lists an occupancy sensor controller, a zone controller, a display control board and a control centre, all without prices. — [IndiaMART Scita listing](https://www.indiamart.com/proddetail/parking-guidance-system-22278001130.html); [Scita catalogue](https://m.indiamart.com/scitasolutions/parking-guidance-systems.html)
- ASN Services (New Delhi): ultrasonic sensors, LED indicators, floor-count display, and software-controlled signage with data logging. Price is "Get Latest Price" only. — [IndiaMART ASN](https://www.indiamart.com/proddetail/parking-guidance-system-16066792062.html)

**Maintenance / AMC**
- Surat Smart City iPARK (2017–18 RFP, 7-year term): in pre-bid queries a bidder proposed "a basic fee at Rs. 65 per car bay per month be paid as compensation for maintaining technology". This is a bidder's suggestion, not an awarded rate, and dates from 2018. It was seen in a search snippet; direct PDF fetch returned 404. — [SSCDL iPARK RFP 01/2018 pre-bid](https://www.suratsmartcity.com/Documents/Tenders/SSCDL_iPARK_RFP_01_2018_PP.pdf); [SSCDL iPARK 01/2017 pre-bid](https://www.suratsmartcity.com/Documents/Tenders/SSCDL_IPARK_01_2017_PP.pdf)
- No source stated an AMC/CAMC percentage of capex for parking or CCTV systems. Government CCTV tenders price CAMC as separate per-year lines; an ONGC tender evaluates CAMC on an NPV basis, and SPMCIL has a "CCTV Surveillance System with 5 years CAMC" BOQ. — [BECIL tender](https://www.becil.com/uploads/topics/17630262968028.pdf); [SPMCIL bid](https://www.spmcil.com/UploadDocument/Final%20Published%20bid_22062022.64d2b40c-329d-4590-9577-d6938a90f215.pdf)

### Inferences
- **Per-bay hardware:** an ultrasonic sensor plus LED indicator at retail is about ₹3,499 + ₹4,000–7,500 ≈ **₹7,500–11,000 per bay** before zone controllers, cabling and install. This is above the blog's ₹2,500–6,000 per slot, which suggests the blog figure is a volume/OEM price. Use ₹2,500–6,000 as the **optimistic vendor quote** and ₹7,500–11,000 as a **retail-component sanity check**.
- The "₹3 lakh complete system" listings are almost certainly starting or demo prices for a small bay count, because bay counts are never stated. They should not be read as per-site totals.
- The Surat ₹65/bay/month proposal implies **₹780 per bay per year**. On the ₹2,500–6,000 capex range that is **13–31% of capex per year**, a reasonable cross-check for AMC assumptions (derived, not sourced as a percentage).
- Ultrasonic bay sensors are designed for car bays. None of the listings claims two-wheeler bay detection, so a vendor PGS would cover only the faculty car bays, and 2W would still need anonymous entry/ramp counting (section 3).

### Gaps
- No Indian per-bay **installed** price from a tender BOQ or awarded contract. GeM bid BOQs are not indexed by web search; the GeM portal needs a direct query for "parking guidance".
- No separate public prices for zone controllers, central controllers, or PGS software licences in India.
- No source for a typical AMC % of capex for PGS hardware (8–15% is common industry lore but **not sourced**, so treat it only as an assumption). The only sourced AMC % found is for software: **20%/year after year 1** on a video-analytics counting licence (see section 3).

---

## 2. Camera-based guidance (Hikvision/Prama, Dahua, Uniview cameras covering 3–6 bays with built-in LED): INR unit prices and licences

### Takeaway
**No INR price was found for any Hikvision, Dahua or Uniview parking-guidance camera.** These units are sold only through integrators as part of a system with a server, guidance screens and licences. The only Indian figure is the vendor blog estimate of **₹6,000–12,000 per slot** for camera-based guidance. Hikvision's guidance cameras read plates per bay by design (ANPR ≥99.5%). Now that the project will **not** read plates, that feature is a privacy liability: it would have to be disabled and contractually confirmed off.

### Cited Findings
- Camera-based guidance costs "₹6,000 – ₹12,000 per slot" (Indian integrator blog, undated). — [Houston Systems blog](https://www.houstonsystems.in/blogs/parking-guidance-system-cost-in-india-camera-based-and-automated)
- Hikvision DS-TCP440-B "4 MP iBeacon Guidance Camera" supports plate recognition and parking-space status detection, with vendor-claimed ANPR accuracy ≥99.5% and space-status detection ≥99.99%. No price is given. — [Hikvision product page](https://www.hikvision.com/vn/products/ITS-Products/Parking-Guidance/Parking-Guidance/ds-tcp440-b)
- A distributor lists the DS-TCP440-B at "$1,000,000.00", clearly a placeholder, so disregard it. — [hikdistribution.com](https://www.hikdistribution.com/products/4-mp-ibeacon-guidance-camera-ds-tcp440-b)
- Hikvision's guidance range also includes a DS-TCP440-DB dual-sensor guidance camera, a DS-TVL121 indoor guidance display and a DS-TPM400-P guidance terminal. None has a public price. — [Hikvision EU Quick Guide Apr 2024](https://www.hikvision.com/content/dam/hikvision/eu/support/brochures/product-catalog/Product-Quick-Guide---E&E-and-Parking-Guidance-EU-Apr.-2024.pdf); [hikvision.az](https://hikvision.az/en/product-category/intelligent-traffic/parking-guidance/)
- Hikvision's indoor guidance solution is built from guidance cameras, LED guidance screens and a parking server running HikCentral. — [Hikvision Parking Management brochure (Oct 2025)](https://pro-av.hikvision.com/content/dam/hikvision/en/brochures-download/product-brochures/Brochure_Parking-Management-Solutions_20251031.pdf); [HikCentral parking guidance video](https://www.hikvision.com/en/newsroom/video-library/hikcentral-professional---parking-lot---parking-guidance-system/)
- **Licences:** a Mexican distributor sells a HikCentral Professional "Parking Charging" module as a lifetime licence that requires base video and I/O licences, and an Entrance & Exit module that includes 2 lanes and 2 ANPR channels. Hikvision's licence list notes that some add-ons are bought per channel. No India prices were found. — [Syscom – Parking module](https://www.syscom.mx/products/222275); [Syscom – E&E module](https://syscom.mx/products/189048); [Hikvision licence part list](https://us-legacy.hikvision.com/sites/default/files/data_sheet/hikcentral_license_and_part_number_list_052821na.pdf)

### Inferences
- At ₹6,000–12,000 per slot, a guidance camera covering about 3–6 bays would cost roughly **₹18,000–72,000 per camera-equivalent** (3 × 6,000 to 6 × 12,000). This is derived arithmetic, not a quoted camera price.
- A Hikvision-style stack adds layered licence costs: base VMS + I/O + parking module + per-lane ANPR channels. This is a recurring lock-in point, because expansion needs more licences from the same ecosystem.

### Gaps
- No INR quote for DS-TCP340/440 or Dahua/Uniview guidance cameras. A real figure needs an authorised Hikvision/Prama India distributor quote; the team could request one from a Gujarat Hikvision partner.
- No INR price for HikCentral parking or ANPR licences.

---

## 3. Anonymous vehicle counting at entries/ramps (loop detectors, IR beam-break, radar, video counters). This replaces ANPR after the scope change: no number plates will be read.

### Takeaway
Anonymous counting is cheap at the sensor level. **Inductive loop detectors cost ₹1,500–14,500** (most ₹1,800–3,550), and loop cable is **₹120/m (100 m MOQ)**. **IR through-beam sensors cost ₹900–11,800** (GeM single-beam ₹3,000–7,000). **Radar detectors cost ₹7,160 (24 GHz module) to ₹35,000 (79 GHz barrier radar)**. **Video-analytics counting licences are ₹35,000 per camera (3 lanes), one-time, plus 20%/year AMC after year 1.** Turnkey "counting + display" parking systems go up to **₹10 lakh** (2W + 4W, multi-level). **Loops are known to undercount motorcycles**, which matters for the student 2W floors.

### Cited Findings
**ANPR / boom barriers: research dropped after the scope change; earlier finds kept as one line.** ANPR cameras on IndiaMART were ₹24,000–78,000 (Hikvision iDS-TCM403 variants ₹47,000–78,000), and ANPR+barrier bundles ₹80,000–2.75 lakh per lane. Park+ barriers rent from ₹4,000/month (₹2.4 lakh over 5 years) against ₹70,000 to buy. Standalone PMS software lists at ₹50,000–1.75 lakh. — [IndiaMART TCM403-BI](https://m.indiamart.com/proddetail/ip-camera-27632006330.html); [IndiaMART Magtech](https://m.indiamart.com/proddetail/magtech-boom-barrier-with-anpr-and-display-2857631286662.html); [Park+ Bangalore](https://parkplus.io/business/boom-barriers/bangalore); [IndiaMART PMS category](https://m.indiamart.com/impcat/parking-management-system.html)

**Inductive loop detectors (IndiaMART "loop detector" category, live 27 Nov 2026; GST not stated)**
- Single-channel generic: ₹1,500 (Jenshri, New Delhi); PD132: ₹1,800–2,800 (several sellers); Centiot PD-132: ₹2,379 (Bengaluru); ₹2,200 (SRG Marketing, **Ahmedabad**); ₹2,800 24 V DC (Shree Bhavani, **Ahmedabad**); ₹2,650 (Aresa, **Ahmedabad**). — [IndiaMART loop-detector category](https://m.indiamart.com/impcat/loop-detector.html)
- Dual-channel: ₹2,500 (Jenshri, New Delhi); ₹2,800 (Indore); ₹3,550 (Aresa Industries, **Ahmedabad**); TLD-600 ₹7,500 (Kolkata); Carlo Gavazzi LDP2PA2DU24 ₹6,500–7,300 (Chennai). — [IndiaMART loop-detector category](https://m.indiamart.com/impcat/loop-detector.html)
- Multi-channel / branded: Houston Systems IP-65 multi-channel ₹14,500; BBC Bircher ProLoop Lite ₹22,500; Nortech ₹5,500. — [IndiaMART loop-detector category](https://m.indiamart.com/impcat/loop-detector.html)
- Traffic-grade inductive loop cable: ₹120/metre, 100 m minimum order (search summary). — [TradeIndia loop cable](https://www.tradeindia.com/products/600-volts-8206-50-feet-thickness-0-35mm-traffic-inductive-loop-vehicle-coil-wire-cable-7499492.html)
- FHWA: loops "have problems with motorcycles in groups or staggering and are hard to tune for motorcycles". Running loops at the sensitivity needed for motorcycles causes "splashover" (false detections from adjacent lanes). Quadrupole loops improve small-vehicle sensitivity. — [FHWA Traffic Monitoring Guide 2022](https://www.fhwa.dot.gov/policyinformation/tmguide/tmg_2022/traffic-data-collection.cfm); [FHWA Traffic Detector Handbook ch. 6](https://www.fhwa.dot.gov/publications/research/operations/its/06139/chapt6.cfm)

**IR beam-break (through-beam photoelectric)**
- GeM marketplace single-beam IR sensors are about ₹3,000–7,000; dual-beam about ₹8,200 (search summary). — [GeM single/dual beam IR sensor](https://mkp.gem.gov.in/defense-and-law-enforcement-and-security-and-safety-equipment-and-suppliesold-conventional-war-weapons-infrared-ir-sensors-single-and-dual-beam-ir-sensor)
- TradeIndia rectangular / M12 IR through-beam sensor: ₹10,001 + 18% GST (≈ ₹11,801). PD140 through-beam: ₹23,000/unit. Genesis through-beam ₹2,000; Omron E3Z-D61 ₹900; through-beam sensor ₹5,800 (Ghaziabad). — [TradeIndia IR through-beam](https://www.tradeindia.com/products/ir-through-beam-sensor-rectangular-4028-c11112790.html); [TradeIndia PD140](https://www.tradeindia.com/products/pd140-through-beam-sensor-c9240482.html); [Aajjo – Zee Tech](https://www.aajjo.com/product/through-beam-sensor-in-ghaziabad-ms-zee-tech-automation)
- A DIY guide notes that 5 mm IR LED/phototransistor pairs work reliably up to 2–5 m outdoors, and that lensed IR modules are needed beyond 5 m. — [Zbotic](https://zbotic.in/parking-lot-security-ir-barrier-beam-and-counter-system/)

**Radar / microwave**
- Object-detection radar (79 GHz, for boom-barrier mounting, 1–6 m range): ₹35,000/piece. NanoRadar SP15 24 GHz short-range industrial radar: ₹7,160/piece (search summary). — [IndiaMART radar detectors](https://m.indiamart.com/impcat/radar-detectors.html); [IndiaMART microwave detectors](https://m.indiamart.com/impcat/microwave-detectors.html)
- Hikvision India sells a DS-TMG033 barrier anti-fall radar (microwave); no price published. — [NCN Online](https://www.ncnonline.net/hikvision-india-unveils-smart-boom-barrier-solutions-for-easy-vehicle-access-control-at-toll-plazas-housing-complexes/)

**Video-based counting and turnkey counting systems**
- Intellinet of Things "Vehicle Counting System": ₹35,000/piece, "Video Analytics based classification and counting of adjacent 3 lanes simultaneously"; licensing "Per Camera License: One Time Cost"; "AMC/Updates @20% after 1 Yr". The same seller lists a 1-way people-counting system at ₹9,800 and footfall-counting software at ₹20,000. — [IndiaMART Intellinet of Things](https://m.indiamart.com/intellinetofthings/video-analytics.html)
- I D Tech Solutions (Gurugram) "Automatic Vehicle Counting Systems Solution": ₹10,00,000 excluding taxes, "for 2-wheelers & 4-wheelers", single-floor or multi-level car parks, with a digital display guiding drivers to vacant slots. Technology and inclusions are not stated. — [IndiaMART ID Tech](https://m.indiamart.com/proddetail/automatic-vehicle-counting-systems-solution-23321993197.html?pos=2)
- Traffic counters / ATCC (IndiaMART category, highway-grade, mostly unspecified technology): Stellarview video-based AVCC ₹1,10,000 (Pune); Terexsoft video-based ATCC ₹90,000 (Bengaluru); Automatic Vehicle Counting System ₹25,000 (GI Smart Parking Tech, Chennai); road-embedded ATCC ₹45,000; Intozi ATCC ₹2,00,000; Hari Darshan industrial vehicle counter ₹1,50,000 (**Ahmedabad**); highway ATCCs ₹9–12 lakh. — [IndiaMART traffic-counters](https://m.indiamart.com/impcat/traffic-counters.html)
- A mobile-app entry-exit parking system at ₹1,00,000 includes "vehicle detectors at the entry and exit" and an LED display of available slots (search summary). — [IndiaMART parking-management-system category](https://m.indiamart.com/impcat/parking-management-system.html)
- Vehant (Indian ATCC vendor) classifies 2W, LMV, HMV and MAV in real time; no price. — [Vehant ATCC](https://www.vehant.com/products/atcc/)

### Inferences
- **Per counting point, sensor hardware (ex-GST):** loop ≈ ₹1,800–3,550 detector + about ₹12,000 cable (100 m MOQ, enough for several loops), plus saw-cutting/sealing labour (not sourced). IR beam ≈ ₹2,000–11,800 per pair. Radar ≈ ₹7,160–35,000. Commercial video-counting licence ₹35,000 per camera covering 3 lanes.
- **5-year cost of one video-counting licence:** ₹35,000 + (20% × ₹35,000 × 4 years) = ₹35,000 + ₹28,000 = **₹63,000 per camera**. Equivalently, the AMC alone is ₹7,000/year per camera after year 1.
- For a **basement ramp carrying mixed 2W + 4W traffic**, loops alone are a poor fit because they undercount motorcycles (FHWA). IR beams cannot tell a 2W from a 4W or one bike from two side by side. Camera line-crossing (YOLO on existing CCTV) can classify 2W vs 4W, which is the colleague's approach. A cheap IR or loop pair can still serve as a **cross-check / drift detector** on the 4W lane.
- The ₹10 lakh turnkey "2W & 4W counting + display" system is the closest commercial equivalent to the project's ramp-counting + gate-board scope. That makes it a useful single vendor price to cite against DIY.

### Gaps
- No Indian price for a dedicated **vehicle-counting camera** (e.g. a Hikvision/Prama "vehicle counting" model) or for camera hardware bundled with the ₹35,000 licence.
- No installation rate for loop saw-cutting in a basement slab, and no evidence on whether the UC basement ramps can be cut at all.
- No 2W-specific counting accuracy data from an Indian deployment.

---

## 4. Software/SaaS vendors: Parquery, Park+, Get My Parking, Smart Parking Ltd, Indian/Gujarat integrators

### Takeaway
**None of the named SaaS vendors publishes prices.** Parquery bills a recurring fee **per monitored space** (amount not public). Get My Parking licenses SaaS to operators (B2B2C). Park+ publishes only barrier rental/purchase "from" prices. Several **Ahmedabad-based** sellers list parking products on IndiaMART at ₹2,400–57,000.

### Cited Findings
- **Parquery** (Zurich): the price is "Consult the company". It runs on existing cameras, which lowers deployment costs, and projects scale from one camera to hundreds. A third-party profile says it bills on a recurring basis per monitored space. It is an Axis technology integration partner. — [CIVITAS tool inventory](https://civitas.eu/tool-inventory/parquery-cloud-based-smart-parking); [Brandfetch profile](https://brandfetch.com/parquery.com); [Axis partner page (India)](https://www.axis.com/en-in/partner-finder/parquery)
- **Get My Parking**: the business model is "primarily B2B2C, licensing its Software-as-a-Service (SaaS) platform to parking operators, commercial landlords, and smart city projects". No price is published. It describes itself as an interoperable platform that integrates any parking equipment. — [Dealroom](https://dealroom.co/companies/get-my-parking/); [Parking.net](https://www.parking.net/parking-news/get-my-parking/indians-prefer-on-street-over-off-street-parking)
- **Park+**: Capterra and Techjockey say pricing is on request. Park+ offers a "Hybrid Model ANPR solution" for societies. A different vendor (Techteer) lists a Society Management System at ₹12,999/month (not Park+, and ANPR not confirmed). — [Capterra Park+](https://www.capterra.com/p/250629/Park/); [Techjockey](https://www.techjockey.com/detail/park-plus); [Park+ society](https://parkplus.io/business/society); [IndiaMART Techteer](https://m.indiamart.com/tech-teer-solutions/housekeeping-services.html)
- **Park Smart** (vendor run by IIT Delhi alumni): ANPR, NFC/RFID entry-exit and visitor management; "over 6 cities … 100+ locations". No prices. — [Swapcard exhibitor profile](https://app.swapcard.com/event/move-asia-virtual-2020/exhibitor/RXhoaWJpdG9yXzE3NDMxMQ==)
- **Global SaaS reference points** (not India): Parkalot $49/$99/$199 per month for up to 15/40/100 spaces; ParqEx from $50 per feature per month. — [Capterra Parkalot](https://www.capterra.com/p/159919/Parkalot/pricing/); [Capterra ParqEx](https://capterra.com/p/215094/ParqEx/)
- **Ahmedabad/Gujarat sellers on IndiaMART (live 27 Nov 2026):** Mivanta India Pvt Ltd (Ahmedabad), "Entry exit control Parking Guidance System" (RFID/smart card/ANPR, on-premise): ₹57,000. Adit Innovation Pvt Ltd (Ahmedabad), "Parking Management & Guidance System": ₹28,000. Eletise Display LLP (Ahmedabad), Parking LED Display: ₹2,400. — [IndiaMART PMS category](https://m.indiamart.com/impcat/parking-management-system.html); [IndiaMART parking-display category](https://m.indiamart.com/impcat/parking-display.html)

### Inferences
- With per-space recurring pricing (Parquery model), 5-year cost scales linearly with bays and never ends. That is the structural argument for a self-owned YOLO occupancy + counting stack. Without a public rate, the comparison has to be shown as a formula: (₹/space/month) × spaces × 60 months.
- The Ahmedabad listings are useful as local quote targets, but their headline prices are clearly per-component or entry prices, not site totals.

### Gaps
- No public per-space price for Parquery, and no price at all for Get My Parking, Park+ ANPR/society, or Smart Parking Ltd (no India-specific information found for Smart Parking Ltd).
- No published client list showing an Indian university using any of these vendors.

---

## 5. Government / public tenders (GeM, smart cities, NDMC, IITs) for parking guidance or ANPR

### Takeaway
Smart-city parking tenders exist (Surat iPARK, NDMC, Raipur, Indore, BMC, Ahmedabad ASCL), but they are **PPP/concession or multi-site bundles with no per-bay or per-lane price visible**. The usable numbers are **NDMC's ₹19.21 crore total performance security for 157 sites** and the **Surat ₹65/bay/month** proposal. Several projects stalled or were re-tendered.

### Cited Findings
- **NDMC (New Delhi), 157 parking sites** being upgraded with ANPR cameras, FASTag readers, boom barriers, digital displays, real-time availability and digital payments. Agencies must furnish performance security of about ₹19.21 crore in total, with EMD of ₹19–23 lakh per cluster; 5% of each site is reserved for women. Date not shown, likely 2025. — [The Hans India](https://www.thehansindia.com/news/cities/new-delhi/ndmc-to-hire-agency-to-upgrade-157-parking-sites-into-smart-facilities-1135497); [Daily Pioneer](https://dailypioneer.com/india/ndmc-plans-smart-upgrade-for-157-parking-sites-reserves-5-area-for-women)
- **NDMC 2016–17 smart-parking RFP:** comprehensive O&M of all hardware and software over the concession period. — [NDMC RFP 2016](https://www.ndmc.gov.in/public_notice/RFP%20Smart%20parking_FINAL_08112016.pdf); [NDMC pre-bid replies 2017](https://ndmc.gov.in/public_notice/Reply%20to%20pre-bid%20queries%20of%20revised%20rfp%20of%20%20smart%20parking%2024.03.2017.pdf)
- **Surat SSCDL iPARK (2017/2018):** multilevel and open lots in the ABD area. The guidance component gives real-time slot availability plus payments over a 7-year term. A bidder proposed ₹65 per car bay per month for maintaining the technology (2018, unawarded proposal). — [SSCDL iPARK RFP 2018](https://www.suratsmartcity.com/Documents/Tenders/SSCDL_iPARK_RFP_01_2018.pdf); [SSCDL corrigendum](https://suratsmartcity.com/Documents/Tenders/SSCDL_iPARK_RFP_01_2018_AC1.pdf)
- **Indore (ISCDL):** a mechanised parking tender with "6 Months for Construction + 05 Years for (O&M)"; a later PPP tender uses 7-year O&M. **Raipur** has smart-parking RFP volumes on NIUA SmartNet. **Ahmedabad (ASCL)** has a smart-solutions RFP whose glossary defines ANPR and AMC, but the excerpt carries no figures. — [NIUA tender doc](https://smartnet.niua.org/sites/default/files/2359_tenderdocument_7_0.pdf); [Raipur RFP Vol 2](https://smartnet.niua.org/sites/default/files/rfp_vol_2_raipur_smart_parking_new_v1.pdf); [ASCL RFP](https://smartnet.niua.org/sites/default/files/2006_asclvoli.pdf)
- **Mumbai (BMC)** reissued its smart-parking tender after "six years of delays and failed bids", now seeking a single contractor for hardware and software. — [Swarajya](https://swarajyamag.com/amp/story/news-brief/mumbais-bmc-redraws-smart-parking-tender-after-six-years-of-delays-and-failed-bids); [Free Press Journal](https://www.freepressjournal.in/mumbai/mumbai-news-bmc-issues-fresh-tender-for-smart-parking-system-after-lack-of-response-to-earlier-rfps)
- **Chandigarh:** an AI-based smart-parking project for 89 locations is "in a limbo" because the RFP has not been finalised. — [Tribune India](https://www.tribuneindia.com/news/chandigarh/ai-based-chandigarh-smart-parking-project-in-a-limbo)
- **IIT Delhi** CCTV/electrical item-rate tender including CAMC, estimated cost ₹2,94,65,683 (not parking-specific; shows that institutes bundle CAMC into tenders). — [IIT Delhi NIT](https://home.iitd.ac.in/public/storage/tenders/NIT_1790232661.pdf)
- A GeM web search returned no parking-guidance BOQ with rates. — [GeM bidplus example](https://bidplus.gem.gov.in/showbidDocument/7331973)

### Inferences
- Public tenders in India mostly push parking tech into **PPP / revenue-share concessions with 5–7-year O&M**. Recurring O&M is therefore normal in vendor deals and should be modelled for 5 years.
- The run of stalled and re-tendered city projects (BMC, Chandigarh) is evidence of delivery risk with vendor-led smart parking in India.

### Gaps
- No awarded per-bay PGS or per-lane ANPR rate from any Indian tender was found. A direct GeM BOQ search (keywords "parking guidance", "vehicle counting", "ANPR camera") and the CPPP award notices are the next step.
- No Ahmedabad Smart City parking-guidance award value found.

---

## 6. LED display boards: outdoor P10 / indoor P4–P5 counter boards, HUB75 + ESP32 DIY, commercial "slots available" boards

### Takeaway
Commercial "parking available" boards on IndiaMART range from **₹2,400–8,000 (small 3–4-digit counters)** through **₹21,000–35,000 (mid boards, e.g. 6×4 ft outdoor P6)** to **₹49,000–1.15 lakh (large outdoor/dot-matrix)**. DIY P10 outdoor RGB modules cost **₹1,149 each incl. GST**, and P4 indoor 64×32 HUB75 modules about **₹1,635 incl. GST**, so a DIY gate board's display surface costs well under ₹10,000.

### Cited Findings
**Commercial boards (IndiaMART "parking display" category, live 27 Nov 2026; GST not stated on any)**
- Small / cheap: LED Parking Space Available Board (red, wall-mount, outdoor) ₹3,000 (Infoled, Mumbai). Parking LED Display ₹2,400 (Eletise Display LLP, **Ahmedabad**). Seven-segment LED parking display, 50 m viewing, MS cabinet ₹8,000 (Dezire, Noida). Parking LED display ₹8,000 (Tsled, Talegaon). Outdoor parking display ₹8,000 (Cyber Netics, Hyderabad). ₹6,000 (S K Digital, Secunderabad). 3-digit parking display ₹12,000 (Kul Systems). — [IndiaMART parking-display](https://m.indiamart.com/impcat/parking-display.html)
- Mid: Vertaxis 64×32 px, 2.5×2 ft ₹21,000 (Pune). IP55 parking display ₹25,000 (Hyderabad). 6×2 ft SS ₹28,000 (Ghaziabad). Speedgatz 7-segment, 3 mm pitch ₹28,400 (Noida). Parking zone display for basement, gantry-mount ₹30,000 (Unab, Coimbatore). Parkingzone ₹30,000 (Bengaluru). Parking bay information board, P10, USB/LAN/Wi-Fi ₹30,000 (Thama, Nagpur). **Outdoor 6×4 ft, 6 mm pitch, with 4 m MS pole ₹34,999** (Parkmont, Pune). — [IndiaMART parking-display](https://m.indiamart.com/impcat/parking-display.html)
- High: HLB acrylic smart parking display ₹45,000. Ignite outdoor ₹49,000–65,000. Ranjeet ₹65,000. Novus 4 mm-pitch ₹80,000. Durga 5 ft ₹80,000. 4-digit car-park display ₹1,00,000 (Chennai). Smartech dot-matrix "Parking Status Display" for malls ₹1,15,000 (Mumbai). The Parking Scout counter display ₹35,000. — [IndiaMART parking-display](https://m.indiamart.com/impcat/parking-display.html); [search summary](https://m.indiamart.com/smartechelectronic/multiline-display-board.html)
- TradeIndia: an MS-body parking display at ₹4,900/piece, MOQ 10. — [TradeIndia parking display](https://www.tradeindia.com/products/parking-display-c6034650.html)
- An Osho Automation PMS listing describes its LED display as 960×320 mm, 230 V, 25 W, a common 3×2 P10 board size. — [IndiaMART PMS category](https://m.indiamart.com/impcat/parking-management-system.html)

**DIY HUB75 modules**
- P10 outdoor full-colour module, SMD3535, 1/4 scan, 32×16 px (320×160 mm): ₹1,149 incl. 18% GST (₹973.73 + GST), Hubtronics India. — [Hubtronics (search summary)](https://hubtronics.in/1831?tag=RGB+Led)
- P4 indoor 2121, 64×32 px, 256×128 mm, HUB75: ₹1,386 + 18% GST ≈ ₹1,635, minimum order 2 (Hubtronics). Waveshare equivalent $19.99 (1–9 pcs). — [Hubtronics P4](https://hubtronics.in/P4-256x128-2121?tag=LED+panel); [Waveshare](https://www.waveshare.com/product/rgb-matrix-p4-64x32.htm)
- Single-colour P10 outdoor: about US$8 FOB China (MOQ 1); €16.01 incl. tax in the EU. — [Made-in-China](https://m.made-in-china.com/hot-china-products/Red_Led_Module_P10.html); [Kubii](https://www.kubii.com/en/modules-led-matrix/3840-waterproof-outdoor-led-panel-p10-3272496313194.html)

### Inferences
- **DIY outdoor gate board (derived):** a 960×320 mm board (3 × 2 = 6 P10 RGB modules, 96×32 px) needs 6 × ₹1,149 = **₹6,894 in panels (incl. GST)**, plus ESP32, 5 V PSU and an IP65 enclosure (prices not sourced here). An **indoor floor board** from 2 × P4 modules (128×32 px) is 2 × ₹1,635 = **₹3,270 in panels**.
- Against comparable commercial boards (₹21,000–35,000 mid-range), DIY saves roughly **₹15,000–30,000 per board** in hardware, but takes on weatherproofing and reliability risk. The colleague's ₹8,000 estimate matches the cheap commercial counters (₹2,400–8,000), not the large outdoor boards.

### Gaps
- No sourced INR prices for ESP32 boards, 5 V/40 A PSUs or IP65 enclosures in this search (likely covered by the hardware researcher).
- Commercial board listings rarely state pixel pitch, brightness or whether a controller or network interface is included.

---

## 7. Case studies of Indian deployments: cost, accuracy, problems

### Takeaway
**No Indian mall, airport, hospital, corporate-campus or university deployment with a published cost was found.** Documented problems: NDMC's imported sensors failing in Delhi dust; BMC and Chandigarh projects stalling; LoRaWAN-style sensors needing heavy battery/maintenance upkeep. The only Indian campus example is an IIT Hyderabad research prototype using a single Hikvision 5 MP camera with deep learning, which is the same approach as the colleague's YOLO plan.

### Cited Findings
- **NDMC Delhi sensor failure:** sensors imported from Italy at 35 of 87 ground-level lots. The NDMC chairman said that once dust settles on them, "some of them stop transmitting signals or detecting availability status", and NDMC asked the contractor for alternate sensors with an "August-end" deadline (article undated; seen via search summary; direct fetch blocked). — [NewsBytes](https://www.newsbytesapp.com/news/delhi/delhi-s-air-pollution-chokes-parking-slot-sensors/story); related: [DNA India "Delhi's hi-tech ghost parking lots"](https://www.dnaindia.com/india/report-delhi-s-hi-tech-ghost-parking-lots-2294616/amp)
- **Chandigarh:** officials say 80 of 89 paid lots have functional LED screens and 9 are not working; the AI parking project's RFP is not finalised. — [Tribune India](https://www.tribuneindia.com/news/chandigarh/ai-based-chandigarh-smart-parking-project-in-a-limbo); [inkl / "LED screens lie"](https://www.inkl.com/news/paid-parking-across-chandigarh-fact-led-screens-lie)
- **Bengaluru:** a smart-parking plan for 85 roads "in six months" was announced, but no completion or cost data was found (fetch blocked). — [Deccan Herald](https://www.deccanherald.com/india/karnataka/bengaluru/parking-to-turn-smart-on-citys-85-roads-in-six-months-781999.html)
- **Amritsar:** a LoRaWAN smart-parking proof of concept at six sites reportedly returned about 10× its solution cost (vendor/alliance material). The LoRa Alliance white paper notes that wireless-network parking sensors "suffer from low battery life and high maintenance costs". — [Smart Cities Council](https://www.smartcitiescouncil.com/article/see-how-amritsar-curbs-illegal-car-parking-menace-and-reduce-traffic-congestion); [LoRa Alliance white paper](https://lora-alliance.org/wp-content/uploads/2020/11/pdf-_automated_illegal_smart_parking_white_paper.pdf)
- **IIT Hyderabad research:** a camera-based open-air lot occupancy system using a Hikvision 5 MP mini-bullet camera at 20 fps and a deep neural network (CSE + Civil departments). — [IITH KID newsletter Feb 2022](https://pr.iith.ac.in/newsletter/download/11/KID%2020220206.pdf)
- **Vendor accuracy claims (not independent):** Housys "up to 99% detection accuracy"; Hikvision guidance camera ANPR ≥99.5%, space status ≥99.99%. — [IndiaMART category](https://m.indiamart.com/impcat/parking-management-system.html); [Hikvision DS-TCP440-B](https://www.hikvision.com/vn/products/ITS-Products/Parking-Guidance/Parking-Guidance/ds-tcp440-b)

### Inferences
- Indian failures cluster around **dust, wireless sensor batteries, and contracting/tender delays**, not around camera software. That supports a camera-first design with local ownership, and it argues against buried or wireless per-bay sensors for the dusty GICT open ground.
- Vendor accuracy figures are self-reported. The project's own ground-truth protocol (from the colleague's PDF) is the right way to compare any vendor claim.

### Gaps
- No Indian mall, airport, hospital or campus PGS case study with reported cost, independently measured accuracy, or sensor replacement rates.
- No confirmed Indian university with a commercial ANPR + PGS deployment.

---

## 8. Hidden costs: licences, cloud subscriptions, integration, replacement sensors, power/cabling, AMC escalation

### Takeaway
Documented hidden costs are **layered VMS licences** (base video + I/O + parking module + per-lane channels), **per-camera analytics licences with 20%/year AMC after year 1**, **monthly rental/SaaS models** (Park+ ₹4,000/month per barrier; society SaaS ₹12,999/month), **replacement sensors** (NDMC dust failures), **battery/maintenance upkeep** for wireless sensors, **18% GST** on top of most listed prices, and **multi-year O&M obligations** of 5–7 years in tenders.

### Cited Findings
- Video-analytics vehicle counting: "Per Camera License: One Time Cost" (₹35,000) plus "AMC/Updates @20% after 1 Yr". — [IndiaMART Intellinet of Things](https://m.indiamart.com/intellinetofthings/video-analytics.html)
- HikCentral Parking module needs base video and I/O licences; the E&E module covers 2 lanes / 2 ANPR channels; some add-ons are per channel. — [Syscom](https://www.syscom.mx/products/222275); [Syscom E&E](https://syscom.mx/products/189048); [Hikvision licence list](https://us-legacy.hikvision.com/sites/default/files/data_sheet/hikcentral_license_and_part_number_list_052821na.pdf)
- Park+ barrier rental starts at ₹4,000/month; purchase starts at ₹70,000. — [Park+ Bangalore](https://parkplus.io/business/boom-barriers/bangalore)
- Society management SaaS at ₹12,999/month (Techteer, not Park+). — [IndiaMART Techteer](https://m.indiamart.com/tech-teer-solutions/housekeeping-services.html)
- Parquery is billed per monitored space on a recurring basis. — [Brandfetch](https://brandfetch.com/parquery.com)
- NDMC needed replacement sensors after dust failures. — [NewsBytes](https://www.newsbytesapp.com/news/delhi/delhi-s-air-pollution-chokes-parking-slot-sensors/story)
- Wireless parking sensors have low battery life and high maintenance costs. — [LoRa Alliance](https://lora-alliance.org/wp-content/uploads/2020/11/pdf-_automated_illegal_smart_parking_white_paper.pdf)
- Listings explicitly exclude taxes (ParkX "excluding all taxes"; Scita ₹6,000 "excluding all taxes"), and some quote "+18% GST" (Mumbai PGS exporter; Hubtronics modules). — [IndiaMART ParkX](https://www.indiamart.com/proddetail/parkx-parking-guidance-system-2853484379991.html); [The Parking Scout](https://www.theparkingscout.com/parking-sensor.htm); [Hubtronics](https://hubtronics.in/P4-256x128-2121?tag=LED+panel)
- Labour is a major share of per-space cost (US: "$300 to $500 per space, depending on local labor costs"). — [USDOT ITS JPO](https://www.itskrs.its.dot.gov/2020-sc00464)
- Vendors add services as paid line items, e.g. The Parking Scout lists "Boom Barrier Repair and Service" at ₹15,000 and mobile-app development at ₹1,00,000/month. — [IndiaMART The Parking Scout](https://m.indiamart.com/theparkingscout/parking-sensor-system.html)
- Tenders specify 5–7-year O&M (Indore 5 yr, Surat 7 yr) and CAMC as separate, NPV-evaluated lines. — [NIUA Indore tender](https://smartnet.niua.org/sites/default/files/2359_tenderdocument_7_0.pdf); [BECIL](https://www.becil.com/uploads/topics/17630262968028.pdf)

### Inferences
- For TCO, model **GST at 18%** on vendor hardware and software unless a quote says otherwise.
- Expansion to GICT and the other sites multiplies per-channel licences, per-space SaaS fees and per-bay sensors. A self-built stack's marginal cost per new site is mainly cameras, labour and a board.

### Gaps
- No sourced figure for **AMC escalation** (annual % increase) in Indian parking contracts.
- No sourced Indian per-metre cabling or per-bay installation labour rates for PGS.
- No price for a replacement ultrasonic sensor from a branded PGS vendor (only generic ₹4,000–7,500 sensor listings).

---

## 9. Derived: illustrative 5-year vendor-vs-DIY TCO for the UC basement (arithmetic shown; no-plates scope)

### Takeaway
On **assumed** quantities (120 car bays + 400 2W bays, 4 anonymous counting points, 2 outdoor + 2 indoor boards), a vendor ultrasonic PGS + counting setup comes to about **₹4.5–15.3 lakh capex ex-GST (mid ≈ ₹8.8 lakh)**, plus about **₹5.8 lakh 5-year maintenance**, giving **≈ ₹14.6 lakh mid-case 5-year TCO ex-GST (≈ ₹17.3 lakh incl. 18% GST)**. A turnkey 2W+4W counting-and-display system is listed at **₹10 lakh ex-tax**. DIY hardware for the same scope is about **₹0.2–1.2 lakh**, before the edge PC, enclosures, cabling and student labour.

### Cited Findings
Inputs, all from the sections above:
- Sensor PGS ₹2,500–6,000/slot; camera PGS ₹6,000–12,000/slot — [Houston Systems blog](https://www.houstonsystems.in/blogs/parking-guidance-system-cost-in-india-camera-based-and-automated)
- Loop detector ₹1,800 (PD132-class); loop cable ₹120/m with 100 m MOQ — [IndiaMART loop detectors](https://m.indiamart.com/impcat/loop-detector.html); [TradeIndia loop cable](https://www.tradeindia.com/products/600-volts-8206-50-feet-thickness-0-35mm-traffic-inductive-loop-vehicle-coil-wire-cable-7499492.html)
- Video-counting licence ₹35,000 per camera (3 lanes), one-time, with 20% AMC/year after year 1 — [IndiaMART Intellinet of Things](https://m.indiamart.com/intellinetofthings/video-analytics.html)
- Video AVCC ₹1,10,000 — [IndiaMART traffic-counters](https://m.indiamart.com/impcat/traffic-counters.html)
- Turnkey 2W+4W parking counting + display ₹10,00,000 ex-tax — [IndiaMART ID Tech](https://m.indiamart.com/proddetail/automatic-vehicle-counting-systems-solution-23321993197.html?pos=2)
- IR through-beam ₹3,000–7,000 (GeM) — [GeM IR sensor](https://mkp.gem.gov.in/defense-and-law-enforcement-and-security-and-safety-equipment-and-suppliesold-conventional-war-weapons-infrared-ir-sensors-single-and-dual-beam-ir-sensor)
- Outdoor board ₹30,000–65,000; indoor/small board ₹8,000–30,000; small counters ₹2,400–8,000 — [IndiaMART parking-display](https://m.indiamart.com/impcat/parking-display.html)
- PMS software ₹50,000–1,75,000 — [IndiaMART PMS category](https://m.indiamart.com/impcat/parking-management-system.html)
- Maintenance proxy ₹65/car bay/month (Surat 2018 proposal) — [SSCDL iPARK pre-bid](https://www.suratsmartcity.com/Documents/Tenders/SSCDL_iPARK_RFP_01_2018_PP.pdf)
- US installed benchmark $300–500/space — [USDOT ITS JPO](https://www.itskrs.its.dot.gov/2020-sc00464)
- DIY: extra cameras ₹3,000–8,000 each (₹12k–64k total); LED panel ~₹8k; screen ~₹15k (from the colleague's proposal, per CONTEXT.md); P10 RGB module ₹1,149 incl. GST; P4 module ≈ ₹1,635 incl. GST — [Hubtronics P10](https://hubtronics.in/1831?tag=RGB+Led); [Hubtronics P4](https://hubtronics.in/P4-256x128-2121?tag=LED+panel)

### Inferences
**ASSUMPTIONS (not sourced; replace once the B-1/B-2 counts and camera inventory arrive):** 120 car bays and 400 two-wheeler bays (the brief's example numbers; real counts are unknown and the B-2 plan is missing). 4 anonymous counting points: gate entry, gate exit, and the 2 directions on the B-1↔B-2 ramp, needed for per-floor totals. 2 outdoor gate boards + 2 indoor floor boards. No boom barriers and no plate reading. Ex-GST unless stated.

**Vendor option V1: ultrasonic PGS (car bays) + anonymous counting + boards + software**

| Item | Low | Mid | High |
|---|---|---|---|
| Car-bay PGS: 120 × ₹2,500 / ₹4,250 / ₹6,000 | ₹3,00,000 | ₹5,10,000 | ₹7,20,000 |
| Counting, 4 points. Low: 4 loop detectors × ₹1,800 + 100 m cable × ₹120 (₹7,200 + ₹12,000). Mid: 4 video licences × ₹35,000. High: 4 video AVCC × ₹1,10,000 | ₹19,200 | ₹1,40,000 | ₹4,40,000 |
| Outdoor boards: 2 × ₹30,000 / ₹47,500 / ₹65,000 | ₹60,000 | ₹95,000 | ₹1,30,000 |
| Indoor boards: 2 × ₹8,000 / ₹19,000 / ₹30,000 | ₹16,000 | ₹38,000 | ₹60,000 |
| PMS / guidance software | ₹50,000 | ₹1,00,000 | ₹1,75,000 |
| **Capex (ex-GST)** | **₹4,45,200** | **₹8,83,000** | **₹15,25,000** |
| Capex incl. 18% GST (×1.18) | ₹5,25,336 | ₹10,41,940 | ₹17,99,500 |

- 5-year maintenance, method A (sourced proxies):
  - Bay technology at the Surat rate: 120 × ₹65 × 12 × 5 = ₹4,68,000.
  - Counting licences at 20% AMC after year 1: 4 × ₹35,000 × 0.20 × 4 years = ₹1,12,000.
  - **Total ₹5,80,000.**
- 5-year maintenance, method B (assumed AMC 10% of capex per year, an unsourced assumption): 0.10 × ₹8,83,000 × 5 = **₹4,41,500**. At an assumed 15%/year: ₹6,62,250.
- **Mid-case 5-year TCO (ex-GST, method A):** ₹8,83,000 + ₹5,80,000 = **₹14,63,000**. With 18% GST on both: **≈ ₹17,26,340**.
- Not included: installation, cabling and loop saw-cutting labour (not sourced for India), slot-level coverage of 2W bays (no vendor product found), licence escalation, and replacement sensors.
- **US-benchmark cross-check:** 120 × $300–500 = $36,000–60,000. At an **assumed ₹85/USD** (not sourced) that is about **₹30.6–51 lakh** installed for car bays alone, which suggests the Indian blog prices exclude installation.

**Vendor option V2: camera-based guidance for car bays**
- Car bays: 120 × ₹6,000–12,000 = ₹7,20,000–14,40,000.
- Counting, boards and software from V1: low ₹19,200 + ₹60,000 + ₹16,000 + ₹50,000 = ₹1,45,200; high ₹4,40,000 + ₹1,30,000 + ₹60,000 + ₹1,75,000 = ₹8,05,000.
- **Capex ≈ ₹8,65,200–22,45,000 ex-GST.**

**Vendor option V3: turnkey "2W + 4W counting + display" system**
- ₹10,00,000 ex-tax, or ₹11,80,000 with 18% GST. Adding an **assumed** 10%/year AMC over 5 years (₹5,00,000) gives **≈ ₹15,00,000 ex-GST over 5 years**.
- It counts by floor, not by slot, so it does not meet the exact-slot requirement on its own.

**Vendor option V4: per-space SaaS / rental (illustrative formulas)**
- Per-space SaaS (Parquery-style): 5-year fee = rate × spaces × 60. Example at an **assumed** ₹100/space/month (no public rate) for 120 car bays: 100 × 120 × 60 = ₹7,20,000, before cameras and boards. Every ₹50/space/month change moves the 5-year total by ₹3.6 lakh for 120 bays.

**DIY option: existing CCTV + YOLO edge PC (slot occupancy + line-crossing counts) + DIY boards (hardware only; labour is student time)**
- Extra cameras: ₹12,000–64,000 (colleague's estimate).
- Counting: YOLO line-crossing on ramp/gate cameras costs ₹0 in licences and can classify 2W vs 4W.
- Optional independent cross-check: 4 IR beam pairs at 4 × ₹3,000–7,000 = ₹12,000–28,000, or 2 loops on the 4W lane at 2 × ₹1,800 + ₹12,000 cable = ₹15,600. Loops undercount motorcycles per FHWA, so they are not suitable as the 2W counter.
- Gate boards, either:
  - DIY panels: 2 outdoor boards at 6 × ₹1,149 = ₹6,894 each (₹13,788 for two) plus 2 indoor at 2 × ₹1,635 = ₹3,270 each (₹6,540 for two), so ₹20,328 in panels, plus controller, PSU and enclosure (unsourced); or
  - 4 commercial small counters at ₹2,400–8,000 = ₹9,600–32,000.
- Software licences: ₹0 (open-source stack per CONTEXT.md).
- **DIY hardware capex (excl. edge PC, enclosures, cabling):** low ₹12,000 + ₹0 + ₹9,600 = **≈ ₹21,600**; high ₹64,000 + ₹28,000 + ₹32,000 = **≈ ₹1,24,000**.
- **Comparison:** against the vendor V1 mid-case 5-year TCO of ₹14.63 lakh, DIY hardware is about **12× (₹14,63,000 / ₹1,24,000) to 68× (₹14,63,000 / ₹21,600) cheaper**. Against the ₹10 lakh turnkey counting system's capex alone, it is about **8–46× cheaper**.
- The real DIY costs are engineering time, reliability, and the long-term maintainer problem once students graduate. The pitch should state these honestly.
- **Scaling to GICT and two more sites:** vendor per-bay or per-space costs scale linearly. Another 120 car bays adds about ₹3–7.2 lakh capex plus ₹4.68 lakh of 5-year maintenance at the Surat proxy, and each extra counting camera adds ₹63,000 over 5 years at the licence + 20% AMC rate. DIY scales mostly with camera count.

### Gaps
- Real bay counts for B-1/B-2 (B-2 plan missing), the number of ramps/gates, and an existing camera inventory are needed to replace the assumptions.
- No India installation labour rate for PGS cabling or loop cutting; vendor quotes may add a significant install line (not estimated here).
- Edge PC, ESP32, PSU, enclosure and electricity costs come from the other research tracks, not this one.
- The most decisive missing input is a **real written quote**. Two local quotes would turn this illustrative TCO into a defensible one: a Hikvision/Prama Gujarat partner for guidance cameras + counting, and an IndiaMART PGS/counting seller such as the Ahmedabad listings above.
