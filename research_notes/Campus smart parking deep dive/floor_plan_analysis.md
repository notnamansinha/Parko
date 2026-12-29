# UC basement floor-plan analysis: B-1 and B-2 capacities, ramps and sensing layout

Every number below is labelled:
- **[M]** measured from a drawing
- **[P]** published fact
- **[R]** regulation or standard
- **[E]** my estimate
- **[I]** inference

Anything taken from a drawing is an **estimate of the design drawing**, not a count of what is painted on site today.

**Sources used**
- **Colleague's PDF**, Fig. 4.2 on pp. 3–4. It is a screenshot of the architect's B-1 plan with zones drawn over it. The embedded raster is only 1470×850 px, so rendering the page at 400 dpi adds no detail. I worked from the embedded image itself, using upscaled crops and pixel profiles made with the locally installed PyMuPDF and Pillow.
- **ArchDaily project page for UC.** It has the architect's own B-1 and B-2 plans and the sections, at 2000 px wide. I viewed these in the built-in browser and measured them with pixel profiles in the page. Nothing was saved to disk.

**Coordinate convention used throughout**
- **x** is metres east of the west outer wall (0 to ~96.6).
- **y** is metres south of the north outer wall (0 to ~36.6).

---

## 1. Method, scale validation and overall basement dimensions

### Takeaway
- Both basements are about **96.6 m × 36.6 m, roughly 3,540 m² gross per level and about 7,070 m² for the two levels** [M].
- Three independent checks back the drawing's scale bar:
  - the lift-shaft label;
  - the standard 2.5 × 5.0 m car bay;
  - the published 96 m × 36 m building footprint.
- Lengths derived from the plans should therefore be good to about ±2%.

