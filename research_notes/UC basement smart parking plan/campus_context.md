# Campus context: Ahmedabad University parking sites and the population that will use them

Compiled 2026-11-28. Method: web search and fetch, OpenStreetMap (OSM) data pulled directly from the OSM API, Esri World Imagery tiles (Vantor WorldView-3, 0.31 m, captured 17 Dec 2025), public DNS records, and the NIRF 2026 PDF parsed locally. Many ahduni.edu.in pages return HTTP 403 to automated fetches, so some university-page facts come from search-engine extracts; these are marked "(search extract)". Distances and areas were computed from OSM geometry, so they are derived values, not published figures.

---

## Q1. Where exactly are UC, GICT, SAS and the "BK building inside HL"?

### Takeaway
All four sites sit in one compact cluster about 500 m across at Commerce Six Roads / University Road, Navrangpura, Ahmedabad 380009. UC, GICT, SAS and the AMSOM heritage building are inside one OSM-mapped Ahmedabad University (AU) compound of about 12.2 ha. "HL" is almost certainly the H.L. College of Commerce campus of the Ahmedabad Education Society (AES), just east across a north–south road. "BK" is most likely the B.K. Majmudar (also spelled Majumdar) Institute of Business Administration (BKMIBA) building on that campus. That identification has not been confirmed on the ground.

