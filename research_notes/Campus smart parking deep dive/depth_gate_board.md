# Gate availability board and in-basement signage: readability, hardware, controller, power, weatherproofing, content, offline/stale behaviour, DIY vs commercial (depth locus L6, board + signage half)

Research date 2026-11-28. Scope: the outdoor "live parking available" board at the UC gate (the lead's ask) and the board "at the ramp" (the colleague's PDF), optional in-basement directional signage, and a design reusable at GICT. Web-app UX is out of scope (other half of L6).

**Provenance tags used on every finding:** [official] = standard/regulator/vendor technical documentation; [datasheet] = manufacturer spec sheet read directly; [vendor] = vendor product page; [listing] = marketplace/retailer listing; [repo] = GitHub README/source; [forum] = community thread; [patent]; [search-snippet] = seen only in a search-engine summary, page not fetched; [prior-note] = first-round note in `UC basement smart parking plan/` (its sources are linked); [estimate] = my arithmetic or assumption, working shown. Quotes in "…" are verbatim and under 15 words.

**Method notes / limits (read first):**
- The Indian VMS guideline IRC:SP:85-2010 was read directly from the scanned official PDF (pages 8–23), so its clause numbers and quotes are primary.
- Reddit could not be reached: `old.reddit.com` and `www.reddit.com/...search.json` were both refused to the fetcher, and the search tool rejects the reddit.com domain ("not accessible to our user agent"). No Reddit evidence is in these notes.
- The shared web-search budget for this turn (200 searches across all agents) ran out part-way through. Later items were filled by fetching known URLs directly. Several Indian prices (ESP32-S3/Ethernet boards, rainproof PSUs, IP65 cabinets, Ethernet surge protectors, Huidu HD-WF2, 2,500-nit LCDs, per-sq-ft outdoor RGB P10 cabinets) therefore remain **estimates** and are marked as such. A follow-up search pass could close them.
- Two adversarial angles were searched: heat failure of outdoor LED displays, and 1/4-scan P10 driver failures. A third came out of the evidence itself: low-brightness "parking displays" sold in India.

---

## 1. Readability from a moving car: character height vs distance and speed, digits per line, resulting board size

### Takeaway
At campus-gate speeds (≤20–25 km/h), a digit about **140 mm** tall is readable from about **29 m** (conservative: older drivers, daytime, 85th percentile) up to about **50 m** (MUTCD static-sign ratio). That is a 14-pixel glyph on 10 mm pitch (P10). A 2 × 2 table (CAR/2W × B-1/B-2) of up to 4-character cells fits a **6 × 3 P10 module board (192 × 48 px, 1.92 m × 0.48 m active)**.

Highway minimums do not transfer to a campus gate:
- IRC:SP:85 asks for 400 mm characters at 120 km/h.
- MUTCD asks for 12 in (305 mm) on CMS below 45 mph.

The right tool is the legibility ratio applied to the measured sight distance and approach speed at the UC gate. Those two numbers are a site item.

### Cited Findings
**Indian guidance (IRC:SP:85-2010, Guidelines for Variable Message Signs), [official], read directly from the scanned PDF** — [IRC:SP:85-2010 (law.resource.org)](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.085.2010.pdf)
- **Parking is in scope.** Cl. 8.1 lists what urban VMS provide, including "(g) Parking information".
- **Letter height at 120 km/h.** Cl. 6.2: "letter size should be minimum 400 mm for English Alphabet". For local scripts the minimum is 380 mm, excluding vowel marks.
- **Matrix and stroke.** Cl. 11.2.2: "Each character has a minimum height of 400 mm +/- 20 mm." The character is 7×5 (H×W). Horizontal spacing between characters is 2S, line spacing is at least 4S, and "S = 1 Stroke = 1/7(character height)".
- **Pixel pitch.** Cl. 11.2.1: highway VMS pixel pitch "should be 22 mm to 25 mm".
- **Reading time.** Cl. 6.3(a): motorists should "read the message twice while travelling at the posted speed".
- **Message load.** Cl. 6.4–6.5: a unit of information is one or two words, up to four, and a 4-unit message "is reaching the limit" for an average person at high speed. A series of messages runs 2–4 s per message (cl. 6.1).
- **Portable VMS.** Cl. 9.2: two lines of at least 10 characters, "Minimum default character height shall be 300 mm", legible from at least 200 m.
- **Placement.** Cl. 9.3 (portable VMS): turn the sign 5–10° toward the driver, and "test check the VMS after installation by driving along the road".
- **Language.** Cl. 7.3: highway VMS must display English, Hindi and the regional language.