### Cited Findings
- **Image resolution.** The colleague's Fig. 4.2 is an embedded PNG of 1470×850 px [M]. The ArchDaily B-1 and B-2 plans are 2000×1107 px each [M]. Sources: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf); [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013); [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **Scale bars.** The 0–1–2–5–10 m bar measures as follows [M]:

  | Image | 0 m at | 10 m at | Scale |
  |---|---|---|---|
  | Colleague image | x = 73 px | x = 211 px | **13.85 px/m** |
  | ArchDaily B-1 and B-2 | x = 81 px | x = 272 px | **19.1 px/m** |

  Sources: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf); [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **Outer wall dimensions** [M]:

  | Image | East–west | North–south |
  |---|---|---|
  | Colleague image | 1341 px = **96.8 m** | 508 px = **36.7 m** |
  | ArchDaily B-1 | 1846 px = **96.6 m** | 699 px = **36.6 m** |
  | ArchDaily B-2 | 1843 px = **96.5 m** | 698 px = **36.5 m** |

  Sources: [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013); [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **Published footprint.** Ahmedabad University describes the building's footprint as "96m x 36m" [P]. I took this from a search-result excerpt; fetching the page directly returned HTTP 403. Source: [AU Stepwell newsletter](https://ahduni.edu.in/stepwell/stepwell-newsletter/a-new-university-centre-discovering-yourself/).
- **Lift-shaft check.** The B-2 plan labels each twin lift shaft "Lift Shaft 4100 X 3000" [P]. On B-1, the same shaft measures 56.7 px ≈ **4.09 m** by about 3.0 m at 13.85 px/m [M]. Source: [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **Bay-size check.** A 4-bay group measures 137.7 px = 9.94 m, so one bay is **2.48 m wide**. Bay depth is 69 px = **5.0 m** [M]. Both match the 2.5 m × 5 m stall in IRC:SP:12-2015 §6.3.3(ii), p.24 [R]. Source: [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf).
- **Project facts.** ArchDaily lists UC at **20,880 m²**, completed **2022** [P]. Source: [ArchDaily project page](https://www.archdaily.com/1001655/ahmedabad-university-centre-stephane-paumier-architects).
- **Floor-to-floor heights.** On Cross-section 1 (scale 22.7 px/m) [M]:
  - ground-floor slab top to B-1 floor: ≈ **3.9–4.0 m**;
  - B-1 floor to B-2 raft: ≈ **3.7 m**;
  - clear height to the hollow-core slab soffit: ≈ **3.4–3.5 m** on B-1 and ≈ **3.35–3.45 m** on B-2.

  The B-2 plan prints the pump-room level as "LVL. = −7000" [P]. Source: [ArchDaily cross-section 1](https://images.adsttc.com/media/images/6474/8992/3d39/be5c/ba41/28d6/large_jpg/08-cross-section-1-10.jpg?1685359007).
- **Basement height rule.** CGDCR 2017 Reg. 6.8.3 requires basement clear height of **minimum 2.80 m and maximum 4.50 m**, measured from the finished basement floor to the bottom-most soffit of beam or slab [R]. Source: [CGDCR 2017 Part II, p.31](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf).

### Inferences
- **Scale.** The scale bar is reliable. I use 13.85 px/m on the colleague's image and 19.1 px/m on the ArchDaily plans.
- **Chiller-room label disagrees.** The plan labels the room "198 sqm", but it measures only about **15.0 × 10.5 m ≈ 158 m²** [M]. The label probably includes walls, shafts or an earlier layout. I did not use it for scale. It is the only internal check that disagrees, and it would imply about 12% larger lengths.
- **Level datum.** Relative to the drawing datum, **B-1 ≈ −3.3 m and B-2 = −7.0 m** [I]. This would put the ground floor about 0.7 m above the datum, consistent with a raised plinth. B-2's level is printed on the plan; B-1's is inferred from the section's 3.7 m spacing.
- **Camera mounting height.** Real clear height under beams, ducts, sprinkler mains and cable trays will be below the 3.4 m to the slab soffit. I assume cameras can be mounted at **h = 2.8–3.0 m** [E]. If the building complies with CGDCR, at least 2.8 m is available everywhere.

### Gaps
- The ArchDaily images are publication drawings, so they may be design-stage rather than as-built.
- Beam depths and MEP clash zones are not shown on any drawing.
- I could not fetch the AU newsletter page directly (HTTP 403). The "96 m × 36 m" figure comes from a search excerpt, but it matches my measurement.

---

## 2. Car bays per zone (B-1: C0–C3), with drawing positions and occlusion notes

### Takeaway
- **B-1 has 49 drawn car bays: C0 5, C1 16, C2 14, C3 14** [M].
- All are **90° perpendicular bays**; none are angled.
- C1–C3 are **back-to-back double rows**; C0 is a single row.
- The colleague's PDF image and the ArchDaily image give identical counts. The coverage auditor's quick count (49) also matches.

### Cited Findings
All rows are measured from the drawings [M]. Sources: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf); [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013).

**B1-C0: 5 bays.** Single row against the W1/stair zone; bays face south onto the north aisle.
- Bay depth y 5.6–10.7.
- Bays 1–4 are at x 5.1–15.2.
- A rectangular pillar sits at the aisle end at x 15.3–16.2.
- Bay 5 is at x 16.5–19.1.

**B1-C1: 16 bays.**
- North row has 10 bays:
  - a 4-bay group at x 5.1–15.1;
  - a single bay at 16.5–19.1;
  - a 4-bay group at 20.4–30.5;
  - a single bay at 31.8–34.4.
- South row has 6 bays: the 4-bay group at 5.1–15.1 and the singles at 16.5–19.1 and 31.8–34.4.
- An enclosed **stair core** (UP/DN, fire hose cabinet (FHC) and door) occupies the south row from x ≈ 20.5 to 31.6.
- Rows are 5.0 m deep: north row y 18.6–23.6, south row y 23.6–28.6.

**B1-C2: 14 bays.**
- North row has 9 bays:
  - a 4-bay group at x 35.7–45.8;
  - a single bay at 47.4–49.9;
  - a 4-bay group at 51.1–61.1.
- South row has 5 bays: the 4-bay group at 35.7–45.8 and the single at 47.4–49.9.
- A **stair core** fills the south row from x ≈ 51 to 61.
- A double column at x ≈ 46.0–46.3 lines up with a drawing seam that runs the full height of the plan. This may be an expansion joint.

**B1-C3: 14 bays.**
- North row has 10 bays:
  - a 4-bay group at x 66.4–76.4;
  - a single bay at 77.8–80.4;
  - a 4-bay group at 81.6–91.6;
  - a single bay at 93.0–95.5.
- A separate south-facing row of **4 bays** sits at x 66.4–76.4, y 24.6–29.6.
- The **B1.1 Chiller Plant Room** (labelled "198 sqm") occupies x ≈ 76.7–91.8, y ≈ 25.8–36.3. Its doors open onto a passage about 2 m wide behind the north row.
- The blue C3 polygon drawn by the colleague also covers part of the chiller room. The polygon area overstates the bay area; the bay count does not change.

**Columns.** Round columns (circles about 0.7 m diameter on the drawing) stand at the north-row aisle edge at x ≈ 4.7, 15.5, 20.0, 30.8, 35.3, 46.1, 50.6, 61.4, 66.1, 76.8, 81.3 and 92.1 m. The grid alternates spans of about **10.8 m and 4.5 m**. Each 4-bay group sits in a 10.8 m span and each single bay in a 4.5 m span.

**Gap between C1 and C2.** The blocks are only about **0.7 m apart**. There is no aisle between them.

### Inferences
- **Bays occluded by structure** [I]:
  - **Behind the C1 stair core**: the C1 north 4-group (x 20.4–30.5, 4 bays). It is invisible from the south aisle and can only be seen from the north aisle.
  - **Behind the C2 stair core**: the C2 north 4-group (x 51.1–61.1, 4 bays), for the same reason.
  - **Behind the chiller plant room**: the C3 north-row east part (x 81.6–95.5, 5 bays). It is visible only from the north (east) aisle.
  - **C3 south-facing 4 bays**: hidden behind C3's own north row when seen from the north aisle. They face a dead-end pocket only about **4.7 m** deep [M] before the W5 two-wheeler row. That is much narrower than the 5.9–7.9 m main aisles, so access is awkward, and these bays are visible only from the pocket or the south wall.
  - **Single bays in 4.5 m spans**, flanked by round columns at their aisle corners: C1 (16.5–19.1, both rows), C1 east singles (31.8–34.4, both rows, hard against C2 with no side view), C2 (47.4–49.9, both rows) and C3 (77.8–80.4 and 93.0–95.5, north row). Columns block oblique views, so these bays need a near-normal camera view.
  - **C0 bays 4 and 5**: separated by the pillar at the aisle end.
- **The lift lobby is not "behind" any bays.** It lies north of the north aisle at x ≈ 61–81, y ≈ 8.4–13.4. It cuts the aisle width in front of C2-east and C3-west to about **5.2 m** (lobby wall to the bay fronts) [M]. That shortens the standoff for any camera that looks at those bays.
- **Count uncertainty** [E]:
  - **Drawing count:** 49 exact.
  - **Plausible as-built range:** **45–49**. The low end assumes the 4 awkward C3 pocket bays are unusable or used for something else. Informal parking in the east cul-de-sac or in aisles is possible, but those spots are not bays.

### Gaps
- The as-built striping is unknown and has to be counted on site.
- Column diameters and any extra columns along the south edge of the blocks are not clear at this resolution. Rectangular columns appear inside the south rows at the group gaps.
- Whether the C3 pocket bays are actually used is unknown.

---

## 3. Two-wheeler rows (B-1 W1–W5): lengths, drawn places and standard-based capacity

### Takeaway
- **B-1 has 122 drawn two-wheeler places** [M]: W1 16, W2 31, W3 15, W4 24, W5 36.
- The bikes are drawn at a **0.85 m pitch** and **2.0 m depth** [M]. That is denser than the IRC standard 2W bay of 1.0 × 2.0 m [R].
- Capacity estimates [E]:

  | | Low (IRC 1.0 m pitch) | Mid (drawn) | High (0.7 m dense informal packing) |
  |---|---|---|---|
  | B-1 | **99** | **122** | **144** |
  | Both levels | 245 | 304 | 355 |

- The colleague's W2 label hides a pillar, so W2 is **31, not 33**. The coverage auditor's "about 125" is close to this.

### Cited Findings
- **IRC standard.** IRC:SP:12-2015 Fig. 6.2, "Parking Layout Design for Two Wheelers", shows **1000 mm × 2000 mm** bays facing a **3000 mm** aisle (p.28) [R]. Source: [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf).
- **ECS factor.** IRC:SP:12-2015 Table 6.2 (p.28, citing the URDPFI Guidelines, MoUD 2014) sets **Two wheeler = 0.25 ECS** (Equivalent Car Space), so 1 car = 4 two-wheelers [R]. Table 6.1 gives **20–36 m² per car** including circulation [R]. Source: [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf).
- **Mumbai norm (secondary).** A Mumbai (MCGM) 2015 policy circular sets a minimum 2W space of **1.20 m × 2.50 m** [R]. I saw this only in a search excerpt and did not fetch the document. Source: [MCGM circular, 03.12.2015](https://portal.mcgm.gov.in/irj/go/km/docs/documents/EODB/Construction%20Permit/Related%20Circulars/Policy%20guidelines%20for%20allowing%20two%20wheeler%20parking%20(Scooter%20Motorcycle_03.12.2015).pdf).
- **Drawn bike geometry.** Repeated bike modules measure 12 bikes per 141–142 px, so the pitch is 11.8 px = **0.85 m**. Bike depth is about 2.0 m [M]. Source: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf).
- **Per-row counts and lengths.** Lengths come from the scale bar [M]; the capacity ranges are [E].

  | Row | Location (x, y in m) | Drawn segments (bikes) | Usable length | Low (1.0 m) | **Mid (drawn)** | High (0.7 m) |
  |---|---|---|---|---|---|---|
  | B1-W1 | x 5–20, y 1–3, along the north wall | 12 + 4 (under a services shaft) | 14.0 m | 13 | **16** | 19 |
  | B1-W2 | x 20.3–50.5, y 8.7–10.7, under the B1↔B2 ramp wall | 12 + 3 + 12 + 4 (pillars between) | 26.4 m | 24 | **31** | 36 |
  | B1-W3 | x 81–96, y 8.4–11 | 12 + 3 rotated (parallel), plus about 2 m empty at the east end | about 12–14 m | 12 | **15** | 19 |
  | B1-W4 | x 0.4–34.6, south wall, y 34.3–36.3 | 12 + 12. Service shafts with doors (no bikes) at x 0.4–4.8 and 15.4–20.3 | 20.4 m | 20 | **24** | 28 |
  | B1-W5 | x 34.6–76.8, south wall | 12 + 12 + 12. Shafts at 45.9–50.9 and 61.2–66.2 | 30.6 m | 30 | **36** | 42 |
  | **B-1 total** | | | about 105 m | **99** | **122** | **144** |

  Sources: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf); [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013).
- **The hidden W2 pillar.** In the colleague's figure, the "B1-W2" label covers a pillar at x ≈ 34.1–34.9 m. The 2000-px ArchDaily plan shows it clearly, which splits that stretch into 3 + 12 bikes. W2 is **31**, not the 33 or 17-bike run the colleague's image suggests [M]. Source: [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013).
- **Aisles in front of the 2W rows** [M]:
  - south aisle (car-bay front to bike front): about **5.9 m**;
  - north aisle (W2 bike front to C-row front): about **7.9 m**;
  - W1's own aisle: about **2.5–3.1 m**.

  All of these meet IRC's 3.0 m 2W aisle. Source: [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013).

### Inferences
- **How to read the three numbers** [E]:
  - **Mid (drawn)** is the design capacity. Use it as the system's nominal capacity.
  - **Low** is what a strict IRC 1.0 m layout would allow.
  - **High** reflects how students actually pack scooters, interleaving handlebars at about 0.6–0.7 m. Indian campus basements routinely exceed the drawn count at peak, often by spilling into aisles.
- **ECS view of B-1** [E]: 49 cars + 122 × 0.25 = **≈ 80 ECS**. At IRC's 32 m²/ECS, that needs about 2,560 m². This is close to B-1's estimated net parking area of about 2,500 m² (see section 5), so the drawn count is internally consistent.
- **W1 access is unclear** [I]:
  - A wall at x ≈ 20 m separates W1 from the ramp.
  - The stair core closes the west end.
  - The C0 row sits between W1 and the north aisle.
  - Riders may reach W1 through the ~1.4 m gap between C0 bays 4 and 5, which is partly blocked by a pillar, or through empty car bays.
  - If W1 has a single access point, a **chokepoint in/out counter** would count it better than a row camera.

### Gaps
- No citable NBC 2016 Part 3 primary text was reachable. Secondary sites disagree: one gives a 1.0 × 2.0 m 2W bay, another 1.25 m² per scooter. I did not use them. The binding Gujarat sizes are in CGDCR Part III; only Part II was read here.
- Actual peak 2W counts per row are needed to choose between the low, mid and high numbers.

---

## 4. Ramps, circulation and counting lines

### Takeaway
- The basement has **two straight two-way ramps (one lane each way)** on the north side:
  - **Ground ↔ B-1:** NE corner, about **8.4 m wide**, about 21 m long inside the footprint. It exits through the east façade.
  - **B-1 ↔ B-2:** NW–centre, about **8.1 m wide** (6.9 m at the services shafts), about **30 m long**, average gradient about 12% (≈ 1:8).
- **Cars and two-wheelers share both ramps**; no separate 2W ramp is drawn.
- The colleague's two green lines form a correct cordon for B-1, and the "to B2" line alone fully determines B-2's totals. I recommend moving or duplicating the counting lines onto flat landings.

### Cited Findings
All items are measured from the drawings [M] unless marked otherwise.

- **Ground ↔ B-1 ramp.**
  - Its B-1-level foot is at x ≈ 75.5 m (the apex of the drawn wedge).
  - It runs east to the façade at 96.5 m and lies between the north wall (y 0.3) and the W3 wall (y 8.4).
  - Lane arrows: **"To Ground"** in the north lane eastbound; **"From Ground"** in the south lane westbound.
  - The green **"to Ground"** line is at x ≈ **83.5 m**, about 8 m up the slope, and spans both lanes.

  Sources: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf); [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013).
- **B-1 ↔ B-2 ramp.**
  - It occupies x ≈ 20.3–50.6, y 0.3–8.4.
  - Lane arrows: **"From B-2"** in the north lane eastbound; **"To B-2"** in the south lane westbound.
  - The green **"to B2"** line is at x ≈ **26.6 m**, about 6 m from the ramp's B-2-level end.

  Source: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf).
- **Which end of the B1↔B2 ramp is at which level.** The B-2 plan answers this:
  - a "break line" is drawn at x ≈ 40 m;
  - **two rows of 2W parking (17 + 17) sit under the ramp** from x ≈ 36 to 51 m;
  - the ramp outline continues dashed (overhead) over them.

  So the ramp is high (at B-1 level) at its **east end, x ≈ 51 m**, and reaches B-2 at its **west end, x ≈ 20 m** [M]/[I]. Source: [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **Circulation.** Dash-dot arrows show a **one-way clockwise loop** around C1+C2 [M]:
  - north aisle eastbound;
  - down the C2/C3 gap aisle, about 4.6 m wide;
  - south aisle westbound, about 5.9 m to the bikes;
  - up the west end aisle, about 4.6 m.

  The aisle north of C3 (lift lobby to C3, about 5.2–7.2 m) is a **cul-de-sac with a drawn U-turn** at the east end. B-1 traffic joins the ramp spine at the junction around x ≈ 51–66 m. Source: [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013).
- **Where the ramp meets the street.** The ground-floor plan shows the ramp void in the NE corner of the building. It opens to a curved driveway on the east and north ("Delivery Area"). Directly south of it is **"G.10 – BMS / Security Centre / Hub Room 68 sqm"**, next to the "UPS/Battery Room" and the "Main LT Panel" service block [P]. Source: [ArchDaily ground-floor plan](https://images.adsttc.com/media/images/6474/8988/3d39/be5c/ba41/28d1/large_jpg/001-ground-floor-plan-3.jpg?1685359006).
- **Security Centre in the section.** Cross-section 1 also labels a "Security Centre" on the level above the "Food Street/Cafeteria" [P]. Source: [ArchDaily cross-section 1](https://images.adsttc.com/media/images/6474/8992/3d39/be5c/ba41/28d6/large_jpg/08-cross-section-1-10.jpg?1685359007).
- **IRC design standards for multi-storey car parks** (§6.3.3, p.24) [R]:
  - ramp gradient **1 in 10 generally, 1 in 8 for very short ramps**;
  - ramp traffic lane width **3.75 m**;
  - inside curve radius **7 m**;
  - clear height **2.1 m**.

  Source: [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf).
- **CGDCR ramp clearance.** Ramps leading to a basement must keep a **4.5 m clear stretch** for fire equipment (Reg. 6.15(17)) [R]. Source: [CGDCR 2017 Part II, p.36](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf).

### Inferences
- **Lane widths** [E]: two lanes in about 6.9–8.4 m gives roughly **3.5–4.2 m per lane**, consistent with IRC's 3.75 m. The schematic arrows are too close together to measure lane centrelines.
- **Gradients** [E]:
  - **B-1 → B-2:** about 3.7 m over about 30.3 m ≈ **12% (≈ 1:8.2)**. This is at IRC's "very short ramp" limit.
  - **Ground ramp:** about 3.3–4.0 m of rise in about 21 m inside the footprint would be 1:5–1:6.4. That is too steep, so the ramp probably runs out beyond the east façade, or the road there is lower than the plinth. It **cannot be resolved from the drawings**.
- **Counting maths** [I]:
  - **B-1 occupancy** (per class: 2W and 4W) = net in across the "to Ground" line − net in across the "to B2" line.
  - **B-2 occupancy** = net in across the "to B2" line. **B-2 has only one vehicular entrance**, so its per-class totals are fully determined by one line. That is the strongest available handle on **two-wheeler totals**, which bay cameras cannot give precisely.
  - Because every line sees mixed 2W and 4W traffic in both directions, each line needs a **direction-aware, class-aware tracker** (4 counters per line). Typical errors to design for: 2W overtaking cars, two 2W side by side, pedestrians walking on the ramp.
- **Where to put the lines** [E]:
  - The colleague's "to B2" line sits on the slope near the B-2 end, where the ramp surface is about 2.9 m below B-1's floor. A camera there would hang from the ground-floor slab about 6 m above the ramp, which is awkward to install over live traffic.
  - Better: count **B1↔B2 at the ramp head on B-1** (flat floor, x ≈ 47–50 m) and **again at the ramp foot on B-2** (x ≈ 15–20 m). Two independent counters on the same flow let disagreements raise alarms.
  - Keep the **Ground line** on the ramp's lower third (x ≈ 78–84 m), where the lanes are channelled. Mount its camera on the B-1 ceiling at the ramp foot (x ≈ 72–74 m), looking east up-ramp.
- **Where the computer and display go** [I]: G.10 (BMS / Security / Hub Room) is immediately next to the ramp mouth. It is the most likely home of the DVR/NVR and network hub, and therefore the natural place for the edge PC and the gate-board controller, with short cable runs to the ramp cameras.

### Gaps
- Actual ramp gradients, where the Ground ramp meets the road, and where the guard or gate stands.
- Which "Security Centre" (ground-floor G.10 or the upper-level room in the section) holds the DVR.
- Whether pedestrians use the ramps.

---

## 5. Regulation cross-check: CGDCR 2017 parking requirement vs the drawn capacity

### Takeaway
- Under Gujarat CGDCR 2017, a college or university building must provide **parking area equal to 40% of its total utilised FSI**, plus **10% visitors parking**, with **at least 50% of required parking for cars**. "Parking area" includes driveways and aisles but excludes ramps.
- For UC's 20,880 m² this implies about **5,500–8,350 m²** of parking area, depending on whether the 20,880 m² includes the basements. That is roughly **172–260 ECS**.
- The drawn basements provide about **172 ECS** (96 cars + 304 2W) on about 5,000 m² net. This matches the low end of the requirement.
- The first-round "120 cars + 400 2W" (220 ECS) would need about 7,000 m², which is **the entire gross area of both basements including plant rooms and ramps**. It is not plausible.

### Cited Findings
- **CGDCR Table 6.44** (Reg. 6.15 "Parking", Part II, pp.34–35), row 6 "Educational" [R]:
  - "c. Colleges and coaching classes – 40% of the Total Utilised FSI";
  - visitors' parking **10%**;
  - "d. Facility for drop-off and pick-up shall be provided within the premise".

  For comparison, **Institutional = 50% (+20% visitors)** and **Assembly-1,2&3 = 50% (+20%)**. Source: [CGDCR 2017 Part II (RMC copy)](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf).
- **Notes to Reg. 6.15** [R]:
  - (4) 50% of visitors' parking at ground level;
  - (5) "**50% of all required parking shall be provided for cars**";
  - (6) "Parking area includes parking space, driveway and aisles but excludes approach road, vehicular lift and vehicular ramps".

  Source: [CGDCR 2017 Part II, p.35](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf).
- **Use class.** CGDCR use class **EDU2** = "College, Polytechnic, University and ancillary use" [R]. Source: [CGDCR 2017 Part II](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf).
- **FSI treatment of basements** [R]:
  - Reg. 6.3.2(2): basement parking area is **not counted** towards FSI.
  - Reg. 6.8.4(1): permitted basement uses include **A.C. plant, sewage treatment plant, water tank**.
  - Reg. 6.8.4(4): in parking basements, other uses are allowed only on basement level 1, up to 25% of its area, and count towards FSI.

  Source: [CGDCR 2017 Part II, pp.~20, 31](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf).
- **Official Ahmedabad copy.** The Ahmedabad Municipal Corporation hosts the same Part II notification. My fetch of it failed with a TLS certificate error, so I used Rajkot Municipal Corporation's copy. Source: [AMC copy](https://ahmedabadcity.gov.in/Uploads/FormsFonts/Town%20Development%20Department%20(B.P.S.P.)/Final_Notification_CGDCR_2017_PART_II_PLANNING_REGULATION_min.pdf).
- **IRC guidance (advisory, not binding in Gujarat)** [R]:
  - Table 7.1 (p.39) for educational buildings in cities over 50 lakh population: **2 ECS per 100 m²** of built-up area.
  - p.33: conventional multi-level parking takes **32 m²/ECS**.

  Source: [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf).

### Inferences
**Required parking area** [E]:

| Scenario | Utilised FSI | 40% (Educational) | 50% (if classed Assembly/Institutional) | ECS at 32 m²/ECS (40% case) |
|---|---|---|---|---|
| A: 20,880 m² includes both basements (about 7,070 m² gross). FSI ≈ 20,880 − 7,070 + basement non-parking uses (~1,000 m²) | about 13,800–15,100 m² | about **5,500–6,000 m²** | about 6,900–7,550 m² | **about 172–188** |
| B: 20,880 m² is FSI area only | 20,880 m² | **about 8,350 m²** | about 10,440 m² | about 261 |
| IRC advisory (2 ECS/100 m²) | 20,880 m² | – | – | about 418 |

**Provided net basement parking area** [E]: about **5,000 m²** (±10%).
- B-1: about 3,470 m² inside the walls, less about 950 m² (chiller plant 158–198, lift lobby about 100, 4 stair cores about 195, shafts about 40, ramps about 420), leaving **≈ 2,500 m²**.
- B-2: about 3,470 m², less about 925 m² (STP and tanks about 165, NE fire tanks, pumps and RO about 270, lifts about 125, stairs about 195, shafts about 40, low end of ramp about 130), leaving **≈ 2,550 m²**.

**Comparison** [E]:
- **Drawn capacity:** 96 cars + 304 2W × 0.25 = **172 ECS**. On about 5,000 m² that is about 29 m²/ECS, inside IRC's 20–36 m² per car.
- **Car share:** cars make up about 56% of ECS, consistent with CGDCR's "50% for cars".
- **Verdict:** the drawn capacity sits right at the Scenario-A requirement. This supports the drawn numbers and rules out "120 + 400".
- **Classification:** under Scenario B, or a 50% Assembly/Institutional classification, the basements alone would fall short, implying surface parking elsewhere on the campus. Weak inference: UC was likely approved as Educational/EDU2.

### Gaps
- UC's approved FSI and area statement (Form 6A) and its use classification are not public. Ask the Estate office for the approved area statement.
- CGDCR has been amended since 2017. I did not verify whether Table 6.44 changed.
- CGDCR Part III (performance regulations: bay, aisle and ramp sizes) was not read.

---

## 6. Proposed sensing layout: cameras per zone, likely blind bays, ramp cameras, where per-bay sensors are needed

### Takeaway
- **Principle:** look **across** each aisle at the row on the far side. Mount at 2.8–3.0 m, stand off about 7–8 m, stay within about ±40–45° of perpendicular, with one camera per 10.8 m structural span (one 4-bay group plus the adjacent single).
- Seen this way, every car bay on both levels is visible without column or vehicle occlusion:

  | Per level | Car-bay cameras | 2W count cameras | Ramp cameras |
  |---|---|---|---|
  | B-1 | ~12–13 | ~8–10 | 2 |
  | B-2 | ~12–13 | ~9–10 | 1–2 |

- Per-bay sensors are only a fallback, for at most about 8–16 of the 96 car bays, mainly the pocket and C0-type bays.
- Two-wheelers stay **count-only**: per-row counts from cameras, with precise per-floor totals from the ramp lines.

### Cited Findings
- **Clear height.** Clear height to the slab soffit is about 3.4–3.5 m (B-1) and about 3.35–3.45 m (B-2) [M]. Source: [ArchDaily cross-section 1](https://images.adsttc.com/media/images/6474/8992/3d39/be5c/ba41/28d6/large_jpg/08-cross-section-1-10.jpg?1685359007).
- **Regulatory minimum.** At least 2.8 m to the beam or slab soffit [R]. Source: [CGDCR 2017 Part II, Reg. 6.8.3](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf).
- **Aisle and standoff geometry, B-1** [M]:
  - north aisle 7.9 m (W2 or C0 front at y 10.7 to C-row front at y 18.6);
  - aisle in front of the lift lobby 5.2 m (y 13.4 to 18.6);
  - south aisle 5.9 m (C-row front at y 28.6 to bike front at y 34.3);
  - C3 pocket 4.7 m;
  - end aisles 4.6 m.

  B-2 has the same grid. Its north aisle is also about 7.9 m, and its C3-equivalent pocket is about 5.7 m. Sources: [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013); [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **Colleague's assumptions** [P]:
  - one 8 GB desktop handles 10–20 streams at 1–2 fps;
  - extra cameras cost ₹3,000–8,000 each;
  - when unsure, report **occupied, never free**.

  Source: [Colleague PDF pp.4–5](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf).

### Inferences
**Geometry check** [E]. Assume a camera at h = 2.9 m with a 2.8 mm lens (about 100° horizontal field of view) and a standoff of D = 7.7 m:
- A ±40° fan covers about **13 m** of row, which is one 10.8 m span plus its single bay.
- Downward angle to the bay-front bumper is about 17°. To a 1.5 m car roof it is about 10°.
- If a tall SUV protrudes 0.5 m past the bay line, at 40° it hides only about 0.4 m of the neighbouring 2.5 m bay. Roofs stay visible.
- Aisle traffic and pedestrians cause **brief** occlusions. Handle them with temporal filtering and the fail-safe "occupied" rule.
- Viewing **along** an aisle (typical security-camera placement) only reliably separates about 3–5 bays per side before tall vehicles hide the bays behind them.

**(a) Car-bay cameras, B-1** [E]

| ID | Mount (x, y in m; h 2.8–3.0 m) | Looks | Bays covered | Standoff D | Worst angle |
|---|---|---|---|---|---|
| B1-N0 | C1 front round column or ceiling, x≈12, y≈18.4 | N | C0 1–5 (x 5.1–19.1) | 7.7 m | ~42° |
| B1-N1 | C0 front / ceiling, x≈12, y≈10.9 | S | C1-N 4-group + single 16.5–19.1 | 7.7 m | ~42° |
| B1-N2 | W2 pillar or ramp wall, x≈25.5, y≈10.9 | S | C1-N 4-group 20.4–30.5 (+ single 16.5–19.1 as overlap) | 7.7 m | ~33–46° |
| B1-N3 | W2 pillar, x≈40, y≈10.9 | S | C1-N single 31.8–34.4 + C2-N 4-group 35.7–45.8 | 7.7 m | ~42° |
| B1-N4 | ceiling at the junction, x≈54.3, y≈11 | S | C2-N single 47.4–49.9 + 4-group 51.1–61.1 | 7.6 m | ~42° |
| B1-N5a/b | lift-lobby south wall, x≈68.5 and ≈74.5, y≈13.4 | S | C3-N 4-group 66.4–76.4 | **5.2 m** | ~35° (2 cameras because of the short standoff) |
| B1-N6 | W3 front or ceiling, x≈84.7, y≈11 | S | C3-N single 77.8–80.4 + 4-group 81.6–91.6 | 7.6 m | ~42° |
| B1-N7 | W3 front or ceiling, x≈93, y≈11 | S | C3-N single 93.0–95.5 (+ overlap) | 7.6 m | ~25° |
| B1-S1 | south wall above W4, x≈12, y≈36.2 | N | C1-S 4-group + single 16.5–19.1 | 7.7 m | ~42° |
| B1-S2 | south wall above W5, x≈36, y≈36.2 | N | C1-S single 31.8–34.4 + C2-S 4-group west half | 7.7 m | ~40° |
| B1-S3 | south wall above W5, x≈45, y≈36.2 | N | C2-S 4-group + single 47.4–49.9 | 7.7 m | ~35° |
| B1-P1 | south wall (W5 east segment), x≈71.4, y≈36.2 | N | C3 south-facing 4 (66.4–76.4) | 6.7 m | ~37° |

Total: **13 cameras for 49 bays.** Cameras can be trimmed to about 11 once a coverage survey shows that existing cameras already cover some spans.

**(a) Car-bay cameras, B-2** [E]
- **Same grid and positions** for C1, C2 and C3 (16 + 14 + 14). Mount the north-side cameras on:
  - the south-of-ramp 2W row front (y ≈ 10.7);
  - the lift-lobby wall (x ≈ 66–77);
  - the NE plant-room wall (y ≈ 10.9).
- There is **no C0 in the NW**. Instead, **B2-C0 = 3 bays on the north wall at x ≈ 53.4–60.9, y 0.5–5.4**, facing south into an open area west of the lift lobby. Cover them with one camera at about x 57, y 12 (D ≈ 6.6 m, ~30°).
- The B2-C3 pocket is 5.7 m, so one camera on the south wall at x ≈ 71 covers it.
- Total: about **13 cameras for 47 bays**.

**(b) Bays likely blind from existing ceiling CCTV** [I]. I assume typical security placement: ramps, lift lobbies, stair doors, a few cameras looking along aisles.
1. **Middle-of-row bays on the long north rows.** These are 29 bays per level spread over about 91 m, and an along-aisle view resolves only the first 3–5 per side.
2. **North-row bays behind the stair cores and the chiller plant room** when viewed from the south aisle: C1-N 20.4–30.5, C2-N 51.1–61.1, C3-N 81.6–95.5. That is 13 bays per level.
3. **C3 south-facing pocket bays.** 4 per level, off the circulation route.
4. **C0** (B-1, 5 bays) and **B2-C0** (3 bays). These are north-wall bays facing an aisle that an along-aisle camera sees edge-on.
5. **Single bays flanked by round columns**: C1/C2/C3 singles, about 9 per level.
6. **Bays in front of the lift lobby** (C2-east and C3-west), because the aisle there is only 5.2 m.

The colleague's step 1 (coverage survey) should grade every bay against this list first.

**(c) Ramp cameras for direction-aware counting** [E]

| ID | Mount | View | Counting lines |
|---|---|---|---|
| B1-R1 (Ground ramp) | B-1 ceiling at the ramp foot, x≈72–74, y≈4 | East, up the ramp | Paired virtual lines at x≈80 and 84 (around the colleague's line), across both lanes; classes 2W/4W |
| B1-R2 (B1↔B2 head) | B-1 ceiling at the junction, x≈53–55, y≈4 | West, down the ramp | Paired lines at x≈46–49 on the ramp head |
| B2-R3 (B1↔B2 foot, redundant) | B-2 ceiling, x≈14–17, y≈4 | East, up the ramp | Lines at x≈18–22. Independent cross-check of R2; mismatch raises an alarm |
| Optional R0 | Ramp mouth outside the east façade (GF, next to G.10) | – | Campus-side entry/exit count for the gate board |

**(d) Where per-bay sensors would be needed if cameras can't see** [E]
- **First candidates:**
  - the C3 pocket bays: 4 on B-1 and 4 on B-2, if the south-wall mounts are blocked by shafts, tanks or services, or parked 2W occlude them;
  - **B1-C0**: 5 bays;
  - **B2-C0**: 3 bays, next to the ramp landing and plant doors.
- **Second line:** column-flanked single bays (about 5 per level) if the coverage survey grades them "partly seen". The fix is usually to move the camera, not add sensors.
- **Total ceiling:** about **16 to 26 of 96 car bays**, expected **≤ 16**.
- **Two-wheelers: no per-place sensors.** That would mean about 300 sensors at a 0.85 m pitch.

**Two-wheeler counting (count-only)** [E]
- **Across-the-aisle cameras on the C-block front edges, looking out at the 2W rows:**
  - B1-W2: 2 cameras at x ≈ 27 and 42, looking north from y 18.4;
  - B1-W3: 1 camera at x ≈ 88;
  - B1-W4/W5: one camera per 10.2 m segment (5), looking south from y 28.8, D ≈ 5.5 m.
- **B1-W1:** 1–2 cameras on C0's back, or a single chokepoint counter if W1 has one access point.
- **B2 under-ramp pocket (34 places, headroom only 1.6–3.4 m):** best handled as a **chokepoint in/out counter at its single east opening (x ≈ 51 m)**. Reset or reconcile it nightly when the basement is empty, to bound drift.
- **What is precise and what is not:** precise per-floor 2W totals come from the ramp lines (B-2's single entrance makes B-2 exact; B-1 = Ground net − B2 net). Per-row 2W numbers are a guide, not a guarantee.

**ASCII sketch, B-1** (north up; not to scale; ▼ and ▲ mark camera facing; R = ramp camera)

```
x(m)  0    5        20                      51        61   66      76  81       96.6
y=0   +==|=========|========================|=========|====|=======|===|=========+
      |ST| W1 2W 16| RAMP B1<->B2 (~8m) R2▶ | junction|LIFT LOBBY | RAMP->GROUND R1▶ (exit E)
      |ST|..aisle..| <To B-2  From B-2>     | curves  |(61-81)    | <From G   To G>   |
      |ST| C0 cars5| W2 2W 31  [green "to B2" @26.6]   [green "to Ground" @83.5] W3 2W 15
y=10.7|--| ▼N1 ▲N0 |▼N2        ▼N3           ▼N4  ▼N5a ▼N5b(y13.4)  ▼N6      ▼N7  |
      |^ |      NORTH AISLE ~7.9 m  ===> one-way east ===>     cul-de-sac + U-turn  |
y=18.6|^ o C1-N[4]o[1]o[4]o[1] o C2-N[4]o[1]o[4] o  |v| C3-N[4]o[1]o[4]o[1]      |
      |^   C1-S[4] [1][STAIR][1]  C2-S[4] [1][STAIR] |v| C3-S[4] [ CHILLER ~158m2 ] ST|
y=28.6|^ <=== SOUTH AISLE ~5.9 m one-way west <===  |v|  pocket ~4.7 m            ST|
y=34.3| ▲S1 W4 2W 24      ▲S2 ▲S3  W5 2W 36           ▲P1     | shafts/tanks     |
y=36.6+==========================================================================+
  (2W count cameras: on the C-block edges, looking out at W2/W3 (north) and W4/W5 (south))
```

### Gaps
- Existing camera positions, models and DVR/NVR are unknown. The camera inventory from IT/Security, which the colleague's PDF already asks for, is the critical input.
- Basement light levels (lux) and whether cameras would need IR.
- Mounting points through the MEP services.
- Whether PoE switches and power exist in the basement. The colleague assumed "no cabling through the basement", which only holds if existing cameras suffice.

---

## 7. B-2: full layout (ArchDaily plan) and what must be confirmed on site

### Takeaway
- **B-2 has the same 96.5 × 36.5 m footprint and the same structural grid as B-1.**
- **47 drawn car bays:** C0 3, C1 16, C2 14, C3 14.
- **182 drawn two-wheeler places** in six natural groups, matching the colleague's "W1–W6 in B-2".
- The NE and SE corners are plant rooms:
  - fire tanks, raw/treated water tanks, water-supply and fire pump rooms, RO plant;
  - the **STP Plant Room** with UF, HVAC make-up, gardening and filter-feed tanks.
- B-2's only vehicle access is the B1↔B2 ramp, which lands at the **west** end (x ≈ 20 m).
- The coverage auditor's B-2 car count (about 47) is confirmed. Their 2W estimate (about 130–150) is **low by about 30–50**; the difference is mostly the under-ramp rows and the bikes drawn in front of shafts.

### Cited Findings
All items are measured from or printed on the [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).

- **Car zones** [M]. Zone names are my proposal, aligned with the colleague's B-1 naming.
  - **B2-C0, 3 bays:** north wall, x ≈ 53.4–60.9, y 0.5–5.4, facing south. It sits where B-1 has the ramp junction.
  - **B2-C1, 16 bays:** 10 north + 6 south, with a stair core in the south row. Same as B1-C1.
  - **B2-C2, 14 bays:** 9 + 5, with a stair core and a double column. Same as B1-C2.
  - **B2-C3, 14 bays:** 10 north + 4 south-facing. The **STP Plant Room** and tanks sit where B-1 has the chiller room. The pocket in front of the south-facing bays is about **5.7 m**.
- **Two-wheeler groups** [M]. Names are my proposal; ranges are [E].

  | Group | Location | Drawn | Low / High |
  |---|---|---|---|
  | B2-W1 (NW) | 12 along the north wall (x 5.1–15.3) + 8 rotated in a stack along the NW stair (x 4.8–7.0, y 4.1–10.9) | **20** | 16 / 23 |
  | B2-W2 (south of ramp) | 3 + 12 + 3 + 12 + 4 between pillars, x 16.6–49.7, y ≈ 8.4–10.7 | **34** | 28 / 41 |
  | B2-W3 (NE, by the lift lobby) | 4 in front of a services shaft + 7 on the north wall + 7 north of the lift lobby, x ≈ 61–71 | **18** | 13 / 21 |
  | B2-W4 (south wall, west) | 4 + 12 + 2 + 12 + 2, x 0.7–33.7. Bikes are drawn in front of the shallow shafts | **32** | 25 / 36 |
  | B2-W5 (south wall, east) | 12 + 4 + 12 + 4 + 12, x 35.4–76.1 | **44** | 36 / 50 |
  | B2-W6 (under the ramp) | 2 × 17 facing a middle aisle, x ≈ 36.3–50.6, y ≈ 1–8 | **34** | 28 / 40 |
  | **B-2 total** | | **182** | **146 / 211** |

- **B-2 plant rooms** [P]:
  - NE: "FIRE TANK-1", "FIRE TANK-2", "TREATED WATER TANK", "RAW WATER TANK", "PUMP ROOM FOR WATER SUPPLY PUMPS & RO PLANT LVL.=−7000", "PUMP ROOM FOR FIRE FIGHTING PUMPS LVL.=−7000", "RO PLANT". The Ground ramp's outline is drawn dashed above them.
  - SE: "STP Plant Room", "HVAC Make up water tank", "UF Permeate Tank / Flushing Water tank", "UF Feed tank", "Gardening Water Tank", "Filter Feed Tank".
  - B-1's SE room is "B1.1 – Chiller Plant Room 198sqm".

  Sources: [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001); [ArchDaily B-1 plan](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013).
- **B-2 circulation** [M]:
  - the ramp lands at the west end, with lanes "To B1" eastbound (up) and "To B-2" westbound (down);
  - curves at x ≈ 10–14 m drop into the same clockwise loop around C1+C2;
  - the C3 aisle is again a cul-de-sac with a U-turn.

  Source: [ArchDaily B-2 plan](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **Under-ramp headroom.** The ramp rises about 3.7 m over about 30 m from x ≈ 20 to 51, so under-ramp headroom is about **1.6 m at x 36 to about 3.4 m at x 51** [E/I], before slab thickness.

### Inferences
- **Same footprint and grid.** The C1–C3 camera plan carries over directly from B-1. B-2's extra work is the 3-bay B2-C0, the under-ramp pocket (chokepoint counter), and the NW 2W stack next to the ramp landing [I].
- **B-2 counting is the most precise part of the system.** One entrance means B-2's per-class totals come straight from the B1↔B2 ramp line(s), so B-2's 2W total can be exact even though its rows are count-only [I].
- **Mixing at the ramp landing.** The NW 2W places (B2-W1) and the ramp landing share space, so expect pedestrian and 2W clutter near the B-2 foot-of-ramp counting line. Put the B2-R3 line on the ramp itself (x ≈ 18–22) rather than on the landing [E].

### Gaps: what must be confirmed on site (both levels)
1. **As-built striping and counts per zone**, especially:
   - the C3 pocket bays and B2-C0;
   - whether the B-2 under-ramp rows exist and are used, given the low headroom;
   - informal parking in the cul-de-sacs and aisles.
2. **Peak 2W density per row.** This decides between the low, mid and high figures.
3. **How riders reach B1-W1**, and whether W1 and the B-2 under-ramp pocket each have a single access point (for chokepoint counting).
4. **Clear height under beams, ducts and sprinklers** in each aisle at the proposed camera points, plus lighting levels.
5. **Existing CCTV inventory:** positions, models, DVR/NVR location (G.10 BMS/Security/Hub Room?) and RTSP/ONVIF availability.
6. **Ramp details:** gradients, where the Ground ramp meets the road, where the guard and gate are, and whether pedestrians use the ramps.
7. **The colleague's B-2 zone names (W1–W6, C0–C3)**, to align with the mapping proposed here.
8. **Whether service vehicles (STP, plant maintenance) cross the counting lines**, and **whether the basement is empty at night**, which would allow drift resets.
9. **The chiller-room "198 sqm" label vs about 158 m² measured**, which tells us whether the drawings are as-built.

---

## 8. Committed position

### Takeaway
**Best-estimate capacities.** These are design-drawing counts [M]; ranges are [E].

| Level | Car bays (drawn → plausible as-built) | 2W places (low / **mid = drawn** / high) |
|---|---|---|
| B-1 | **49** (45–49) | 99 / **122** / 144 |
| B-2 | **47** (44–47) | 146 / **182** / 211 |
| **UC total** | **96** (89–96) | 245 / **304** / 355 |

- **Replace** the first-round assumption of "120 car + 400 2W" with **96 car + about 300 2W**.
- Size cloud, app and edge loads for up to about 100 cars and up to about 360 2W.
- Use **mid** as the gate-board capacity until the site count confirms or replaces it.

**Basement dimensions:** about **96.6 m × 36.6 m per level, about 3,540 m² gross and about 2,500 m² net parking per level** [M/E]. Floor-to-floor is about 3.9–4.0 m from ground to B-1 and about 3.7 m from B-1 to B-2. Clear height to the soffit is about 3.35–3.5 m. Assume camera mounts at 2.8–3.0 m.

**Sensing layout** [E]:
- about 12–13 across-the-aisle bay cameras per level, plus about 8–10 2W count cameras per level;
- 3 ramp counters: Ground line, B1↔B2 head and B1↔B2 foot;
- per-bay sensors only as a fallback for at most about 16 car bays;
- 2W precision comes from the ramp counts (exact per floor); rows stay count-only.

### Cited Findings
- **Car counts** are identical across two independent images (the colleague's 1470 px and ArchDaily's 2000 px) and agree with the coverage auditor (49 and 47). Sources: [Colleague PDF p.4](file:///C:/Users/Naman%20Sinha/Downloads/Live%20parking%20availability%20for%20the%20UC%20basement.pdf); [ArchDaily B-1](https://images.adsttc.com/media/images/6474/8998/3d39/be5c/ba41/28d8/large_jpg/06-basement-1-floor-plan-8.jpg?1685359013); [ArchDaily B-2](https://images.adsttc.com/media/images/6474/898c/3d39/be5c/ba41/28d4/large_jpg/07-basement-2-floor-plan-9.jpg?1685359001).
- **The regulation cross-check is consistent.** CGDCR requires 40% of utilised FSI for colleges, with 50% for cars [R], and the drawn total is about 172 ECS on about 5,000 m². Sources: [CGDCR 2017 Part II, Table 6.44](https://www.rmc.gov.in/rmcwebsite/docs/All_TPS/TP_35/CGDCR_2017_PART_2_PLANNING_REGULATIONS.pdf); [IRC:SP:12-2015](https://law.resource.org/pub/in/bis/irc/irc.gov.in.sp.012.2015.pdf).

### Inferences
**Confidence**
- **High:** car counts on the drawings, overall dimensions, ramp positions and circulation.
- **Medium-high:** drawn 2W counts. B-1 is ±2 because of label and pillar ambiguity. B-2 is ±4 because the under-ramp and shaft-front rows were counted at 2000 px.
- **Medium:** heights (schematic publication section) and the regulation cross-check (FSI basis unknown).
- **Low–medium:** real-world 2W capacity, ramp gradients, and every statement about existing CCTV, which is entirely unknown.

**What would overturn these numbers**
1. **A site count** showing re-striped or removed bays, or 2W parked in car bays or aisles at peak. As-built always beats drawings.
2. **Drawings found to be design-stage**, for example if the chiller-room label or the B-2 under-ramp rows are not as built.
3. **The colleague's own B-2 plan** differing from ArchDaily's.
4. **An approved area statement** showing a different use class or FSI, which would move the regulation band.
5. **A camera survey** showing that services force mounting heights below about 2.6 m. That would shrink camera coverage and push more bays toward per-bay sensors.

### Gaps
- No primary NBC 2016 text was reached.
- The CGDCR Part III bay and aisle dimensions and the current amended Table 6.44 were not checked.
- The existing CCTV inventory and the as-built condition both need the site visit and IT/Security, as already listed in `pending.md`.