### Cited Findings
**Campus anchor**
- Nominatim geocodes "Ahmedabad University" to 23.0374071 N, 72.5528610 E, on University Road, Gulbai Tekra, Navrangpura, 380009 (OSM way 328551551, amenity=university) — [Nominatim/OSM](https://www.openstreetmap.org/way/328551551)
- The OSM AU polygon (way 328551551) covers 121,875 m² (≈12.2 ha, ≈30 acres), bbox 23.03556–23.03880 N, 72.55072–72.55475 E (area computed from OSM geometry) — [OSM way 328551551](https://www.openstreetmap.org/way/328551551)
- Wikipedia says the campus covers "158 acres" and gives coordinates 23°02′20″N 72°33′22″E. That acreage conflicts strongly with the ~30-acre OSM polygon of the central campus; it may count other AES land or simply be wrong — [Wikipedia](https://en.wikipedia.org/wiki/Ahmedabad_University)
- The AU HQ address is Commerce Six Roads, Navrangpura, Ahmedabad 380009. AES's registered office is also near Commerce Six Roads — [Wikipedia: AES](https://en.wikipedia.com/wiki/Ahmedabad_Education_Society)
- University Road runs east–west along the north edge of the AU compound (≈23.0389 N). Commerce College Road runs south-east from Commerce Six Roads circle (≈23.0397 N, 72.5547 E). Commerce Six Roads metro station (Gujarat Metro Rail) is at 23.0407 N, 72.5530 E — [OSM way 167449499 (University Road)](https://www.openstreetmap.org/way/167449499); [OSM way 1198134737 (metro station)](https://www.openstreetmap.org/way/1198134737)

**University Centre (UC)**
- OSM way 1242718842 "University Centre", operator Ahmedabad University, 5 above-ground levels, centroid ≈23.03846 N, 72.55214 E, mapped footprint ≈3,379 m² — [OSM way 1242718842](https://www.openstreetmap.org/way/1242718842)
- The building footprint is 96 m × 36 m, with "over 20,880 square meters" total — [uni.xyz journal](https://uni.xyz/journal/ahmedabad-university-centre-by-stephane-)
- Architect: Stephane Paumier Architects (SPA Design, Delhi). Area 20,880 m², completed 2022. Floor plans list Basement 1 and Basement 2, ground, floors 1–4 and a terrace. The building is "located at the vehicular entrance with underground parking" and is a "gateway between the city and the pedestrian university campus" — [ArchDaily](https://www.archdaily.com/1001655/ahmedabad-university-centre-stephane-paumier-architects)
- The RIBA International Award 2024 entry gives a gross internal area of 18,700 m², a completion date of 15 Mar 2022, and AU as the client — [RIBA](https://www.riba.org/awards-and-competitions-landing-page/awards/riba-international-awards/2024/ahmedabad-university-centre)
- The building was inaugurated on AU's 13th Foundation Day (March 2022) at 2.25 lakh sq ft. It has "a single access point from the main street" — [India Education Diary, 16 Mar 2022](https://indiaeducationdiary.in/?p=249355)

**GICT Building (School of Engineering and Applied Science, SEAS)**
- OSM relation 5578592 "GICT Building", official_name "School of Engineering and Applied Science", 4 levels, centroid ≈23.03734 N, 72.55212 E. The outer ring is 5,543 m² with a 1,336 m² inner courtyard, giving a built footprint of ≈4,200 m² — [OSM relation 5578592](https://www.openstreetmap.org/relation/5578592)
- University address: "GICT Building, Central Campus, Navrangpura, Ahmedabad 380009". The Central Library is in Room 018 of the GICT Building — [AU Libraries contact](https://ahduni.edu.in/academics/libraries/contact/) (search extract)
- Wikipedia: SEAS is housed in the GICT building — [Wikipedia](https://Www.wikipedia.org/wiki/Ahmedabad_University) (search extract)

**SAS (School of Arts and Sciences) building**
- OSM way 1302510315 "School of Arts and Sciences", 6 levels, centroid ≈23.03757 N, 72.55361 E, footprint ≈3,800 m² — [OSM way 1302510315](https://www.openstreetmap.org/way/1302510315)
- Architect: Rahul Mehrotra Architects (RMA). The site near the campus entrance, beside a historic building, was "a constraint and a challenge". The ground floor is kept open for access to the heritage building. Completed 2020 per RMA — [RMA Architects](https://rmaarchitects.com/architecture/school-of-arts-and-sciences-ahmedabad-university/)
- Plot area 62,517 sq ft, built-up area 2,18,000 sq ft, project 2016–2020 — [Buildofy](https://www.buildofy.com/projects/school-of-arts-and-sciences-ahmedabad)
- Architect attribution conflicts. India Education Diary (2022) credits SPA Design with the SAS building — [India Education Diary](https://indiaeducationdiary.in/?p=249355). RMA's own site and AU's pages credit RMA. RMA is the more reliable attribution.
- The Amrut Mody School of Management (AMSOM) Heritage Building sits just south of SAS (OSM way 374538122, ≈23.03684 N, 72.55357 E). It is a retrofitted Art Deco former L.D. Arts building, inaugurated 5 Mar 2022, and houses AMSOM graduate and executive programmes — [OSM way 374538122](https://www.openstreetmap.org/way/374538122); [AU blog](https://ahduni.edu.in/blog/restoring-an-art-deco-piece-on-the-ahmedabad-campus/) (search extract)

**"HL" and "BK"**
- "In 2009, the HL Institute of Commerce and BK Majmudar Institute of Business Administration were consolidated under Amrut Mody School of Management" — [AMSOM about-us](https://ahduni.edu.in/academics/schools-centres/amrut-mody-school-of-management/about-us) / [Wikipedia](https://Www.wikipedia.org/wiki/Ahmedabad_University) (search extract; I could not open either page directly to confirm the exact wording)
- BKMIBA's address is "H.L. College Campus, Navrangpura, Ahmedabad 380009". It was established in 1999 and offers a BBA (Hons). Listings disagree on whether it is affiliated to Gujarat University or is a constituent of AMSOM/AU — [Collegedunia](https://s2.collegedunia.com/college/17289-bk-majumdar-institute-of-business-administration-bkmiba-ahmedabad); [CareerIndia](https://www.careerindia.com/colleges/b-k-majumdar-institute-of-business-administration-ahmedabad-gujarat-cp4796)
- The AES list of institutions includes the B.K. Majumdar Institute of Business Administration — [AES colleges](https://aesahd.edu.in/colleges.shtml)
- OSM maps the H.L. campus buildings east of the AU polygon: "HL College of Commerce" (way 318707625, ≈23.03699 N, 72.55512 E) and "HL Institute of Business Administration" (way 317658274, ≈23.03704 N, 72.55576 E, ≈1,032 m² footprint). An unnamed amenity=college area of ≈36,343 m² is centred ≈23.03802 N, 72.55544 E and includes a 14,139 m² sports pitch (way 362908054). BKMIBA is **not** mapped as a separate building in OSM — [OSM way 318707625](https://www.openstreetmap.org/way/318707625); [OSM way 317658274](https://www.openstreetmap.org/way/317658274); [OSM way 1304819995](https://www.openstreetmap.org/way/1304819995)
- A different "B.K." institution, the B.K. School of Business Management (Gujarat University), is mapped about 500 m west inside the Gujarat University campus (way 376974741, ≈23.03606 N, 72.54816 E). It is not on the H.L. campus — [OSM way 376974741](https://www.openstreetmap.org/way/376974741)
- Other AU premises north of University Road: "HL Institute of Computer Applications and AES Institute of Computer Studies" (operator AU, ≈23.03964 N, 72.55296 E), four small "Ahmedabad University Office Building" footprints near Commerce Six Roads (≈23.0392 N, 72.5554–72.5561 E), and Venture Studio (≈23.03964 N, 72.55493 E) — [OSM way 260053075](https://www.openstreetmap.org/way/260053075); [OSM way 317658416](https://www.openstreetmap.org/way/317658416)

**Student housing (off the core campus)**
- Student Village is "Opposite Gujarat University Metro Station, Navrangpura". The Student Village Annexe is "Besides Samudra Complex, Mithakali". A student-life article says both are within about 1 km of the Central Campus, and a shuttle runs between residence and campus, except on Sundays and holidays — [AMSOM housing page](https://ahduni.edu.in/amsom/student-life/hostel); [Careers360](https://university.careers360.com/articles/a-glimpse-into-student-housing-and-residential-life-at-ahmedabad-university) (search extracts)

### Inferences
- **Straight-line distances between OSM centroids (computed):**

| Pair | Distance |
|---|---|
| UC – GICT | ≈124 m |
| UC – SAS | ≈180 m |
| GICT – SAS | ≈154 m |
| UC – AMSOM heritage | ≈232 m |
| UC – HL College of Commerce | ≈345 m |
| UC – HL Inst. of Business Admin. | ≈402 m |
| GICT – HL College of Commerce | ≈309 m |
| SAS – HL College of Commerce | ≈167 m |
| UC – Commerce Six Roads metro | ≈263 m |

  Every site is within ≈500 m of every other. One campus network, or a few short fibre or Wi-Fi bridge links, can plausibly reach all sites. One central server is feasible, with an edge node per site.
- **What "BK building inside HL" most likely means, best first:**
  1. The BKMIBA building on the H.L. College of Commerce campus (AES), which AU's AMSOM absorbed in 2009 (most likely).
  2. A building the team calls "BK" that OSM maps as "HL Institute of Business Administration".
  3. The Gujarat University B.K. School of Business Management. This is unlikely: it is not "inside HL" and not AU-operated.

  The project lead should confirm with a pin drop.
- The H.L. campus lies **outside** the OSM AU polygon and across a north–south road that imagery shows carrying through traffic (≈72.5547 E). It will probably need its own gate and network uplink, and possibly a different landlord or permission chain (AES rather than AU).
- UC sits on University Road, beside an OSM private gate node (barrier=gate) at 23.03870 N, 72.55296 E, about 90 m east of the UC centroid. That gate is a strong candidate for the vehicular entrance that ArchDaily describes. This is inferred, not confirmed.

### Gaps
- No public source gives an official site plan showing building names and gates. The BKMIBA building's exact footprint and coordinates are unconfirmed.
- I found no authoritative expansion of the acronym "GICT". One unverified source called it "Global Centre for Environment and Energy (GICT)", which does not fit the letters.
- The 158-acre Wikipedia figure is unexplained.

---

## Q2. What do public sources and imagery say about parking at each site?

### Takeaway
Only UC's parking is documented publicly: two basement levels built mainly for students' two-wheelers, with a sewage treatment plant (STP) in the basement. No source gives capacities, ramp positions or slot counts for any site. Dec 2025 satellite imagery shows unpaved open grounds west and south of GICT, with a few cars parked along a tree line south of GICT. It also shows a gridded paved lot (≈850 m²) south of SAS, next to the Centre for Heritage Management. Two-wheelers parked under the dense tree canopy cannot be counted from the air.

### Cited Findings
**UC basement**
- "Two-level basement parking has been created for the numerous vehicles, largely two-wheelers, that students ride to the University". Moving them underground frees the green spaces around the building — [India Education Diary](https://indiaeducationdiary.in/?p=249355); [Shiksha](https://www.shiksha.com/news/college-ahmedabad-university-unveils-its-new-2-25-lakh-sq-ft-state-of-the-art-university-centre-blogId-85661)
- The building has a sewage treatment plant in the basement that recycles grey and black water. One search summary placed it in the second basement (B-2) — [uni.xyz](https://uni.xyz/journal/ahmedabad-university-centre-by-stephane-); B-2 location per search extract of [India Education Diary](https://indiaeducationdiary.in/?p=249355) (the fetched page did not state which level)
- ArchDaily, RIBA, designboom and uni.xyz give **no** parking capacity, ramp description or slot count — [ArchDaily](https://www.archdaily.com/1001655/ahmedabad-university-centre-stephane-paumier-architects); [RIBA](https://www.riba.org/awards-and-competitions-landing-page/awards/riba-international-awards/2024/ahmedabad-university-centre); [designboom](https://www.designboom.com/architecture/stacked-geometric-concrete-volumes-ahmedabad-university-india-05-31-2023/)

**University-wide parking rules**
- "Only limited two wheeler parking is available on campus. You may secure a campus parking permit and will need to wear a helmet to be admitted into the campus parking area on a vehicle." "No car parking is available to students on the campus." AMC runs multi-level parking nearby, the nearest next to the Navrangpura bus station — [AU Getting Around](https://ahduni.edu.in/academics/schools-centres/office-of-the-dean-of-students/getting-around/) (search extract; page date unknown)
- Alternatives to driving: a free campus shuttle (schedule on AURIS), a paid university bus service on city routes, two metro stations nearby, and "Smart Bike" bicycle sharing on campus with MYBYK — [AU Getting Around](https://ahduni.edu.in/academics/schools-centres/office-of-the-dean-of-students/getting-around/); [AU news: smart bike](https://ahduni.edu.in/news/smart-bike-launched-at-ahmedabad-university/) (search extracts)

**OSM mapping and imagery**
- OSM has **no** amenity=parking features inside the AU polygon. The only mapped parking nearby belongs to CEPT University, next door to the west: a private, supervised, free, paved surface lot ("CEPT University Parking Space", Mo–Fr 08:30–20:00) and parking aisles at ≈72.5505 E — [OSM node 3239343341](https://www.openstreetmap.org/node/3239343341); [OSM way 374922964](https://www.openstreetmap.org/way/374922964)
- OSM gate nodes (barrier=gate, access=private) around the AU and HL compounds:

| Location | Coordinates |
|---|---|
| University Road (near UC) | 23.03870, 72.55296 |
| Either side of the N–S road | 23.03648, 72.55466 and 23.03679, 72.55487 |
| South edge | 23.03620, 72.55386 and 23.03631, 72.55430 |
| H.L. campus | 23.03661, 72.55557 |
| H.L. east side | 23.03857, 72.55625 and 23.03854, 72.55642 |

  Source: [OSM API map extract](https://api.openstreetmap.org/api/0.6/map?bbox=72.5500,23.0355,72.5570,23.0405)
- Imagery source and date: Esri World Imagery for this location is "Vivid Mosaic Metro", Vantor WorldView-3, 0.31 m resolution, captured 2025-12-17, stated positional accuracy 8.47 m — [Esri World Imagery identify](https://services.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer/identify?geometry=72.5521,23.0375&geometryType=esriGeometryPoint&sr=4326&layers=all&tolerance=1&mapExtent=72.55,23.03,72.56,23.04&imageDisplay=400,400,96&returnGeometry=false&f=json)

### Inferences
These come from my own visual reading of the 17 Dec 2025 imagery at about 0.275 m/px, so they are not published facts.
- **UC:** A light-grey paved apron, ≈8–10 m wide, runs from University Road down the west side of UC and around its south side. This is likely the vehicle route to the basement ramp(s). The ramp mouths themselves are not visible from above.
- **GICT, area A (west):** A large unpaved, bare-earth open ground (≈90 m × 200 m) lies west of UC and GICT (centre ≈23.0373–23.0383 N, 72.5511–72.5514 E), crossed by dirt tracks. No orderly parking rows are visible in this image.
  - At its south-west edge, near 23.0373 N, 72.5509 E, are two long red- or brown-roofed sheds (roughly 15–20 m × 40–55 m), white canopy tents and several vehicles under trees. These could be covered two-wheeler sheds, but they are at the AU/CEPT boundary, so ownership is uncertain.
  - Further west, a paved lot with about 10–15 cars matches CEPT's mapped parking.
- **GICT, area B (south):** An unpaved bare-earth patch (≈23.0362–23.0367 N, 72.5525–72.5534 E) lies south of GICT and the fabrication shop. About 8–10 cars are parked in a line along its northern tree line (≈23.0366 N, 72.5527–72.5530 E), and a few more vehicles sit on the paved road just south of GICT.
  - This fits the project lead's description of "open ground, scattered, staff 4W spread out".
  - There are no painted bays, so slot-level detection here would need virtual (software-defined) bays or zone counting.
- **SAS:** A gridded, paved surface lot of roughly 37 m × 23 m (≈850 m², very roughly 30–35 car spaces at ~25 m² gross per car) sits south of SAS and next to the Centre for Heritage Management (≈23.0367–23.0369 N, 72.5542–72.5546 E). There is also a paved apron north of SAS (≈23.0380 N, 72.5541 E). Either could be the "SAS" parking that is closed to students. Neither public source mentions a SAS basement.
- **H.L. campus:** It is dominated by an oval cricket ground with a pavilion (≈23.0375–23.0388 N, 72.5550–72.5560 E). The HL College and HLIBA buildings sit along its south side, and much of the ground between them is under tree canopy. Any parking at "BK" is likely to be open-ground or under trees. Again, two-wheelers under canopy cannot be seen from the air.
- **Tree canopy:** Canopy is dense across all sites. Overhead or pole-top camera views of the open-ground lots will be partly blocked by foliage, which favours entry/exit ANPR plus zone counting over per-bay vision there.
- **Rough UC capacity:** If each basement level roughly matches the 96 × 36 m footprint (≈3,450 m²), about 70% of it is usable for parking, and a two-wheeler needs about 2.5–3.5 m² gross, then one all-2W level holds roughly 700–950 bikes. Car zones (C0–C3), ramps and the B-2 STP reduce this. A plausible UC total is high hundreds to about 1,500 two-wheelers plus a few dozen cars. **This is unverified; replace it with architect plan counts.** Basements also often extend beyond the footprint.

### Gaps
- No published bay counts, ramp positions or gate list exist for any site. I found no Google Maps review text or Reddit/Quora threads about AU parking.
- There is no public description of GICT's two parking areas, the BK/HL parking, or SAS parking. The imagery interpretation above should be ground-truthed with the photos the project lead plans to supply.
- The imagery is from a single date (17 Dec 2025), probably a mid-morning pass during exam or winter-break season, so vehicle counts in it say nothing about peak demand.

---

## Q3. How many students, faculty and staff are there, and how many might drive 2W vs 4W?

### Takeaway
AU has about 3,800–3,950 students, per its NIRF 2026 submission (2024-25 data) and AU quick facts. That is about 49% female and about 82% from Gujarat. It has about 175–185 regular full-time faculty plus about 80 visiting faculty. The non-teaching staff count is not published. A clearly labelled proxy estimate puts peak-day demand at roughly 800–1,800 student two-wheelers and about 150–300 staff/faculty cars across all sites. It should be replaced with a one-day gate count.

### Cited Findings
**NIRF 2026 (data to 2024-25) — [NIRF 2026 Overall, AU](https://ahduni.edu.in/site/assets/files/7300/nirf_2026_overall_report-ahmedabad_university_1.pdf)**

| Programme | Male | Female | Total | Within Gujarat | Outside Gujarat | Outside India |
|---|---|---|---|---|---|---|
| UG (4-year) | 1,577 | 1,481 | 3,058 | 2,514 | 537 | 7 |
| PG (2-year) | 172 | 157 | 329 | 263 | 65 | 1 |
| PG-Integrated | 182 | 236 | 418 | 331 | 86 | 1 |

- PhD (to 2024-25): 95 full-time and 24 part-time.
- Sanctioned intake 2024-25: UG 675, PG 225, PG-Integrated 85. UG sanctioned intake has fallen from 785 (2022-23) to 730 (2023-24) to 675 (2024-25), while PG has risen from 140 to 225.
- Faculty table: 289 rows in total, 204 tagged "Regular" and 85 "Visiting". About 24 rows are marked as no longer working there (21 Regular, 3 Visiting), leaving about 183 regular and about 82 visiting current faculty. The gender split of all rows is about 181 male to 104 female. These counts come from my parse of the PDF table, so treat them as ±a few.
- Teaching plus non-teaching salaries were ₹79.28 crore in 2024-25.

**Other headcount figures**
- AU quick facts: 3,785 students, 175 full-time faculty, 29 programmes, 25 majors — [AU media page](https://ahduni.edu.in/media/) (search extract; date unstated)
- Wikipedia: about 4,000 students, more than 100 PhD students, about 200 academics (citation needed) — [Wikipedia](https://en.wikipedia.org/wiki/Ahmedabad_University)
- Careers360: about 3,500 students and 175 faculty (page updated May 2025) — [Careers360](https://www.careers360.com/university/ahmedabad-university-ahmedabad)

**City-level proxies for vehicle use**
- In 2021-22, Ahmedabad's registered vehicles were 75% two-wheelers, 18% four-wheelers and 4% three-wheelers. More than 4.39 million vehicles are registered across three RTOs against about 7.4 million people. A 2024 Centre for Development survey found 35% of men and 11% of women use two-wheelers, and education accounts for 18% (men) and 22% (women) of daily commutes — [Down To Earth, 4 Jun 2025](https://www.downtoearth.org.in/air/how-india-moves-in-ahmedabad-every-second-person-owns-a-vehicle)
- Ahmedabad trip modal split (Metro DPR, via MobiliseYourCity 2026): private two-wheeler 25.9%, car 3.9%, walk 37.2%, formal public transport 11.4%, cycle 9.1%, informal public transport 6.1% — [MobiliseYourCity factsheet 2026](https://www.mobiliseyourcity.net/sites/default/files/2026-05/MobiliseYourCity_Factsheet%202026_AHMEDABAD%20%28INDIA%29_1.pdf) (search extract)
- An AU urban-transport report says two-wheelers dominate work and education trips in Ahmedabad — [AU transport report](https://ahduni.edu.in/site/assets/files/15436/report4-surat-urbantransportreport-ahmedabaduniversity_lr.pdf) (search extract)

### Inferences
**These are estimates, not data.**
- **Population base:** about 3,924 enrolled (NIRF snapshot). Assume 75–90% are present on a peak day, giving roughly 2,950–3,500 students. Out-of-state students (≈18%) mostly live in Student Village with a shuttle, so they are less likely to own a 2W in Ahmedabad.
- **Student 2W arrivals on a peak day:**

| Scenario | Share of enrolled arriving by 2W | Peak-day student 2W, all sites |
|---|---|---|
| Low | 20% (close to the city's gender-weighted 2W usage of ~23%) | ≈800 |
| Mid | 30% | ≈1,200 |
| High | 45% (affluent, in-state private-university cohort; Gujarat's scooter culture) | ≈1,800 |

  Peak concurrent occupancy is typically 60–80% of daily arrivals, giving roughly 500–1,400 student 2W parked at once.
- **Faculty and staff:** about 183 regular plus some of the ~82 visiting faculty. Non-teaching staff are unknown; a placeholder of 250–450 is a pure assumption. With about 50–70% of regular faculty arriving by car and staff split between 2W and 4W, design for roughly 150–300 cars and 150–350 staff two-wheelers across all sites.
- **Design implication for the web app:** the theoretical user ceiling is about 4,500–5,000 accounts (students plus faculty plus staff). Peak concurrent web sessions will be a small fraction of that, likely a few hundred around 08:30–10:00 arrivals, so even a modest backend is ample.
- **Growth:** UG intake is shrinking while PG grows, so headcount is roughly flat (±10%) over the next 2–3 years. New schools could change this.
- **Validation:** a single day of manual counts at the UC ramp and GICT lots (08:00–18:00, 15-minute bins) would replace these proxies with real numbers.

### Gaps
- There is no published non-teaching staff headcount. I could not open the AU Annual Report 2024-25, the Dec 2025 factsheet or the NAAC SSR (HTTP 403).
- No AISHE or survey data exists on AU or Ahmedabad student vehicle ownership specifically.
- No public figure exists for the number of parking permits AU issues.

---

## Q4. Does AU already use stickers, RFID, gate passes, ANPR, boom barriers or a parking app? What security and CCTV setup is known?

### Takeaway
AU publicly requires a **campus parking permit** and a **helmet** to enter its parking area, and it enforces the helmet rule strictly ("no helmet, no entry"). Security is staffed by a Campus Security / Campus Operations team. Nothing public mentions RFID, ANPR, boom barriers, a parking app on campus, the name of the security agency, or camera counts. The only parking-app link is an AU faculty/staff startup (Parkin, 2021) aimed at city parking.

### Cited Findings
- Students need a campus parking permit and a helmet to be admitted into the parking area. There is no student car parking. A Campus Security and Campus Operations team is "within a phone call away", and campus and residences are "guarded by security staff and technology" — [AU Getting Around](https://ahduni.edu.in/academics/schools-centres/office-of-the-dean-of-students/getting-around/) (search extract)
- Ahmedabad Mirror (Oct 2024): of 11 institutes it checked, only AU strictly implements the helmet rule, described as "no helmet, no entry". At CEPT, guards check entrants but not helmets — [Ahmedabad Mirror via Magzter](https://magzter.com/stories/newspaper/Ahmedabad-Mirror/HELMET-RULE-IMPLEMENTATION-INSTITUTIONAL-FAILURE) (search extract; full article paywalled/403)
- In Nov 2024, Gujarat Police wrote to universities asking them to enforce the helmet rule strictly — [Ahmedabad Mirror via Magzter](https://magzter.com/nb/stories/newspaper/Ahmedabad-Mirror/GUJ-POLICE-WRITES-TO-VARSITIES-TO-ENFORCE-HELMET-RULE-STRICTLY) (search extract)
- Parkin is a city parking-discovery app (Android/iOS) with a database of "Park-Pins" covering AMC-owned and private spots, built by AU faculty/staff. GUSEC selected it for funding (AU news, 31 Jul 2021) — [AU news](https://ahduni.edu.in/news/professor-jaina-mehta-and-vidit-ghelanis-startup-parkin-is-selected-by-gusec-for-funding/) (search extract)
- The UC basement has existing CCTV recording to a DVR, according to the project lead (internal; see CONTEXT.md). No public source corroborates it.

### Inferences
- The permit already implies a registry of student vehicles (plate, owner) somewhere in Campus Operations, possibly on paper or a spreadsheet. If it exists, it is the natural seed for a plate whitelist used for ANPR matching and for helmet or plate-to-ID lookups.
- Gate guards already stop or inspect riders for helmets. This creates a natural point where a vehicle slows down, which is good for ANPR read rates, especially for two-wheelers with rear-only plates.

### Gaps
- No public information on the security agency's name, guard headcount, CCTV vendor, camera count or NVR/DVR models, sticker design, permit fee or permit numbers. All of this must come from AU Campus Operations / IT.
- No reviews or social posts describe congestion at UC ramps or gates.

---

## Q5. What does AU use for email and identity, and what does that mean for SSO?

### Takeaway
ahduni.edu.in mail is hosted on **Google Workspace** (MX records point to Google). The domain is **also** verified in a managed **Microsoft Entra ID** tenant branded "Ahmedabad University". "Sign in with Google" restricted to the domain is the most likely SSO path. IT must confirm which identity provider (IdP) holds the authoritative accounts for students, faculty and staff.

### Cited Findings
- MX records for ahduni.edu.in: aspmx.l.google.com (10), alt1.aspmx.l.google.com (20), alt2.aspmx.l.google.com (30), aspmx2.googlemail.com (40), aspmx3.googlemail.com (50). This is a Google Workspace mail setup (queried 2026-11-27) — [Google Public DNS MX query](https://dns.google/query?name=ahduni.edu.in&type=MX)
- TXT records include several google-site-verification entries, two Microsoft "MS=" domain-verification entries, a zoho-verification entry, and SPF `v=spf1 include:spf.mailjet.com include:_spf.google.com include:mail.zohopayroll.in ~all` — [Google Public DNS TXT query](https://dns.google/query?name=ahduni.edu.in&type=TXT)
- Microsoft's realm discovery returns NameSpaceType "Managed", FederationBrandName "Ahmedabad University", cloud microsoftonline.com. OpenID discovery for the domain resolves to tenant d95bf95d-585e-4859-8c18-bb8e7597f5f2 — [getuserrealm](https://login.microsoftonline.com/getuserrealm.srf?login=test@ahduni.edu.in&json=1); [OpenID config](https://login.microsoftonline.com/ahduni.edu.in/.well-known/openid-configuration)
- AU uses an internal portal called AURIS, for example to publish shuttle schedules — [AU Getting Around](https://ahduni.edu.in/academics/schools-centres/office-of-the-dean-of-students/getting-around/) (search extract)

### Inferences
- **Google** is the safest default for web-app login: OIDC with the `hd=ahduni.edu.in` hint plus a server-side check of the `hd` claim. Every student and staff member with university email can sign in without a new password store.
- The managed Entra tenant probably exists for Microsoft 365 Education licences (Office/Teams). Entra SSO would work only if all users are provisioned there, which is unknown.
- Neither IdP will tell the app who is a guard or an admin. Those roles need an app-side allow-list or Google Groups.
- Zoho (payroll) and Mailjet are visible but irrelevant to SSO.
- Separating students from faculty from staff (for example, to show 4W availability only to faculty) may need a directory attribute or email-pattern rule. AU email formats were not checked, by design.

### Gaps
- Whether AU IT permits third-party OAuth apps on Workspace (admin app-access controls), and whether Entra accounts exist for all students.

---

## Q6. What local conditions affect the hardware (heat, monsoon flooding, dust)?

### Takeaway
Outdoor hardware must survive air temperatures up to about 45–48 °C, a hot-dry season from March to June, intense monsoon cloudbursts (24-hour totals above 250–400 mm historically, and over 11 inches in 12 hours in July 2026), afternoon and evening monsoon thunderstorms, and PM10 dust at about 100 µg/m³ annual average, which is 1.6× the national standard. No public report of UC or Navrangpura basement flooding was found, but the city floods widely in heavy spells.

### Cited Findings
**Heat**
- IMD Ahmedabad climatology (2010–2019): hot semi-arid climate, normal annual rainfall 824 mm, average summer maximum 39 °C. The average of the highest maximum is 40/43/45 °C for March/April/May. The highest maximum in 2010–19 was 48 °C on 20 May 2016 — [IMD Ahmedabad climate PDF](https://mausam.imd.gov.in/ahmedabad/mcdata/climate.pdf)
- News reports date the 48 °C record to 19 May 2016, the first time in 100 years (the earlier record was 47.8 °C on 27 May 1916) — [DeshGujarat](https://deshgujarat.com/2016/05/19/heat-breaks-100-year-record-for-ahmedabad-touches-48-degree-c/). IMD gives 20 May 2016, so the date conflicts by one day.
- Ahmedabad reached 46.7 °C in May 2024, the hottest day since May 2016 — [Gujarat Samachar](https://english.gujaratsamachar.com/news/gujarat/hottest-day-in-eight-years-ahmedabad-records-46-7-degrees)
- 2026 season: 44.8 °C in late April, 44.4 °C on 28 May, and still 42–43 °C in mid-June — [DeshGujarat 27 Apr 2026](https://deshgujarat.com/2026/04/27/ahmedabad-records-seasons-high-at-44-8c-as-intense-heat-grips-gujarat/); [DeshGujarat 29 May 2026](https://deshgujarat.com/2026/05/29/gujarat-reels-under-intense-heat-mercury-touches-44-4c-in-ahmedabad/); [DeshGujarat 11 Jun 2026](https://deshgujarat.com/2026/06/11/ahmedabad-hottest-at-42-8c-as-temperatures-stay-above-normal-across-gujarat/)
- An analysis reports 53 of 56 summer days above 40 °C — [The Wire](https://thewire.in/environment/ahmedabad-bakes-53-of-56-summer-days-cross-40-degrees-celsius)

**Monsoon rain and thunderstorms**
- IMD, highest 24-hour monsoon rainfall: 288.1 mm on 30 Jul 2014 (2010–19). Historic extremes include 414.8 mm on 27 Jul 1927 and 249.3 mm on 27 Jun 1997.
- IMD, monsoon thunderstorms: on average 4.8 thunderstorm days in June and 7.1 in July, mostly between 15:00 and 21:00 IST.
- Source for both bullets: [IMD Ahmedabad climate PDF](https://mausam.imd.gov.in/ahmedabad/mcdata/climate.pdf)
- 23 Jul 2026: Ahmedabad recorded over 11 inches of rain in 12 hours. AMC logged widespread waterlogging (15 BRTS stations and corridors; 43 housing societies and 66 areas). Search extracts report about 6.2 inches in Navrangpura — [DeshGujarat (11 inches)](https://deshgujarat.com/2026/07/23/ahmedabad-city-records-over-11-inches-of-rain-in-12-hours-area-wise-rainfall-data-here/); [DeshGujarat (15 locations)](https://deshgujarat.com/2026/07/23/waterlogging-reported-at-these-15-locations-across-ahmedabad/); [DeshGujarat (66 areas)](https://deshgujarat.com/2026/07/23/43-housing-societies-66-areas-are-waterlogged-in-ahmedabad-due-to-heavy-rain/)
- 14 Sep 2026: up to 5.63 inches of rain in 12 hours, with fallen trees in Navrangpura. 18 Sep 2026: Navrangpura was among the top-rainfall areas at 4.29 inches — [DeshGujarat 14 Sep 2026](https://deshgujarat.com/2026/09/14/up-to-5-63-inches-of-rain-in-ahmedabad-city-in-12-hours-area-wise-details-here/); [DeshGujarat 18 Sep 2026](https://deshgujarat.com/2026/09/18/heavy-rain-lashes-ahmedabad-amid-imd-yellow-alert-area-wise-details-here/)
- July 2026: basement shops at Mangaltirth Towers in Paldi, a neighbouring area, were submerged — search extract, [newkerala](https://www.newkerala.com/news/a/ahmedabad-returns-normal-after-torrential-rain-admin-246.htm)

**Dust and air quality**
- NCAP: Ahmedabad's PM10 was 164 µg/m³ in the 2017-18 base year and 98 µg/m³ in FY 2023-24. The national annual standard is 60 µg/m³ — [PIB NCAP document](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2024/aug/doc202488370301.pdf) (search extract)
- FY 2025-26 PM10 was about 100 µg/m³ per PRANA data — [Down To Earth](https://www.downtoearth.org.in/air/india-on-e-wheels-how-serious-is-gujarat-about-tackling-vehicle-pollution) (search extract)

### Inferences
- **Outdoor gate boards and cameras (GICT open grounds, gates):** use at least IP65/IP66 enclosures with sun hoods, a high-brightness (≥5,000 nit-class) outdoor LED or HUB75 panel, and components rated to at least 60–70 °C. A sealed box in direct May sun runs well above ambient. Prefer shaded mounting under the plentiful tree canopy or building overhangs.
- **Edge PCs:** put them in air-conditioned server or electrical rooms, not in basements or outdoor boxes.
- **Lightning:** outdoor poles need surge and lightning protection on PoE and power lines, because storms cluster in the evening hours of peak exit traffic.
- **UC basement:** design for the risk of water ingress during cloudbursts. Mount equipment high, avoid floor-level sensors in B-2 (which also holds the STP), and choose a fail-safe UI state (the "not monitored" grey state from the proposal) when B-2 is closed or flooded.
- **Dust:** camera domes and LED faces need a cleaning schedule. Dust also degrades ANPR at night through IR backscatter. Monsoon trees and leaf fall add occlusion and alter camera views seasonally at the open-ground sites.

### Gaps
- No public record of UC basement or AU campus flooding specifically. AU Campus Operations should be asked whether B-2 has ever taken water.
- No AMC list naming Navrangpura or Commerce Six Roads as a chronic waterlogging hotspot was found.

---

## Q7. What AMC parking policy matters, and which Indian campuses offer precedents?

### Takeaway
AMC is shifting the city from free to paid parking (Revised Parking Policy 2023; new pay-and-park rates approved in Nov 2026). The city also runs a large camera-based ANPR and e-challan network under Safe and Secure Ahmedabad (SASA). Nearby campuses show the low-tech norm and its failure mode:
- DA-IICT and IIT Kanpur use registration stickers; IIT Kanpur adds RFID tags with owner-card dual authentication at barriers.
- Gujarat University announced sticker-only entry and gates but never implemented them.

I found **no** public, outcome-reported smart-parking or ANPR deployment at an IIT, IIM Ahmedabad, CEPT, Nirma or Ashoka. FASTag-based parking at airports, malls and metro stations is the most mature Indian precedent for automatic **4W** identification.

### Cited Findings
**AMC and city**
- AMC's "Revised Parking Policy 2023" says on- and off-street public parking is inadequate and proposes moving from free to paid parking. Draft General Parking Control (Management) By-laws 2023 define parking permits, charges and impound lots — [AMC Revised Parking Policy 2023](https://ahmedabadcity.gov.in/Images/Revised%20Ahmedabad%20Parking%20Policy%202023.pdf); [Draft AMC Bye-laws 2023](https://ahmedabadcity.gov.in/Images/Draft%20Ahmedabad%20Municipal%20Corporation%20Bye_Laws%202023.pdf) (search extracts)
- 14 Nov 2026: the AMC standing committee approved higher pay-and-park rates for multilevel, plot, on-street and under-bridge parking. Current rates are ₹5/hour for 2W and ₹15/hour for 4W, and no rollout date has been set — [DeshGujarat](https://deshgujarat.com/2026/11/14/amc-approves-new-pay-and-park-rates-rollout-awaited/)
- In 2024, AMC opened about 1,500 plots for parking via an amended leasing policy — [DeshGujarat](https://deshgujarat.com/2024/06/30/amc-adjusts-leasing-policy-opens-1500-plots-for-parking/)
- Safe and Secure Ahmedabad (SASA, Smart City Ahmedabad Development Ltd) runs ANPR plus red-light violation detection at junctions with automatic e-challans. Camera counts are reported inconsistently: 5,629 CCTV with 1,695 at 130 junctions; RLVD/ANPR at 92 junctions per NITI; "over 6,500" per data.gov.in — [NITI Frontier Tech](https://frontiertech.niti.gov.in/story/ai-for-urban-vigilance-enforcement-and-safety-in-the-age-of-smart-governance); [SASA blog (NIUA)](https://smartnet.niua.org/sites/default/files/resources/sasa_project_blog_.pdf) (search extracts)
- Gujarat University declared every Monday a "No Vehicle Day" (May 2026) — [Gujarat Samachar](https://english.gujaratsamachar.com/news/gujarat/gujarat-university-declares-every-monday-as-no-vehicle-day-to-cut-fuel-use-pollution-85688516655.html) (search extract)
- In Nov 2024, Gujarat Vidyapith planned to become a vehicle-restricted zone with designated lots, opening gates near the metro — [DeshGujarat](https://deshgujarat.com/2024/11/12/gujarat-vidyapith-campus-likely-to-become-vehicle-restricted-zone)

**Campus precedents**
- **DA-IICT (Gandhinagar), rules dated Oct 2024:**
  - Students may bring two-wheelers only, one per student.
  - The vehicle must be registered with the Hostel Supervisor, who issues an Institute sticker. "Without this sticker, security staff will not permit entry."
  - Parking is only in designated areas, near Halls of Residence and the lecture-theatre sheds.
  - Fines run from ₹500 to ₹3,000, escalating to permanent suspension of vehicle entry. Helmets are mandatory.
  - Source: [DA-IICT Vehicle Rules for Students](https://www.daiict.ac.in/sites/default/files/other-files/DA-IICT_Vehicle_Rules_for_Students.pdf)
- **IIT Kanpur:**
  - Permanent employees get a photo pass plus a vehicle sticker/RFID tag per registered vehicle.
  - Contractors, vendors and Nankari residents get passes or tokens without RFID.
  - PhD students and some others get permanent passes; hall residents get time-bound stickers on DOSA's recommendation.
  - RFID-enabled passes have dual authentication: the barrier opens only when the vehicle tag matches the owner's RFID card.
  - Sources: [IITK vehicle pass guidelines](https://iitk.ac.in/security/guidelines-for-issuing-vehicle-pass); [IITK RFID pass guideline PDF](https://www.iitk.ac.in/new/hindi/data/IIT-Kanpur-Security/RFID_enabled_pass-distribution-guideline.pdf) (search extract)
- **Gujarat University (Feb 2024):** the announced "closed campus" plan (sticker-only entry, iron gates) stalled. Tenders produced no result, and unauthorised vehicles still enter without ID checks — [Gujarat Samachar](https://english.gujaratsamachar.com/news/gujarat/gujarat-universitys-ambition-of-campus-fortress-torn-apart-by-prolonged-inaction) (search extract; article now 404)
- **Panjab University (Chandigarh):** made entry stickers mandatory, with repeatedly extended deadlines, and considered two automated gates — [Tribune](https://www.tribuneindia.com/news/chandigarh/october-14-new-deadline-for-ban-on-entry-of-vehicles-without-stickers-in-pu); [Tribune](https://www.tribuneindia.com/news/chandigarh/pu-may-get-2-automated-gates-36164) (search extracts)
- **CEPT University (immediate neighbour):** its parking is mapped as private, supervised, free surface parking — [OSM node 3239343341](https://www.openstreetmap.org/node/3239343341)

**FASTag (4W)**
- FASTag is an RFID windscreen tag, mandatory nationally since 15 Dec 2019, and about 97% of vehicles on national toll highways carry a FASTag UHF tag — [Wikipedia: FASTag](https://en.wikipedia.com/wiki/FASTag); [RFID Journal](https://www.rfidjournal.com/?p=199622) (search extracts)
- FASTag parking is live at GMR Hyderabad Airport (first), Brookfield Mall Bengaluru (2021), DMRC Kashmere Gate metro parking (Jul 2021) and Phoenix Marketcity Chennai (2023). NPCI claims 50+ parking locations — [NPCI NETC FASTag Parking](https://www.npci.org.in/PDF/netc/NETC_FASTag_Parking.pdf); [NPCI/DMRC release](https://www.npci.org.in/PDF/npci/press-releases/2021/NPCI-Press-Release-DMRC-Inaugurate-India's-First-Cashless-Metro-Parking-with-NETC-FASTag-at-Kashmere-Gate.pdf); [Paytm blog](https://paytm.com/blog/payments/paytm-enables-fastag-based-parking-at-chennai-mall-phoenix-marketcity) (search extracts)

**Academic ANPR evidence**
- Campus ANPR gate systems appear in academic literature: one Malaysian campus auto-gate study reported 91.58% plate-detection accuracy. No Indian campus deployment with published results was found — [Slideshare/paper](https://www.slideshare.net/nooriasukmaningtyas/license-plate-recognition-for-campus-autogate-system) (search extract)

### Inferences
- **AU's model today** (permit plus helmet check at the gate) is the DA-IICT model. The cheapest upgrade path is to digitise the permit into a plate whitelist and add ANPR at the gates or ramps. RFID or FASTag can then serve as a secondary 4W identity, since most faculty cars already carry FASTag UHF tags. Two-wheelers have no FASTag, so 2W identity must come from ANPR, a campus-issued UHF sticker, or both.
- **Gujarat University's failure** shows that physical-gate and tender projects stall without administrative ownership. The project should secure a named owner in Campus Operations early.
- **Public perception of plate reading:** SASA has made ANPR familiar to Ahmedabad residents, which may ease acceptance. Campus plate reading still needs its own DPDP-compliant notice and retention policy.
- **Rising city parking charges** (AMC 2026) raise the value of on-campus slots and may increase demand pressure and permit misuse. That strengthens the case for plate-level tracking.

### Gaps
- No public source documents smart parking, RFID or ANPR at IIM Ahmedabad, CEPT, Nirma, Ashoka, BITS or any IIT with outcome metrics such as accuracy, cost or queue times.
- No AMC "smart parking app" was confirmed.
- The SASA camera counts conflict across sources.