**US guidance (MUTCD 2009 edition), [official]** — [MUTCD 2009 Ch. 2L](https://mutcd.fhwa.dot.gov/HTM/2009/part2/part2l.htm); [MUTCD 2009 Ch. 2A](https://mutcd.fhwa.dot.gov/htm/2009/part2/part2a.htm)
- **Legibility ratio.** §2A.13: "A minimum specific ratio of 1 inch of letter height per 30 feet of legibility distance should be used."
- **CMS letter height.** §2L.04 ¶06: "minimum letter height should be 12 inches" on roads below 45 mph, and 18 in at 45 mph or more.
- **CMS legibility distance.** §2L.03 ¶04: "legible from a minimum distance of 600 feet for nighttime conditions", with 800 ft in daylight.
- **Lines and characters.** §2L.04: "CMS should be limited to no more than three lines, with no more than 20 characters per line."
- **Phases and units.** §2L.05: no more than two phases per message, and no more than four units of information at operating speeds of 35 mph or more.
- **Mounting height.** §2A.18: at least 7 ft above the curb where parking or pedestrian activity is likely.

**Human-factors data (US Access Board VMS legibility review), [secondary review of peer-reviewed studies]** — [Access Board](https://www.access-board.gov/research/communication/variable-message-signing/vms-legibility/)
- **Legibility index (LI).** LI "on the order of 35 ft/in" accommodates average older and younger observers (Upchurch 1991; Garvey & Mace 1996).
- **Daytime 85th percentile.** In daytime, LIs "dropped to 22 ft/in" for 85th-percentile younger subjects and 17 ft/in for 85th-percentile older subjects (Garvey & Mace 1996).
- **Font.** 5×7 matrix fonts are recommended (Garvey & Mace; Dudek; Bentzen & Easton). A typical 5×7 stroke-to-height ratio is about 1:7.
- **Stroke.** A pseudo-double-stroke font cut legibility distance by 25% versus single stroke.
- **Contrast polarity.** Positive contrast (light characters on a dark face) gave a 29% better legibility distance at night.
- **Diminishing returns.** Garvey & Mace saw proportional gains in legibility distance up to about 8-inch letters.

**FHWA measured CMS legibility, [search-snippet]** — [FHWA 15027](https://www.fhwa.dot.gov/publications/research/safety/15027/004.cfm); [FHWA PCMS handbook](https://ops.fhwa.dot.gov/publications/fhwahop20030/fhwahop20030.pdf)
- 13-inch letters were read at about 390 ft (FHWA 15027).
- The PCMS handbook table pairs 18 in with 720 ft (about 40 ft/in).

**Commercial parking counters, for scale, [vendor]**
- Nortech VMS-RGB-08A-P: 64 × 16 px at 8 mm pitch. The spec says "10cm high characters" and viewing up to 35 m, but the same page also says 8 cm and 6–30 m, so it is inconsistent. — [Nortech](https://www.nortechcontrol.com/products/inductive-loop-detectors/full-colour-parking-guidance-sign)
- Signal-Tech 4-digit space-available sign: 4½-inch (114 mm) or 7½-inch (190 mm) characters. — [Signal-Tech spec (docx, read)](https://www.signal-tech.com/downloads/signal-tech-space-available-specs.docx); [Signal-Tech 4-digit page](https://www.signal-tech.com/space-available/4-digit-led)

**UC capacities (sets the digits needed), [prior-note]** — `CONTEXT.md` §4
- About 49 car bays on B-1 and about 47 on B-2: 2 digits.
- About 125 two-wheeler places on B-1 and about 130–150 on B-2: 3 digits.

### Inferences
- **Character height per metre of reading distance [estimate].** Height needed = D × 25.4 / (0.3048 × LI) = **D × 83.3 / LI** mm (D in m, LI in ft/in):

  | LI (ft/in), basis | mm per m | D = 17 m | D = 25 m | D = 33 m | D = 50 m |
  |---|---|---|---|---|---|
  | 30 (MUTCD §2A.13) | 2.8 | 47 | 69 | 92 | 139 |
  | 35 (Access Board, average) | 2.4 | 40 | 60 | 79 | 119 |
  | 22 (85th pct younger, day) | 3.8 | 64 | 95 | 125 | 189 |
  | 17 (85th pct older, day) | 4.9 | 83 | 123 | 162 | 245 |

- **Distance a driver needs [estimate].** Read a 4-unit message (about 4 s, with IRC's "read twice" relaxed because drivers can slow at a gate), plus about 2 s to decide and turn: 6 s in all. Then D = 6 s × speed:

  | Speed | Distance |
  |---|---|
  | 10 km/h | 17 m |
  | 15 km/h | 25 m |
  | 20 km/h | 33 m |
  | 30 km/h | 50 m |

- **What P10 buys [estimate].** A 14-px digit on P10 is 140 mm. That is readable to 140 / 4.9 ≈ **29 m** at LI 17 and 140 / 2.8 ≈ **50 m** at LI 30. It covers a gate approach at ≤20 km/h even for the conservative older-driver case.
- **Finer pitch does not add range.** On P5 the same 14-px glyph is 70 mm (14–25 m); on P4 it is 56 mm (11–20 m). Finer pitch only smooths glyphs at short range, at higher cost and power per m². For the gate, P10 wins; P4/P5 suit indoor signs read from 10–20 m.
- **Units of information [estimate].** Four numbers in a 2 × 2 table is four units, within MUTCD's ≤4 at ≥35 mph. Labels (B-1/B-2, car/scooter pictograms) are static and become familiar to daily users (faculty and students), so they cost little reading time.
- **Characters per line [estimate].** A cell must hold the widest value, so **4 characters per cell** ("FULL", "FEW", "--", "150").
  - Width of a row ≈ pictogram (16 px) + 2 cells × 4 chars × ~10 px + 2 gaps × 16 px ≈ 128 px, so 5 modules (160 px) is enough.
  - The **6th module column** (192 px) leaves room for a site label ("UC") and a liveness dot.
  - Height: three 16-px rows (header B-1/B-2, CAR row, 2W row) = 48 px = **3 modules**.
  - That is about 14 characters on the widest row, inside MUTCD's 3 lines × 20 characters.
- **Line spacing [estimate].** The 4S line spacing of IRC 11.2.2 is not met with 14-px glyphs in 16-px rows (only 2 px apart). Mitigations:
  - colour-separate the rows;
  - make the header row a smaller 10–12 px font;
  - or move to a 6 × 4 board (64 px tall; 24 modules) if a drive-test shows rows running together.
- **If drivers must decide earlier [estimate].** If they decide on University Road before the turn-in (≥30 km/h, D ≈ 50 m+), use 24–32 px digits (240–320 mm). That doubles board height to 6 × 4 to 6 × 6 modules.
- **Glyph style [estimate].** Light-on-black (positive contrast), single-stroke bold 5×7-style digits, about 2 px stroke on a 14-px glyph (≈1:7). English plus pictograms rather than IRC's three scripts: a private campus board is not bound by IRC 7.3, and Gujarati glyphs need more pixels (IRC 6.2).

### Gaps
- **UC approach speed, sight line and decision point.** The gate's approach speed and sight distance are unknown, as is where drivers actually decide (on University Road vs inside the gate). SITE: measure with a phone GPS log and a tape, then drive-test a mock-up per IRC 9.3.
- **Current MUTCD.** The 11th edition (2023) Part 2L was not checked; figures are from the 2009 edition.
- **EN 12966.** Character-height and legibility classes were not retrieved (paywalled; the UK highways PDF fetched was the superseded TD 33/90 siting standard, not EN 12966).
- **IRC:67 static-sign letter heights** were not consulted.

---

## 2. LED choice: pitch, single-colour vs RGB, brightness in Ahmedabad sun, viewing angle, IP, temperature, dimming, lifetime, Indian prices

### Takeaway
Use **outdoor RGB P10, 1/4-scan, SMD3535** modules: the datasheet gives ≥6,000 cd/m² white, 120°/120° viewing, IP65, and −20 to +60 °C. They cost **₹1,149 incl. GST** in India. Use colour only for status words, and keep numbers in the brightest colours (white/green/amber).

Two weaknesses to plan around:
- **The red channel alone is only about 1,600 cd/m² [estimate].** A red "FULL" is the hardest thing on the board to read in sun.
- **The modules' +60 °C rating is thin margin** over Ahmedabad's 45–48 °C ambient plus solar gain. Shading, orientation and ventilation are mandatory.

Single-colour red P10 (₹590) is cheaper and simpler but loses colour semantics and uses the HUB12 interface (controller issues, §3). Many Indian "parking displays" state 350–800 cd/m², which is indoor-grade and will wash out.

### Cited Findings
**Brightness requirements and benchmarks**
- **IRC:SP:85 cl. 11.2.3 [official]:** certified luminance "at least 12,000 cd/m2 under 40,000 Lux", measured with the front face, mask and polycarbonate in place.
  - Brightest-to-dimmest pixel ratio "less than 3:1".
  - Automatic brightness adjustment "based on Light dependent resistor (LDR)".
  - — [IRC:SP:85-2010](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.085.2010.pdf)
- **MUTCD §2L.04 ¶10 [official]:** CMS "shall automatically adjust their brightness under varying light conditions". Luminance contrast should be 8–12. — [MUTCD 2009 Ch. 2L](https://mutcd.fhwa.dot.gov/HTM/2009/part2/part2l.htm)
- **Access Board review [secondary]:** Garvey & Mace recommended **30 cd/m² at night and 1,000 cd/m²** for bright daytime viewing. Dudek's night range is 30–230 cd/m². — [Access Board](https://www.access-board.gov/research/communication/variable-message-signing/vms-legibility/)
- **Commercial parking signs aimed at sunlight [vendor]:**
  - Nortech full-colour parking sign: 4,000 cd/m², with automatic luminance from a built-in ambient sensor. — [Nortech](https://www.nortechcontrol.com/products/inductive-loop-detectors/full-colour-parking-guidance-sign)
  - Dahua IPMPGI-211AA outdoor parking screen: 6,000 cd/m², P10, 32 × 16 px. — [Dahua](https://www.dahuasecurity.com/nl/products/intelligent-traffic/smart-parking-products/outdoor-parking/led-screens/ipmpgi-211aa)

**Outdoor RGB P10 module datasheet: Eager LED P10-O4S-SMD3535-32x16, 1/4 scan, 320 × 160 × 25 mm [datasheet, read directly]** — [Eager LED spec PDF](https://eagerled.com/Standard%20module/320x160mm%20Module%20Specification/P10%20Outdoor%20SMD3535%204S%20320x160mm%20LED%20Module%20Specification.pdf)
- Brightness "≥6,000 cd/㎡"; viewing angle 120° horizontal and 120° vertical; best viewing distance ≥10 m.
- "Max. Power Consumption 28 W" per module.
- Working temperature "-20～+60 ℃"; humidity 10–90% RH; protection grade IP65.
- "Lifetime 100,000 hours" but **"MTBF 5000 hours"**.
- Lamp intensities at 20 mA: red 600 mcd, green 1,350 mcd, blue 280 mcd.
- Brightness adjustment: "100 grades by software or automatically by sensor"; "Pure black mask".

**Other temperature and IP ratings**
- IRC:SP:85 [official]:
  - cl. 10.3: the VMS shall operate continuously from −34 °C to +65 °C, and at +65 °C "it should be automatically switched off for safety reasons";
  - cl. 11.3: LEDs rated −40 °C to +85 °C;
  - cl. 11.4.1: controller cabinet IP55.
  - — [IRC:SP:85-2010](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.085.2010.pdf)
- Commercial signs [vendor]:
  - Nortech: IP54, −25 to +60 °C.
  - Dahua: IP54, −30 to +60 °C, 30 W.
  - Signal-Tech: IP55/NEMA 3R, −40 °F to +165 °F (+74 °C).
  - — [Nortech](https://www.nortechcontrol.com/products/inductive-loop-detectors/full-colour-parking-guidance-sign); [Dahua](https://www.dahuasecurity.com/nl/products/intelligent-traffic/smart-parking-products/outdoor-parking/led-screens/ipmpgi-211aa); [Signal-Tech spec](https://www.signal-tech.com/downloads/signal-tech-space-available-specs.docx)

**Single-colour P10 [listing/search-snippet]**
- A Made-in-China single-red P10 listing: brightness ≥3,500 cd/m², 1/4 scan, HUB12, IP65. — [Made-in-China](https://colorvision-led.en.made-in-china.com/product/RXTEmcbUuDpi/China-Wholesale-P10-Outdoor-Single-Red-Color-LED-Display-Module-320X160mm.html) [search-snippet]
- A semi-outdoor red P10 sheet: −30 to +60 °C. — [rcscomponents](https://www.rcscomponents.kiev.ua/datasheets/semi-outdoor_p10_led.pdf) [search-snippet]
- An IndiaMART red P10 at ₹200/piece with 2,000 cd/m². — [IndiaMART P10 category](https://m.indiamart.com/impcat/p10-led-module.html) [search-snippet]

**Indian prices [listing, fetched 2026-11-28; Hubtronics prices include 18% GST]**
- **RGB outdoor.** "P10 Outdoor Full Color LED Display Module - 3535 LED - 4 Scan - 32x16": **₹1,149** (₹973.73 + GST). No brightness or IC is stated on the page; a datasheet "P10-HS3535-4S.pdf" is linked. — [Hubtronics](https://hubtronics.in/1831?tag=RGB+Led)
- **Single-colour.**
  - "P10 RED High Brightness … 32x16 - 2835 SMD": **₹590** (₹500 + GST). No brightness, IP or temperature is stated. — [Hubtronics](https://hubtronics.in/P10-led-panel-india?tag=LED+panel)
  - P10 Outdoor BLUE HUB12: ₹572.30. — [Hubtronics](https://hubtronics.in/P10-blue-led-panel-india?tag=LED+panel)
- **Indoor RGB.**
  - P6 indoor RGB 32 × 32 HUB75: ₹1,768.82 (same page).
  - P4 indoor 64 × 32 HUB75: ≈ ₹1,635. — [prior-note: Hubtronics P4](https://hubtronics.in/P4-256x128-2121?tag=LED+panel)
- **Power supplies.** 5 V 40 A 200 W slim SMPS **₹1,049**; 5 V 60 A 300 W slim SMPS **₹1,349**. — [Hubtronics](https://hubtronics.in/P10-blue-led-panel-india?tag=LED+panel)
- **Adversarial: many Indian "parking displays" are indoor-grade [listing].** Of 28 IndiaMART listings, only two state brightness, and both are low. Most state neither brightness nor pitch.
  - "IP 55 Parking Display": 350 cd/m², ₹25,000 (Hyderabad).
  - "LED Parking Space Available Board": outdoor, 800 cd/m², ₹3,000 (Mumbai).
  - — [IndiaMART parking-display](https://m.indiamart.com/impcat/parking-display.html)

**Sun and heat failure modes (adversarial search) [vendor KB / patent]**
- **Thermal dimming.** Daktronics KB: a display dims "when it is hot outside and the sun is shinning" on the face. The cause was a failed enclosure fan that let the controller exceed **70 °C** and enter thermal dimming. — [Daktronics KB DD2372255](https://www.daktronics.com/en-us/support/kb/DD2372255)
- **Sealed enclosures [patent, search-snippet].** A sealed case acts like a greenhouse under solar radiation, and a waterproof housing with no heat exit cannot be air-cooled. Filtered fans work, but "the filter needs to be periodically replaced". — [US 9338923](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9338923); [US 10321614](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10321614)

**Board credibility in India [prior-note].** Chandigarh officials said 80 of 89 paid lots have functional LED screens and 9 do not. A press headline called the screens liars. — [Tribune India](https://www.tribuneindia.com/news/chandigarh/ai-based-chandigarh-smart-parking-project-in-a-limbo); [inkl](https://www.inkl.com/news/paid-parking-across-chandigarh-fact-led-screens-lie)

### Inferences
- **Per-colour brightness on the RGB module [estimate; assumes luminance scales with lamp intensity].** The lamp intensities total 600 + 1,350 + 280 = 2,230 mcd. Scaling the ≥6,000 cd/m² white figure by each colour's share:

  | Colour | Calculation | ≈ cd/m² |
  |---|---|---|
  | Green only | 6,000 × 1,350 / 2,230 | 3,630 |
  | Red only | 6,000 × 600 / 2,230 | 1,610 |
  | Amber (R+G) | 6,000 × 1,950 / 2,230 | 5,250 |
  | White | (datasheet) | 6,000 |

  All are above Garvey & Mace's 1,000 cd/m² daytime figure. Red-only is below the 4,000–6,000 cd/m² that commercial outdoor parking signs advertise, and far below IRC's 12,000 cd/m² for highway VMS at 40,000 lux. Design rule:
  - numbers in white or green;
  - "FULL" in red **plus a sun hood**;
  - verify on site in May afternoon sun.
- **Night dimming range [estimate].** At 8-bit brightness (0–255; library default 128), one step on a 6,000 cd/m² module is about 6,000 / 255 ≈ 24 cd/m². That is close to the 30 cd/m² night target, so an LDR/lux-sensor curve from ~30 cd/m² at night to full in sun is feasible without extra hardware.
- **Single-colour vs RGB.** Single red outdoor P10 is brighter in its one colour (2,000–3,500 cd/m² listings vs about 1,600 for RGB's red channel) and half the price. But it cannot show green "available" vs red "FULL", and it uses HUB12 (see §3). If the sun test fails for RGB, the fallback is an **amber or red single-colour board** with words instead of colours ("FULL", "--").
- **Temperature margin.** The module is rated to +60 °C and Ahmedabad ambient reaches 45–48 °C. A black face in direct sun absorbs most of roughly 1 kW/m² of peak irradiance [estimate, general physics]. Across the 0.92 m² face of a 6 × 3 board that is up to ~800 W of solar heat, versus ~50–150 W of LED power during typical text display [estimate]. So **shading and orientation dominate the thermal design**, not electronics.
- **Orientation [estimate from solar geometry at 23° N].** A north-facing board gets almost no direct sun. A south-facing board takes winter sun at about 43° elevation at noon. East and west faces take low morning and evening sun straight on the face. Pick the board's facing to suit the approach direction, then add a hood.
- **MTBF contradiction.** The Eager sheet's "MTBF 5000 hours" contradicts its "Lifetime 100,000 hours". Taken literally, 18 independent modules would see a module fault about every 5,000 / 18 ≈ 280 h (≈12 days). That is implausible for a commercial product, so the datasheet MTBF looks unreliable. Plan **2 spare modules from the same batch** (colour and brightness matching) and a quarterly visual check.
- **IP65 meaning.** IP65 modules are dust-tight and water-jet resistant on the module face (IEC 60529 definitions; the IEC page returned 403 to the fetcher). Rear electronics still need the cabinet to provide protection plus condensation drains (§4).

### Gaps
- **Datasheet for the module actually sold.** The Hubtronics RGB module's own datasheet (brightness, driver IC, temperature) was not read. Ask the seller for the IC markings and the datasheet before buying (see the §3 driver risk).
- **No field data** on P10 module surface temperature in Indian summer sun.
- **No Indian price** for amber single-colour outdoor P10, or for rainproof-class PSUs (e.g., Meanwell outdoor series): search budget exhausted.
- **EN 12966** luminance classes (L1–L3) and temperature classes (T1–T3) were not retrieved.

---

## 3. Controller options: ESP32 + HUB75 DMA (MIT) vs commercial cards (Huidu, Novastar, Linsn, Onbon) vs Raspberry Pi vs sunlight-readable LCD

### Takeaway
**An ESP32-S3 running the MIT-licensed ESP32-HUB75-MatrixPanel-DMA library (or ESPHome's `hub75` component) is the best fit.** It is the only option where *our* firmware decides what is shown when data goes stale. It explicitly supports outdoor 1/4-scan panels through a virtual-panel mapping, though a 2026 forum case shows that mapping a specific P10 can fail. **Bench-test one module before buying 18.**

Commercial Indian cards are cheap (Huidu HD-W60 ₹825; HD-E62 with Ethernet ₹2,779) but are **asynchronous players**: they store programs and keep playing them. Their only documented control is vendor apps.
- Huidu has an official Apache-2.0 SDK repo and an MIT Go library for its full-colour cards (TCP port 10001, XML), tested only on HD-WF2.
- No public SDK documentation was found for Onbon, Linsn or Listen. Novastar's Taurus SDK documentation was unreachable.

A useful hybrid: **Huidu HD-WF1/HD-WF2 are ESP32-S3 boards with ESPHome presets**. Commercial hardware, open firmware.

Raspberry Pi with rpi-rgb-led-matrix (GPL-2.0) works but brings Linux timing and flicker issues. Pi 5 support is unclear.

A 2,500-nit LCD is dimmer than 6,000-nit LED, has no Indian price found, and its strength (graphics) is wasted on drivers.

### Cited Findings
**ESP32-HUB75-MatrixPanel-DMA [repo]** — [GitHub](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)
- **Licence and chips.** MIT. Supported: ESP32, ESP32-S2, ESP32-S3, ESP32-P4. Not supported: ESP32-C2/C3/C5/C6/H2.
- **Outdoor scan types.** It "Supports non-two-scan panels" via `VirtualMatrixPanel_T`, including 1/4 to 1/16 scan, i.e. "non-two-scan outdoor panels".
- **Supported shift-register ICs.** ICN2037, SM16208, DP5125D/F, TC5020AP, ICND2012, RUC7258, FM6126A, ICN2038S, FM6124, MBI5124, SM5266P, and DP3246 with SM5368/DP32020A row decoders.
- **Unsupported.** S-PWM panels (ICND1065, DP3364, MBI5051), SM1620B, RUL5358 / SHIFTREG_ABC_BIN_DE. ICN2053/FM6353 panels need a separate fork. Buying advice: "ask the seller to confirm that the panel is NOT an "S-PWM" chip".
- **Memory.** Plain ESP32 has about 200 KB free SRAM, and "Resolutions above 128x64 may cause memory errors" without an S3 with Octal PSRAM, or a P4. Quad-SPI PSRAM is "too slow".
- **Brightness.** 0–255, default 128.
- **Power.** "A stable power supply is critical." Put a 1,000–2,000 µF capacitor on each panel. Use level shifters if 3.3 V is not recognised.
- **RF.** "High-frequency DMA signals may cause Wi-Fi interference on some board designs."

**ESPHome `hub75` display component [official docs]** — [ESPHome HUB75](https://esphome.io/components/display/hub75/)
- **Board presets** include `huidu-hd-wf1`, `huidu-hd-wf2`, `adafruit-matrix-portal-s3`, `apollo-automation-m1-rev4/rev6` and `esp32-trinity`.
- **Wiring and drivers.** `scan_wiring: SCAN_1_4_16PX_HIGH` is "1/4 scan for 16px high panels". `shift_driver` options: GENERIC, FM6124, FM6126A, ICN2038S, MBI5124, DP3246. Runtime `hub75.set_brightness` 0–255.
- **Limits.** ESP32-C2/C3/C6/H2 are not supported. ESP32-S3 with PSRAM is recommended for large installs.

**Driver failure case (adversarial) [forum]** — [Arduino forum, Aug 2026](https://forum.arduino.cc/t/esp32-s3-plus-p10-rgb-hub75-32-by-16-one-quarter-scan-panel-not-working/1454590)
- **Setup.** ESP32-S3 N16R8; P10 RGB 3535 4S (1/4 scan), DP5125D driver; library v3.0.14 and a "P10 fixed" fork; 5 V 40 A PSU.
- **Symptom.** Only two lines rendered correctly.
- **Advice from posters.** 4-scan panels often use non-standard pixel mapping. The pinout depends on the row-driver type. Consider a level shifter.
- **Outcome.** Unresolved as of the visible page, even though DP5125D is on the library's supported-IC list. The difficulty is the panel's pixel-mapping pattern, not the IC.

**HUB12 single-colour P10 on ESP32 [prior-note]**
- A user could not drive a single-colour P10 from an ESP32 with DMD32, though the same library worked on an Uno. — [Arduino forum](https://forum.arduino.cc/t/how-to-interface-single-color-red-p10-led-module-with-an-esp32/1227199)
- A 32 × 16 P10 can draw up to 2 A. — [DMDESP32new](https://github.com/xdywza/DMDESP32new)

**Huidu commercial controllers**
- **Prices [listing].** — [Hubtronics W60](https://hubtronics.in/w60?tag=2016); [Hubtronics accessories](https://hubtronics.in/P10-blue-led-panel-india?tag=LED+panel)
  - HD-W60 (Wi-Fi + USB, single/dual colour, "Up to 32*512 Pixels Single Color", 2 × HUB12): **₹824.82**, programmed via the LED ART app or HD2016/HD2020 PC software. No SDK/API mentioned.
  - HD-W2: ₹236. HD-W04: ₹824. HD-E62 (4 × HUB12, **Ethernet** + USB): **₹2,779**. HD-E63: ₹3,540. W2C: ₹1,356. A2C: ₹707.
- **Official SDK [repo].** `huidutech/sdk` is Apache-2.0, contains only `fullcolor/demo/csharp`, and the README is essentially empty. — [huidutech/sdk](https://github.com/huidutech/sdk)
- **Community Go library [repo].** `alparslanahmed/huidu-led` (MIT, v0.1.0 2026-02-18) is "reverse-engineered" from the official C# SDK 2.0.10. — [huidu-led](https://github.com/alparslanahmed/huidu-led)
  - Protocol: binary TCP, default port 10001, XML commands, 30 s heartbeat.
  - "Fully tested with Huidu HD-WF2" only.
  - Offers text, brightness (manual / scheduled / sensor) and screen on/off. Real-time area updates are not claimed; `UpdateProgram` exists.
  - An open issue reports an HD-C08L returning empty responses. — [issue #1](https://github.com/alparslanahmed/huidu-led/issues/1)
- **"Asynchronous" players [search-snippet].** Huidu's own manuals title its cards "asynchronous control system". — [HD-C08L manual](https://manuals.plus/huidu/hd-c08l-led-display-asynchronous-control-system-manual)
- **IRC expects local storage [official].** IRC:SP:85 cl. 14 expects a VMS to store at least 20 frames locally.

**Huidu HD-WF4 as an ESP32-S3 board [repo]**
- A sailing head-up-display project lists "Huidu HD-WF4" among its three supported ESP32-S3 boards and drives HUB75 panels from it. — [MikeP-NZ/Head-up-display](https://github.com/MikeP-NZ/Head-up-display)

**Novastar Taurus [search-snippet; docs host unreachable (DNS failure on fetch)]** — [VNNOX Taurus SDK](https://docs.vnnox.com/display/VNNOXEN/6.4+Taurus+SDK); [TB3 spec](https://docs.vnnox.com/download/attachments/28312199/Taurus%20Series%20Multimedia%20Player%20TB3%20Specifications-V1.6.5.pdf?api=v2)
- A Taurus SDK exists: Linux builds need pthread/Qt, and device discovery uses UDP.
- The TB3 spec reportedly states third-party applications are not supported.
- Novastar/Taurus is a video-wall media-player class product.

**Onbon BX / Linsn / Listen:** searches returned no SDK documentation (gap).

**Raspberry Pi: hzeller/rpi-rgb-led-matrix [repo]** — [GitHub](https://github.com/hzeller/rpi-rgb-led-matrix)
- GPL-2.0 or later.
- Outdoor panels are "typically brighter" but use internal multiplexing: choose `--led-multiplexing=<0..17>`.
- Pi 4 is "the fastest supported chip". The Pi 5 statements contradict each other ("support has now been added" vs "not officially supported as of 2025/11").
- Must start as root.
- Flicker sources: insufficient 5 V, onboard sound, `top`, ntp, 1-Wire. The page suggests `isolcpus` to reserve a core.

**Sunlight-readable LCD [vendor/listing, search-snippet]** — [SureView 43OD](https://assured-systems.com/sureview-43od-43-outdoor-digital-signage-display-1500cdm2) (fetch 403); [IndiaMART outdoor display category](https://m.indiamart.com/impcat/outdoor-led-display.html)
- SureView 43OD: 2,500 cd/m², IP65, no price.
- Keewin 43": 2,500 nits, IP66.
- Indian listings: a "Large Format Commercial Display 43 inch" at ₹70,000 with no brightness or IP stated.
- No Indian price was found for a 43" ≥2,500-nit IP65 unit.

### Inferences
- **Why ESP32 for live counts.** The decisive criterion is not price but **who owns the stale timer**. With an ESP32 the board itself knows how old its data is and can blank cells or show "ASK GUARD" (§5). An asynchronous commercial card keeps showing the last pushed program if our server or network dies, and no documented per-program TTL was found. That violates "never a false number" unless the host can always reach it, which is exactly the failure being guarded against.
- **Library maturity.** ESP32-HUB75 is MIT, actively maintained (pushed 2026-11-27 per prior-note), and has an ESPHome wrapper. ESPHome gives OTA, Wi-Fi/Ethernet and an MQTT client with LWT as configuration [not verified in this pass for Ethernet + hub75 together; check].
- **Memory sizing.** 192 × 48 = 9,216 px is above the 128 × 64 = 8,192 px "may cause memory errors" threshold for plain ESP32. **Use ESP32-S3 with Octal PSRAM (e.g., N16R8)**, or lower colour depth (the board needs about 8 colours, not 24-bit).
- **Lowest-risk hardware path.** Buy one RGB P10 module and one ESP32-S3, ask the seller for the IC markings, and run the library's `Pixel_Mapping_Test`.
  - If mapping fails, try ESPHome `SCAN_1_4_16PX_HIGH` and the other `shift_driver` values.
  - Then buy a module batch with a known-good IC/mapping.
  - Avoid S-PWM ICs.
- **Hybrid option.** Buy a Huidu HD-WF2 (ESP32-S3 with HUB75 ports and level shifting) and flash ESPHome with the `huidu-hd-wf2` preset. Commercial PCB, open firmware.
  - The sources give no Ethernet port on WF-series boards, so it would use Wi-Fi. Set `WIFI_PS_NONE`, see §5.
- **Single-colour HUB12 boards.** Huidu cards are the practical driver, but they lack a usable real-time API and are asynchronous. A **single-colour board is therefore only recommended with an ESP32 HUB12 driver that has been bench-proven**; DMD32-on-ESP32 failures are reported.
- **Raspberry Pi [estimate].** Viable, and GPL is fine since the project is open-source. It adds an SD-card filesystem, root-level GPIO timing, flicker tuning and slower boot, against an ESP32's single firmware image. Consider it only if the board must render rich graphics (e.g., a campus overview map) indoors.
- **LCD.** The colleague's "small screen ~₹15k" will be a consumer/indoor panel. No ≥1,500-nit outdoor LCD was found at anything near that price, and 2,500-nit outdoor LCDs are quote-only. LED wins for an outdoor gate: brighter, modular, repairable per module.

### Gaps
- **Prices not found** (search budget exhausted):
  - Huidu HD-WF2;
  - ESP32-S3 N16R8 dev boards;
  - W5500/LAN8720 Ethernet modules;
  - Olimex ESP32-POE / WT32-ETH01.
- **Ethernet + hub75 combination** in ESPHome on ESP32-S3 not verified; DMA and the SPI Ethernet may conflict on pin budget.
- **Commercial SDKs.** Whether Huidu's SDK 2.0 also drives single-colour E-series cards (HD-E62) is unknown. No Onbon/Linsn/Listen SDK documentation was found. Novastar Taurus SDK content was unreachable.
- **No measured ESP32-HUB75 refresh rate** for an 18-module 1/4-scan chain at 3-bit colour.

---

## 4. Power, protection, thermal, weatherproofing, vandal resistance, mounting

### Takeaway
- **Power.** Size the PSUs from the datasheet's 28 W per module. A 6 × 3 board is 504 W at full white, so **2 × 5 V 60 A (300 W) supplies** (₹1,349 each) cover it. Typical text load is much lower (~50–150 W, estimate).
- **Protection.** Follow IRC:SP:85 where it scales down sensibly:
  - surge arresters on field cables, plus a separate earth conductor with **≤3 Ω** earth resistance;
  - sealed or gasketed front, plus "screened ventilation louvres and drains";
  - aluminium mask or hood shading the LEDs from the sun;
  - natural (unpainted) aluminium on the back, top, bottom and sides to minimise heat build-up;
  - lockable access panels;
  - a thermal cut-off.
- **Mounting.** At least 7 ft (2.1 m) to the underside where pedestrians pass (MUTCD).
- **UPS.** Optional: a dark board is honest. Put the controller and network switch on the UPS-backed circuit if one exists at the gate.

### Cited Findings
**IRC:SP:85-2010 [official]** — [IRC:SP:85-2010](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.085.2010.pdf)

| Clause | Requirement |
|---|---|
| 10.2 | Front windows and access doors sealed or gasketed; "Screened ventilation louvres and drains shall be included" against condensation |
| 10.3 | Operate continuously −34 °C to +65 °C; minimise solar heat absorption by housing and face design; controller monitors temperature and humidity sensors; switch off automatically at +65 °C |
| 10.4 | Mask face areas between pixels black; polycarbonate face against water, dust and insects; "An aluminum mask shall be utilized in front of the polycarbonate window" |
| 10.7 | "back, top, bottom and sides shall have a maintenance free natural aluminum finish" |
| 10.9 | Access panels gasketed with locks; door switch monitored by the controller |
| 11.3 | Temperature monitoring inside the board, reported to software |
| 11.3 (f) | Diagnostics "for link or power failure" |
| 11.4.1 | Controller cabinet aluminium, IP55, with "Lightning protection and terminations" for communication cables |
| 11.4.2 | Controller able to run from 12 V DC battery |
| 13 | Surge arresters on field cables and "maximum 3 Ohms earthing resistance" via a separate earth conductor |
| 17 | 230 V AC 50 Hz with surge and lightning protection; "Inverter of adequate power capacity having 6 hours back up" |
| 18 | Minimum design life 10 years |

**Module power [datasheet, repo]**
- Eager P10 RGB outdoor module: "Max. Power Consumption 28 W". — [Eager LED spec](https://eagerled.com/Standard%20module/320x160mm%20Module%20Specification/P10%20Outdoor%20SMD3535%204S%20320x160mm%20LED%20Module%20Specification.pdf)
- ESP32-HUB75 README: 1,000–2,000 µF capacitor per panel; common ground. — [repo](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA)
- P10 single-colour: up to 2 A per module. — [prior-note: DMDESP32new](https://github.com/xdywza/DMDESP32new)

**Protection prices [listing]** — [IndiaMART SPD](https://m.indiamart.com/impcat/surge-protection-device.html)
- Type 2 230 V SPDs on IndiaMART:
  - Phoenix VAL-MS-EET2-320-P, 20 kA: ₹550 (Matrix Green Enterprise, **Ahmedabad**);
  - 1P+N 40 kA: ₹400;
  - ABB OVR T2 40-275 P QS: ₹1,872;
  - DEHN 1P+N: ₹1,900;
  - Type 1+2, 50 kA: ₹1,040 (Vadodara).
- No Ethernet (RJ45) surge-protector prices were listed.

**Thermal [vendor KB, patent]**
- Daktronics: a failed controller-enclosure fan caused >70 °C and thermal dimming. Fix: replace the fan and check its direction. — [Daktronics KB](https://www.daktronics.com/en-us/support/kb/DD2372255)
- Patents: sealed cases trap solar heat; filtered fans need periodic filter replacement. — [US 9338923](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9338923) [search-snippet]

**Weather details on a commercial sign [vendor].** Signal-Tech signs are "pre-wired with drip loop construction" in an aluminium cabinet rated IP55/NEMA 3R. — [Signal-Tech spec](https://www.signal-tech.com/downloads/signal-tech-space-available-specs.docx)

**Mounting [official].** MUTCD §2A.18: at least 7 ft above the curb where parking or pedestrian activity is likely. — [MUTCD Ch. 2A](https://mutcd.fhwa.dot.gov/htm/2009/part2/part2a.htm)

**Site climate [prior-note].** May highs about 45 °C (record 48 °C); monsoon cloudbursts (over 11 in in 12 h, July 2026); PM10 about 100 µg/m³. — `CONTEXT.md` §2

### Inferences
- **PSU sizing [estimate].**
  - Gate board 6 × 3 RGB: 18 × 28 W = 504 W max at 5 V = 100.8 A. Two 5 V 60 A (300 W) supplies = 600 W, so 84% at the theoretical full-white worst case. **One supply per 9 modules**, each on its own fuse.
  - The firmware should **cap global brightness** (e.g., ≤80% in daytime) and never paint full-white backgrounds. Together these keep real draw around 10–30% of maximum.
  - Ramp board 3 × 2 = 168 W max: one 5 V 40 A (200 W) supply.
- **Energy [estimate].** About 70 W average × 8,760 h ≈ 613 kWh/yr. At an assumed ₹9/kWh (tariff not sourced) that is about ₹5,500/yr.
- **The cheap PSUs are not rainproof.** The slim SMPS priced above are open-frame or perforated units, so they must sit inside the ventilated, drained cabinet with drip loops on all cable entries.
- **Surge and earthing [estimate].** Fit a Type 2 1P+N SPD at the board's MCB/RCCB plus an RJ45 surge protector at each end of the gate Ethernet run. Earth to the campus earth pit, testing ≤3 Ω per IRC 13.
- **Thermal [estimate].**
  - Black louvred hood (IRC's "aluminum mask") projecting about 150–200 mm over the face.
  - Rear cabinet ventilated by two thermostat-switched fans through dust filters, given Ahmedabad's PM10. Budget filter cleaning every 1–3 months.
  - Natural aluminium (or white) back and sides.
  - A temperature sensor in the controller bay. Firmware derates brightness above about 55 °C and blanks the LEDs (showing nothing, not a false value) at about 65 °C, mirroring IRC 10.3.
- **Do not seal the whole board airtight.** IP65 modules on the front plus an IP54/IP55 rear with drains and louvres follows IRC 10.2 better than a sealed box, which becomes a greenhouse.
- **Vandal resistance and mounting [estimate].**
  - Lockable rear access, tamper screws, no exposed cables. An optional polycarbonate front window costs brightness and adds heat (IRC uses it together with the mask); omit it at a guarded gate.
  - Mount with the bottom edge ≥2.1 m on a pole or the gate structure. Tilt 5–10° toward the approach (IRC 9.3 practice).
- **UPS [estimate].** IRC's 6-hour inverter is a highway-VMS requirement. On campus, a dark board during a power cut tells no lie. Feed the board from the same UPS/DG-backed distribution board as the edge server and network gear if one exists. If only the controller and switch are on UPS, the panels still go dark: acceptable.
- **Network to the gate [estimate].**
  - Preferred: wired Ethernet (Cat6 outdoor in conduit, ≤100 m) from the nearest campus switch or the UC Security Centre.
  - Longer runs: fibre with media converters.
  - Avoid campus Wi-Fi with captive portals or client isolation.
  - Also note the README's warning about DMA-generated Wi-Fi interference.

### Gaps
- **Real infrastructure at the UC gate.** Distance to the nearest network switch and UPS-backed DB, earth-pit location and resistance, and mounting structure are unknown: SITE survey with IT and estates.
- **Prices still estimated.** IP65 cabinets, rainproof PSUs and RJ45 SPDs have no Indian prices yet.
- **No electricity tariff source** for the energy estimate.

---

## 5. Data path, latency and failure behaviour: local MQTT, retained state, Last Will, stale data, watchdog, OTA

### Takeaway
Drive the board from a **site-local MQTT 5 broker** (on the UC edge box) over the site LAN, so the internet is not in the path.

**What the board subscribes to:**
- one retained `state` message published by the single occupancy authority, carrying `seq`, a timestamp, per-cell values and a quality flag, with an MQTT 5 **Message Expiry Interval** so the broker discards stale retained state;
- the engine's retained **Last Will** `status` topic.

**What the board decides locally**, from its **own receive timer**:
- per stale or unknown cell: "--";
- if the engine is offline or the heartbeat has stopped for T seconds: the whole board shows "LIVE COUNT OFF – ASK GUARD";
- **never the last number**;
- "FULL" only when a fresh, exact value is 0.

**Robustness and speed:**
- Frames swap atomically (IRC: all lines change together, <100 ms).
- Task watchdog set to panic and reset; OTA with app rollback.
- The board adds well under a second of latency, provided Wi-Fi modem-sleep is off or Ethernet is used.

### Cited Findings
**MQTT 5.0 (OASIS standard) [official]** — [MQTT v5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html)
- **Retained message expiry (§3.3.1.3):** "If the current retained message for a Topic expires, it is discarded". There is then no retained message for that topic.
- **Message Expiry Interval (§3.3.2.3.3):** if the interval passes before onward delivery, the server "MUST delete the copy of the message for that subscriber".
- **Retain on subscribe (§3.8.4, §3.8.3.1):** with Retain Handling ≠ 2, "all matching retained messages are sent to the Client" on subscribe.
- **Keep Alive (§3.1.2.10):** if no packet arrives "within one and a half times the Keep Alive", the server MUST close the connection as if the network had failed.
- **Will message (§3.1.2.5, §3.1.3.2.2):** published when the client "fails to communicate within the Keep Alive time", subject to the Will Delay Interval. If the client reconnects first, the server "MUST NOT send the Will Message".
- **Will Retain (§3.1.2.7):** with Will Flag and Will Retain both set, "the Server MUST publish the Will Message as a retained message".

**Practice note [secondary].** A new publish without the retain flag does not clear an existing retained message; only an empty payload does. — [gist](https://gist.github.com/machinekoder/3ba0e8a7172c0804bc3e68e25ec49bed) [search-snippet]

**ESP-IDF Wi-Fi power save [official]** — [ESP-IDF Wi-Fi performance and power save](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/wifi-driver/wifi-performance-and-power-save.html)
- "The default Modem-sleep mode is WIFI_PS_MIN_MODEM."
- The station "wakes up every DTIM to receive beacon".
- Receive delay "may be the same as the DTIM cycle".
- Disabling modem sleep "minimizes the delay in receiving Wi-Fi data in real time".

**ESP-IDF watchdogs [official]** — [ESP-IDF watchdogs](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/wdts.html)
- By default the Task Watchdog only prints a warning and backtrace. `CONFIG_ESP_TASK_WDT_PANIC` makes a timeout trigger a panic and system reset.
- Tasks subscribe with `esp_task_wdt_add()` and feed with `esp_task_wdt_reset()`.
- The Interrupt Watchdog panics by default.

**ESP-IDF OTA rollback [official]** — [ESP-IDF OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html)
- With `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE`, a new image boots as `ESP_OTA_IMG_PENDING_VERIFY`.
- If it is not confirmed with `esp_ota_mark_app_valid_cancel_rollback()` before the next reboot, it becomes `ESP_OTA_IMG_ABORTED` and the device returns to the previous app.
- A crash or power loss during first boot also rolls back.

**IRC:SP:85-2010 [official]** — [IRC:SP:85-2010](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.085.2010.pdf)
- **Atomic change (cl. 11.2.4):** the display must change "from one page of text to another in less than 100 ms". "All lines of text shall energize and de-energize simultaneously."
- **Self-monitoring (cl. 11.4.3):** the controller must "continuously monitor the display of the sign, independent of any external commands".
- **Health reporting (cl. 16(c)):** health status includes "individual display matrix LED status, Controller status", time-stamped.
- **Message attributes (cl. 16(b)):** include "message blank".
- **Blank signs (cl. 9.3, portable VMS):** "No blank signs should be facing the drivers for extended periods."

**MUTCD 2009 §2L.01 [official]:** "Some changeable message signs have a blank mode". MUTCD sets no requirement for what to show on malfunction. — [MUTCD Ch. 2L](https://mutcd.fhwa.dot.gov/HTM/2009/part2/part2l.htm)

**Commercial counter conventions [vendor]**
- Nortech shows "FULL" when the count falls below 1, with zero and negative counts in red. — [Nortech](https://www.nortechcontrol.com/products/inductive-loop-detectors/full-colour-parking-guidance-sign)
- Signal-Tech supports OPEN, FULL and CLSd messages. — [Signal-Tech](https://www.signal-tech.com/space-available/4-digit-led)
- Neither public spec documents behaviour on communication loss.

**Earlier community practice [prior-note]**
- A retained Last Will is used for online/offline status. — [Wokwi example](https://wokwi.com/projects/453040587037896705)
- A campus car-count sign builder was told "a way to reset your counter from time to time is needed". — [Arduino forum](https://forum.arduino.cc/t/searching-for-sensors-to-count-cars-in-parking-areas/1025914)
- The audit flags that "FULL – ask guard" on outage "asserts something false". — `audit_evidence.md` §C

### Inferences
- **Topic and payload design [estimate; proposal]**
  - **State** (retained, QoS 1, MQTT 5 Message Expiry = 30 s): `au/parking/v1/site/uc/board/gate1/state`
    - Payload: `{"seq":184223,"ts":"2026-…Z","hb_s":5,"cells":{"B1.car":{"v":12,"q":"exact"},"B2.car":{"v":0,"q":"exact"},"B1.2w":{"band":"FEW","q":"count"},"B2.2w":{"v":null,"q":"down"}},"msg":null}`
    - The engine republishes every `hb_s` = 5 s even with no change (heartbeat), and immediately on any change.
  - **Engine status** (retained Last Will `"offline"`; the engine publishes `"online"` on connect): `au/parking/v1/site/uc/engine/status`
  - **Board status** (the board's own retained LWT, plus a JSON heartbeat with temperature, lux, firmware version, uptime and last seq rendered): `au/parking/v1/board/gate1/status`
  - **Guard/admin override** (retained, with expiry, e.g. "B2 CLOSED"): `au/parking/v1/site/uc/board/gate1/override`
  - **Layout and labels** (retained), so the **same firmware is reused at GICT**: `au/parking/v1/board/<id>/config`
- **Board rendering rules [proposal]**
  1. **Booting:** show "STARTING" until the first fresh state arrives.
  2. **Whole board stale:** if engine status is `offline`, or no state has been received for **T = 3 × hb_s = 15 s** (by the board's own monotonic clock, not the payload `ts`), clear every number and show "LIVE COUNT OFF / ASK GUARD" in amber. Per IRC 9.3, prefer an explicit message over a long blank.
  3. **Per cell:** `q:"down"` or missing gives "--" (amber). `q:"count"` (two-wheeler rows not slot-exact) gives a band (SPACE/FEW/FULL) or a number only if the precision contract allows it. `q:"exact"` gives the number, and "FULL" in red only if v = 0 **and** the cell is fresh and exact.
  4. **Atomic frames:** build each frame off-screen and swap in one go (double buffer), per IRC 11.2.4.
  5. **Liveness dot:** a single pixel-pair toggles on each heartbeat so the guard can see the board is alive.
  6. **Overrides:** a guard override replaces the affected cells. It expires by itself when its MQTT expiry lapses, so it cannot get stuck.
- **Why both a broker-side expiry and a board-side timer.**
  - Message Expiry cleans the retained state for late subscribers, e.g. a board rebooting after an outage, so it never receives an old snapshot.
  - The board timer catches the case where the board stays connected but the engine silently stops publishing without a TCP drop (a hung process).
  - The engine LWT catches engine crashes within about 1.5 × keep-alive. With keep-alive 10 s that is 15 s, or set the Will Delay to 0.
- **Single authority and consistency with the web app.** The occupancy engine's state machine is the only source. It publishes one snapshot with `seq` to MQTT (boards) and to the web backend (SSE to the app). Both display the same `seq`; the app can show "as of HH:MM:SS". An admin page compares the board-reported `last seq rendered` with the engine's current `seq` to detect a board lagging or frozen.
- **Latency budget for the board leg [estimate].**

  | Step | Time |
  |---|---|
  | Engine publish → local broker | ~ms |
  | Broker → ESP32 over wired Ethernet | ~ms to tens of ms |
  | Broker → ESP32 over Wi-Fi with default modem-sleep | up to one DTIM cycle (often 100–300 ms; AP-dependent) |
  | Render | <20 ms |
  | Panel refresh | ≥ tens of Hz |

  The board leg is therefore <0.1 s wired and <0.5 s on Wi-Fi with `WIFI_PS_NONE`. The deliberate "confirmed left" window in the detector dominates the total, not the board.
- **Internet independence.** The broker, engine and board are all on the campus LAN. The cloud web app is just another subscriber, via a bridge. An internet outage does not touch the board.
- **Multi-site.** A campus "redirect" line ("UC FULL → GICT 14") needs GICT's state on the UC broker, through a broker bridge over the campus LAN. If the bridge is stale, that line is dropped rather than showing an old GICT number.
- **Watchdog and resilience [estimate].**
  - Enable `CONFIG_ESP_TASK_WDT_PANIC`. Subscribe the render, network and MQTT tasks.
  - Reconnect with backoff; never block rendering on the network.
  - Optional nightly soft-reboot at 03:00 if the heap is fragmented.
  - Hardware: a brown-out-safe 5 V rail to the ESP32 (separate small supply or buck from the 5 V bus with a large capacitor).
- **OTA [estimate].** Serve from the local edge box over the LAN, never from the internet. Use ESP-IDF rollback (or ESPHome OTA) with a first-boot self-test: MQTT connects and the panel test pattern renders, then mark the app valid. Sign or verify images. Keep a USB-flash fallback in the cabinet.

### Gaps
- **No measured numbers** for ESP32 Wi-Fi/Ethernet MQTT end-to-end latency, or for ESP32 + HUB75 uptime over months unattended (also a first-round gap). Measure in the pilot: log `ts` → render time on the board's status topic.
- **Ethernet + hub75 on one board:** whether ESPHome supports both together on ESP32-S3 was not verified.
- **Comms-loss behaviour of commercial signs** (Nortech, Signal-Tech, Dahua) is not in their public specs.

---

## 6. Content design and placement: gate vs ramp, per-level and per-type layout, honesty levels

### Takeaway
**The gate board answers "is there space for my vehicle type in UC, and on which level?"** A 2 × 2 table (rows: car pictogram = faculty cars, scooter pictogram = student two-wheelers; columns: B-1, B-2) carries four values plus a site label and a liveness dot, with ≤4 characters per cell.

**The ramp board (colleague's PDF)** answers the level choice at the point where B-1/B-2 diverge. It is worth adding only if that decision point is physically separate from the gate and not visible from it.

Honesty levels must appear on the board, not just in the app:
- exact number;
- band ("FEW") for count-only two-wheeler rows;
- "--" for unmonitored or down;
- "ASK GUARD" for whole-board loss.

### Cited Findings
- **IRC:SP:85 [official]:** a 4-unit message is near the limit for high-speed drivers (cl. 6.5). Common, familiar language speeds comprehension (cl. 6.6). Place signs to "Allow the road user sufficient time to read and comprehend the message and react" (cl. 7.1(b)), and so that "direct sunlight are negated" (cl. 8.2). — [IRC:SP:85-2010](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.085.2010.pdf)
- **MUTCD [official]:** ≤3 lines and ≤20 characters per line; ≤2 phases; ≤4 units at ≥35 mph. — [MUTCD Ch. 2L](https://mutcd.fhwa.dot.gov/HTM/2009/part2/part2l.htm)
- **Colleague's PDF [prior-note].** The honesty levels are exact slots / section counts / "not monitored" (grey, never guessed), with the rule "when unsure → report occupied, never free". The PDF places the display "at the ramp", showing each level's total and which sections have space. — `CONTEXT.md` §4; `audit_coverage.md` P3, P12
- **Who parks where [prior-note].** At UC, cars are faculty only and students park two-wheelers only. — `CONTEXT.md` §2
- **Commercial vocabulary [vendor].** Signal-Tech uses OPEN / FULL / CLSd, Nortech uses FULL; these are conventions for driver vocabulary. — [Signal-Tech](https://www.signal-tech.com/space-available/4-digit-led); [Nortech](https://www.nortechcontrol.com/products/inductive-loop-detectors/full-colour-parking-guidance-sign)

### Inferences
- **Proposed gate layout (6 × 3 P10, 192 × 48 px) [proposal]:**

  ```
  Row 0 (10–12 px, white):  UC  •            B-1      B-2        (• = liveness dot)
  Row 1 (14 px):            [car icon]       12 (grn)  FULL (red)
  Row 2 (14 px):            [scooter icon]   FEW (amb)  34 (grn)
  ```

  - **Outage:** rows 1–2 are replaced by "LIVE COUNT OFF" / "ASK GUARD" (amber).
  - **One level's cameras down:** that column shows "--".
  - **UC full for a class while GICT has space:** row 0 alternates every 3 s (≤2 phases) with "UC FULL → GICT 14". Drop this if it overloads a reading drive-test.
- **Wording choices [estimate].**
  - Use pictograms rather than "FACULTY/STUDENT" words; they are language-neutral and avoid Gujarati/Hindi pixel cost.
  - Show "FULL" rather than "0": unambiguous and the convention.
  - Never show negative or above-capacity numbers. Clamp them and raise an admin alert.
  - Do not show per-bay IDs on the gate board. The exact location belongs in the app and the in-basement signs. Showing "1 left" to everyone at the gate invites a race to the same spot (herding is covered by the web-app half of L6).
- **Gate vs ramp, both addressed [estimate].**
  - **The lead's requirement is the gate.** It is the board that must exist, so build it first.
  - **The PDF's ramp board** is the same hardware at a smaller size (3 × 2 P10 = 96 × 32 px). It shows per-level rows only ("B1 12 FEW" / "B2 FULL 34"), which fits 9 characters × ~10 px in 96 px.
  - **Merging the two:** if the ramp mouth is within about 30 m of the gate and on the same sight line, **one board at the ramp mouth can serve both**. SITE decides.
- **Two-wheeler precision on the board.** Until two-wheeler counts meet the precision contract (L2), show bands (SPACE / FEW / FULL), each with a hysteresis threshold, rather than a falsely precise number. This keeps "never a false number" true on the board.

### Gaps
- **Gate and ramp geometry unknown.** No photos or plan of the UC gate, ramp mouth, sight lines or the guard booth location (pending.md).
- **Driver comprehension untested.** Pictograms and band vocabulary have not been tested with real drivers: mock it up on a laptop at the gate and ask 10 drivers.

---

## 7. In-basement directional signage: per-zone counts at aisle junctions, per-bay indicator lights, vendor offerings, DIY cost, value

### Takeaway
For UC's small, regular-user floors (about 47–49 car bays per level), **one indoor "level entry" sign per level** is the best value: about ₹8–12k each, DIY with 2 × P4 indoor RGB modules. It shows per-zone car counts with arrows (C0–C3) and two-wheeler row bands (W1–W6).

**Per-bay indicator lights** cost about ₹3,499 each at retail (≈ ₹3.4 lakh for ~96 car bays before wiring and controllers). They only make sense with per-bay sensors. Evidence on driver benefit is weak and depends on how hard the search is. **Do not buy them in Phase 1.**

### Cited Findings
- **Vendor PGS offerings [prior-note: vendor/listing]**
  - Ultrasonic PGS: per-bay sensor plus LED indicator, zone controllers, floor-count displays and software-controlled signage (ASN Services, The Parking Scout, others).
  - LED Parking Light Indicator ₹3,499/piece (The Parking Scout). — [IndiaMART The Parking Scout](https://m.indiamart.com/theparkingscout/parking-sensor-system.html)
  - Retail per-bay hardware ≈ ₹7,500–11,000 before controllers, cabling and installation. — `vendor_pricing_india.md` §1
- **Camera-based guidance [prior-note: official vendor docs].** Hikvision's guidance range: guidance cameras with built-in LEDs covering 3–6 bays, a DS-TVL121 indoor guidance display, and a HikCentral server; no public prices. — [Hikvision EU Quick Guide 2024](https://www.hikvision.com/content/dam/hikvision/eu/support/brochures/product-catalog/Product-Quick-Guide---E&E-and-Parking-Guidance-EU-Apr.-2024.pdf)
- **Evidence on value of parking guidance information [search-snippet; full texts not fetched: Konsult page certificate expired; ITS KRS 403; ETH PDF empty]:**
  - Southampton: 34–41% of drivers say they "always" or "nearly always" use the signs, and about 8% changed destination.
  - Benefits rise "as the difficulty of finding a place increases". Other studies show drivers "take limited notice".
  - Real-time systems in European cities are linked to "up to 25 percent" lower search-related downtown traffic.
  - — [KonSULT (Leeds)](https://www.its.leeds.ac.uk/projects/konsult/private/level2/instruments/instrument040/l2_040c.htm); [ITS JPO KRS](https://www.itskrs.its.dot.gov/2000-b00036); [Axhausen et al., ETH](https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/24872/l31.pdf?sequence=2)
- **Indoor modules [listing].** P4 indoor 64 × 32 HUB75 ≈ ₹1,635 incl. GST; 5 V 40 A SMPS ₹1,049. — [Hubtronics P4 (prior-note)](https://hubtronics.in/P4-256x128-2121?tag=LED+panel); [Hubtronics SMPS](https://hubtronics.in/P10-blue-led-panel-india?tag=LED+panel)
- **Basement height [prior-note].** UC basement floor-to-floor is about 3.5–3.7 m, so indoor signs mounted at 2.1–2.4 m clear vehicles. — `CONTEXT.md` §4
- **Mobile signal underground is unknown** (audit E item). — `audit_evidence.md` §E

### Inferences
- **Level-entry sign [estimate].** 2 × P4 (128 × 32 px, 512 × 128 mm) gives 14-px digits of 56 mm, readable at about 11–20 m. That suits a sign read at walking-pace speeds just after the ramp.
  - Example content: row 1 "C1←3  C2→0  C3→5"; row 2 "W1-W3 FEW  W4-W6 SPACE".
  - A 2 × 2 P4 (128 × 64 px) allows two zones per row with larger digits if aisles are long.
- **Cost per level-entry sign [estimate].** Panels ₹3,270 + ESP32-S3 ₹1,500–2,500 (est.) + 5 V 40 A ₹1,049 + enclosure ₹1,000–2,500 (est.) + cabling ₹1,000–3,000 (est.) ≈ **₹7.8k–12.3k**. Two signs (B-1 and B-2) ≈ **₹15.6k–24.6k**.
- **Per-bay lights at UC scale [estimate].** 96 × ₹3,499 = ₹3,35,904 for indicators alone. They need per-bay power and data, and a per-bay witness that agrees with the camera. With about 48 bays per level, a few zones and regular faculty users, the search is easy and the marginal benefit is low (per the "benefits rise with difficulty" finding).
- **When to reconsider per-bay lights.** If the camera plan adds ultrasonic sensors in blind bays (L4), those vendor sensors often come with integrated LEDs at little extra cost.
- **Why signage still matters underground.** If mobile signal in B-1/B-2 is poor, the app cannot guide drivers inside the basement, so physical signs at the level entry become the in-basement guidance. Verify the signal before deciding the sign count.

### Gaps
- **No controlled study of in-garage zone-count signs** (vs city-level parking guidance) was retrieved. The quantitative effect on search time in a small garage is unknown.
- **No B-2 plan** to place aisle-junction signs, and no photos of the B-1 ramp landing.

---

## 8. Commercial "spaces available" boards (incl. Ahmedabad sellers): specs and external count input

### Takeaway
**International parking count signs accept external counts:**
- Signal-Tech: RS-485 / RS-232 / Ethernet, "engineered to accept data from 3rd-party parking systems";
- Nortech: RS-485 bus from its counter module, up to 8 signs per bus;
- Dahua IPMPGI-211AA: Ethernet;
- Parklio: Modbus / TCP / REST (search-snippet).

They are rated for sun: 4,000–6,000 cd/m², IP54–IP55, up to +60–74 °C. They are quote-only, the protocols are vendor-specific, and their public specs do not document comms-loss behaviour.

**Indian IndiaMART "parking displays"** run ₹2,400–₹1,15,000. Almost none state brightness, pitch or an input interface. None mention RS-485/Modbus; one Nagpur P10 board lists USB/LAN/Wi-Fi.

**Ahmedabad sellers found:**
- Eletise Display LLP: ₹2,400;
- Ambe Corporation: ₹10,500;
- KVAR Technologies: ₹15,000 "Truck Terminal Display", listed under Ahmedabad on one page and Mumbai on another.

### Cited Findings
- **Signal-Tech [vendor spec, docx read]:**
  - 4-digit seven-segment display showing numbers and OPEN / FULL / CLSd;
  - 4½" or 7½"/6" characters;
  - "built-in automatic dimming";
  - IP55/NEMA 3R;
  - −40 °F to +165 °F;
  - "RS485, RS232 or Ethernet communication with count module";
  - "engineered to accept data from 3rd-party parking systems";
  - 2-year warranty.
  - — [Signal-Tech spec](https://www.signal-tech.com/downloads/signal-tech-space-available-specs.docx); [Signal-Tech 4-digit](https://www.signal-tech.com/space-available/4-digit-led)
- **Nortech VMS-RGB-08A-P [vendor]:**
  - 64 × 16 px at 8 mm pitch; up to 5-digit counts;
  - RS-485 count bus from a counter module or shared occupancy controller, "each displaying a different count value" (up to 8 signs per bus);
  - IP54; −25 to +60 °C; 4,000 cd/m² with automatic luminance;
  - FULL when count < 1.
  - — [Nortech](https://www.nortechcontrol.com/products/inductive-loop-detectors/full-colour-parking-guidance-sign)
- **Dahua IPMPGI-211AA [vendor]:**
  - "Displays the number of available parking spaces"; P10, 32 × 16 px;
  - 6,000 cd/m²; RJ-45 Ethernet (no RS-485 listed); count source and protocol not stated;
  - 100–240 VAC, 30 W; −30 to +60 °C; IP54;
  - floor-standing, 2,000 × 700 × 140 mm, up to 70 kg; "lifespan 100,000 h".
  - — [Dahua](https://www.dahuasecurity.com/nl/products/intelligent-traffic/smart-parking-products/outdoor-parking/led-screens/ipmpgi-211aa)
- **Parklio [search-snippet]:** lists TCP/IP, REST API and MODBUS among supported protocols for its real-time availability display. — [Parklio](https://parklio.com/en/parking-solutions/display)
- **IndiaMART "parking display" category (28 listings, GST not stated) [listing]:**
  - Examples: Kamal & Co. ₹17,998; KVAR ₹10,000–15,000; Instrutel IP55 350 cd/m² ₹25,000; Ignite outdoor ₹65,000; Dhanvi 6 × 2 ft ₹28,000; Vertaxis 64 × 32 px ₹21,000; The Parking Scout hanging P10 ₹5,300; Infoled outdoor 800 cd/m² ₹3,000; Smartech ₹1,15,000; R.S. Enterprises 4-digit ₹1,00,000; Novus P4 ₹80,000.
  - **Thama Display (Nagpur) "Parking Bay Information LED Board", P10, "USB/LAN/WiFi", ₹30,000.**
  - Rocket Science FareVue "Integrated with PMS" ₹15,000.
  - "No listing mentions RS485, Modbus, or sensor input" (fetch summary).
  - — [IndiaMART parking-display](https://m.indiamart.com/impcat/parking-display.html)
- **Ahmedabad listings [listing].** Eletise Display LLP "Parking Led Display" ₹2,400; Ambe Corporation "Parking Display" ₹10,500; KVAR Technologies "Truck Terminal Display" ₹15,000 (digit size 0.5"–12"). No indoor/outdoor rating, pitch or interface stated. — [IndiaMART Ahmedabad parking display](https://dir.indiamart.com/ahmedabad/parking-display.html)
  - **Conflict:** the category page lists KVAR in Mumbai.
- **Turnkey comparator [prior-note].** I D Tech Solutions "Automatic Vehicle Counting Systems Solution" for 2W and 4W with display: ₹10,00,000 ex-tax. — [IndiaMART ID Tech](https://m.indiamart.com/proddetail/automatic-vehicle-counting-systems-solution-23321993197.html?pos=2)

### Inferences
- **Imported signs** (Signal-Tech, Nortech, Dahua) prove that external count input is normal. But each expects its own counter or controller protocol. Feeding them from our engine means a protocol adapter (RS-485 from an ESP32 or a USB-RS485 dongle on the edge box), and comms-loss behaviour must be tested on the actual unit. Imported prices are quote-only; expect them to exceed DIY substantially.
- **Indian listings mostly sell programmable scrolling boards** with Huidu-type cards. Asking them for "an outdoor 6 × 3 P10 RGB cabinet, IP65 front, ≥5,000 cd/m², without controller (HUB75 ribbon exposed)" and fitting our ESP32 controller is the pragmatic **hybrid**: a local cabinet maker supplies weather-proofing and PSUs; we supply the logic.
- **Ask every Indian vendor three questions:**
  1. brightness in cd/m² **certified**, not "high brightness";
  2. module temperature rating and cabinet ventilation;
  3. whether the controller exposes a documented LAN API **and** what the board shows when the host disappears.

  The listings answer none of these.

### Gaps
- **No prices** for Signal-Tech, Nortech, Dahua or Parklio signs in India; no Indian distributor confirmed.
- **Ahmedabad sellers' specs and APIs unknown.** Their real specs and API support need calls or RFQs (SITE/RFQ item).
- **No register map or protocol document** was found for any sign's RS-485/Modbus input.

---

## 9. Recommended BOM and cost: UC gate board, ramp board(s), reusable GICT design; committed position

### Takeaway
Two DIY-hybrid boards built from **one module SKU (outdoor RGB P10, ₹1,149)** and **one controller design (ESP32-S3 + open firmware + MQTT)**:
- **gate board (6 × 3):** about **₹46k–73k installed**, of which ₹38k–52k is hardware before cabling and pole;
- **ramp board (3 × 2):** about **₹16k–27k installed**.

Two indoor level-entry signs add about **₹16k–25k**. Phase 1 signage total ≈ **₹0.78–1.25 lakh** (estimate).

This costs about the same as a mid-to-high Indian commercial board (₹30k–65k listings). The value is that ours is bright enough by datasheet, has a real-time API, and knows when its data is stale. The colleague's "~₹8k LED panel" matches the parts cost of the ramp board (₹9.4k), not an installed outdoor gate board.

### Cited Findings
- **Module, PSU and controller prices [listing]:**
  - P10 outdoor RGB ₹1,149; P10 red ₹590; P4 indoor RGB ≈ ₹1,635;
  - 5 V 40 A ₹1,049; 5 V 60 A ₹1,349;
  - Huidu HD-E62 (Ethernet) ₹2,779; HD-W60 ₹825.
  - — [Hubtronics RGB P10](https://hubtronics.in/1831?tag=RGB+Led); [Hubtronics red P10](https://hubtronics.in/P10-led-panel-india?tag=LED+panel); [Hubtronics accessories](https://hubtronics.in/P10-blue-led-panel-india?tag=LED+panel); [Hubtronics W60](https://hubtronics.in/w60?tag=2016); [Hubtronics P4 (prior-note)](https://hubtronics.in/P4-256x128-2121?tag=LED+panel)
- **SPD [listing].** ₹550 (Phoenix, Ahmedabad seller) to ₹1,900 (DEHN). — [IndiaMART SPD](https://m.indiamart.com/impcat/surge-protection-device.html)
- **Module power [datasheet].** 28 W max per module; IP65; −20 to +60 °C; ≥6,000 cd/m². — [Eager LED spec](https://eagerled.com/Standard%20module/320x160mm%20Module%20Specification/P10%20Outdoor%20SMD3535%204S%20320x160mm%20LED%20Module%20Specification.pdf)
- **Commercial board range [listing].** ₹2,400–₹1,15,000; outdoor ones ₹30k–65k. — [IndiaMART parking-display](https://m.indiamart.com/impcat/parking-display.html)
- **Audit's assumed outdoor board price [prior-note].** ₹30k / 47.5k / 65k (low / mid / high). — `audit_evidence.md` A.3.1

### Inferences
**A. UC gate board: 6 × 3 outdoor RGB P10, 1.92 × 0.48 m active (≈2.0 × 0.6 m cabinet)**

| Item | Qty | ₹ (low – high) | Basis |
|---|---|---|---|
| P10 outdoor RGB, 1/4-scan, SMD3535 (IC confirmed, non-S-PWM) | 18 | 20,682 | listing ₹1,149 × 18 |
| 5 V 60 A 300 W SMPS (one per 9 modules, each fused) | 2 | 2,698 | listing ₹1,349 × 2 |
| ESP32-S3 N16R8 + W5500 Ethernet + 74HCT245 level shift + RTC + 5 V buck/caps (or Huidu HD-WF2 reflashed) | 1 | 1,500 – 2,500 | **estimate** |
| SPD Type 2 1P+N 230 V | 1 | 550 – 1,900 | listing |
| RJ45 surge protectors (both ends) | 1–2 | 800 – 2,500 | **estimate** |
| MCB/RCCB, fuses, terminal blocks | – | 1,500 – 2,500 | **estimate** |
| Cabinet: Al/MS, IP65 front gasket, louvred filtered rear, drains, hood (~150–200 mm), locks | 1 | 8,000 – 15,000 | **estimate** (local fabricator) |
| 2 thermostat fans + filters, temperature sensor, lux/LDR sensor | – | 1,500 – 2,500 | **estimate** |
| 1,000–2,000 µF caps per module, HUB75 ribbons, power looms | – | 800 – 1,500 | **estimate** (README advice) |
| Cat6 outdoor + conduit, ≤100 m | – | 3,000 – 6,000 | **estimate** |
| Pole/bracket + installation + earthing tie-in | – | 5,000 – 15,000 | **estimate**, site-dependent |
| **Total** | | **46,030 – 72,780** | sum |
| Spares: 2 modules + 1 PSU + 1 controller | | ≈ 5,650 | 2,298 + 1,349 + ~2,000 |

- **Hardware before cabling and pole:** ₹38,030 – ₹51,780.
- **Running cost [estimate]:** ≈ ₹5.5k/yr electricity (at an assumed ₹9/kWh), plus filter cleaning.
- **Budget variant:** 6 × 2 modules (12; no header row) saves about ₹6.9k in panels.
- **Single-colour fallback:** 18 × red P10 = ₹10,620 in panels, but needs a bench-proven ESP32 HUB12 driver (§3).

**B. Ramp board (only if the ramp mouth is a separate decision point): 3 × 2 outdoor RGB P10 (96 × 32 px, 0.96 × 0.32 m)**

| Item | ₹ |
|---|---|
| Panels 6 × ₹1,149 | 6,894 |
| ESP32-S3 controller | 1,500–2,500 (est.) |
| 1 × 5 V 40 A SMPS | 1,049 |
| SPD | 550–1,900 |
| Enclosure + hood | 3,000–6,000 (est.) |
| Sensors | 500–1,000 (est.) |
| Cabling | 1,000–3,000 (est.) |
| Mounting | 2,000–5,000 (est.) |
| **Total** | **₹16,493 – 27,343** |

Parts only (panels + controller + PSU) = ₹9,443 – 10,443, which is in line with the colleague's ₹8k. If the ramp mouth is covered, indoor P5/P4 modules would cut panel cost, but **keeping the same outdoor SKU gives shared spares**.

**C. In-basement level-entry signs: 2 × P4 indoor RGB each.** ₹7,819 – 12,319 each; ×2 = **₹15,638 – 24,638**. See §7.

**D. Reusable GICT design.**
- **Identical hardware to A** (or B for a single small lot). Identical firmware; layout, labels and site ID come from the retained `config` topic.
- **Same MQTT topic schema** with `site/gict`.
- **Site-specific deltas:**
  - power: nearest DB, or a small solar kit if none (not costed);
  - network: Ethernet if a switch is within 100 m, otherwise a point-to-point Wi-Fi bridge (not costed) or campus Wi-Fi with `WIFI_PS_NONE` (risk: captive portal and client isolation);
  - orientation and hood for sun;
  - content, e.g. "GICT  CAR 14  2W FEW" plus a campus redirect line to/from UC.
- Because GICT is open ground, its board is likely viewed from further and at road speed, so check whether 24–32 px digits are needed (§1).

**E. Phase 1 signage total [estimate].** A + B + C = ₹78,161 – ₹1,24,761 installed, plus about ₹6k spares. Without the ramp board (merged with the gate): ₹61,668 – ₹97,418.

**F. Long-run cost of one gate board, 10 years [estimate].** 10 years matches IRC's minimum design life.

| Component | ₹ |
|---|---|
| Capex | 46k–73k |
| Electricity, ~₹5.5k/yr × 10 | ≈ 55k |
| Spares and replacements: 2 modules + 1 PSU per year assumed (not sourced) ≈ ₹3.6k/yr × 10 | ≈ 36k |
| Filter/fan upkeep ≈ ₹1k/yr | ≈ 10k |
| **Total** | **≈ ₹1.5–1.75 lakh over 10 years** |

- No vendor AMC is involved, but this assumes student or staff maintenance time, which is not costed.
- A commercial board carries the same electricity and spares costs. The difference is mainly AMC, and the inability to fix its stale-data behaviour.
- **Other sites (BK in HL, SAS):** same hardware and firmware; only the `config` topic, power and network deltas change.

### Committed position
**Recommended gate board design.**
- **Display:** a 6 × 3 outdoor RGB P10 board (1.92 × 0.48 m active, 192 × 48 px).
  - Modules: 1/4-scan SMD3535, datasheet ≥6,000 cd/m², 120°/120°, IP65 front, −20…+60 °C, driver IC confirmed non-S-PWM.
  - Cabinet: louvred, filtered, drained, with a black aluminium sun hood and natural-aluminium back.
  - Mounting: bottom edge ≥2.1 m, tilted 5–10° to the approach, facing away from direct sun where the approach allows.
  - Electrics: 2 × 5 V 60 A supplies, Type 2 SPD, RJ45 surge protection, earth ≤3 Ω.
- **Controller:** ESP32-S3 (Octal PSRAM) running open firmware: ESP32-HUB75-MatrixPanel-DMA (MIT) or ESPHome `hub75`.
  - Wired Ethernet to the UC site MQTT 5 broker.
  - Retained, expiring state with `seq`; engine and board Last Wills; board-side 15 s stale timer.
  - Task watchdog set to panic; OTA with rollback from the local edge box.
- **Content:** a 2 × 2 table (car/scooter × B-1/B-2), 14-px (~140 mm) digits readable to about 29 m (conservative) or 50 m (MUTCD ratio).
  - Values: green numbers, red FULL, amber "--"; "LIVE COUNT OFF / ASK GUARD" on loss; never a stale number.
  - Brightness auto-dimmed from ~30 cd/m² at night to full in sun.
- **Scope beyond the gate:**
  - Build the ramp board (3 × 2, same SKU) only if the ramp mouth is a separate, non-visible decision point.
  - Add two indoor P4 level-entry signs.
  - **No per-bay indicator lights in Phase 1.**
- **Cost [estimate]:** gate ₹46k–73k installed; all Phase 1 signage ₹0.78–1.25 lakh.

**Confidence.**
- **Medium on the design numbers.** The legibility arithmetic rests on MUTCD, IRC and peer-reviewed legibility indices; brightness and power on a manufacturer datasheet.
- **Low-medium on cost.** About 40% of line items are estimates; panels and PSUs are listed prices.
- **Low on thermal survival and module-to-library compatibility** until tested.

**What would overturn it:**
1. **One-module bench test fails.** The purchased module cannot be mapped with ESP32-HUB75 or ESPHome (as in the Aug-2026 DP5125D case). Then switch module batch or IC. As a last resort, use a Huidu full-colour card through the SDK 2.0 TCP protocol, accepting the asynchronous-stale risk and adding a host-side blanking command.
2. **May-afternoon sun test fails.** Green or red digits are unreadable at 30 m even under the hood. Then move to single-colour high-brightness amber/red modules with word-only states, or to larger digits.
3. **Module or controller exceeds about 60 °C in a June test** despite hood and fans. Then reorient or relocate, add forced ventilation, or buy a commercial cabinet rated higher.
4. **Site survey shows approach >25 km/h or reading distance >50 m** (e.g., drivers decide on University Road). Then increase digit height to 24–32 px, i.e. a 6 × 4 to 6 × 6 board, roughly +₹7k–21k in panels.
5. **A local Ahmedabad vendor quotes a complete IP65 outdoor RGB P10 6 × 3 cabinet with PSUs, without controller, below about ₹25k.** Then buy that and fit our controller instead of fabricating.
6. **IT will not allow a cable to the gate and campus Wi-Fi is unusable.** Then budget a point-to-point bridge, or co-locate the board with an existing network drop.

### Gaps
- **Unsourced line items:** ESP32-S3 / Ethernet boards, cabinets, RJ45 SPDs, fans, cabling and labour are estimates. The web-search budget ran out before Robu.in / Amazon.in / IndiaMART prices for these could be gathered.
- **No written quotes** from Ahmedabad LED sign makers. RFQ suggested: "6 × 3 P10 outdoor RGB, IP65, ≥5,000 cd/m² certified, natural-aluminium back, louvred rear with filtered fans, hood, 2 × 5 V 60 A, no controller, HUB75 exposed".
- **GICT inputs missing:** power, network and approach geometry are unknown (pending photos/site visit).
- **Reddit** maker experience was not retrievable (fetcher and search both blocked).
