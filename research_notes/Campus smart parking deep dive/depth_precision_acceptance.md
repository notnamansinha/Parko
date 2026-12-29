# Precision contract, fail-safe logic and statistical acceptance testing (Locus L1)

Prepared 2026-11-28 for the "Campus smart parking deep dive". Scope: audit locus D.1 (L1), plus contradictions C1, C2, C3, C11 and C21 and weak claims W6, W10 and W14 from `audit_evidence.md`, plus the extra questions in the assignment brief. `query.md` was re-read before these notes were finalised. Every item below serves the lead's requirements: "free only after the vehicle has definitely left", "can't approx errors", "very least latency", exact slot for car and bike, gate board plus web app, cheaper than a vendor, multi-site, and no number plates.

**Evidence tags** follow the audit legend: [M] measured, [F] forum or anecdote, [V] vendor or operator claim, [S] seen only in a search snippet (page not read), [C] colleague's PDF, [E] estimate, [D] derived arithmetic, and [A] this note's own arithmetic or reading (verify before relying on it). This note adds **[O]**: an official, standard or owner requirement document, which states a requirement and measures nothing.

**Method notes.**
- **Searches.** Scholarly sources came first (OpenAlex API, arXiv API, PubMed, Project Euclid, NeurIPS, ICML). Official and agency documents came next (NIST e-Handbook, FDOT, Iowa DOT, ONVIF, IEC via secondaries), then consultant and vendor material, then news. Semantic Scholar returned HTTP 429 twice.
- **Reddit.** `old.reddit.com` cannot be fetched by this tool, and a `site:reddit.com` search returned no relevant thread. The outcome is recorded as required.
- **Adversarial searches** (4 run): "parking guidance system shows spaces available but garage full complaint", "ultrasonic parking guidance sensor false vacant problems motorcycle…", "TPIMS … reported available when full", and a vendor "99%… measured… audit methodology" query.
- **Search budget.** The shared web-search budget ran out near the end of the session. Two planned checks were not run, and both are listed under Gaps: an effective-sample-size citation and ASTM E2532.
- **Quoting.** Copyright policy limits verbatim quotes to essentially one, so load-bearing claims are paraphrased with **page or section pointers** for verification instead. The single verbatim quote is the Iowa TPIMS line in Q2.
- **Arithmetic.** All sample-size numbers were computed exactly for this note: a one-sided Clopper–Pearson bound by bisection on the binomial CDF, in pure Python with no packages. Wald SPRT boundaries use the NIST formulas.

---

## Q1. How should "precise, no approximation errors" be written as a measurable precision contract?

### Takeaway
"Can't approx errors" cannot be tested as written. It becomes testable when split into two kinds of promise:

- **Deterministic guarantees.** These can be made literally exact and proven by design and fault injection:
  - no stale "free" is ever displayed;
  - no "free" comes from an unhealthy camera;
  - no "free" appears before its confirmation window ends;
  - the board and the app always show the same state.
- **Statistical guarantees.** These can only be *bounded*, never proven to be zero:
  - false-free rate;
  - false-occupied (missed-free) rate;
  - latency percentiles;
  - per-floor count error;
  - grey share;
  - uptime.

The headline metric must be **false-free per free declaration**. Industry's "% accuracy per observation" hides exactly the error the lead cares about.

