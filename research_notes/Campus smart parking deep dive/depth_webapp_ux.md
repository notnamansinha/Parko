# Web-app UX and product design for the AU live-parking system (depth note, audit locus L6, web-app half)

Covers students (2W), faculty (cars), guards and admins. The aim is a precise, fast, trustworthy and scalable app.
Written 2026-11-28. Scope: the **web app** half of audit locus L6 ("Gate board, in-basement signage and web-app UX").
The gate-board engineering is covered elsewhere. This note covers only how the app must agree with the board.

Provenance tags used on every finding:
- **[PR]** peer-reviewed or scholarly record (abstract read via the OpenAlex or Semantic Scholar API, or the full text).
- **[PRE]** preprint (arXiv).
- **[STD]** standard or official documentation (W3C, WHATWG, WebKit, MDN, Google developer docs, Government of India).
- **[OPR]** operator or agency report (SFMTA, universities).
- **[VEN]** vendor or consultant.
- **[SEC]** secondary source, news or aggregator.
- **[SNIP]** seen only in a search-engine result summary; the page itself was not opened. Lower confidence; verify before quoting in the final report.
- **[CALC]** my own computation (script in scratchpad).
- **[C]** the colleague's PDF.
- **[INF]** my inference.

Verbatim quotes are under 15 words and in quotation marks.

---

## Q0. Method, inputs and provenance (how this was researched)

### Takeaway
I followed a scholarly-first pass: OpenAlex API, then Semantic Scholar API for abstracts. Next came official docs (WHATWG HTML, W3C WCAG 2.2, WebKit, MDN, web.dev, Google), then operator reports and product pages. I ran three adversarial searches.

Reddit could not be reached by any route:
- `old.reddit.com` JSON returned non-JSON.
- WebFetch refused `old.reddit.com`.
- The search tool refused the `reddit.com` domain.

Forum-style evidence therefore comes from review aggregators and consultant write-ups. The web-search budget ran out near the end, so several "verify" items are listed as gaps rather than resolved.

### Cited Findings
- **Project inputs read:**
  - query.md (re-read before finishing).
  - CONTEXT.md.
  - audit_evidence.md: C14 (herding conflict), C19 (board/app disagreement), C11 (latency), D.6 (L6 brief).
  - audit_coverage.md: gap 16 "No UI/UX at all"; P4 "not engaged".
  - backend_architecture.md: Q5 SSE limits, Q8 seq/snapshot recovery, Q9 auth/`hd` claim.
  - The colleague's PDF page 2 mock-up.
- **Colleague mock [C]** (PDF p.2, "LIVE OUTPUT · Section B1-C2 · Cars"):
  - Nine tiles C2-1…C2-9: red = occupied, green = free, plus one grey tile labelled "not covered".
  - Legend: "free (4) / occupied (5) / not covered (1)".
  - Footer: "Updated 5 s ago · section total: 4 free of 9 monitored".
  - The camera photo beside it shows a readable plate. That photo must be redacted before anything is published, as CONTEXT.md already flags.
- **Adversarial searches run** (≥2 required):
  1. "parking app showed open space but full when arrived everyone same spot".
  2. "parking guidance information causes congestion drivers converge same car park study".
  3. "parking guidance system green light occupied spot inaccurate complaints garage sensors wrong".
  4. A Reddit retry via old.reddit JSON (blocked).

  Results are folded into Q1, Q2 and Q6.

### Inferences
- [INF] The evidence base is strong on theory and simulation of information-induced competition, and on accessibility and PWA platform rules.
- [INF] It is weak on field measurements of herding at campus scale. The design therefore treats the anti-herding features as pilot hypotheses with metrics, not settled facts.

### Gaps
- No Reddit or first-hand forum threads could be retrieved. User-complaint evidence is from Trustpilot and App Store snippets [SNIP] and a consultant article [VEN].
- The web-search quota was exhausted before these could be checked:
  - Xiao, Lou & Frisby (2018, TR-B) abstract.
  - Caicedo (2010, TR-D) results.
  - Weinberger et al. (2020, TR-C) cruising numbers.
  - CarPlay's parking category.

---

## Q1. Herding / the "last space" problem: when does showing exact free bays cause racing, and how do we give exact location without it?

### Takeaway
The colleague's worry is real, but it is **conditional**. Theory and simulation consistently show that when many drivers see the same free resource, they over-compete for it. Some studies find search time can get *worse*, not better. This happens precisely when:
- free spaces are few (occupancy above roughly 85–90 %);
- many informed drivers decide at the same time;
- the information is far ahead of arrival.

At moderate occupancy, real-time information reduces cruising (Seattle: −27.9 % cruising time). The lead's "exact location" and the colleague's "counts first" are therefore not opposites. The evidence supports this design:
- show exact confirmed-free bays (the lead's requirement);
- make *decisions* on counts and headroom at level, zone and site, never "go to bay X";
- add damping and spreading when counts are low;
- leave the in-vehicle job to the boards.

### Cited Findings

**Theory: over-competition and "less is more" [PR]**
- **Kokolaki, Karaliopoulos & Stavrakakis (IEEE T-VT 2013), game-theoretic analysis.**
  - With complete information, "drivers tend to overcompete for the on-street parking space", which gives redundant cruising.
  - The inefficiency can be eased by "systematic manipulation of the information that is announced".
  - "counterintuitive less-is-more effects emerge".
  - [Leveraging Information in Parking Assistance Systems](https://doi.org/10.1109/tvt.2013.2269015) [PR, abstract via OpenAlex].
  - Same group, LNCS 2014: [On the Efficiency of Information-Assisted Search for Parking Space](https://doi.org/10.1007/978-3-642-54140-7_5) [PR, TLDR only].
- **Delot et al. (Mobile Information Systems 2013).** In a competitive context, "it is crucial not to communicate that resource to each driver". Otherwise drivers waste time racing for one space, of which "only one of them would be fulfilled" — [Sharing with Caution](https://doi.org/10.1155/2013/703830) [PR].
- **Ayala, Wolfson et al. (ACM SIGSPATIAL 2011; IEEE MDM 2012).** While driving, "travelers are better suited being guided to a particular and ideal parking slot" than choosing from a map Their incomplete-information algorithms "outperform even algorithms with complete information in some cases" — [Parking slot assignment games](https://doi.org/10.1145/2093973.2094014); [Parking in Competitive Settings: A Gravitational Approach](https://doi.org/10.1109/mdm.2012.44) [PR].
- **Reservation-based Smart Parking System (IEEE INFOCOM workshops 2011).** Even when free spaces are known, "many vehicles may pursue very limited parking spaces" — [A Reservation-based Smart Parking System](https://doi.org/10.1109/infcomw.2011.5928901) [PR].
- **Analogue from route guidance (J. Adv. Transp. 2017).**
  - A "concentration phenomenon" is mitigated "when only a fraction of drivers are informed".
  - "adverse effects due to concentration rise out from the excessive informed drivers".
  - An optimal penetration rate exists.
  - [Connected vehicle environment and optimal penetration rate](https://doi.org/10.1155/2017/2697678) [PR].

**Simulation: information without coordination [PRE] [PR]**
- **Hemmatpour, Dogani & Laoutaris (arXiv 2508.19979, SIGSPATIAL '25), data-driven Madrid simulation, peak 09:00–17:00.**
  - In uncoordinated "everyone goes to the nearest displayed free spot" mode, app users searched **19.24 min**, against 17.83 min for uninformed drivers.
  - App users' success was **34.25 %** against 38.63 %. Showing everyone the same free spots made app users slightly *worse off*.
  - Coordinated assignment with a probabilistic competitor model cut app users to **6.69 min**.
  - Quote: "multiple participants may target the same spot, resulting in conflicts".
  - [Reducing Street Parking Search Time via Smart Assignment Strategies](https://arxiv.org/html/2508.19979v1) [PRE, fetched].
- **Wu, Balkumar, Luo, Hampshire & Saigal (arXiv 1611.04845, U. Michigan).**
  - They cite Tasseron et al.: at 90–95 % occupancy, cruise time "does not decrease significantly and may also increase".
  - They cite Wahle et al.: broadcasting real-time information to too many drivers "can negatively affect system performance".
  - [An Evaluation of Information Sharing Parking Guidance Policies](https://arxiv.org/html/1611.04845) [PRE; secondary citation of Tasseron and Wahle].
- **Stochastic Poisson game (TR-B 2016).** A decentralized coordinated mechanism "significantly reduces cruise vehicles" compared with greedy strategies. A "least cruise first" strategy that uses real-time open-spot information beats "nearest first" — [Stochastic Poisson game for an online decentralized and coordinated parking mechanism](https://doi.org/10.1016/j.trb.2016.02.006) [PR; machine-generated TLDR from Semantic Scholar, abstract withheld].
- **Geng & Cassandras (IEEE T-ITS 2013), assign-and-reserve system.**
  - It carries a "guarantee that there is no resource reservation conflict". It beats uncontrolled parking and "state-of-the-art guidance-based systems" on time-to-park.
  - It was simulated on part of the **Boston University campus** and implemented in a garage, with "a new light system scheme" to guarantee reservations.
  - [New "Smart Parking" System Based on Resource Allocation and Reservations](https://doi.org/10.1109/tits.2013.2252428); [ITSC 2011 version](https://doi.org/10.1109/itsc.2011.6082832) [PR].

**Field evidence: information helps at moderate occupancy, and uptake is modest [PR] [OPR]**
- **Seattle OpenPark, controlled field experiment with delivery drivers (Scientific Reports 2022).** With real-time curb availability, cruising time fell **27.9 %** and cruising distance **12.4 %** — [Providing curb availability information to delivery drivers reduces cruising](https://doi.org/10.1038/s41598-022-23987-z) [PR].
- **Thompson & Bonsall (Transport Reviews 1997), review of parking guidance and information (PGI) evidence.** "overall response levels to dynamic information are much lower than might be expected" — [Drivers' response to parking guidance and information systems](https://doi.org/10.1080/01441649708716974) [PR].
- **Uptake figures [SNIP].**
  - Matsuyama: under 20 % of drivers used PGI information — [TRID record](https://trid.trb.org/view/463106).
  - Southampton: about 8 % changed destination because of PGI — [Southampton eprint](https://eprints.soton.ac.uk/39382/1/39382.pdf).
- **SFpark (SFMTA 2014 evaluation summary, read from the PDF).**
  - Reported search time in pilot areas fell from **11:36 to 6:36 min (−43 %)**, against −13 % in control areas.
  - The share of time blocks were "too full" fell 16 % in pilots, while it rose 51 % in controls.
  - Double parking "increases dramatically as parking occupancy exceeds 80 percent".
  - Caveat from SFMTA itself: "pricing and information are critical factors, they were not the only variables".
  - The main lever was **demand-responsive pricing** toward 60–80 % occupancy, not the app.
  - [SFpark Pilot Project Evaluation Summary (June 2014)](https://www.sfmta.com/sites/default/files/reports-and-documents/2018/04/sfpark_eval_summary_2014.pdf) [OPR].
- **Millard-Ball, Weinberger & Hampshire (TR-A 2014).**
  - SFpark cut cruising by about half relative to control areas [SNIP] — [paper PDF](https://millardball.its.ucla.edu/wp-content/uploads/sites/22/2022/06/Millard-Ball_Weinberger_Hampshire_2014_Assessing_the_impacts_SFPark.pdf); [DOI](https://doi.org/10.1016/j.tra.2014.02.016).
  - Companion TRB 2013 abstract: the chance of finding a space tracks occupancy "until about 85%-90%", then "the system breaks down and the chances of finding a spot deteriorate rapidly". Hourly occupancy predicts finding a spot better than long averages — [TRB 92nd Annual Meeting paper (OpenAlex record)](https://api.openalex.org/works?search=Is%20the%20curb%2080%25%20full%20or%2020%25%20empty) [PR, abstract via OpenAlex].
- **Shoup (Transport Policy 2006).**
  - 16 cruising studies from 1927 to 2001 found 3.5–14 min to find a curb space, and 8–74 % of traffic cruising [SNIP].
  - Shoup later warned that the "30 %" figure is often misread [SNIP].
  - [EconPapers record](https://econpapers.repec.org/RePEc:eee:trapol:v:13:y:2006:i:6:p:479-486).
  - Weinberger, Millard-Ball & Hampshire (TR-C 2020), "Parking search caused congestion: Where's all the fuss?", argue cruising is acute only in some places [SNIP, numbers not read] — [preprint](https://millardball.its.ucla.edu/wp-content/uploads/sites/22/2022/06/Weinberger_Millard-Ball_Hampshire_2020_Parking_search_caused_congestion_fuss_preprint.pdf).

**Prediction and "likely available on arrival" [PR]**
- **Xiao, Lou & Frisby (TR-B 2018).** Title: "How likely am I to find parking? – A practical model-based framework for predicting parking availability". This is the canonical "probability on arrival" framing. Record verified; abstract not read — [DOI](https://doi.org/10.1016/j.trb.2018.04.001) [PR].
- **Kay et al. (CHI 2016), transit apps.** Discrete "quantile dotplots" let users reason about uncertain real-time predictions on phones. They "reduce the variance of probabilistic estimates by ~1.15 times" against density plots — [When (ish) is My Bus?](https://doi.org/10.1145/2858036.2858558) [PR].
- **Google Maps "parking difficulty".**
  - It shows **categorical** predicted labels such as "Limited parking", from a logistic-regression probability.
  - Ground truth was >100K crowdsourced answers to "How long did it take to find parking?".
  - It is not a real-time free-space count.
  - [Google Research blog, 3 Feb 2017](https://research.google/blog/using-machine-learning-to-predict-parking-difficulty/) [VEN, fetched].

**Adversarial: wrong "free" destroys trust [VEN] [SNIP]**
- **Walker Consultants (2020).**
  - Count-based guidance accuracy can decline to "around 85% over a 30-day period" without manual recounts. Single-space systems should hold >99.5 %.
  - Inaccurate signs lead parkers to distrust the system; operators then reset counts constantly or switch the system off.
  - [Modern Parking Guidance Systems Need Modern Accuracy Assessment Practices](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/) [VEN, fetched].
- **SpotHero reviews (Trustpilot).** Booked lots were "completely full" on arrival [SNIP] — [Trustpilot SpotHero](https://www.trustpilot.com/review/spothero.com?page=5).
- **RingGo help centre.** An app can show "no spaces" because only app-allocated spaces are counted [SNIP] — [RingGo help](https://help.myringgo.co.uk/hc/en-gb/articles/22439014757788-The-app-says-the-car-park-is-full-but-there-are-spaces-available).

### Inferences
- [INF] **When herding bites at UC.**
  - Racing for the "last space" needs three things together: (a) few free bays, (b) several drivers deciding on the same snapshot, (c) a lag between decision and arrival that is long relative to the refill rate.
  - At UC, (a) applies at the morning peak, when the app matters most. That is roughly 96 car bays (≈49 on B-1, ≈47 on B-2) for ~175–290 faculty, plus ~255–290 2W places for ~3,800 students (CONTEXT.md).
  - (c) is large for **pre-trip** use: people check the app 5–20 min before arriving.
  - (c) is small for **in-basement** use: seconds. But a phone shouldn't be used there (Q5); boards do that job.
  - Herding is therefore mainly a *pre-trip* problem. Pre-trip decisions should be made on **level, zone and site headroom plus a short-horizon prediction**, not on individual bays.
- [INF] **Worked illustration (assumptions, not data).**
  - Say 30 faculty cars arrive between 9:00 and 9:30 (1/min) and B-1 shows 3 free car bays at 9:10.
  - Anyone who checked the app in the previous ~10 min saw some version of "B-1 has a few free".
  - If 30–50 % of arrivals use the app, roughly 3–5 drivers aim at the same 3 bays. At least one will likely circle to B-2.
  - That costs ~1–2 min in a basement, not catastrophic, but it is exactly the "app was wrong" moment that erodes trust (Walker).
  - The pilot must measure arrival rate, app share and collisions, not assume them.
- [INF] **Resolution of the lead vs colleague tension.** Keep **both**. They serve different decisions:
  - **Counts (and headroom) decide.** Site, level and zone, before and at the gate.
  - **The exact map verifies and orients.** "Which bays on B-1 C2 are confirmed free right now, and for how long?" This is visible to everyone, which satisfies the lead.
  - The map is never turned into a per-driver instruction ("go to C2-4"). That instruction is the herding trigger in all the models above.
- [INF] **Mitigation menu, ranked by fit for an anonymous, barrier-less, no-plate campus.**
  1. **Counts first, headroom-ranked suggestion.** "Best bet: B-2 (9 free)". The suggestion is chosen by free count × probability of still free at arrival, not by "nearest free bay". Cheap, robust, matches Kokolaki's "less is more" and Delot's "don't tell everyone the same resource". **Adopt.**
  2. **Low-count damping.** When a zone or level has ≤2 free car bays, or ≥90 % occupancy:
     - the card says "2 free – likely taken before you arrive" and names the alternative with headroom;
     - the exact bays stay visible on the map, labelled with "free for 40 s".

     **Adopt.** The thresholds come from the 85–90 % breakdown (SFpark/TRB) and are tuned in the pilot.
  3. **Staggered (rotated) suggestions via anonymous intent.** An optional "I'm heading there" tap creates a random, location-free token that expires in ~10 min. Recent intents are subtracted from free counts *only when ranking suggestions*, so the next person is steered to the next-best zone. This is a lightweight version of coordinated assignment (Hemmatpour; Geng & Cassandras) without identity. **Pilot as an A/B experiment**: it is untested at this scale and relies on voluntary taps.
  4. **"Likely available on arrival" prediction.**
     - Once 4–8 weeks of data exist, show a separate, clearly labelled *pattern* strip, e.g. "Usually full by 9:40 on Mon" or "~70 % chance B-1 has a car space at 9:30".
     - Use discrete wording or dotplots (Kay 2016) and categorical labels (Google).
     - **Never colour a bay "free" on a prediction.** That would break the lead's precision rule.
     - **Adopt in phase 2.**
  5. **Hard holds / reservations.** **Reject for students and faculty.**
     - There are no barriers, plates or identities, so a hold can't be enforced, and an unenforced guarantee is the SpotHero-review failure mode.
     - Geng & Cassandras needed a light-based guarantee scheme.
     - Keep "Reserved" only as a **guard/admin-set** bay state (events, VIP, accessible bays).
  6. **Push alerts on single-bay events** ("a bay just freed"). **Reject.** It is the purest herding trigger: one resource broadcast to every subscriber.
- [INF] **Latency.** The "least latency" requirement matters most where the decision is seconds from the bay: the gate and floor boards. For pre-trip app use, a 5–15 s data age is irrelevant next to a 10–20 min trip; *prediction quality* matters more there. Present this to the lead as "latency budget for boards, freshness honesty for the app".
- [INF] **Students (2W).** UC's ~255–290 2W places against ~3,800 students means UC 2W will likely fill early. The dominant student need is **site-level diversion**: "UC 2W full → GICT".
  - Site-level herding (everyone diverts to GICT) is the risk.
  - The mitigation is honest GICT capacity: "not monitored yet" or a band. A fake number must not be shown.

### Gaps
- No field study of bay-level herding at a campus basement was found. All herding evidence is theory, simulation, or city-scale on-street parking.
- UC peak arrival rate, app adoption share and collision frequency are unknown. Measure them in the pilot: guard spot-checks plus app intent and arrival logs.
- Caicedo (TR-D 2010) and Xiao et al. (TR-B 2018) full results were not read (Elsevier abstracts withheld; search quota exhausted).

---

## Q2. Live floor-plan slot maps: rendering, state colours, freshness, and "not monitored"

### Takeaway
- **Rendering.** Render each level as **inline SVG** traced from the architect's plan: about 150–250 nodes per level, far below the point where SVG slows. Update bays by toggling a state class from SSE deltas; never re-render the map. Canvas, Leaflet or MapLibre add weight without benefit for a few hundred bays.
- **State encoding.** It must not rely on hue. The colleague's green/red tiles are nearly the same luminance; by my calculation they are ~1.1:1 and collapse to two olive-browns under deuteranopia. Use **light vs dark fills plus glyphs plus text**.
- **States.** Free (confirmed), Occupied, Leaving/confirming (counted as not free), Not monitored, Stale/unknown, Reserved/Closed (guard).
- **Freshness.** It must show *data age from the detector*, not page-refresh time.

### Cited Findings
- **SVG vs canvas thresholds.**
  - TU Dresden (2018 poster): SVG and Canvas perform "almost equally"; frame-rate loss began above ~400 graph nodes ≈ 8,000 graphical elements [SNIP] — [Horak 2018 poster](https://mt.inf.tu-dresden.de/cnt/uploads/Horak-2018-Graph-Performance-Poster.pdf).
  - yWorks warns that SVG DOM gets too big with "thousands of elements" on slower devices [SNIP] — [yWorks](https://www.yworks.com/blog/svg-canvas-webgl).
  - Boris Smus: SVG degrades with object count while canvas stays flat [SNIP] — [smus.com](https://smus.com/canvas-vs-svg-performance/).
- **Lighthouse DOM-size guidance.** It "Warns when the body element has more than ~800 nodes" and errors above ~1,400. Large DOMs make the browser "constantly recompute the position and styling of nodes" — [Chrome Lighthouse: DOM size](https://developer.chrome.com/docs/lighthouse/performance/dom-size) [STD].
- **WCAG 2.2 colour and contrast rules** — [WCAG 2.2](https://www.w3.org/TR/WCAG22/); [Understanding 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) [STD].
  - 1.4.1 Use of Color (A): "Color is not used as the only visual means of conveying information".
  - 1.4.11 Non-text Contrast (AA): graphics need "a contrast ratio of at least 3:1 against adjacent color(s)".
  - The Understanding doc's sufficient techniques for status are text (G14) and colour plus pattern (G111). Failure F81 is colour-only status.
- **Color Universal Design (Okabe & Ito).**
  - "Do not convey information in color only." Add line style, symbol shape or hatching.
  - Avoid red/green pairs and pairs of equal brightness.
  - "label elements of the graph on the graph itself" rather than with a separate key.
  - [jfly.uni-koeln.de/color](https://jfly.uni-koeln.de/color/) [STD-like academic guide].
- **Colour-vision deficiency in Indian males** [SNIP, PMC articles].
  - Typically ~2–6 %, with up to ~15 % in one Manipur population.
  - A 2018 review gives "2%–4% on average" for India, against a ~8 % global male figure.
  - [PMC4645753](https://pmc.ncbi.nlm.nih.gov/articles/PMC4645753); [PMC6016265](https://pmc.ncbi.nlm.nih.gov/articles/PMC6016265).
- **[CALC] Contrast and colour-blind simulation.**
  - Method: WCAG relative luminance; Machado-2009 severity-1.0 deutan/protan matrices. Script: `scratchpad/scripts/contrast.py`, `c2.py`.
  - Colleague-style green #2E7D4F vs red #C0392B (my approximation of the PDF render): **1.08:1** normal, 1.14:1 deutan.
  - Okabe-Ito bluish-green #009E73 vs vermillion #D55E00: **1.13:1** normal, 1.08:1 deutan. Hue-only pairs fail as state carriers.
  - Proposed **free = pale green fill #DFF3EA with dark-green #007A5A border and ✓ glyph** vs **occupied = dark slate #3C4650 fill with white car glyph**: **8.3:1** in normal, deutan and protan vision.
  - Free border vs white page: 5.3:1 (meets 1.4.11).
  - Dark-green label text #00513C on the pale fill: 8.1:1.
  - Not-monitored dashed outline #8A8A8A vs white: 3.45:1.
  - Reserved purple #7A3E9D vs white: 7.0:1. But reserved vs occupied is only 1.4:1, so Reserved **must** carry a lock glyph and outline pattern.
- **Colleague's honesty levels [C] / CONTEXT.md.** "exact slots / section counts / not monitored (grey, never guessed)". Fail-safe: "when unsure → report occupied, never free". The mock's "4 free of 9 monitored" phrasing is a good model.
- **UW–Madison hospital garages (2025).**
  - Per-stall lights: green open, red occupied, other colours for ADA, reserved and EV.
  - LED boards show counts and point drivers to areas with openings.
  - The article claims a "23–44%" reduction in search time without naming a source.
  - [UW Transportation Services, 16 May 2025](https://transportation.wisc.edu/2025/05/16/parking-guidance-uw-hospital/) [OPR].
- **Delhi T3 MLCP vendor page** [SNIP]. The control-room "Space Availability Display System" uses yellow for available and red for occupied. Conventions vary even among vendors — [trafficinfratech](https://trafficinfratech.com/terminal3_guiding_to_park/2).

### Inferences
- [INF] **Floor plans.**
  - Trace each level once (CAD/PDF to SVG; Inkscape is fine) into a normalised coordinate system.
  - Each bay is a `<g id="UC-B1-C2-04" data-zone="UC-B1-C2" data-type="car">` with a polygon and a text label.
  - 2W rows are single polygons with a count badge.
  - Ship one SVG per level (~10–30 KB gzipped, estimate), cached by the service worker.
  - B-1 holds ≈49 car bays, 5 2W rows, zone outlines, ramps, the lift core and labels: roughly 150–250 elements, ≤1/3 of Lighthouse's warning level.
  - Pinch-zoom via CSS transform, plus **+/− and "fit" buttons** (WCAG 2.5.7).
  - The same geometry feeds the admin's camera-polygon editor and the guard console, so there is one source of truth for bay IDs.
- [INF] **State model.** Every rendered element has exactly one of the following states:

  | State | Counts as free? | Visual (light theme) | Text / ARIA |
  |---|---|---|---|
  | **Free (confirmed)** | Yes | Pale-green fill, dark-green 2 px border, ✓ glyph | "C2-4 free · confirmed 35 s ago" |
  | **Occupied** | No | Dark-slate fill, white car glyph | "C2-4 occupied" |
  | **Leaving / confirming** (vehicle gone, confirmation window running) | **No** | Dark-slate fill with a white diagonal-stripe overlay and a ⧗ glyph | "C2-4 – vehicle leaving, confirming" |
  | **Not monitored** (camera cannot see; structural) | No (excluded from denominator) | White fill, grey dashed outline, eye-slash glyph | "C2-10 not monitored – we never guess" |
  | **Stale / unknown** (detector or edge silent beyond threshold) | **No** | Whole level desaturated, cross-hatch, banner | "No live data since 10:42" |
  | **Reserved / Closed** (guard override) | No | White fill, purple solid outline, lock or ⛔ glyph | "C0-1 reserved until 14:00 (event)" |
  | **Accessible bay** (attribute, combinable) | – | Wheelchair badge corner | "accessible bay" |

  Dark theme: invert the scheme (free = dark-green fill with light ✓; occupied = near-black with grey car). Keep the glyphs.
- [INF] **2W rows.** Show the **count** and the word "count" ("W3 · 4 places"). Fill the row polygon in proportion, with the number printed on it. Never draw individual bike slots unless they are both marked and sensed; this is the colleague's "bikes hide bikes" honesty level 2. If the row count is from ramp/row estimation, label it accordingly.
- [INF] **Freshness indicator** (fixes the ambiguity in "Updated 5 s ago").
  - Show the age of the **newest detector heartbeat for that level**, in server time, corrected for client clock skew using the snapshot's server timestamp.
  - Three tiers, to be tuned to the measured heartbeat:
    - **Live** (data age ≤15 s): "● Live · 4 s".
    - **Delayed** (15–60 s): amber "Delayed · 40 s".
    - **Not live** (>60 s, or the stream is down): free counts are replaced by "—". The map greys with hatch and a "Not live since 10:42" banner. Last-known values appear only in small text labelled "last known".
  - Under the "unknown is never free" rule, a stale screen must never show a green number.
- [INF] **"Not monitored" explanation.** Tapping a grey bay opens one sentence: "Our cameras can't see this bay, so we don't guess. It is never counted as free." Zone totals read "4 free of 9 monitored · 1 not monitored". The word for this state must be identical on the board, the app and the guard console. Pick "Not monitored"; the colleague uses both "not covered" and "not monitored".

### Gaps
- No mobile-specific SVG benchmark on low-end Android (2–3 GB RAM) was found. Test on a ~₹7–9k Android phone in the pilot: target first render under 1 s and a bay update under 50 ms.
- Colleague mock hex values were approximated from the rendered PDF image, not read from source files.
- The pale-fill vs white-page contrast is only 1.16:1, so the dark-green border carries the 3:1 non-text contrast. A designer must keep the border ≥2 px.

---

## Q3. PWA specifics: install, offline shell, realtime reconnection and gap recovery, web push, battery and data. Is a native app ever justified?

### Takeaway
A PWA is sufficient for every phase.
- **Realtime.** SSE over HTTP/2 with `id: <seq>`, Last-Event-ID resume, a ~15 s heartbeat comment, and snapshot refetch on gaps. Close the stream when the tab is hidden.
- **Offline.** The app shell, floor-plan SVGs and last snapshot are cached, but the snapshot is shown as "Not live".
- **Push** is for guards and admins (health alerts) and for opt-in, site-level public digests only.
  - iOS needs Home-Screen install on 16.4+ and a user gesture.
  - Android Chrome works without install.
- **Native** is justified only for an in-car display (Android Auto POI category) or background geofencing. Neither is needed now.

### Cited Findings
- **SSE spec** — [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html) [STD].
  - Reconnection waits "a delay equal to the reconnection time", which the `retry:` field can set.
  - `Last-Event-ID` "reports an EventSource object's last event ID string to the server".
  - Legacy proxies may "drop HTTP connections after a short timeout", so send a comment line "every 15 seconds or so".
  - A 204 response stops reconnection; a non-200 response or a wrong Content-Type fails the connection permanently.
- **SSE connection limit.** 6 per browser per domain over HTTP/1.1, ~100 streams over HTTP/2 — [MDN EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource), via backend_architecture.md Q5 [STD].
- **Seq/epoch recovery pattern** (Centrifugo): replay if history covers the gap, else `recovered:false`, then reload the snapshot — [Centrifugo history & recovery](https://centrifugal.dev/docs/server/history_and_recovery), via backend_architecture.md Q8 [VEN docs].
- **Page Visibility API** — [MDN Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API) [STD].
  - An app "doesn't want to poll the server for updates when the page isn't visible".
  - Browsers throttle background timers.
  - Tabs using **WebSockets are left unthrottled**, so a socket left open in the background keeps the radio and CPU busy unless the app closes it.
- **Push API.**
  - It needs an active service worker.
  - Waking a service worker for push "can result in increased resource usage, particularly of the battery".
  - Push is "Baseline: Widely available" since March 2023.
  - Firefox quotas apply to non-notification pushes.
  - [MDN Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) [STD].
- **iOS/iPadOS 16.4 web push** — [WebKit: Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) [STD].
  - "A web app that has been added to the Home Screen can request permission."
  - It must be "in response to direct user interaction".
  - The manifest `display` must be "standalone or fullscreen".
  - The Badging API is supported, and Focus modes apply.
- **Safari storage.**
  - Script-writable storage, including "Service Worker registrations and cache", is deleted after 7 days of Safari use without interaction with the site.
  - Home-Screen web apps "have their own counter of days of use".
  - [WebKit, 24 Mar 2020](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/) [STD].
- **Chrome install criteria.**
  - HTTPS.
  - A manifest with name, 192 and 512 px icons, `start_url` and a standalone-type `display`.
  - At least one click or tap and 30 s of viewing.
  - `beforeinstallprompt` enables a custom install button. The page says nothing about Safari, which has no install prompt event.
  - [web.dev: install criteria](https://web.dev/articles/install-criteria) [STD].
- **Android for Cars App Library.** Its approved categories include point-of-interest apps (parking, charging), with the `androidx.car.app.category.POI` identifier [SNIP] — [developer.android.com: other driving-related apps](https://developer.android.com/design/ui/cars/guides/app-types/other-apps); [Use the Android for Cars App Library](https://developer.android.com/training/cars/apps).
- **Backend context.** AU expects hundreds of concurrent users, with a 20k stress case. A single small Go fan-out hub (Centrifugo) or a Cloudflare DO handles that easily — backend_architecture.md Q5–Q6.

### Inferences
- [INF] **Realtime client protocol** (consistent with backend_architecture.md Q8):
  1. `GET /v1/sites/{site}/snapshot` returns `{seq, epoch, server_time, levels:[…], bays:[…]}`. It is CDN-cacheable for 1–2 s.
  2. Open `EventSource('/v1/sites/{site}/stream?from=seq')` over HTTP/2.
  3. Apply each delta only if `seq == last+1`. On a gap or epoch change, show "Updating…" (keep the current state, freshness pill amber), refetch the snapshot, then resume.
  4. The server sends `:hb` every 10–15 s; the client watchdog trips at 2.5× the heartbeat.
  5. On `visibilitychange → hidden`, close the stream. On visible, refetch the snapshot and reopen it.
  6. Reconnect with exponential backoff plus random jitter, so that a server restart does not cause a synchronised reconnect storm. Jitter is standard practice; I did not fetch a source.
  7. Subscribe only to the site(s) on screen.
- [INF] **Gap recovery UX.**
  - Never blank the screen and never animate counts during recovery.
  - Freeze the numbers, change the pill to "Reconnecting…", and after the "Not live" threshold, grey the free counts.
  - When the snapshot arrives, apply it silently and announce nothing unless a watched zone crossed a threshold (Q5).
- [INF] **Data and battery.** Rough estimates; verify in the pilot.
  - A heartbeat comment is ~5 bytes every 15 s; deltas are ~100–200 bytes per bay change.
  - At a busy peak (a few changes per minute per level), the stream is about **tens of KB per hour**.
  - The snapshot is ~5–15 KB, and the shell plus SVGs ~150–250 KB once.
  - Closing on hidden avoids background drain.
  - No polling is needed. Where SSE is blocked (some proxies), fall back to a 10 s snapshot poll **only while visible**.
- [INF] **Offline shell.**
  - The service worker precaches the shell, fonts and level SVGs, and uses stale-while-revalidate for the snapshot.
  - Opening offline (for example underground with no signal) shows the last snapshot under a full-width "Offline · last known 10:41 · not live" banner, with free counts replaced by "—".
  - On iOS non-installed Safari, expect the cache to be evicted after 7 days idle. That is acceptable, because the network path still works.
- [INF] **Install.**
  - Android: a custom "Install app" chip after the second visit (`beforeinstallprompt`).
  - iOS: a one-time sheet "Share → Add to Home Screen". Show it only to users who ask for alerts, since only installed iOS web apps can get push.
  - Installing is never required to see counts.
- [INF] **Push policy.**
  - **Guards and admins:** camera, edge or board offline; drift alarm (ramp count ≠ bay sum); a stale site for more than N minutes.
  - **Public, opt-in:** site-level state changes only, e.g. "UC 2W is full – GICT has space", rate-limited to ≤1 per site per 30 min. Also service notices.
  - **Never** "bay C2-4 just freed" (Q1).
  - Use VAPID web push directly from the backend, or FCM. No vendor lock-in is needed.
- [INF] **Native app.** Not justified for phases 1–3. It would become justified only if one of these held:
  - (a) the university wants an **Android Auto in-car** surface. That is the only lawful "while driving" display (POI category, templated and distraction-limited).
  - (b) background geofencing ("approaching campus – B-2 has space") is wanted. The web can't do it.
  - (c) iOS push uptake is critical and Home-Screen install friction proves fatal.

  A Capacitor/TWA wrapper of the same PWA is the cheap path if (c) happens.

### Gaps
- No fetched source on reconnect-jitter best practice. The SSE `retry` default is "a few seconds" and implementation-defined.
- CarPlay's parking-app category was not checked (search quota).
- Whether AU's proxy or Cloudflare path buffers SSE was not tested. That is an L7 item: tunnel test with 10–15 s heartbeats.
- Basement 4G/5G signal is unknown. It is a pending on-site check, and it decides whether in-basement app use is even possible.

---

## Q4. Audiences: student view, faculty view, guard app, admin dashboard; auth model

### Takeaway
One PWA, four roles, two auth tiers:
- **Public, no login:** students and faculty see counts, maps and site comparison.
- **Google sign-in** (validate the ID-token `hd` claim = `ahduni.edu.in` plus a role allowlist): guards and admins.

Students get a 2W-first, site-comparison view. Faculty get a car-first view with the exact bay map one tap away. Guards get a bay-override console with reasons and expiry, plus health alerts. Admins get history, peaks, turn-aways, accuracy audits, configuration and exports.

### Cited Findings
- **Google OIDC.** Restrict by validating the **`hd` claim** in the ID token. The `hd` request parameter only narrows the account picker. AU mail MX records point to Google Workspace — backend_architecture.md Q9, citing the [Google OpenID Connect reference](https://developers.google.com/identity/openid-connect/reference) [STD].
- **Roles proposed in backend Q9:**
  - public: anonymous, read-only, CDN-cached;
  - guard: SSO + allowlist, override events with author, reason, expiry and audit;
  - admin: config + health dashboards.
- **Colleague architecture [C].** The app "serves the guard screen and the public view" (PDF §4.1).
- **Audit C19.** The board reads the site-local MQTT broker while the app reads the core, so they "can then show different numbers, and no rule says which wins" (audit_evidence.md).
- **Walker Consultants.** Recommended audit practice:
  - spot-check red/green indicators at quiet and busy times;
  - photograph and record each wrong stall;
  - run physical counts every few days during commissioning;
  - track accuracy over time.

  [Walker](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/) [VEN].
- **Vendor and tender dashboards** commonly list a real-time occupancy dashboard with historical reporting, plus per-user access rights [SNIP] — [SWARCO parking guidance software](https://www.swarco.com/products/parking/parking-software/parking-guidance-software); [Birmingham Airport PGS requirement](https://www.flybirmingham.com/static/4e54bf5c1adefb094aad9763bc26e9e3/Parking-Guidance-System-Mimimum-Response-Requirement.pdf) (fetch failed: HTTP 508).
- **WCAG 3.3.8 Accessible Authentication (Minimum), AA.** A cognitive function test "is not required for any step in an authentication process" unless an alternative or mechanism exists — [W3C: What's new in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/) [STD].

### Inferences
- [INF] **Student view (default when "2-wheeler" is chosen; choice remembered in localStorage, no login).**
  - Site cards ranked by 2W headroom: UC B-1 (W1–W5), UC B-2 (W1–W6), GICT (later).
  - Per-row counts. A "Full" state with the nearest alternative.
  - A pattern strip ("UC 2W usually full by 9:15", phase 2).
  - Rules reminders (permit + helmet).
- [INF] **Faculty view ("Car").**
  - Level cards: B-1 and B-2 car counts by zone C0–C3, then the B-1/B-2 map one tap away with confirmed-free bays.
  - Reserved and accessible bays marked.
  - GICT car area when monitored.
  - No login is needed: occupancy is anonymous.
  - Optional "favourite zone" stored locally only.
- [INF] **Guard console** (phone or tablet at the UC Security Centre; Google sign-in plus allowlist).
  1. **Live mirror** of the gate board, showing *exactly* the numbers and seq the board shows, with board-online status.
  2. **Alerts inbox**: camera, edge and board heartbeats; drift (ramp counter vs bay sum); "bay occupied >12 h"; a "not monitored" share above the threshold. Pushed to the duty phone.
  3. **Bay sheet** (tap a bay):
     - Set **Reserved until…**, **Closed (maintenance/obstruction)** or **Blocked (wrongly parked 2W in car bay)**, each needing a reason and an expiry.
     - **Flag "detector wrong"** with a quick note or photo. The photo is optional; any plate in it must be blurred or discouraged.
     - Guards **cannot force "Free"** against a detector reading of occupied or unknown, which preserves the fail-safe. They can mark "verified empty" only when the detector also says free or leaving, which ends the confirmation window early.
  4. **Verification round mode**: walk a zone and tap ✓ or ✗ per bay. This is ground truth for accuracy metrics (Walker practice; the colleague's 15-minute ground-truth survey).
  5. Every action is an **override event** (author, time, reason, expiry). Overrides propagate to the **site broker first**, then the core, so the board and app agree (fixes C19).
- [INF] **Admin dashboard** (Google sign-in + admin role):
  - **Multi-site overview:** occupancy now, % time ≥90 % today, health.
  - **History:** occupancy by site, level and zone in 5-min bins.
  - **Peak analysis:** time-to-full by weekday; the share of each weekday's hours at ≥85/90 % (the SFpark/TRB breakdown band).
  - **Turn-aways** (Q8).
  - **Accuracy:** audit results, false-free incidents, mean confirmation latency.
  - **Overrides log.**
  - **Config editor:** site → level → zone → bay, upload and trace SVG, camera polygon mapping, thresholds.
  - **Exports:** CSV/Parquet of aggregated data, plus an open JSON feed of zone counts.
- [INF] **Auth details.**
  - Public endpoints are anonymous, cacheable and need no cookies.
  - Guard and admin sessions use short-lived tokens; server-side checks of the `hd` claim and allowlist; no student data stored.
  - Google sign-in satisfies WCAG 3.3.8, since there is no CAPTCHA and no transcription.
  - Confirm with AU IT whether Entra or Google is the sanctioned IdP (backend Q9 gap).

### Gaps
- No primary vendor manual showing override semantics was readable. The Hikvision PMS manual only showed its table of contents; the Birmingham PDF returned HTTP 508.
- Guard staffing, the device at the Security Centre, and whether guards use personal phones for push are unknown. Ask Security.
- The number of reserved and accessible car bays at UC is unknown (the audit flags the accessible-parking duty).

---

## Q5. Accessibility (WCAG 2.2 AA), languages (English/Gujarati/Hindi), glanceability and driving safety

### Takeaway
- **Accessibility.** Target WCAG 2.2 AA:
  - state never by colour alone;
  - 3:1 for state graphics, 4.5:1 for text;
  - ≥24×24 CSS px targets, so a **list view** is the accessible primary and the map is secondary at phone width;
  - zoom buttons instead of drag-only;
  - `role="status"` announcements only for threshold crossings;
  - a "pause live updates" toggle;
  - `lang` set per language.
- **Languages.** Ship English and Gujarati first, Hindi next. Keep bay and level codes (B1-C2-04) in Latin in every language so they match signage.
- **Driving safety.** In India, handheld devices while driving are allowed only for route navigation with a mounted device. The app is therefore designed as a **before-you-drive / passenger** tool, and the boards guide drivers.

### Cited Findings
- **WCAG 2.2 criteria** — [WCAG 2.2](https://www.w3.org/TR/WCAG22/); [What's new in 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/) [STD].
  - 1.4.3 (AA): text contrast "at least 4.5:1".
  - 1.4.10 Reflow (AA): "without requiring scrolling in two dimensions".
  - 2.5.7 Dragging Movements (AA): "can be achieved by a single pointer without dragging".
  - 2.5.8 Target Size (AA): "at least 24 by 24 CSS pixels".
  - 2.4.11 Focus Not Obscured (AA).
  - 3.1.1 Language of Page (A): "default human language of each web page can be programmatically determined".
  - 3.1.2 Language of Parts (AA).
  - 4.1.3 Status Messages (AA): messages "can be programmatically determined through role or properties".
  - 4.1.1 Parsing is obsolete and removed.
- **2.2.2 Pause, Stop, Hide.** It applies to auto-updating information. Its normative text was **not** extracted in my fetch; the requirement is from my knowledge of WCAG and must be checked against the spec.
- **India, Motor Vehicles (Driving) (Amendment) Regulations 2020 (GSR 586(E), 25 Sep 2020; in force 1 Oct 2020).**
  - Handheld devices while driving may be used solely for route navigation, with the device fixed on the dashboard, in a way that does not disturb the driver's concentration [SNIP + gazette copy listed, wording not verified verbatim].
  - Sources: [PIB release](https://pib.gov.in/PressReleasePage.aspx?PRID=1659408); [GSR 586(E) copy (ACMA)](https://www.acma.in/uploads/otherdocmanager/Final%20Notification-GSR%20586(E)-25Sept2020-DrivingRegulation2020.pdf).
  - A ₹1,000–5,000 fine figure appears in news reports but was not verified against the statute.
- **NHTSA visual-manual guidelines (2013, voluntary, in-vehicle devices).** Eyes-off-road should be limited "to two seconds at a time and twelve seconds total" [SNIP] — [US DOT release](https://www.transportation.gov/briefing-room/us-dot-releases-guidelines-minimize-vehicle-distractions); [Federal Register 2013-09883](https://regulations.justia.com/regulations/fedreg/2013/04/26/2013-09883.html).
- **SFMTA** assumes that "reducing circling by distracted drivers looking for parking" improves safety — [SFpark eval summary](https://www.sfmta.com/sites/default/files/reports-and-documents/2018/04/sfpark_eval_summary_2014.pdf) [OPR].

### Inferences
- [INF] **Map vs list at phone width.** On a 360 CSS-px screen, ~49 car bays across a level plan render well under 24 px each. The **zone list with bay chips** (each chip ≥44×44 px; 24 is the AA floor) is therefore the accessible default, and the SVG map is an enhancement with zoom.
  - Screen-reader users get a zone-by-zone table: "Zone C2: 4 free of 9 monitored; free bays C2-4, C2-6, C2-8, C2-9".
  - SVG bays get `role="img"` and `aria-label`; the map's container gets a text summary.
- [INF] **Live announcements.**
  - Do not put the whole board in `aria-live`; it would chatter at every bay change.
  - Announce via `role="status"` only when the user's **watched** level or zone crosses a threshold (e.g. "B-1 cars: now 2 free") or freshness changes ("Data delayed").
  - Provide "Pause live updates" (2.2.2) and respect `prefers-reduced-motion`: no count-up animations or pulsing.
- [INF] **Languages.**
  - All UI strings in English, Gujarati (ગુજરાતી) and Hindi (हिन्दी).
  - `lang` on `<html>` and on any mixed-language fragment.
  - Self-hosted subset fonts (Noto Sans Gujarati and Noto Sans Devanagari) so the app works offline.
  - State words come in short pairs: Free / ખાલી / खाली; Occupied / ભરેલું / भरा; Not monitored / નિરીક્ષણ નથી / निगरानी नहीं. These need a native-speaker review; they are my drafts.
  - Western Arabic digits everywhere, to match the board.
  - Bay codes stay Latin.
  - Test 30–40 % text expansion in cards.
  - The gate board should use the same two primary languages, so the board and app words are identical.
- [INF] **Glanceability and safety.**
  - The Home screen must answer "where should I go?" in **one glance without interaction**: the vehicle type is remembered and the recommendation card is at the top in ≥28 px numerals. That serves passengers and pre-trip checks.
  - No turn-by-turn navigation inside basements.
  - No "drive mode".
  - A permanent, short footer: "Don't use while driving – the boards at the gate show the same numbers."
  - No speed or geolocation sensing: it is privacy-invasive and unnecessary.
  - In-basement guidance belongs to floor boards at decision points (B-1 landing: "B-1 cars 2 · B-2 cars 9 ↓") and, if bought, per-bay LEDs.
  - The app's role underground is at most passenger or walking use (e.g. a student on foot looking for a 2W row, or faculty after parking).

### Gaps
- The exact text of 2.2.2 and the MV Act fine schedule were not verified (search quota).
- No Gujarati UX-copy guidance or localisation study for Indian transport apps was found. Plan a 5-person usability check with Gujarati-first users.
- Basement signal decides whether in-basement *walking* use is possible (pending site check).

---

## Q6. Lessons from existing apps and pages (Park+, ParkMobile, SpotHero, airports/malls, university garage pages)

### Takeaway
- **University pages** mostly show **one number per garage**: visitor spaces, or percent full. They often omit a timestamp and rarely explain outages. AU can beat this with freshness, honest "not monitored" and "not live" states, and per-zone detail.
- **Commercial apps** (SpotHero, ParkMobile, Park+) are **booking and payment** products whose "availability" is inventory, not sensed occupancy. Their worst reviews come from **guarantees that fail on arrival**, which argues against soft holds on an unenforced campus.
- No public live-slot pages for Delhi or Bengaluru airports were found.

### Cited Findings
- **Texas A&M "Live Garage Counts".**
  - "Live counts of available visitor spaces." One number per garage (e.g. CCG 176, PRG 237, three garages at 0).
  - **No timestamp, no colour, no disclaimer.**
  - A "0" is ambiguous between full and no data.
  - [transport.tamu.edu](https://transport.tamu.edu/parking/realtimestatus.aspx) [OPR, fetched].
- **Other university pages** [SNIP]:
  - **University of Arizona:** real-time hourly-space counts per garage — [parking.arizona.edu](https://parking.arizona.edu:443/parking/garages/garage-counts).
  - **UNLV "Park & Go":** real-time occupancy percentages — [UNLV announcement](https://unlv.edu/announcement/university-notifications/new-website-provides-parking-availability-campus-garages) (404 on fetch).
  - **UW–Madison:** live counts of open visitor stalls — [transportation.wisc.edu](https://transportation.wisc.edu/).
  - **Baylor:** a pin map of live counts, noting counts are not an indicator of permit availability — [Baylor garage counter map](https://baylor.edu/assets/index.php?id=988607).
  - **FGCU:** warned that "the availability number may not be accurate" during sensor repair — [FGCU garage availability](https://www.fgcu.edu/parkingservices/garage-availability); the data loads dynamically, and the note was seen only in the snippet.
  - **UMass Lowell:** counts come from gate entry and exit data — [UML news 2019](https://www.uml.edu/news/stories/2019/parking-spaces-app.aspx).
- **UC Davis.**
  - Event-specific "Return to Campus Live Parking Tracker" pages with fill percentages for the Quad, Pavilion and Gateway structures.
  - A separate **predictive** "Parking Impacts" page.
  - The JAPA real-time app covers only UC Davis Health lots.
  - [SNIP; tracker page returned 403] — [Parking Impacts](https://transportation.ucdavis.edu/impact); [tracker](https://transportation.ucdavis.edu/transportation-and-parking-impacts/jan-8-9-return-campus-live-parking-tracker); [JAPA](https://health.ucdavis.edu/parking/japa/).
- **No public live counts found** for **UCLA** (static visitor and rate info; PS18 closure notices), **UW Seattle** (2020 note on internal real-time tracking only) or **ASU** (a "near real-time" ASU Maps pilot announcement; the page 404'd) [SNIP]:
  - [UCLA visitors](https://www.transportation.ucla.edu/campus-parking/visitors)
  - [UW Transportation Services](https://transportation.uw.edu/node/651)
  - [ASU announcement](https://live-asu-uto-d9.ws.asu.edu/near-real-time-parking-information-now-available-asu-maps)
- **UW–Madison hospital garages:** per-stall green/red lights plus LED boards directing to areas with openings (Q2) [OPR].
- **SFpark:** real-time availability was published via LED screens at garages and the SFpark app, plus demand pricing [SNIP for channels] — [ITS JPO summary](https://www.itskrs.its.dot.gov/2015-b00983); [SFMTA evaluation](https://www.sfmta.com/node/16359).
- **Park+ (India).**
  - The current App Store listing: "Locate and book verified parking spaces near you"; FASTag recharge.
  - The listing makes **no real-time-availability claim**.
  - [App Store IN](https://apps.apple.com/in/app/park/id1244749178) [VEN, fetched].
  - Third-party reviews claim real-time availability at select locations, mostly Delhi NCR malls [SNIP, SEC, low reliability] — [Parksy review](https://www.parksy.com/blog/park-india-parking-review).
- **SpotHero (reservation model).** Reviews report reserved garages "completely full" on arrival [SNIP] — [Trustpilot](https://www.trustpilot.com/review/spothero.com?page=5).
- **ParkMobile.** At ASU and UCLA it appears as a **payment** channel, not an occupancy display [SNIP] — [ASU ParkMobile](https://cfo.asu.edu/parkmobile); [ParkMobile UCLA](https://parkmobile.io/parking/locations/ca/los-angeles-parking/destination/university-of-california-los-angeles).
- **Airports (India).**
  - No public live slot-availability page was found for Delhi T3 or Bengaluru.
  - A third-party BLR guide says availability "is not guaranteed to be accurate at the time of your arrival".
  - [SNIP] — [Delhi Police traffic parking page](https://traffic.delhipolice.gov.in/en/node/66); [indiaairport.com BLR](https://indiaairport.com/airports/bangalore/parking.htm).
- **Google Maps parking difficulty:** categorical prediction labels (Q1) [VEN].

### Inferences
- [INF] **Lessons to copy:**
  - one big number per site, readable at a glance (TAMU, Arizona);
  - an overflow suggestion ("Garage full? Park at the overflow lot", as FGCU does);
  - a prediction page kept separate from live data (UC Davis);
  - per-stall indicators and area-pointing boards for the final hundred metres (UW–Madison).
- [INF] **Lessons to beat:**
  - always timestamp the data;
  - distinguish **0 free** from **no data**;
  - publish an outage banner automatically from heartbeats rather than by hand;
  - show "of N monitored";
  - publish accuracy audits.

  These are cheap trust wins that most campus pages lack.
- [INF] **Do not adopt the reservation model** (SpotHero, Park+ booking). AU parking is free, permit-based, barrier-less and plate-less. A "reserved for you" promise is unenforceable and would reproduce the worst-review pattern.

### Gaps
- Live pages could not be rendered for UCF, FGCU, UNLV and SJSU (a JS-loaded spinner, a 404, or a certificate error). Their exact UI and disclaimers are unverified.
- No Indian mall or airport public live-slot web page was found. It may exist only in apps (Park+) or on in-venue boards.
- Reddit user sentiment about campus counters is unavailable (blocked).

---

## Q7. Multi-site navigation: campus map with per-site availability and directions

### Takeaway
- Use a **ranked list first, map second**, as with counts and the bay map.
- At AU all sites lie within ~500 m. What matters is the **vehicle entrance** (one-way gates, ramps), not the building centroid.
- "Directions" deep-links to Google Maps with the entrance coordinate. No API key is needed.
- Unmonitored sites (GICT open ground for now) appear with an honest "No live data" state, never a guessed number.

### Cited Findings
- **Google Maps URLs** — [Maps URLs: get started](https://developers.google.com/maps/documentation/urls/get-started) [STD].
  - Directions use `https://www.google.com/maps/dir/?api=1&destination=…&travelmode=…`.
  - "You don't need a Google API key to use Maps URLs."
  - `dir_action=navigate` starts navigation when the origin is near the user.
  - Links open the Google Maps app on Android and iOS when installed, otherwise the browser.
- **Site geometry** (CONTEXT.md):
  - UC ~23.03846, 72.55214;
  - GICT ~23.03734, 72.55212 (~124 m from UC);
  - SAS ~23.03757, 72.55361 (~180 m);
  - HL/BK ~345 m across a public road (BK identity unconfirmed);
  - GICT is unpaved open ground, with tree canopy hiding 2W from above.

### Inferences
- [INF] **Campus screen.**
  - The list of sites is sorted by headroom for the chosen vehicle type. Each card shows: site name; counts per level or area; a freshness pill; a walking-time hint to main buildings (static); and a **Directions** button using the *vehicle entrance* lat/lng.
  - Below the list sits a small static SVG campus diagram (not a slippy map), with site pins in the same light/dark-plus-glyph encoding. Tapping a pin selects its card.
  - Use OSM- or Google-derived outlines, traced once.
- [INF] **Herding across sites.** When UC 2W is full, recommend GICT only if GICT is monitored or has a known capacity band. Otherwise say "UC full · GICT: no live data (usually has space before 10:00)" once patterns exist. This avoids sending 200 students to an unknown lot.
- [INF] **Data model.** Each site needs: `entrance_points[]` (vehicle, pedestrian), `vehicle_types[]` and `monitoring_level` (exact / count / none) per area, so the UI renders honesty levels generically for UC, GICT, HL/BK and SAS without code changes.

### Gaps
- Vehicle entrance coordinates and one-way rules for each site are unknown; they are needed from the lead or Estates.
- Whether students may park 2W at SAS or HL/BK, and when, is unknown (CONTEXT.md lists SAS as closed to students).

---

## Q8. Analytics the university will want, without personal data

### Takeaway
The university will want occupancy over time, peaks, time-to-full, turn-aways, dwell and turnover, class mismatches (2W in car bays), system accuracy and latency, and app usage.

All of this can be built from **anonymous bay and ramp events**. But **per-bay histories of faculty car bays can re-identify individuals**, because habitual bay use plus timing points to a person. Keep public and exported data aggregated (zone level, ≥15-min bins), and keep per-bay sessions admin-only with short retention. Use cookieless, IP-truncated app analytics only.

### Cited Findings
- **DPDP Act s.2(t).** "Personal data" means data about an individual "identifiable by or in relation to such data" — backend_architecture.md Q9, citing [DPDPA s.2](https://dpdpa.com/dpdpa2023/chapter-1/section2.html) [STD/SEC].
- **Occupancy thresholds.**
  - SFpark targeted 60–80 % occupancy.
  - Double parking rises sharply above 80 %.
  - Finding a space breaks down above ~85–90 %.
  - Hourly averages predict this better than long-period averages.
  - [SFMTA eval summary](https://www.sfmta.com/sites/default/files/reports-and-documents/2018/04/sfpark_eval_summary_2014.pdf) [OPR]; [TRB 2013 abstract (OpenAlex)](https://api.openalex.org/works?search=Is%20the%20curb%2080%25%20full%20or%2020%25%20empty) [PR].
- **Accuracy tracking.** Count-based errors accumulate (to ~85 % in 30 days without recounts); single-space errors don't. Track accuracy over time with physical counts and spot-checks — [Walker](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/) [VEN].
- **Colleague [C].** Ramp counting lines exist at "to B2" and "to Ground" for totals and drift checks (CONTEXT.md §4).

### Inferences
- [INF] **Metric set.** All are derived from anonymous events.

  | Metric | Definition | Granularity shown |
  |---|---|---|
  | Occupancy % | occupied ÷ monitored, per class | site/level/zone, 5-min (admin), 15-min (export/public) |
  | Time-to-full | first time each weekday that a level/class reaches ≥95 % | per day |
  | Hours at ≥85 % / ≥90 % | share of operating hours in the breakdown band | per week |
  | Turn-aways (est.) | ramp entries followed by an exit within *X* min with no new bay occupancy on that level, plus entries while the board showed FULL | per day/hour |
  | Dwell and turnover | bay-session durations (anonymous) → distribution; sessions per bay per day | zone-level histograms |
  | Class mismatch | 2W detected in car bays; car in 2W rows | count per day |
  | Not-monitored share | not-monitored ÷ total bays | per level |
  | Accuracy | audit matches ÷ audited bays; **false-free incidents** (the critical KPI) | per audit round |
  | Freshness and latency | p50/p95 of event-to-server and server-to-client (anonymous client beacons) | per day |
  | Uptime | % time each camera, edge and board heartbeat was healthy | per device |
  | App usage | page views, installs, push opt-ins, "heading there" taps (cookieless) | per day |

- [INF] **Privacy rules.**
  1. No plates, no video, and no device IDs in analytics.
  2. Per-bay session history is admin-only and kept ~90 days, then rolled up to zone level. This guards the "identifiable in relation to" risk for faculty who habitually use the same bay.
  3. Public and open data are zone-level counts in ≥15-min bins.
  4. App analytics are self-hosted and cookieless (e.g. Umami or Plausible-style), with IPs truncated and no third-party trackers.
  5. Guard and admin audit logs are kept for accountability; they are personal data of staff and need a retention policy.
- [INF] **Turn-away estimation** needs the ramp counting lines plus level-level occupancy. Validate it against guard observation in the pilot before reporting it to management.

### Gaps
- No source on standard "turn-away" estimation from anonymous counts was found; the definition above is my proposal.
- The retention period should be confirmed with AU's legal/IT office (not legal advice).

---

## Q9. Committed position: recommended UX (screens, states, rules)

### Takeaway
**"Counts decide, the map verifies, the boards guide."**

The app shows the **exact location of confirmed-free bays** (meeting the lead's requirement), but every *recommendation* is made at the **zone, level and site** level, ranked by headroom and soon by probability on arrival. It never instructs a specific bay. When availability is low, it damps and spreads demand.

Precision comes from a strict state model:
- free only after confirmation;
- "leaving" is not free;
- unknown and stale are never free;
- not monitored is grey and never guessed.

Freshness is always shown as *detector data age*. The app, board and guard console read **one authority** and show identical numbers.

**Confidence:**
- **High:** the state model, honesty and freshness rules, accessibility rules, the PWA/SSE approach.
- **Medium:** counts-first plus low-count damping as the anti-herding core. Strong theory and simulation; no campus field data.
- **Low–medium:** anonymous "heading there" staggering. Novel and untested; run it as an A/B pilot.

### Cited Findings
Key evidence pointers (full citations in Q1–Q8):
- over-competition and "less is more" (Kokolaki 2013);
- don't tell everyone the same resource (Delot 2013);
- uncoordinated informed drivers do worse, coordinated assignment does far better (Hemmatpour 2025: 19.24 vs 6.69 min);
- information helps at moderate occupancy (Seattle −27.9 %);
- breakdown above 85–90 % occupancy (SFpark/TRB);
- trust collapses with wrong "free" (Walker);
- colour-only state fails WCAG 1.4.1, and the colleague mock is ~1.1:1 [CALC];
- SSE resume and heartbeat semantics (WHATWG);
- iOS push requires Home-Screen install (WebKit);
- driving rules (GSR 586(E), NHTSA).

### Inferences

**A. Product rules (normative for the build)**
1. **R-FREE:** A bay is "Free" only after the detector's confirmation window ends. During the window the state is "Leaving / confirming", which counts as **not free** everywhere.
2. **R-UNKNOWN:** If level data age exceeds the "Not live" threshold (start at 60 s; tune to heartbeat × 4), free counts become "—" and the map greys. A stale green number is never shown.
3. **R-AGE:** Freshness = server-time age of the newest detector heartbeat for that level, skew-corrected. Tiers: Live ≤15 s, Delayed 15–60 s, Not live >60 s (starting values).
4. **R-COUNTS-FIRST:** Home and site screens show counts and recommendations. Maps are one tap away and always available.
5. **R-NO-BAY-INSTRUCTION:** The app never tells a user to go to a specific bay. Suggestions name a site, level or zone.
6. **R-DAMP:** If a zone or level has ≤2 free car bays (or ≥90 % occupancy), the card says "N free – may be taken before you arrive" and names the best alternative. Exact bays remain visible with "free for Xs".
7. **R-PUSH:** No push on single-bay events. Public push is site-level only and rate-limited. Guard and admin push is for health.
8. **R-ONE-TRUTH:**
   - The board, app and guard console render the same `current_state` with the same `seq`.
   - Overrides are written to the site broker and the core, and an override is shown identically on all three.
   - The guard console displays the board's last-acknowledged seq.
9. **R-HONEST-DENOMINATOR:** Always "X free of Y monitored (Z not monitored)". The 2W rows are labelled "count".
10. **R-NO-FORCE-FREE:** Overrides can reserve, close or block. A guard cannot force "free" against a detector reading of occupied or unknown.
11. **R-A11Y:**
    - glyph + text + light/dark luminance for every state;
    - targets ≥44 px (the AA floor is 24);
    - list view as the accessible default;
    - zoom buttons;
    - status announcements only on watched-threshold crossings;
    - a pause-updates toggle;
    - `lang` set per language.
12. **R-SAFETY:** The footer always says "Don't use while driving – follow the boards". There is no in-basement turn-by-turn and no speed or location sensing.
13. **R-PRIVACY:** No login for public use. No cookies on public endpoints. Cookieless analytics. Per-bay history is admin-only with limited retention.

**B. Screens (wireframe-level)**

*P1 — Home "Where can I park?" (public, no login, the default route)*
```
┌──────────────────────────────────────┐
│ AU Parking        [EN|ગુ|हि]   ● Live 4s │
│ I'm parking a: [ 2-wheeler ]( Car )   │  ← remembered locally
├──────────────────────────────────────┤
│ BEST BET NOW                          │
│ UC · B-2 cars       9 free            │  ← headroom-ranked, ≥28px numerals
│ B-1 has 2 – likely gone by arrival    │  ← R-DAMP text
│ [See B-2]   [Directions ↗]            │
├──────────────────────────────────────┤
│ UC Basement     B-1  2   B-2  9   ▸  │  ← site cards, ranked
│ GICT            No live data yet  ▸  │  ← honest unmonitored state
│ (pattern) UC cars usually full 9:40 Mon │  ← phase 2, labelled "pattern"
├──────────────────────────────────────┤
│ ⚠ Don't use while driving – the gate │
│   board shows the same numbers.       │
└──────────────────────────────────────┘
```
States of the freshness pill:
- `● Live 4s` (dark text, green dot plus the word "Live");
- `◐ Delayed 40s` (amber text plus the word);
- `○ Not live since 10:42` (grey; all free counts become "—").

*P2 — Site detail (UC)*
- Tabs B-1 | B-2. Per level:
  - Cars: zone rows C0–C3 with "4 free of 9 monitored · 1 not monitored", each with a [Map] link.
  - 2-wheelers: rows W1–W5 (B-1) or W1–W6 (B-2) with "W3 · 4 places (count)".
- Footer: "How we know" link and "Last accuracy check: 14 Nov – 99.x % of bays matched" (admin-published).

*P3 — Level map (B-1)*
- An SVG plan (ramps, lift core, zone outlines) with bay tiles in the Q2 state encoding and 2W row polygons with count badges.
- Inline legend on the map: label tiles with ✓ / 🚗 / ⧗ / eye-slash / 🔒.
- Controls: [+] [−] [Fit] [List view].
- Below the map: "Confirmed free: C2-4 (free 2 min), C2-6 (40 s), C1-3 (5 min)". This is the lead's exact location, as text too.
- The R-DAMP banner when ≤2 free.

*P4 — Bay sheet (tap a bay)*
- "B1-C2-04 · Free · confirmed 10:41:07 (35 s ago) · monitored by camera B1-3".
- Not-monitored variant: "We can't see this bay, so we never guess. It's never counted as free."
- Reserved variant: "Reserved until 14:00 – Convocation (set by Security)".

*P5 — About / trust page*
- What each state means, and the confirmation window explained in one line.
- Privacy: no number plates, no video stored, no login.
- Latest accuracy audit.
- Contact Security.
- Install instructions (Android chip; iOS "Share → Add to Home Screen" sheet, shown when alerts are requested).

*G1 — Guard console (Google sign-in, `hd` + allowlist)*
- Tabs: [Live mirror] [Alerts (3)] [Bays] [Verify round].
- Live mirror: the board's numbers plus "Board online · seq 18342 acked 2 s ago".
- Alerts: "Camera B2-5 offline 4 min → zone B2-C3 now Not live"; "Drift: ramp count 51 vs bays 47 on B-1".
- Bay sheet actions: Reserve until… / Close / Block (2W in car bay) / Flag detector wrong. Each needs a reason and an expiry. There is no "force free".
- Verify round: zone checklist with ✓ / ✗ per bay. Results feed admin accuracy.

*A1 — Admin dashboard (Google sign-in, admin role)*
- **Overview:** all sites now, today's time-to-full, % hours ≥90 %, health.
- **History:** 5-min occupancy lines and a weekday×hour heatmap.
- **Peaks and turn-aways.**
- **Accuracy:** audits, false-free incidents with drill-down.
- **Latency:** p50/p95.
- **Overrides log.**
- **Config:** site/level/zone/bay editor, SVG upload and trace, thresholds.
- **Exports:** aggregated CSV/Parquet and an open zone-count JSON feed.

**C. Build and performance budget (starting targets, verify in pilot)**
- Shell + JS ≤150 KB gz.
- Level SVG ≤30 KB gz.
- Snapshot ≤15 KB.
- First meaningful render <2 s on a low-end Android over 4G; a bay update applied in <50 ms.
- Total DOM ≤800 nodes per screen (Lighthouse warning level).
- SSE over HTTP/2 with seq/epoch, a 15 s heartbeat, close-on-hidden, jittered backoff, and snapshot refetch on gaps.

**D. Pilot experiments that decide the open questions**
1. **Herding baseline.** For 2 weeks, log per-zone free counts at each faculty arrival and guard-observed "circled to another level" events. Compute collisions per 100 arrivals by occupancy band.
2. **A/B on R-DAMP and "heading there".** Alternate weeks; compare collisions, time-to-park (from ramp line to bay occupancy) and complaints.
3. **Freshness thresholds.** Measure heartbeat jitter and set Live/Delayed/Not-live at heartbeat × 2 / × 4.
4. **Accessibility.** A screen-reader pass (TalkBack, VoiceOver), a CVD simulation pass, and a 5-user Gujarati-first usability test.
5. **Basement signal.** Test 4G/5G and campus Wi-Fi in B-1 and B-2 at three points each.

### Gaps (what would overturn this position)
- **Car zones never exceed ~85 % occupancy at UC** (pilot data). Herding is then moot, and the faculty view can open directly on the bay map. That would be a reorder, not a redesign.
- **Collisions are rare even at ≥90 %** (e.g. arrivals are naturally spread by class timetables). Drop R-DAMP to a softer hint and drop the "heading there" feature.
- **The confirmation window has to be long** (>30 s) for an acceptable false-free rate. The app's exact map then lags the physical state, and per-bay LEDs or floor boards become the primary in-basement guidance. This strengthens "the boards guide".
- **Strong basement signal and real passenger use underground.** Add an in-basement "walking mode" (a large single-zone view).
- **AU IT mandates SSO for any campus app.** Move public views behind Google sign-in. This costs friction and makes the privacy story harder, but leaves the UX structure unchanged.
- **iOS dominates and alert demand is high, but install rates are low.** Wrap the PWA (Capacitor) for store distribution, or consider native for an Android Auto POI surface.
- **Evidence that showing bay-level free states publicly enables misuse** (e.g. "saving" bays with 2W or cones). Reduce public map granularity to zone level and keep exact bays for in-basement boards and LEDs.