### Cited Findings
- **Event accuracy and time accuracy are separate metrics in practice.** The only independent, public, video-ground-truthed parking-sensor evaluation found (University of Florida for FDOT, Nov 2016) ran two separate tests:
  - *turnover accuracy*: whether each parking event (ingress or egress) is identified correctly;
  - *occupancy accuracy*: the percentage of time the reported space status is correct.

  Results [M] (Table 6, p. 28):
  - SENSIT: 1,073 events, 95.25% turnover accuracy, 97.36% occupancy accuracy over 134 h;
  - Sensys: 776 events, 97.94% turnover accuracy, 99.15% occupancy accuracy over 168 h;
  - CivicSmart: 488 events, 96.11% turnover accuracy, 97.20% occupancy accuracy over 112 h.

  Occupancy accuracy came out higher than event accuracy for every vendor. — [UFTI/FDOT BDV31-977-56, 2016, pp. 28–29](https://rosap.ntl.bts.gov/view/dot/31706) (PDF pp. 37–41 read)
- **FHWA material reflects the same split as targets** [S]: turnover accuracy 90% and occupancy accuracy 95%. — [FHWA Talking Freight, Sept 2018 (search extract; PDF not machine-readable)](https://www.fhwa.dot.gov/Planning/freight_planning/talking_freight/september_2018/talkingfreight9_19_18mt.pdf)
- **Walker frames accuracy per stall status, without a unit.** Walker's single-space benchmark is >99.5%, judged by comparing system-reported stall status with the status seen in stored stall images: first all stalls, then a statistically valid subset, with spot checks at idle and busy times. The article never says whether the unit is a stall-snapshot, an event or a time share, and it gives no confidence level. — [Walker Consultants, 27 Mar 2020 (read in full)](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/) [consultant; targets are the author's experience, no test data cited]
- **The first-round notes found no published false-free rate.** No paper or vendor reports false-free (shown free while occupied) separately from overall accuracy. — `research_notes/UC basement smart parking plan/occupancy_detection_tech.md`, lines 49 and 55; headline figures mislead, e.g. SJSU's 99.51% came from a validation set that was 93% empty patches ([par.nsf.gov 10092486](https://par.nsf.gov/servlets/purl/10092486)) [M, biased]
- **Systems that flag uncertainty already have an "unknown" state.** OcpDet, for example, discards up to ~20% of low-confidence predictions. — [arXiv 2208.08220](https://ar5iv.labs.arxiv.org/html/2208.08220) [M] (via first-round notes)
- **Operators already treat over-reporting free space as the costly direction.** A US DOT ITS lesson says over-counting available spaces frustrates patrons and costs credibility and revenue. — [ITS JPO Lessons Learned 2007-L00401](https://www.itskrs.its.dot.gov/2007-l00401) [S; page returned 403]

### Inferences
- **[A] Why per-observation accuracy is the wrong headline metric for UC.** Faculty cars dwell for hours. A system that reports every transition 5 minutes late still scores **97.5% "occupancy accuracy"**; at 1 minute late it scores 99.5%. Working: 3 transitions per bay per 10-hour day × 5 min = 15 min wrong out of 600 min = 2.5% error.
  - Conversely, a 30-second false "free" that sends a driver to an occupied bay barely moves a time-based score.
  - So the contract must count **events** (free declarations), not observations. This resolves the audit's complaint that the report "never states the unit of the ≥99.5% per observation gate" (§A.3.2).
- **[A] Proposed metric definitions.** These form the contract vocabulary, and each is directly measurable from logs plus DVR ground truth.

| # | Metric | Unit / definition | Why |
|---|---|---|---|
| M1 | **False-free rate (FFR)** | Wrong free declarations ÷ all free declarations shown to users. A declaration is wrong if the bay held a vehicle (any class, including a 2W in a car bay) at the declaration time t_d, or at any time while it stayed displayed free *without a new arrival after t_d* | The lead's core requirement, "free only after definitely left" |
| M1b | **Spontaneous false-free exposure** | Wrong frees per 1,000 *occupied bay-hours*, measured on bays known to be occupied throughout an interval | The cheap-to-measure component (Q4); catches flicker |
| M2 | **False-occupied / missed-free** | Share of truly-free bay-minutes shown occupied or grey, *excluding* the declared confirmation window | The cost of the fail-safe; protects usefulness |
| M3 | **Time-to-free latency** | t(display FREE on board and app) − t(ground-truth "bay clear": last vehicle pixel leaves the bay polygon on the DVR, clock-corrected); report p50, p95, p99 | The "very least latency" requirement; the free path is deliberately slow |
| M4 | **Time-to-occupied latency** | Same, for arrivals; p95 | Prevents a race in which two drivers are sent to one bay |
| M5 | **Per-floor count error** | At random audit instants: displayed free count − true free count. *One-sided*: share of instants where displayed > true (over-report), plus the distribution of \|error\| | Gate board honesty |
| M6 | **Grey / unknown share** | Bay-hours in UNKNOWN ÷ monitored bay-hours, per zone | Bounds the price of honesty |
| M7 | **Decision availability** | Share of operating minutes in which each bay has a fresh decision (frame age ≤ T_fresh) | Uptime |
| M8 | **Stale-free violations** | Count of any FREE displayed after its lease (TTL) expired, or after its source camera became unhealthy | A deterministic guarantee: the target is exactly 0 |

- **[A] The driver experiences more than detection error.** The driver's probability of reaching a "free" bay and finding it taken is FFR *plus* a race term: someone else parks between display and arrival. The race term is real but is not a detection error. The contract must state that it is excluded from M1 and handled by UX (counts-first, "free as of hh:mm:ss"). That UX design is locus L6.
- **[A] What can be "exact" (deterministic) versus "bounded" (statistical).**
  - *Exact, by design and proof:* M8, board–app consistency (one state authority with sequence numbers), and "no FREE without N seconds of confirmed empty plus healthy camera". These are code properties, testable exhaustively by fault injection (Q7).
  - *Bounded only:* M1–M7.
  - This split is the honest operational reading of "no approximation errors": *the system never estimates or rounds a slot state, and never shows a guess; it shows a confirmed state, an explicit grey, or nothing. The residual misclassification rate is measured and published with a confidence bound.*

### Gaps
- I found no published operator data on **driver behaviour after a false "occupied" or grey** (how many drivers leave, how many search). The cost side of the fail-safe (M2, M6) can only be set by the lead's judgement and pilot logs.
- There is no published false-free rate for any parking system, camera or sensor, so no external benchmark exists for M1.

---

## Q2. How do industry specs, tenders and standards define and measure "≥99% accuracy"? Are there EN/ISO/IRC/ITE standards?

### Takeaway
I found **no EN, ISO, IRC or ITE standard** for testing the accuracy of parking-occupancy detection.

Owner specs and consultants use a bare "≥99%" or ">99.5%". The unit, the confidence level and the strata are usually left undefined, and the evaluator is often the vendor.

The few independent measurements land at **94–99%**, not the 99.5–99.99% that vendors and consultants quote. Long-run field accuracy can collapse when nobody monitors sensor health.

### Cited Findings
- **Consultant benchmark (Walker).** The targets are [consultant]:
  - single-space systems: >99.5%, stable, with no accrual of errors;
  - in-motion count points: >99%, using several hundred recorded events per count point across times of day, traffic loads, lighting and pedestrians;
  - whole facility: around 85% over 30 days without recounts;
  - no more than about half of count errors cancel;
  - any vendor "automatic count resets" during the test invalidate it.

  The article tells owners to obtain the vendor's detailed test process and stall images and audit the results themselves. — [Walker, 2020 (read)](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/)
- **An owner requirement (Birmingham Airport).** The document asks for ≥99% detection accuracy for occupied versus vacant, consistent across lighting and vehicle sizes, ignoring pedestrians, bicycles and luggage carts. Its counting target is 98%. During the warranty it accepts 95–97%, with recalibration if performance drops below that. — [Birmingham Airport, "Parking Guidance System Minimum Response Requirement"](https://www.flybirmingham.com/static/4e54bf5c1adefb094aad9763bc26e9e3/Parking-Guidance-System-Mimimum-Response-Requirement.pdf) [O, S: fetch failed with HTTP 508; content from search extract; date unknown]
  - **[A]** The document is internally inconsistent: 99% at acceptance against 95–97% in warranty. It also defines no unit, sample size or confidence level.
- **An independent agency evaluation (FDOT 2016)** [M].
  - **Design:** video ground truth; per-event and per-time accuracy; three vendors with 10 spaces each; 112–168 hours per vendor; 488–1,073 events per vendor (pp. 27–29).
  - **Statistics:** it reported 95% confidence intervals using the normal (Wald) approximation, Equation 1 on p. 29.
  - **Field faults observed** (pp. 30–31):
    - sensors produced extra on/off events of 10–40 s while a truck sat parked;
    - one vendor's sleep mode left 8 PM–6 AM undetected;
    - one sensor's readings were lost for three weeks;
    - sensor IDs were mixed up after recalibration;
    - a server outage caused latency;
    - the vendor's clock offset against video drifted from 2 to 6 minutes for two weeks.

  — [UFTI/FDOT 2016](https://rosap.ntl.bts.gov/view/dot/31706)
- **Long-run field reality (Iowa TPIMS, 2019–2021)** [M].
  - Against its own predefined standard (85% accurate for small sites, 90% for large), the flow-based data met it only 60% of the time at small sites and 30% at large sites.
  - Most sites had less than 5% downtime.
  - Sensor pucks began failing after about 1.5 years at some sites, and in the report's words: "these failures were not discovered until about a year later".
  - The report recommends continuous sensor-health monitoring and independent verification, and built a camera-based alert that flags discrepancies between camera truck counts and the sensor data.

  — [Iowa State CTRE, *Evaluation of Iowa TPIMS Phase 2*, 2023, Executive Summary pp. xi–xii (read)](https://cwims.intrans.iastate.edu/wp-content/uploads/2023/12/evaluation_of_Iowa_TPIMS_phase_II_w_cvr.pdf)
- **Philadelphia International Airport garages (2010)** [news + operator claim].
  - The parking authority said the overhead-sensor PGS was accurate about 94% of the time and would never be 100%.
  - Drivers found rows or floors full while signs showed spaces. Sensors missed cars straddling two spaces and illegally parked cars. A floor total read as an aisle count confused drivers. Some drivers simply ignored the signs.

  — [Philadelphia Inquirer, 1 Jul 2010 (read)](https://www.inquirer.com/philly/business/20100701_Problems_with_airports_new_automated_parking.html)
- **Vendor ceilings.** Hikvision's guidance camera DS-TCP140-B claims ≥99.99% parking-space status accuracy. — [datasheet (403; search summary)](https://assets.hikvision.com/prd/normal/all/doc/m000035452/DS-TCP140-B_Datasheet_20240428.pdf) [V, S]. A vendor-owner quoted in the press called entrance/exit counters only 60–70% accurate and per-space sensors 99.9% accurate. — [HowStuffWorks (403; snippet)](https://electronics.howstuffworks.com/everyday-tech/how-parking-garages-track-open-spaces-why-they-often-get-it-wrong.htm) [V, S]
- **Standards searched.**
  - **ISO 16787:2017** (assisted parking systems) is about *vehicle* driver-assist, not space detection. — [ISO 16787](https://www.iso.org/standard/73768.html) [O; relevance ruled out]
  - **IEC 62676-4** (video surveillance application guidelines) is the closest usable norm for *camera coverage grading*. Its 2014 edition sets operational pixel densities:
    - Detection 25 px/m;
    - Observation 63 px/m;
    - Recognition 125 px/m;
    - Identification 250 px/m.

    The 2025 revision replaces these with seven levels from 20 px/m (overview) to 1,500 px/m (scrutinize). — [Axis white paper on IEC 62676-4](https://whitepapers.axis.com/en/pixel-density-based-on-iec-62676-4-2014) [O via V]
  - **Acceptance-sampling norms** (ISO 2859 family; NIST e-Handbook §6.2) supply the generic attribute and sequential sampling machinery (Q3). — [NIST/SEMATECH §6.2.6](https://www.itl.nist.gov/div898/handbook/pmc/section2/pmc26.htm) [O]

### Inferences
- **[A] A "≥99% detection accuracy" clause is usually measured as the share of correctly classified space snapshots or events over a vendor-run window.**
  - It typically has no stated unit, strata or confidence level, and no separate false-free figure.
  - At UC's low turnover this metric is dominated by long steady states (Q1). So a vendor's "99%" is compatible with a false-free rate anywhere from ~0.1% to several percent per declaration.
  - **[A] FDOT's own numbers illustrate the interval problem.** At 488 events and 96.11%, the exact upper bound on the event-error rate is ~6.0% (97.5% one-sided Clopper–Pearson). Their Wald interval gives a slightly narrower ~5.6%.
- **[A] The 1–2 year field record (Iowa: undetected failures for a year; FDOT: sleep mode, clock drift, ID mix-ups) is the strongest evidence.** Acceptance testing alone is not enough. The contract needs **continuous** verification (Q7), not just a commissioning test.
- **[A] Re-weighting audit claim C21.** "98–99.5% per observation after fine-tuning" (report) and "≥99.99%" (vendor) are not comparable with each other or with M1. The only independent parking-sensor numbers in hand (FDOT 95–99%; Philadelphia ~94%; Iowa's standard met only 30–60% of the time) argue for *measuring* UC's own M1 rather than importing any figure.

### Gaps
- I could not retrieve the text of an **Indian smart-city PGS RFP** clause on accuracy testing; the reasons are below. A follow-up should obtain one GeM or CPPP PGS bid's technical specification and UAT clause, which is locus L5.
  - The Raipur RFP Vol 2 (smartnet.niua.org) refused the connection.
  - The Surat iPARK RFP returned 404.
  - The NDMC RFP exceeded 10 MB.
- **ASTM E2532** (test methods for traffic-monitoring devices) might give a count-point accuracy test standard relevant to ramp counting (L2). The verification search could not run because the search budget was exhausted.
- I found no IRC, ITE, EN or BIS document on parking-occupancy accuracy. The searches cannot prove that none exists.

---

## Q3. How many audited events are needed to claim false-free ≤ X at 95% confidence? (rule of three, Clopper–Pearson, Wilson, SPRT)

### Takeaway
With zero observed failures, n ≈ 3/X audited free declarations are needed at 95% confidence (the rule of three). That is **~3,000 for ≤1/1,000** and **~300 for ≤1/100**. Each failure observed pushes the requirement up by roughly 50%.

A sequential test (SPRT) can stop earlier, but it answers a different question. It decides between "good" (p₀) and "bad" (p₁); it does not give an upper bound. The contract should therefore use the exact Clopper–Pearson bound for acceptance and SPRT for ongoing monitoring.

### Cited Findings
- **Rule of three.** With 0 events in n trials, the 95% upper confidence limit is approximately 3/n. — Hanley & Lippman-Hand, "If nothing goes wrong, is everything all right?", *JAMA* 1983; 249(13):1743–5 ([JAMA abstract page](https://jamanetwork.com/journals/jama/article-abstract/389714); [derivation](https://en.wikipedia.org/wiki/Rule_of_three_(statistics))) [scholarly; secondary-verified, PubMed blocked]
  - A Bayesian treatment with a uniform prior gives the closely related 3/(n+1). — [Winkler, Smith & Fryback, "The Role of Informative Priors in Zero-Numerator Problems"](https://jimsmith.host.dartmouth.edu/wp-content/uploads/2022/04/The_Role_of_Informative_Priors_in_Zero_Numerator_Problems.pdf) [scholarly, S]
- **Choice of interval.** Brown, Cai & DasGupta (*Statistical Science* 2001, 16(2)) show that the Wald interval's coverage is erratic and that textbook advice on it is misleading. They recommend the Wilson or equal-tailed Jeffreys interval for small n. Clopper–Pearson is known to be conservative. — [doi:10.1214/ss/1009213286](https://www.doi.org/10.1214/SS/1009213286) [scholarly, S]
- **Sequential sampling (NIST e-Handbook §6.2.6)** [O]:
  - item-by-item SPRT acceptance and rejection lines, with formulas for h₁, h₂ and s from p₁, p₂, α and β;
  - truncate at about 3× the matching single-sample size;
  - efficiency is judged by average sample number;
  - worked example: p₁ = 0.01, p₂ = 0.10, α = 0.05, β = 0.10 gives acceptance at n = 24 with 0 defects.

  — [NIST/SEMATECH e-Handbook, Sequential Sampling](https://www.itl.nist.gov/div898/handbook/pmc/section2/pmc26.htm)
- **Origin.** Wald's SPRT: "Sequential Tests of Statistical Hypotheses", *Annals of Mathematical Statistics* 1945. — bibliographic record via [Springer reprint introduction (1992)](https://doi.org/10.1007/978-1-4612-0919-5_17) [scholarly]

**[A] Table 1: fixed-sample size n needed so that the one-sided exact (Clopper–Pearson) upper bound on FFR is ≤ target, given k failures observed**

| Target FFR | 90% conf, k=0 | k=1 | k=2 | k=5 | 95% conf, k=0 | k=1 | k=2 | k=5 |
|---|---|---|---|---|---|---|---|---|
| ≤ 1/100 (1%) | 230 | 388 | 531 | 926 | **299** | 473 | 628 | 1,049 |
| ≤ 1/200 | 460 | 777 | 1,063 | 1,853 | 598 | 947 | 1,258 | 2,100 |
| ≤ 1/500 | 1,151 | 1,944 | 2,660 | 4,636 | **1,497** | 2,371 | 3,146 | 5,254 |
| ≤ 1/1,000 | 2,302 | 3,889 | 5,321 | 9,273 | **2,995** | 4,742 | 6,294 | 10,511 |
| ≤ 1/2,000 | 4,605 | 7,778 | 10,643 | 18,548 | 5,990 | 9,486 | 12,590 | 21,024 |

The table matches the audit's §A.3.2 approximations (≈3,000 / 4,750 / 6,300 / 10,500).

**[A] Table 2: 95% upper bound on FFR after n audits with 0 failures, by interval method**

| n | Clopper–Pearson (exact) | Wilson (one-sided, z = 1.645) | Jeffreys (≈1.92/n) |
|---|---|---|---|
| 300 | 0.99% | 0.89% | ~0.64% |
| 1,000 | 0.30% | 0.27% | ~0.19% |
| 3,000 | 0.10% | 0.09% | ~0.064% |

**[A] Table 3: Wald SPRT for monitoring (α = β = 0.05)**

| p₀ ("good") vs p₁ ("bad") | Accept "good" after n consecutive clean audits | …with 1 / 2 / 3 failures | Reject "good" early if |
|---|---|---|---|
| 0.05% vs 0.2% | 1,961 | 2,884 / 3,807 / 4,730 | 3 failures by roughly n ≈ 800 |
| 0.1% vs 0.4% | 980 | 1,440 / 1,901 / 2,362 | 3 failures by n ≤ 406; 4 by n ≤ 868; 5 by n ≤ 1,330 |
| 0.25% vs 1% | 391 | 574 / 758 / 942 | 3 failures early |
| 0.5% vs 2% | 194 | 286 / 377 / 468 | 3 failures early |

Expected sample number when the true rate equals p₀ (0.1% vs 0.4%): ~1,640 [A].

### Inferences
- **[A] Use the exact Clopper–Pearson bound for the contract.**
  - It is conservative, so it cannot be accused of flattering the system.
  - It is simple to explain: "0 errors in 2,995 audited frees ⇒ ≤ 1/1,000 at 95%".
  - Wilson and Jeffreys are less conservative. They may be reported alongside, but not used as the gate.
- **[A] SPRT is the right *monitoring* tool, not the acceptance claim.** A run of 980 clean audits accepts "FFR is nearer 0.1% than 0.4%" at 5%/5% risk. That is weaker than "≤ 0.1% at 95%", which needs 2,995 audits. The protocol in the Committed position uses SPRT as a continuous alarm.
- **[A] What 1/1,000 means at UC.** At an assumed ~150 free declarations per weekday (96 car bays × ~1.5 departures/day [E]; to be measured, audit pending item E1), the expected number of wrong "free" displays is:
  - at FFR = 1/1,000: ≤ 0.15/day, about **0.9 per 6-day week**;
  - at 1/500: ~1.8 per week;
  - at 1/100: ~9 per week.

  This is the honest translation the lead should sign.
- **[A] Why the report's Phase 1 exit cannot be met in its stated window (C2 confirmed).** "Two consecutive weeks" of live operation yields roughly 1,500–1,800 free declarations at UC (12 weekdays × ~125–150 [E]). That cannot support ≤ 1/1,000 even with zero errors. It *can* support ≤ 1/500 (n ≥ 1,497) only if every declaration is audited and none fails. Hence the DVR-replay strategy in Q4.
- **[A] Autocorrelation and effective sample size (audit question 2).** Fifteen-minute marks are not independent trials. For UC car bays: 96 bays × 4 marks/h × 10 h × 5 days = 19,200 marks.
  - Model each bay as a two-state Markov chain with mean dwell of ~6 h occupied and ~4 h free. The lag-15-min autocorrelation is then ρ ≈ exp(−(1/6 + 1/4) × 0.25) ≈ 0.90.
  - The AR(1) effective sample size n(1−ρ)/(1+ρ) is then ≈ **1,000**. That is close to the number of *state changes* (~750 departures in 5 days), not 19,200.
  - Worse, a false "free" lasting under 15 minutes is almost never sampled by the marks at all.
  - So 15-minute marking is right for M2/M6 (grey and missed-free shares) and wrong for M1. M1 needs a **per-declaration audit**.

### Gaps
- The ESS formula is the standard AR(1) variance-inflation result. I could not fetch a citable reference before the search budget ran out. The [A] number is illustrative.
- I did not find the JAMA 1983 full text; it was confirmed via secondary sources.

---

## Q4. How can thousands of audited events be collected cheaply, and how should they be stratified?

### Takeaway
Three cheap sources together reach the ~3,000-declaration gate in weeks, not months.

1. **Offline replay of Security's existing ~30-day DVR retention** through the frozen pipeline. This needs written approval, uses no new storage, and reads no plates.
2. **"Known-occupied interval" soak tests.** These measure spontaneous false frees per occupied bay-hour with very few human labels.
3. **A fast human verification UI.** It shows the bay crop at t_d and at t_d + 30 s for a uniformly random sample, plus all flagged disagreements, weighted correctly.

A second-modality auditor on a few bays is too slow to *accept* the system, but it is the right *continuous* monitor.

### Cited Findings
- **Camera systems can be audited remotely.** Walker notes that ground truth for camera-based systems comes from reviewing images with the system status overlaid, often remotely at accelerated speed. Loop, IR and ultrasonic systems need costly on-site manual tests. — [Walker 2020](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/) [consultant]
- **Video ground truth is the agency norm.** FDOT recorded its own video as ground truth and reduced it with a purpose-built data-analysis tool (Appendix E). The UNSW campus study used five weekdays × five hours of video (~1,400 vehicles) plus 700 manually inspected images per camera. — [FDOT 2016](https://rosap.ntl.bts.gov/view/dot/31706) [M]; [UNSW WoWMoM 2019](https://www2.ee.unsw.edu.au/~hhabibi/pubs/conf/19wowmom.pdf) [M] (via report)
- **Verification is much faster than drawing.** Yes/no human verification of proposed labels cut total annotation time 6–9× versus drawing boxes. The baseline cited is ~42 s to draw one box. — [Papadopoulos et al., CVPR 2016](https://openaccess.thecvf.com/content_cvpr_2016/html/Papadopoulos_We_Dont_Need_CVPR_2016_paper.html) [scholarly, S; per-verification seconds not retrieved]
- **Targeted sampling can stay unbiased.** "Active testing" selects which test points to label so that error estimates need fewer labels, while correcting the selection bias. — [Kossen et al., ICML 2021, arXiv 2103.05331](https://arxiv.org/abs/2103.05331) [scholarly, abstract]
- **Camera-based auditing works in the field.** Iowa TPIMS built a low-cost visual-sensing alert that flags significant discrepancies between surveillance-camera truck counts and sensor flow data. — [Iowa TPIMS Phase 2, p. xi](https://cwims.intrans.iastate.edu/wp-content/uploads/2023/12/evaluation_of_Iowa_TPIMS_phase_II_w_cvr.pdf) [M]

### Inferences
- **[A] Source 1: DVR replay.** Assume ~30 days of retention [E; to confirm with Security] holding ~22 weekdays × ~150 free events ≈ **3,300 free declarations**.
  - Replaying that footage through the *frozen* pipeline (same model, thresholds and state machine, through the same RTSP or decoder path) and auditing every emitted FREE reaches the 1/1,000 gate in one batch.
  - **Guards:**
    - no replayed day may have been used for training or tuning (a temporal hold-out);
    - replay must use the same stream (sub- or main) as production;
    - auditors view the DVR on Security's console or an export approved by Security;
    - nothing new is stored and no plates are read, consistent with the no-plates decision. The DPDP training-footage approval already listed in the report applies.
- **[A] Source 2: known-occupied soak tests (M1b).** Pick intervals where the DVR shows a bay occupied at the start and at the end, and a 16× fast-forward check shows no departure (~2–4 min of review per bay-hour block [E]). Any FREE emitted inside such an interval is a false free with no further labelling.
  - **Yield:** ~96 bays × 0.7 occupied × 8 h ≈ 540 occupied bay-hours per weekday, so ~11,800 per month of DVR.
  - **Bound:** zero spontaneous false frees in 11,800 bay-hours gives ≤ 0.25 per 1,000 bay-hours at 95%.
  - **Window curve:** the same data yields the *distribution of false-"empty" run lengths*. That is exactly the error-versus-confirmation-window curve the audit asked for (C11). See Q6.
  - **Mirror test for M2:** known-empty intervals (night, or bays empty at both ends).
- **[A] Source 3: human verification of transition events.** A uniformly random sample of FREE declarations (the unbiased estimate) plus 100% of flagged ones: witness disagreement, ramp-versus-bay mismatch, camera-health warning. The flagged ones are analysed separately or importance-weighted as in active testing.
  - **UI:** the bay crop at t_d and at t_d + 30 s, beside the reference-empty crop, with keys for Correct / Wrong / Unclear. "Unclear" items go to full-frame DVR review.
- **[A] Audit-effort table** (seconds per event are estimates; measure on day 1):

| Audited events | 20 s/event (crop UI) | 30 s | 60 s | 120 s (manual DVR scrubbing) |
|---|---|---|---|---|
| 299 (≤ 1% gate) | 1.7 h | 2.5 h | 5 h | 10 h |
| 1,497 (≤ 1/500) | 8.3 h | 12.5 h | 25 h | 50 h |
| 2,995 (≤ 1/1,000) | 16.6 h | 25 h | 50 h | 100 h |
| 4,742 (≤ 1/1,000 with 1 failure) | 26 h | 40 h | 79 h | 158 h |

  The audit's §A.3.2 estimate of 50–100 person-hours matches the manual-DVR column. A crop UI cuts that to roughly 17–25 h.
- **[A] Calendar time.** With replay access, Gate B (≤ 1/1,000) is gated by labelling hours (~1–2 weeks for two people part-time), not by waiting for events. Live-only collection would take ~20 weekdays at ~150 events/day [E].
- **[A] Second-modality auditor.** A ToF or ultrasonic sensor on, say, 10 bays yields only ~10–30 free events a day, so 100–300 days to reach 3,000. It is useless for initial acceptance. Its value is as an always-on SPRT monitor and as the independent witness for those bays (Q5).
- **[A] Guard spot checks.** Every day, ~10–20 random current-FREE bays are pushed to a guard's phone ("Is B1-C2-07 empty? Yes / No"). That gives ~250–500 checks a month: enough to run SPRT at 0.25% versus 1% and to catch drift. It is not enough to re-prove 1/1,000 monthly.
- **[A] Stratification.** Strata are defined by the failure mechanisms that produce *false free*, not by convenience. Proposal:
  - **(S1)** normal daytime lighting;
  - **(S2)** low-light, lights-off or IR periods (if the basement dims at night; confirm);
  - **(S3)** peak arrival and departure hours (queues, people walking through bays, doors open);
  - **(S4)** bays adjacent to a parked SUV, van or other large vehicle (the compound-occlusion case, [arXiv 2311.08410](https://arxiv.org/pdf/2311.08410));
  - **(S5)** pillar-adjacent or "partly seen" bays from the coverage survey;
  - **(S6)** adversarial objects in car bays: a two-wheeler parked in a car bay, a very small car, a dark car, a car straddling two bays (Philadelphia), a cone or barrier;
  - **(S7)** fast re-park: a car leaves and another arrives within the confirmation window.

  **Rule:** overall FFR ≤ 1/1,000 at 95% *and* each stratum ≥ 299 audited declarations with 0 failures (each stratum ≤ 1% at 95%). Rare strata (S6, S7) are filled with **staged tests**: the team parks a scooter in a car bay, and so on, rather than waiting for natural events. Demanding ≤ 1/1,000 *per stratum* would need ~3,000 × 7 ≈ 21,000 audits, which is not affordable.

### Gaps
- Security's actual DVR retention (assumed ~30 days), whether replay or export is allowed, and whether the DVR's OSD clock is accurate are all unknown. Add these to pending.md.
- The real seconds-per-verification on a bay-crop UI is not published. Measure it on day 1.
- Actual UC turnover per bay per day is pending item E1 (audit §E).

---

## Q5. Fusion and independence: what makes two "witnesses" truly independent, and what joint-failure rate should be planned for?

### Takeaway
Two witnesses that read the **same frame from the same camera** are not independent, and the evidence says they will share most of their errors.

Independence must come from **different physics or a different viewpoint**, on **separate power, network and clock paths**, with **no shared occluder**. Even then, plan with a common-cause share (β) of about 10% unless it is measured lower.

AND-gating "free" on two witnesses cuts false-free. It also raises false-occupied and grey, and makes time-to-free equal to the *slower* witness.

### Cited Findings
- **Independently built versions fail together.** Knight & Leveson (*IEEE TSE* 1986; 912 citations per OpenAlex) had 27 versions of one program written independently at two universities. Coincident failures were far more frequent than independence predicts, and the independence hypothesis was rejected. Multi-version voting still reduced failure probability substantially. — [doi:10.1109/tse.1986.6312924](https://doi.org/10.1109/tse.1986.6312924); [author PDF copy](https://www.kth.se/social/files/564df871f2765419e306178d/KnightLeveson.pdf) [M; content via search extracts]
- **CNNs make the same mistakes.** Geirhos, Meding & Wichmann (NeurIPS 2020) measured trial-by-trial error consistency. CNNs of different architectures make errors on the *same* images far more than chance, while CNN–human error overlap is barely above chance. A search extract gives κ ≈ 0.55 CNN–CNN versus ≈ 0.32 human–human (figure caption, unverified). — [arXiv 2006.16736 (abstract read)](https://arxiv.org/abs/2006.16736) [M]
- **Diversity measures exist in the literature** (Kuncheva & Whitaker 2003, *Machine Learning*; 2,923 citations). — [doi:10.1023/a:1022859003006](https://doi.org/10.1023/a:1022859003006) [scholarly; bibliographic only, not read]
- **Common-cause failure in safety engineering (IEC 61508 β-factor).**
  - CCF rate = β × channel failure rate.
  - IEC 61508 offers β values of about 0.5–10%, scored by a checklist of defences.
  - About 10% applies by default when no defences are credited.
  - Diversity is among the most effective ways to lower β.

  — [Analog Devices EngineerZone, "How to quantify common cause failures"](https://ez.analog.com/ez-blogs/b/engineerzone-spotlight/posts/how-to-quantify-common-cause-failures) [practitioner secondary, S]; [SINTEF A26922, CCF in SIS](https://www.sintef.no/globalassets/project/pds/reports/sintef-a26922-common-cause-failures-in-safety-instrumented-systems-beta....pdf) [S]
- **Fusing two viewpoints helps parking occupancy.**
  - Fusing views at different azimuths (0° and 90°) beat single cameras under overcast, sunny and night conditions (IoU 0.898 for the fused pair).
  - Single views degraded in low light.
  - A distortion-reduction module lifted IoU from 0.734 to 0.856 in hard geometric cases.

  — [Lassen, Lübke & Franchi, IEEE Sensors Letters 2025 (abstract page)](https://cris.fau.de/publications/348570390) [M; IoU, not false-free]
- **Multi-sensor bays in the field.** FDOT vendors used 2–3 sensors per space and declared a space occupied if *any* sensor was on (an OR for occupied, i.e. an AND of "empties" for free). — [FDOT 2016, p. 28](https://rosap.ntl.bts.gov/view/dot/31706) [M]
- **No study found** gives a measured joint false-vacant rate for camera plus ultrasonic or ToF on fixed bays, or a Dempster–Shafer versus Bayesian comparison for bay occupancy (search returned only grid-mapping patents and reviews). — [arXiv 2104.12537 review](https://arxiv.org/pdf/2104.12537) [S]

### Inferences
- **[A] Independence in operational terms.** P(both say "empty" | occupied) ≈ P(A says empty | occ) × P(B says empty | occ). Checklist for a witness to count as *independent* of the CCTV detector:
  1. **Different sensing physics or a clearly different viewpoint.** Ultrasonic or ToF from the ceiling over the bay, or a second camera at more than ~60° azimuth difference or overhead. The bay must not be blocked by the *same* occluder (e.g. the SUV in the next bay).
  2. **Different failure triggers.** Lighting, glare and IR failure hit cameras. Height, low ground clearance, open-bed vehicles and crosstalk hit ultrasonic. Neither should be able to switch the other off.
  3. **Separate power and network path,** or at least a separately monitored heartbeat. One PoE switch dying must not freeze both witnesses into "empty".
  4. **Separate software and training data** where software is involved. Two models trained on the same UC crops share errors (Geirhos).
  5. **Independently timestamped.** FDOT found a 2→6-minute vendor clock skew.

  **Not independent:** detector + crop classifier + reference-empty match on one frame (the report's design). Treat these as *one* witness with better internal filtering. This confirms C3 and W14.
- **[A] Planning numbers.** Use P_joint ≈ β·min(pA, pB) + (1−β)·pA·pB. With each witness at a 1% false-empty rate per decision:

| β (common-cause share) | Joint false-free | Improvement over one witness |
|---|---|---|
| 0 (ideal independence) | 1.0 × 10⁻⁴ | 100× |
| 2% (diverse physics, separate paths) [E] | 3.0 × 10⁻⁴ | ~34× |
| 10% (IEC "no defences" default) | 1.1 × 10⁻³ | ~9× |
| 50% (same-frame models, cf. Geirhos κ ≈ 0.55 [loose analogy]) | 5.1 × 10⁻³ | ~2× |

  So a same-frame "second witness" buys perhaps 2×. A diverse modality buys roughly 10–30×. Plan with β = 10% until UC data shows otherwise.
- **[A] Measuring β at UC hits the same rule-of-three wall.** To show joint failures ≤ 1/1,000 you need ~3,000 occupied-bay "opportunities" with zero joint failures. The soak test (Q4, Source 2) delivers that cheaply, since every hour of a known-occupied bay sampled at 2 fps gives many decision opportunities. Report β as the measured ratio P(both wrong) / P(A wrong) on those intervals.
- **[A] Ramp events are a *system-level* witness, not a bay witness.** Σ(bay states) on a floor versus the ramp-derived car count catches gross failures: a moved camera freeing a whole row, or a frozen stream. It cannot confirm which bay is free. Use it to trigger UNKNOWN on a zone when the mismatch exceeds a threshold, never to emit FREE.
- **[A] Side effects of AND-gating "free"** (both witnesses must say empty):
  - false-free falls to ≈ P_joint;
  - false-occupied *rises* to ≈ fA + fB;
  - time-to-free becomes max(tA, tB) plus the window;
  - a witness that is down forces the bay to grey (or occupied), so per-bay availability (M7) becomes the product of both witnesses' availabilities.

  With an ultrasonic sensor (3–4 s vendor filter, [Gavazzi](https://www.mouser.com/datasheet/2/1032/SBPSUSL_eng-1806076.pdf) [V]) and a camera at 2 fps with a 5–10 s window, the camera dominates latency.
- **[A] Bays with only an ultrasonic sensor have one witness.** The fix: give those bays a *dedicated camera* as the second witness, or accept a declared single-witness class with its own, looser FFR target shown in the coverage register. This resolves the audit's point that the report's hybrid breaks its own two-witness rule.

### Gaps
- No measured camera + ToF/ultrasonic joint error rate exists for parking bays. It must be measured on a UC trial; this is shared with L4.
- I verified Knight & Leveson's and IEC 61508's numbers through secondary sources only.

---

## Q6. Confirmation windows, hysteresis, Bayesian/HMM filtering: what does each second of latency buy, and how does "unsure → occupied" interact with latency?

### Takeaway
A confirmation window only removes **transient** false-"empty" errors. Change-detection theory says its cost grows only *logarithmically* with the error reduction wanted, but only while errors are short and roughly independent.

Errors that persist do not shrink with a longer window. A persistently hidden car, a dark car under poor light, or a moved camera stays wrong however long the window is. Only a different witness or a health monitor fixes those.

So the window should be set from UC's measured distribution of false-empty *run lengths* (the soak test), not guessed. "Unsure → occupied" adds latency only when uncertainty persists after the vehicle has left.

### Cited Findings
- **Quickest-change-detection theory.** CUSUM is minimax-optimal (Lorden 1971; Moustakides 1986). Expected detection delay grows roughly as log(γ) / D_KL, where γ is the mean time to false alarm. So the false-alarm interval grows *exponentially* in the threshold, while delay grows *linearly*. — [Xie, Zou, Xie & Veeravalli, "Sequential (Quickest) Change Detection: Classical Results and New Directions", arXiv 2104.04186](https://arxiv.org/pdf/2104.04186) [scholarly, S]
- **Commercial sensors flicker while a vehicle is parked.** FDOT saw sensors emit extra on/off events lasting 10–40 s while a truck stayed parked for hours. The vendor's built-in lag time is what kept occupancy status correct. — [FDOT 2016, pp. 30–31](https://rosap.ntl.bts.gov/view/dot/31706) [M]
- **Camera flicker can be longer.** One Home Assistant user running Frigate at 3 fps saw a parked car detected for ~2 s, then lost for 2–3 minutes. — [HA community thread](https://community.home-assistant.io/t/frigate-car-presence-keeps-flickering/1010518) [F] (via report)
- **A practical open-source temporal filter.** Frigate drops any single detection below `min_score` and confirms an object only when the *median of its score history* (padded to at least 3 values) passes `threshold`. In the docs' example, confirmation comes at frame 4. — [Frigate docs, Object filters (read)](https://docs.frigate.video/configuration/object_filters/) [docs]
- **Long memory buys accuracy at a high latency cost.** MIT's street-parking system used a 100-frame tracking memory at 15 s sampling, raising peak accuracy from 72.2% to 95.8% at the price of minutes of lag. — [arXiv 1902.07401](https://ar5iv.labs.arxiv.org/html/1902.07401) [M] (via report)
- **Hold state unless appearance changes.** Conduent patents hold the previous state when a patch changes without a matching appearance change. — [US 10325165](https://uspto.report/patent/grant/10325165) [patent] (via report)
- **No HMM-based or Bayesian-filter parking-bay occupancy paper with an error-versus-latency curve** turned up in an arXiv API query (parking ∧ occupancy ∧ temporal/hidden/smoothing). The results were forecasting papers, UWB background subtraction (arXiv 2201.06128) and evidential grids (arXiv 1401.5657). — [arXiv API query](http://export.arxiv.org/api/query?search_query=all:parking%20AND%20all:occupancy%20AND%20(all:temporal%20OR%20all:hidden%20OR%20all:smoothing)&max_results=15) [scholarly; negative result]

### Inferences
- **[A] A worked toy model** (assumes independence, so it is an *upper* limit on what windows can do). Suppose per-frame false-"empty" probability on an occupied bay is q = 5% at 2 fps. Requiring N consecutive empty frames gives:
  - N = 3 (1.5 s): ~1.3 × 10⁻⁴ per opportunity;
  - N = 6 (3 s): ~1.6 × 10⁻⁸.

  Real errors are correlated: an occluding SUV stays put, and lighting persists. So the true curve flattens at the rate of *persistent* misses, which no window removes. That is why the window must be fitted to measured run lengths.
- **[A] Procedure for choosing the window N.**
  1. Run the frozen detector on known-occupied soak intervals (Q4) and record every run of consecutive "empty" outputs.
  2. Plot the survival function P(run length > w).
  3. Choose w so that the expected spontaneous false frees per 1,000 occupied bay-hours meet the M1b target.
  4. Add a margin: 1.5× the longest run observed in non-occluded bays.
  5. Any bay with runs longer than about 30–60 s is a *coverage* problem: it needs a second witness or a grey grade, not a longer window.

  This produces the "curve of window length against false-free rate" the audit demanded (C11).
- **[A] Asymmetric hysteresis is the right structure.** Occupied is declared after 2–3 frames (≈1–1.5 s at 2 fps). FREE needs N seconds of empty, plus a healthy camera, plus the second witness where one exists, plus no ramp or zone mismatch alarm.
  - A two-state HMM or Bayesian filter is equivalent to this with a learned threshold. It offers no benefit over a calibrated CUSUM or run-length rule unless the error statistics vary over time. If they do, run per-stratum thresholds (night versus day).
- **[A] Latency budget, all [E] until L3 measures it:**
  - time-to-free ≈ DVR stream delay (0.5–2 s) + frame wait (≤ 0.5 s) + inference (≤ 0.4 s) + window w + fan-out (< 1 s);
  - with w = 5–10 s this gives ~7–14 s, consistent with the report's 6–15 s;
  - **every extra second of w adds exactly 1 s to every free event**, so w is the only big knob;
  - time-to-occupied ≈ 2–4 s.
- **[A] How "unsure → occupied" costs latency.**
  - If the departing car leaves a clean empty bay, uncertainty ends as soon as the window does, so no extra latency.
  - If the bay stays ambiguous (a person standing in it, an open door from the next car, a shadow), the bay stays occupied or grey until it resolves. That is M2 time, not M3. The contract must exclude it from the latency percentile and count it in M2.
  - Sampling bays in transition at a higher rate (2–5 fps) shortens w in seconds for the same number of frames. This conflicts with keyframe-only decoding (audit §A.3.3, locus L3).

### Gaps
- No parking study publishes a false-free-versus-window curve. It must be produced on UC data (soak test).
- Whether UC basement lighting dims at night, and so whether IR-mode strata exist, is unknown.

---

## Q7. Production monitoring and fail-safe engineering: tamper and moved-view detection, lens dirt, IR failure, drift, heartbeats, self-audits, guard overrides

### Takeaway
The field record shows that undetected sensor faults, not classifier error, dominate long-run inaccuracy:
- Iowa: failures went unnoticed for about a year;
- FDOT: sleep mode, a lost sensor, clock drift and ID mix-ups.

Every camera and every bay therefore needs:
- machine-checked health (fresh frames, not frozen, not black, not blurred, not moved);
- a **lease (TTL) on every displayed FREE**;
- a daily random self-audit with an SPRT alarm;
- guard overrides that can always make a bay *more* conservative, and can make it *free* only with evidence, an expiry and a log entry.

### Cited Findings
- **Iowa TPIMS.** Sensor failures after ~1.5 years went undiscovered for ~1 year. The evaluation recommends continuous sensor-health monitoring and independent verification, and built a camera-versus-sensor discrepancy alert. — [Iowa TPIMS Phase 2, pp. xi–xii](https://cwims.intrans.iastate.edu/wp-content/uploads/2023/12/evaluation_of_Iowa_TPIMS_phase_II_w_cvr.pdf) [M]
- **WSDOT TPIMS** (WA-RD 956.1, page dated 22 Jul 2026). The data platform includes anomaly detection, long-term monitoring of verification events, and an API that can carry changes in the level of trust in sensor output. — [UW TRAC project page](https://depts.washington.edu/trac/?p=9821) [O/M; summary only]
- **FDOT failure list:** sleep mode, a 3-week sensor outage, ID mix-up after recalibration, server outage, and vendor clock offset drifting from 2 to 6 minutes. — [FDOT 2016, pp. 30–31](https://rosap.ntl.bts.gov/view/dot/31706) [M]
- **ONVIF standard tamper events.** The ONVIF Imaging Service defines *Tampering* sub-topics: ImageTooBlurry, ImageTooDark, ImageTooBright and GlobalSceneChange (moved view). VMSs such as Milestone expose them as tampering start and stop events. — [ONVIF Imaging Service Spec](https://www.onvif.org/specs/srv/img/ONVIF-Imaging-Service-Spec.pdf) [O, S]; [Milestone ONVIF driver: tampering](https://doc.milestonesys.com/latest/en-US/onvifdriver/tampering.htm) [V, S]
- **Limits of built-in tamper detection.** Bosch's tamper detection cannot tell which kind of tampering occurred. A person walking close to the camera can trigger it, so a sustained condition is required before alarming. — [Bosch VCA tamper-detect white paper](https://cdn.commerce.boschsecurity.com/public/documents/TN_VCA_tamper_detect_WhitePaper_enUS_22996235531.pdf) [V, S]
- **Academic tamper detection.** Camera tampering is treated as change detection against a background model, with three classic classes: covered (occlusion), defocused and moved (displacement). See Ribnick et al. "Real-Time Detection of Camera Tampering" (U. Minnesota), which stresses keeping false alarms low. Mantini & Shah's 2023 survey evaluates ten feature types on real surveillance video as time series. — [Ribnick et al.](https://mha.cs.umn.edu/Papers/TamperingPaper.pdf) [scholarly, S]; [arXiv 2310.07886](https://arxiv.org/abs/2310.07886) [scholarly, abstract]; [Lee et al., Sensors 2015](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4481966/) [S]
- **FFmpeg filters for stream health.** FFmpeg ships `freezedetect`, `blackdetect`, `blurdetect` and `scdet` (scene-change) filters. — [FFmpeg filters documentation](https://ffmpeg.org/ffmpeg-filters.html) [docs; only the table of contents was retrieved, so parameters were not verified]
- **Drift precedent.** Fixed cameras drift slowly and suddenly, so polygons go stale. — [US 9756248](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9756248) (via report). At UNSW, rising duplicate-event rates preceded camera blackouts. — [UNSW 2019](https://www2.ee.unsw.edu.au/~hhabibi/pubs/conf/19wowmom.pdf) (via report) [M]
- **Bypass and override management in process safety (IEC 61511 practice).**
  - Every bypass is authorised, indicated and recorded in a bypass log.
  - It is time-limited and never indefinite.
  - It carries compensating measures.
  - The register records what was bypassed with start and finish times.
  - One operator standard escalates bypasses beyond 72 h to management of change (that is the company's own rule, not IEC's).

  — [automationforum.co summary of IEC 61511 bypass/override](https://automationforum.co/iec-61511-safety-bypass-override-sis-maintenance/) [S]; [Chevron "Bypassing Critical Protections" standard](https://jopcontractors.chevron.com/EHS/Cow/Bypassing%20Critical%20Protections%20CoW%20Technical%20Standard.pdf) [S]

### Inferences
**[A] Fault-injection catalogue: the "no stale free" test suite.** The pass criterion for every row: **zero FREE displayed** on the board or app for affected bays from fault onset + T_detect until recovery and re-confirmation. Each row is a deterministic test (M8).

| # | Fault | How to inject | Detection mechanism | Expected safe state | Max detect time (proposal [E]) |
|---|---|---|---|---|---|
| F1 | Frozen frame (DVR repeats the last frame) | Pause the RTSP source or loop one frame | Frame-hash or pixel-diff over time; DVR OSD clock not advancing; `freezedetect` | Camera's bays → UNKNOWN (grey) | 10 s |
| F2 | Black or no video (IR or lamp failure, cable) | Cover the lens; cut lights in a test bay | Mean luminance and `blackdetect`; ONVIF ImageTooDark | UNKNOWN | 10 s |
| F3 | Camera moved or zoomed (moved view) | Nudge the camera 2–5° | Feature match (ORB/SIFT) of fixed structure (pillars, lines) against a reference; ONVIF GlobalSceneChange | UNKNOWN until polygons are re-registered and re-verified by a human | 30 s |
| F4 | Lens dirt or defocus, dust film | Smear a test lens or defocus it | Sharpness (Laplacian variance) trend against baseline; ONVIF ImageTooBlurry | Degraded → UNKNOWN past threshold | Hours (trend) |
| F5 | Decode errors or RTSP drop | Drop packets; kill the RTSP session | Decoder error counter; frame age > T_fresh | UNKNOWN | 5 s |
| F6 | Clock skew (DVR, edge or core) | Shift the edge clock by ±2 min | NTP/chrony offset monitor; DVR OSD-versus-edge comparison (FDOT saw 2→6 min) | Alarm; reject events outside the skew window | 1 min |
| F7 | Edge ↔ core network partition | Pull the uplink | Heartbeat or lease expiry at core and board | Board and app grey or blank on lease expiry; never hold the last FREE | Lease TTL (e.g. 15 s) |
| F8 | Duplicate or out-of-order events | Replay an old event batch | Per-bay monotonic sequence numbers; snapshot + delta gap detection | Old FREE discarded; state unchanged | Immediate |
| F9 | Edge crash or restart | `kill -9` the pipeline | On restart all bays start UNKNOWN; *no* FREE restored from disk without fresh confirmation | UNKNOWN → re-confirm | Restart + window |
| F10 | Core crash or failover | Stop the core | Board falls back to site-local state only if the lease is still valid; otherwise blank | Blank or grey | Lease TTL |
| F11 | Board offline or stale | Unplug the board network | Board firmware expires its own display after the TTL | Blank or "—", never a number | TTL |
| F12 | Model or config update regression | Deploy a deliberately worse model | Canary: replay a fixed audited DVR set before rollout; SPRT alarm after rollout | Roll back; affected zone grey | Before deploy |
| F13 | Security changes DVR stream settings | Change sub-stream resolution | Resolution or fps check on each (re)connect | UNKNOWN until polygons are verified | On reconnect |
| F14 | Two-wheeler in a car bay; car straddling two bays | Staged test | Detector class set includes 2W; straddle → both bays occupied | Both OCCUPIED | Normal window |
| F15 | Guard override error | Guard sets a bay "free" wrongly | Override rules (below) | Override expires; audit log entry | Expiry |

- **[A] Leases make "no stale free" literally provable.** Every FREE that leaves the edge carries (bay, seq, t_decided, expires_at = t + TTL). Board and app display FREE only while now < expires_at and the sequence number is the latest. The edge must re-assert the bay at least every TTL/2. Any failure upstream (F1–F11) therefore turns into grey or blank within the TTL without needing to be detected. This is the single most valuable design rule for the lead's "definitely left" requirement.
- **[A] Continuous self-audit.**
  1. Each day, ~20 random FREE declarations go to a guard or team review queue (crop UI or a DVR timestamp).
  2. Each week, a reconciliation report compares bay sums with ramp counts per floor.
  3. Each week, the known-occupied soak metric (M1b) is computed automatically on bays with a second witness: the ToF says occupied while the camera says free counts as a disagreement.
  4. **Alarm:** a Wald SPRT with p₀ = 0.25% and p₁ = 1% on the daily audits (Table 3: accept after 391 clean audits; reject after 3 early failures). On reject, the zone goes grey and is investigated as an incident.
  5. Health KPIs per camera: frame age, decode errors, sharpness, scene-match score, and event rate. Rising duplicate or flicker rates are the UNSW precursor.
- **[A] Guard override rules** (adapted from IEC 61511 bypass practice):
  - **Conservative overrides** (mark occupied, blocked, closed or reserved) are always allowed. They need a reason code and auto-expire, for example at end of day.
  - **Liberal overrides** (mark free) are allowed only when the guard confirms in person or by camera view. They hold only until the next sensor decision or ≤ 10 min, whichever is first, and they are shown internally as "free (guard)".
  - **Never** allow a bulk "set floor free".
  - Every override is logged: who, when, bay, before/after, reason, expiry. Overrides count in the audits.
  - Overrides go to the *single* state authority, which pushes them to both board and app (resolves C19).
- **[A] Privacy fit.** The monitoring stores health metrics, decision logs and timestamps, never video. Audit evidence lives in Security's DVR under its existing retention. If bay-crop thumbnails are ever kept for audit, mask plates and use short retention, consistent with the no-plates decision.

### Gaps
- FFmpeg filter parameters and ONVIF tamper-event semantics were seen only in the table of contents or snippets. Check them against the UC recorder's actual ONVIF event support once the camera inventory exists (pending B).
- No published false-alarm rates for tamper detectors on basement CCTV were retrieved.

---

## Q8. What can "no approximation errors" honestly mean, per zone type?

### Takeaway
"No approximation" can honestly promise three things:
- the system never displays an estimate in place of a confirmed per-bay state;
- the system never displays a stale state;
- every residual error rate is measured, bounded and published.

What can be promised differs sharply by zone type. Two-wheeler rows and open ground can only carry one-sided, conservative counts until stalls are marked and seen from above.

### Cited Findings
- **Errors by system type.** Single-space errors stay confined to stalls. Count-based errors accumulate, so the system-wide figure decays toward ~85% in 30 days without recounts. — [Walker 2020](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/) [consultant]
- **The colleague's three honesty levels:** exact slots, section counts, and "not monitored" (grey, never guessed); unsure → occupied. — `CONTEXT.md` §4 [C]
- **Per-place two-wheeler detection works only on defined places seen from above** (LumiGuide, 40–60 places per sensor). — [LumiGuide](https://dutchcycling.nl/participants/lumiguide/) [V] (via report)
- **Count-based garage signs mislead even at ~94% claimed accuracy.** Drivers read floor counts as aisle counts, and cars straddling bays were missed. — [Philadelphia Inquirer 2010](https://www.inquirer.com/philly/business/20100701_Problems_with_airports_new_automated_parking.html) [news]

### Inferences
**[A] Honest per-zone promises.** These are what the lead would actually sign.

| Zone type | What is displayed | What "no approximation" means here | Contract numbers |
|---|---|---|---|
| **Car bays graded "fully seen" + second witness** (camera + ToF/ultrasonic or a second camera) | Per-bay FREE / OCCUPIED / grey | Every FREE had both witnesses empty for w seconds on healthy, fresh inputs. The residual FFR is audited | FFR ≤ 1/1,000 at 95% (Gate B); M3 p95 ≤ ~15–20 s [E]; grey ≤ 2% bay-hours |
| **Car bays, camera only ("fully seen", single witness)** | Per-bay, flagged as single-witness in the internal register | Same, with a higher FFR ceiling because there is no independent veto | FFR ≤ 1/500 at 95% [proposal], tightened once β is measured |
| **Car bays partly or not seen (blind, behind pillars)** | **Grey "not monitored"**, never a guess | Literally exact: the bay is honestly unknown until instrumented | Listed in the coverage register; target is zero blind bays after gap-fill |
| **Two-wheeler rows (free-form)** | Row or floor *available count* = capacity − max(ramp-derived, row-derived) − margin | Not exact. A **one-sided** promise: the displayed number does not exceed true free places at a stated confidence. Capacity itself is elastic (audit C6) | Over-report at ≤ 1–5% of audit instants [proposal]; margin from measured drift, e.g. 1,000 crossings/day at 1% random error gives SD ≈ √10 ≈ 3.2 and a 99% one-sided margin ≈ 7 [A, illustrative] |
| **Two-wheeler rows with marked stalls + overhead sensing** (if Estate paints stalls; L2) | Per-stall FREE | As for car bays | As for car bays, once L2 shows it feasible |
| **Open ground (GICT etc.), unmarked** | Zone count or band ("plenty / few / full"), with timestamp | "Approximate" is unavoidable while no slots exist; the honest move is a coarse band rather than a precise-looking wrong number | Band accuracy at audit instants; slot-level only after bays are marked |
| **System-wide (any zone)** | Any number at all | Never stale: lease or TTL, blank on failure | M8 = 0 in all fault-injection tests |

- **[A] Wording for the gate board and app.** "Free (confirmed hh:mm:ss)" for bay-level zones. For 2W, "≈ / at least N free". For a failure state, blank or grey. This avoids the Philadelphia floor-versus-aisle confusion and the report's "FULL – ask guard" offline message, which asserts something possibly false (audit §C).

### Gaps
- The 2W one-sided margin needs L2's measured ramp and row error rates; the figures above are illustrative only.
- The lead has not yet stated how much grey (M6) is tolerable. That is a value judgement, not research.

---

## Committed position: recommended precision contract and acceptance protocol

### Takeaway
Replace "can't approx errors" with a signed **three-number contract plus deterministic guarantees**. Accept the system with an **exact binomial bound on audited free declarations, filled by DVR replay**. Run it with **leases, health monitors, daily random audits and an SPRT alarm**.

**Confidence: moderate-to-high** on the statistics and the structure, which are standard and arithmetic-checked. **Low** on the specific target numbers: turnover, DVR retention, latency and the UC error rates are all unmeasured.

### Cited Findings
- The statistical basis is Q3 (rule of three; exact binomial; NIST SPRT). The field evidence that continuous verification matters is Q2 and Q7 (Iowa, FDOT). The independence evidence is Q5 (Knight & Leveson, Geirhos, IEC 61508 β).

### Inferences
**[A] The one-page precision contract** (the lead fills in or approves the bracketed values):

1. **False-free (M1).** At public launch, ≤ **[1 per 1,000]** free declarations at 95% confidence (exact one-sided Clopper–Pearson), demonstrated on ≥ 2,995 audited declarations with 0 failures (or ≥ 4,742 with 1). Each stratum S1–S7 must show ≥ 299 audited with 0 failures. *Plain meaning at UC: at most about one wrong "free" a week at the bound.*
2. **Grey budget (M6).** ≤ **[2%]** of monitored car-bay-hours per zone, after gap-fill. Every grey bay is listed with its fix.
3. **Free latency (M3).** p95 ≤ **[15–20 s]** and p99 ≤ **[60 s]** from DVR-verified "bay clear" to board and app. Occupied latency (M4) p95 ≤ **[5 s]**. The final numbers are set after the L3 DVR stopwatch test.
4. **Deterministic guarantees, all with zero tolerance, proven by fault-injection suite F1–F15:**
   - no FREE displayed past its lease;
   - no FREE from an unhealthy or stale input;
   - board and app derive from one state authority;
   - liberal overrides expire.
5. **Reported but not gated in Phase 1:**
   - M2 missed-free share;
   - M5 floor-count over-report rate;
   - M7 decision availability (target ≥ 99% of operating minutes);
   - 2W one-sided count error.

**[A] Acceptance protocol (revised Phase 1 exit; statistically achievable):**
- **Gate A (shadow pilot, internal).**
  - Coverage survey graded with an objective pixel-density rule: bay area ≥ the IEC 62676-4 "observation" density, 63 px/m, as a starting proposal.
  - Fault suite F1–F15 passed.
  - Soak test: ≥ 5,000 known-occupied bay-hours with spontaneous false frees ≤ the M1b target. This also sets the window w and estimates β where a second witness exists.
  - Each stratum: ≥ 299 audited frees with 0 failures (≤ 1% at 95%).
- **Gate B (public launch).** ≥ 2,995 audited free declarations with 0 failures (≤ 1/1,000), or the agreed alternative row of Table 1.
  - Source: the 30-day DVR replay on hold-out days plus live shadow events.
  - Effort: ~17–25 person-hours with a crop UI, or ~50–100 hours with manual DVR scrubbing.
  - Calendar: ~2–4 weeks once replay is approved, *not* "two consecutive weeks of live gates".
- **Gate C (ongoing).**
  - Daily 20 random audits, with a Wald SPRT (p₀ = 0.25%, p₁ = 1%, α = β = 0.05).
  - Every rejection → zone grey plus an incident.
  - Quarterly re-proof on ≥ 1,000 audited events (≤ 0.3% at 95%).
  - Any detected false free is logged as an incident with root cause.

**What would overturn this position:**
- **UC turnover far lower than assumed** (e.g. < 50 free events/day) *and* DVR replay refused. Gate B then takes months, and the lead must accept 1/500 or fund a second-modality auditor.
- **Soak tests showing long false-empty runs** (> 60 s) on many "fully seen" bays. The camera-only class then fails, and the design shifts to per-bay sensors plus camera for car bays (L4).
- **A measured β near the same-frame level (≥ 30%) between camera and ToF.** That would mean the "independent" witness is not independent, for example a shared power or network path or a shared occluder geometry.
- **The lead insisting on a literal zero.** No finite audit can prove it (Q3). The only literal zeros available are the deterministic guarantees (item 4) and grey-not-guess.
- **A published standard or Indian tender clause** defining parking-occupancy acceptance differently. None was found, so the contract should then be aligned to it.

### Source register (provenance; date accessed 2026-11-28 unless stated)
| Source | Date of source | Type | Read depth |
|---|---|---|---|
| [Walker Consultants accuracy article](https://walkerconsultants.com/modern-parking-guidance-systems-need-modern-accuracy-assessment-practices/) | 27 Mar 2020 | Consultant | Full |
| [UFTI/FDOT BDV31-977-56](https://rosap.ntl.bts.gov/view/dot/31706) | Nov 2016 | Agency research, measured | Exec summary + pp. 27–31 |
| [Iowa TPIMS Phase 2 evaluation](https://cwims.intrans.iastate.edu/wp-content/uploads/2023/12/evaluation_of_Iowa_TPIMS_phase_II_w_cvr.pdf) | 2023 (PDF metadata Aug–Dec 2023) | Agency research, measured | Exec summary |
| [WSDOT/TRAC TPIMS page](https://depts.washington.edu/trac/?p=9821) | page dated 22 Jul 2026 | Agency research summary | Page |
| [Birmingham Airport PGS requirement](https://www.flybirmingham.com/static/4e54bf5c1adefb094aad9763bc26e9e3/Parking-Guidance-System-Mimimum-Response-Requirement.pdf) | unknown | Owner spec [O] | Search extract only (fetch 508) |
| [FHWA Talking Freight Sept 2018](https://www.fhwa.dot.gov/Planning/freight_planning/talking_freight/september_2018/talkingfreight9_19_18mt.pdf) | 19 Sep 2018 | Agency presentation | Search extract only |
| [ITS JPO lesson 2007-L00401](https://www.itskrs.its.dot.gov/2007-l00401) | ~2007 | Agency lesson | Snippet (403) |
| [Philadelphia Inquirer](https://www.inquirer.com/philly/business/20100701_Problems_with_airports_new_automated_parking.html) | 1 Jul 2010 | News / operator claim | Full |
| [HowStuffWorks garage counts](https://electronics.howstuffworks.com/everyday-tech/how-parking-garages-track-open-spaces-why-they-often-get-it-wrong.htm) | unknown | Popular press | Snippet (403) |
| [Hanley & Lippman-Hand, JAMA 1983](https://jamanetwork.com/journals/jama/article-abstract/389714) | 1983 | Scholarly | Via secondary sources |
| [Brown, Cai, DasGupta 2001](https://www.doi.org/10.1214/SS/1009213286) | 2001 | Scholarly | Abstract extract |
| [NIST/SEMATECH §6.2.6](https://www.itl.nist.gov/div898/handbook/pmc/section2/pmc26.htm) | undated (living handbook) | Official handbook | Full page |
| [Wald 1945 (via Springer intro)](https://doi.org/10.1007/978-1-4612-0919-5_17) | 1945 / 1992 | Scholarly | Bibliographic |
| [Knight & Leveson 1986](https://doi.org/10.1109/tse.1986.6312924) | 1986 | Scholarly, measured | Bibliographic + extracts |
| [Geirhos et al. NeurIPS 2020](https://arxiv.org/abs/2006.16736) | 2020 | Scholarly, measured | Abstract |
| [Kuncheva & Whitaker 2003](https://doi.org/10.1023/a:1022859003006) | 2003 | Scholarly | Bibliographic only |
| [EngineerZone CCF/β-factor](https://ez.analog.com/ez-blogs/b/engineerzone-spotlight/posts/how-to-quantify-common-cause-failures); [SINTEF A26922](https://www.sintef.no/globalassets/project/pds/reports/sintef-a26922-common-cause-failures-in-safety-instrumented-systems-beta....pdf) | n.d. / ~2015 | Practitioner / research institute | Snippets |
| [Xie et al., QCD survey, arXiv 2104.04186](https://arxiv.org/pdf/2104.04186) | 2021 | Scholarly | Snippet |
| [Kossen et al., Active Testing, ICML 2021](https://arxiv.org/abs/2103.05331) | 2021 | Scholarly | Abstract |
| [Papadopoulos et al., CVPR 2016](https://openaccess.thecvf.com/content_cvpr_2016/html/Papadopoulos_We_Dont_Need_CVPR_2016_paper.html) | 2016 | Scholarly | Snippet (PDF 403) |
| [Lassen et al., IEEE Sensors Letters 2025](https://cris.fau.de/publications/348570390) | 2025 | Scholarly, measured | Abstract page |
| [ONVIF Imaging Service Spec](https://www.onvif.org/specs/srv/img/ONVIF-Imaging-Service-Spec.pdf); [Milestone tampering doc](https://doc.milestonesys.com/latest/en-US/onvifdriver/tampering.htm) | various | Standard / vendor doc | Snippets |
| [Bosch tamper white paper](https://cdn.commerce.boschsecurity.com/public/documents/TN_VCA_tamper_detect_WhitePaper_enUS_22996235531.pdf) | n.d. | Vendor | Snippet |
| [Ribnick et al. camera tampering](https://mha.cs.umn.edu/Papers/TamperingPaper.pdf); [Mantini & Shah 2023](https://arxiv.org/abs/2310.07886) | 2006 / 2023 | Scholarly | Snippet / abstract |
| [Axis on IEC 62676-4](https://whitepapers.axis.com/en/pixel-density-based-on-iec-62676-4-2014) | 2014 std; page current | Standard via vendor | Snippet |
| [Frigate object filters docs](https://docs.frigate.video/configuration/object_filters/) | current | Open-source docs | Full page |
| [IEC 61511 bypass summary](https://automationforum.co/iec-61511-safety-bypass-override-sis-maintenance/); [Chevron bypass standard](https://jopcontractors.chevron.com/EHS/Cow/Bypassing%20Critical%20Protections%20CoW%20Technical%20Standard.pdf) | n.d. | Practitioner / operator standard | Snippets |
| [ISO 16787](https://www.iso.org/standard/73768.html) | 2017 | Standard (ruled irrelevant) | Snippet |
| [FFmpeg filters](https://ffmpeg.org/ffmpeg-filters.html) | current | Software docs | Table of contents only |
| [arXiv API query (negative result)](http://export.arxiv.org/api/query?search_query=all:parking%20AND%20all:occupancy%20AND%20(all:temporal%20OR%20all:hidden%20OR%20all:smoothing)&max_results=15) | run 2026-11-28 | Scholarly index | Full listing |
| First-round sources reused (OcpDet, MIT 1902.07401, SJSU, UNSW, Gavazzi, Hikvision, Conduent, HA forum) | see report | Mixed | Via first-round notes |

Syndicated or duplicate copies were counted once: the Walker article appears at two URLs, and the Axis white paper in several languages.

### Gaps
- **Not run, because the shared web-search budget ran out:**
  - a citation for the AR(1) effective-sample-size formula;
  - ASTM E2532 traffic-detector test methods;
  - a second attempt at the text of an Indian PGS tender UAT clause.

  A follow-up turn can close these.
- **Measurements only UC can supply:**
  - real free-events per bay per day;
  - DVR retention and replay permission;
  - DVR clock accuracy;
  - glass-to-glass latency;
  - the false-empty run-length distribution;
  - the joint failure rate (β) of camera and second witness;
  - seconds per audit on a crop UI.
- **For pending.md:**
  - Security's DVR retention period and permission to replay or export it for audits;
  - DVR OSD clock accuracy;
  - whether basement lighting dims at night (IR strata);
  - who will act as daily auditor (guard or team) and how many minutes per day they can give.
