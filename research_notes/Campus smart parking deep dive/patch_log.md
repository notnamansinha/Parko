# Patch log: "Campus smart parking deep dive" report (2026-11-28)

Role: PATCHER. The report was patched in place with targeted Edit hunks and additive inserted subsections; it was not regenerated. Inputs: `query.md`, `critic_instruction.md` (I1–I25), `critic_depth.md` (P1–P24), `critic_width.md` (W1–W20), `critic_dialectic.md` (D1–D17), `gap_fetch.md`, and the source notes (`depth_precision_acceptance.md` F1–F15 table; `floor_plan_analysis.md` §6; `depth_gate_board.md` §5; `depth_backend_fleet.md` Q8–Q9; `community_sweep.md` Q4). A pre-patch copy was kept in the session scratchpad only.

Report size: ≈24,870 → ≈35,800 words. Every in-document anchor link was checked against GitHub-style heading slugs (0 broken), and every markdown table was checked for consistent column counts (0 mismatches).

**Totals: 86 findings. 75 applied (three only in part: I12, I23, W13), 10 merged into another finding, 1 declined (I11).**

## Merge plan (duplicate groups and the one value chosen)

| Group | Members | Primary | Decision |
|---|---|---|---|
| DVR replay does not cover new cameras/sensors; audit crops vs "nothing persisted" | P1, D1, I1, I2 | P1 (+ I1's launch-promise paragraph) | Two approved routes for production acceptance: (a) project recording or bay-only crops kept ≤30 days, access-logged, masked, then deleted; (b) live audit. Production keeps "no frames or crops persisted"; signage states the exception |
| Cost verdict priced D2b, but Tier 1 = D3 | P2, D2, I4 | P2 | Tier 1 = D3: ₹8.6–9.7 L (5-yr) / ₹12.3–14.0 L (10-yr) reconciled vs vendor mid ₹8.61 / ₹12.61 L → parity to ~12% dearer; break-even ≈₹4,300–4,900/slot |
| Occupied-latency p95 | P5, I3 | P5 | Budget ≤5.9 s board / ≤6.6 s app; contract ≤6 s board / ≤7 s app |
| Grey/freshness threshold (30 vs 60 s) | P6, I15 | P6 | 30 s, not 60 s: Live ≤15 s, Delayed 15–30 s, Not live >30 s; a FREE greys at lease expiry (15 s). The 30 s value is backed by the backend note and the load-test restart storm; I15's 60 s proposal was rejected |
| Fault suite not listed | P16, I17 | P16 | F1–F15 with detection times from `depth_precision_acceptance.md` (F13 = "Security changes stream settings", as in the note) |
| Tier 2 correlation gate | P17, D4 | Combined | 1/1,000 needs ρ ≤≈0.09 (≤≈0.19 for 1/500). The trial cannot measure ρ, so it is reported, not gated. Tier 2 rests on complementarity plus the Gate B camera-only result |
| Camera counts and edge sizing | I13, P19 | I13 | 26 car-bay cameras; 52–64 dedicated views + 3 ramp = 55–67 cameras; 88–100 inferences/s; two Orin Nano Super still fit. P19's cable figure was also applied |
| Vendor witness-2 trigger | P20, I19 | P20 | ≤₹3,000/slot all-in, open data, AMC ≤10%/yr. I19's "≤₹30/bay/month" was rejected because it is 12%/yr, outside the 5–10% bands |
| Electricity tariff and campus VM | P21, I20 | Both applied | Board ≈₹2.8–5.5k/yr at ₹4.60–9/kWh (confirm AU's tariff); campus VM ₹600/month includes IT staff time, power alone ≈₹263 |
| Car mismatch rule and non-bay cars | P12, W7 | Both applied | Ramp head/foot: B-2 = max, B-1 = Ground − min; alarm at margin + 3. Car zones grey when \|ramp − bay sum − non-bay cars\| > margin + 1 for ~10 min |
| Aisle occlusion vs per-sample reset | P8, W6 | Both applied | Conflict resolved: an aisle-tracked occluder pauses the window; any other UNKNOWN restarts it; a stationary occluder >60 s → UNKNOWN + guard alert |
| CERT-In wording | W2 vs gap_fetch | gap_fetch | gap_fetch overrides the width critic. Incident reporting (6 h) binds AU regardless of legal form; logs may sit outside India if they can be produced to CERT-In; clocks may use NIC/NPL-conforming sources; body-corporate status is a legal-cell question |
| Security: CVE and Mosquitto | W1 + gap_fetch | Combined | gap_fetch's CVE and Mosquitto text replaces W1's last sentence. Ed25519 signing is kept only as "optional hardening" with fault test F16 |

## Status of every finding

### Instruction critic (I1–I25)

| ID | Sev | Status | Where / note |
|---|---|---|---|
| I1 | critical | Applied (group P1) | Exec summary "Precision promise" bullet; new "What Tier 1 can promise at launch" paragraph; decision 1 and checklist 1 note that launch is effectively ≤1/500 |
| I2 | major | Merged into P1 | Privacy guardrail now has the approved-window exception (≤30 days, not I2's 7 days, to match D1 and the recording route); signage text updated |
| I3 | major | Merged into P5 | — |
| I4 | major | Merged into P2 | D2b reconciled break-even ≈₹3,700–4,300 is stated alongside Tier 1's |
| I5 | major | Applied | Appendix B gained a Section column and true mappings; straddle sentence (F14); board 70 W; prior art (I7); "which car" (I6) |
| I6 | major | Applied | "What 'which car' becomes without plates" in the PWA section |
| I7 | major | Applied | New H3 "Who has built this before…" (Parkit, shenyicong, Indian student repos, REVA, IIIT Bhopal, Roboflow), citing `community_sweep.md` Q4 URLs |
| I8 | major | Applied | Unknowns table with desk routes in the AU section; calendar per gap_fetch |
| I9 | major | Applied | Service table rows "PWA static hosting" and "Not evaluated this round" (Azure, AWS IoT/API GW/AppSync, Cloud Run, Fly.io, Hasura) |
| I10 | major | Applied | GICT roadside-rows rows in the sites table and the multi-site table; on-site item renamed; per-site BOM sentence |
| I11 | major | **Declined** | CONTEXT.md is outside the report and the brief limits edits to the report. Appendix B now marks item 42 as open and lists what CONTEXT.md must change. The coordinator should update CONTEXT.md (§1, §3.1, §4 implication, SAS/GICT figures, date, §5 recommendations) |
| I12 | major | Applied (mostly) | Linked contents list after the evidence-tags paragraph; "Executive summary" label; checklist-row column in the top table; anchor links for checklist, Appendix A/B/C, replay, reconciliation and security. Not every in-text pointer was linked |
| I13 | minor | Applied | Edge sizing, colleague table, Appendix A W11; D2b "25" footnoted (+≈₹4–8k for the 26th) |
| I14 | minor | Applied | Options (a), (b), (e2) now use ≈11–15 s at N = 10 s (≈6–10 s at N = 5 s) and ≈4–6 s sensor-armed |
| I15 | minor | Applied (zone-table split) / freshness merged into P6 | Two-wheeler zone row split into painted-unproven and unpainted |
| I16 | minor | Applied | S1b and S4 rows added to the decode table |
| I17 | minor | Merged into P16 | — |
| I18 | minor | Applied | Checklist-row column; new checklist row 19 (board placement); row 17 with costs (updated to the Tier 1 headroom) |
| I19 | minor | Merged into P20 | — |
| I20 | minor | Applied | VM footnote; decision 4 "₹7–12k/yr apart (self-host ≈₹15.9k; Firestore ≈₹5–7k at pilot)", plus the P7 parity caveat |
| I21 | minor | Applied | 61 items; imagery "term-time weekdays" with 2024-05-17 named; five-day-week equivalent (0.75) added |
| I22 | minor | Applied | All "X locus" → "X analysis"; "loci" defined once in the method section |
| I23 | minor | **Applied in part** | The 600-word sensor paragraph was split into "Why ultrasonic is unproven", "ToF traps" and "Wiring". Declined: moving "What changed" and the statistics to appendices, and collapsing Appendix A. These are large moves beyond the hunk limits and are not needed now that the contents list gives navigation |
| I24 | minor | Applied | New H1 with subtitle; lead split into six labelled bullets |
| I25 | minor | Applied | Risk register after the checklist (mitigations updated to the Tier 1 figures, CVE and F16) |

### Depth critic (P1–P24)

| ID | Sev | Status | Where / note |
|---|---|---|---|
| P1 | critical | Applied | "Replay covers only what Security records" with routes (a) and (b); heading, What-changed row, Appendix A C2, ramp validation, zone table, colleague table, conclusion, phase table Gate B |
| P2 | critical | Applied | Exec summary, decision 5, What-changed rows, D3 table row ("= recommended Tier 1", reconciled values), break-even, reconciliation paragraph, checklist 18, conclusion, Appendix A C4 |
| P3 | major | Applied | Break-even paragraph; owner ≤0.1 FTE (decision 7, checklist 17, "rests on a named in-house owner") |
| P4 | major | Applied | Like-for-like ≈₹4.5–11.7 L vs ₹4.7–10.7 L = parity; (d1) AMC ₹0.5–2.3 L |
| P5 | major | Applied | Footnote ≤5.9 s; contract ≤6/≤7 s; free p95 = N + 3.9/4.6 s; N cap ≈10.4 s (15 s contract), ≈15.4 s (20 s) |
| P6 | major | Applied | Timer table (lease TTL 15 s, renewals ≤5 s not stored as events, board timers, keep-alive, heartbeat, app tiers, override expiries); UX freshness text |
| P7 | major | Applied | Firestore heartbeat caveat (+₹0.6–0.95k/month; ₹1.4–2.2k campus; parity); table footnote; decision 4; checklist 9; Appendix A C17 |
| P8 | major | Applied | Per-sample rule paragraph; "2 of the last 3" normalised; starting N = 10 s |
| P9 | major | Applied | M1b ≤0.28 / ≤0.56 per 1,000 bay-hours in the contract and N-fitting text; Gate A soak ≥10,800 (≥5,400 camera-only) |
| P10 | major | Applied | Turnover sensitivity (≥1.42/bay/weekday; ~31 weekdays at 1.0); trial 240–960 events → ≤1/80–1/300 |
| P11 | major | Applied | Margin formula with bias term; 4 → 5 places; "does not over-report at the stated confidence…"; pocket as a separate zone |
| P12 | major | Applied | "Ramp disagreement rule" paragraph; car mismatch rule (with W7) |
| P13 | major | Applied | Single site authority on the B-1 box in the topology paragraph |
| P14 | major | Applied | Grade A/B/C rule paragraph; ceiling 16–26 (+₹0.27–0.72 L); **STRUCTURAL done:** Appendix C camera mounts and ramp lines from `floor_plan_analysis.md` §6 |
| P15 | major | Applied | Campus scale 0–9% after corrections; per site ≈₹2.4–2.9 L + uplink (multi-site section and conclusion) |
| P16 | major | Applied | Fifteen tests listed with detection times |
| P17 | major | Applied (combined with D4) | Trial paragraph, decision 2, checklist 2 |
| P18 | minor | Applied | ≤17 km/h conservative / ≤30 km/h MUTCD; band words SPACE → **MANY** (≤4 chars) in all places; IRC line-spacing mitigation |
| P19 | minor | Merged into I13 | Cable "~1,380 m + ~0.8–1.5 km for stall cameras" applied in the colleague table and Appendix A C15 |
| P20 | minor | Applied | 706–1,681 (2,115 with contingency); ex-GST, labour-excluded note; Tier 2 ≈₹9.0 L with TF-Luna; single trigger; 25-camera footnote |
| P21 | minor | Applied | Board footnote: 70 W, 613 kWh/yr, ₹2.8–5.5k/yr |
| P22 | minor | Applied | 98.75% (97.5% if arrivals lag) |
| P23 | minor | Applied (as an "Effort" paragraph after the phase table, not as a new table column) | — |
| P24 | minor | Applied | **STRUCTURAL done:** Appendix D (topic tree, board payload, event envelope with `expires_at`, override record and expiries) |

### Width critic (W1–W20)

| ID | Sev | Status | Where / note |
|---|---|---|---|
| W1 | critical | Applied | New H2 "Security and governance…", H3 "Network, broker and device security" (camera VLAN, dual-homed edge, board VLAN with read-only credentials, Mosquitto 2.x auth/ACL/TLS per gap_fetch, optional Ed25519 + F16, WAF, physical locks, CVE-2021-36260 per NVD/CISA KEV); site-broker service row |
| W2 | major | Applied (gap_fetch-corrected wording) | H3 "CERT-In: six-hour incident reporting, logs and clocks"; data-model clock sentence; still-to-collect row |
| W3 | major | Applied | Public/private repository split, blind-spot maps never published, secret scanning, DCO; CI/CD row; checklist 15; Appendix C note |
| W4 | major | Applied | "Retention, stated once" (bay_state 90 days; other raw 13–24 months; logs 180 days; recordings ≤30 days); purpose limit banning attendance, punctuality, discipline and locating a person; data-model retention sentence |
| W5 | major | Applied | "Change control" paragraph after the phase table |
| W6 | major | Applied | "Aisle traffic crosses every across-aisle sightline"; trial case added; per-sample rule pauses on aisle tracks |
| W7 | major | Applied | Non-bay cars paragraph in "Two witnesses…" |
| W8 | major | Applied (gap_fetch wording) | "Accessible bays are a legal input" in the capacity section; still-to-collect; channel log |
| W9 | major | Applied | Assigned-bay paragraph in the data model; `reserved_for` values extended |
| W10 | major | Applied | Visitor/event paragraph in the AU section; `visitor` value |
| W11 | major | Applied | "Emergencies invert the logic" (site CLOSED, fire-alarm dry contact, float switch, fire-officer sign-off; NBC not reached, marked to verify) |
| W12 | major | Applied | H3 "Option 0 and the baseline…"; decision 5 options; checklist 18; Phase 0 baseline week |
| W13 | major | Applied, **STRUCTURAL in part** | H3 "Dated timeline and approval path" (calendar per gap_fetch; hard dates; ordered approval path). A full RACI matrix and a Gantt chart were not drawn; procurement lead times stay unknown (Accounts question) |
| W14 | major | Applied | "Guard identity and audit integrity" paragraph (tablet + personal PIN, seeded audit crops) |
| W15 | minor | Merged into W11 | B-2 equipment ≥1.5 m, float-switch closure, monsoon stratum inside the emergencies paragraph |
| W16 | minor | Applied | Outdoor theft/tamper in the multi-site section; basement locks and disabled ports in the security H3 |
| W17 | minor | Applied | Edge power paragraph (+200–400 W of basement cameras; post-outage re-convergence test) |
| W18 | minor | Applied | Portal-glare sentence in the ramp paragraph |
| W19 | minor | Applied | EV sentence in the data model; Estate still-to-collect row |
| W20 | minor | Applied | "Open data" definition in the cost verdict |

### Dialectic critic (D1–D17)

| ID | Sev | Status | Where / note |
|---|---|---|---|
| D1 | critical | Merged into P1 | FDOT/UNSW precedent and "N fitted on along-aisle views does not carry over" included |
| D2 | critical | Merged into P2 | — |
| D3 | major | Applied (gap_fetch wording: 92.2% indoor weekday daytime, errors toward false-free) | Paragraph after the options footnote; option (b) evidence cell; Appendix A W6; risk register |
| D4 | major | Merged into P17 | — |
| D5 | major | Applied (gap_fetch wording) | Option row (b2); fisheye paragraph; trial sentence; Phase 1 scope. gap_fetch corrected the unit count to 12–16 (not 6–12) and showed capex is not lower |
| D6 | major | Applied (gap_fetch: 87–122 h/yr, ₹17–49k) | Open-ground section; multi-site cost sentence; checklist 16; Appendix A W8 |
| D7 | major | Applied (gap_fetch wording) | Backend table row; "Polling-only snapshot" block; decision 4; checklist 9; load-test caveat. gap_fetch added the latency cost (+4–7 s, app p95 ≈18.6–21.6 s) and the R2 warning |
| D8 | minor | Applied | Sensitivity paragraph after the "Read side by side" paragraph |
| D9 | minor | Applied | DPDP s.17(2)(b) in the privacy section |
| D10 | minor | Applied | N100/N150 + Hailo-8 as a bench candidate |
| D11 | minor | Applied | Still-to-collect RTSP row; decode-table footnote |
| D12 | minor | Applied | Per-camera ≥60 clean frees; monsoon and event-day samples in the re-proof; Gate B row |
| D13 | minor | Applied | SSIP caveat |
| D14 | minor | Applied | Named-alternative rule in the herding section |
| D15 | minor | Applied | Contract (2) peak reporting; 2W Gate 1 peak grey ≤10% |
| D16 | minor | Applied | Single-colour P10 bench test |
| D17 | minor | Applied (gap_fetch wording) | Camera-price footnote (STQC/BIS registration) |

## Numbers normalised (final values, applied everywhere they occur)

| Quantity | Final value |
|---|---|
| Recommended build | Tier 1 = TCO model D3 (26 cameras + ≤16 grade-C nodes; ceiling 16–26, +₹0.27–0.72 L) |
| Tier 1 TCO | ₹8.17 L / ₹11.73 L unreconciled; **₹8.6–9.7 L (5-yr) / ₹12.3–14.0 L (10-yr) reconciled** vs vendor mid ₹8.61 / ₹12.61 L → **parity to ~12% dearer** |
| D2b TCO | ₹7.26 L / ₹10.48 L unreconciled; ₹7.7–8.7 L / ₹11.0–12.7 L reconciled |
| Break-even vendor price (10% AMC) | D2b ≈₹3,400 unreconciled, ≈₹3,700–4,300 reconciled; **Tier 1 ≈₹4,000 unreconciled, ≈₹4,300–4,900 reconciled** |
| Labour headroom | ₹63k/yr (D2b unreconciled); **₹15–36k/yr (≈0.04–0.1 FTE) for Tier 1 reconciled**; owner ≤0.1 FTE |
| Campus-scale saving | 19–21% on model prices → **0–9%** after boards, Jetsons and VPS |
| Per added site | ₹2.0 L (model) → **≈₹2.4–2.9 L + uplink radio**; open-ground reset labour ≈₹17–49k/yr (87–122 h) |
| Vendor witness-2 trigger | ≤₹3,000/slot all-in, open data, AMC ≤10%/yr (4 places) |
| Vendor sensor AMC (5 yr) | ₹0.5–2.3 L ex-GST; like-for-like vs Tier 2 ≈₹4.5–11.7 L vs ₹4.7–10.7 L (parity) |
| Tier 2 cost | ₹3.7–8.1 L (≈₹9.0 L with TF-Luna) |
| Vendor at ₹7,500/slot | ≈₹13.8 L (5-yr); Tier 1 ~30–38% cheaper |
| Backend gap | ≈₹7–12k/yr at a 1-min heartbeat (self-host ≈₹15.9k/yr; Firestore ≈₹5–7k/yr pilot); Firestore ≈₹1.4–2.2k/month at 15 s freshness → parity |
| Car-bay cameras | 26 (model priced 25; footnoted) |
| Full build-out | 52–64 dedicated views + 3 ramp = **55–67 cameras**; **88–100 inferences/s**; two Orin Nano Super or one Orin NX |
| Cable | ~1,380 m (car bays + ramps) + ~0.8–1.5 km (stall cameras) |
| Occupied latency p95 | Budget ≤5.9 s board / ≤6.6 s app; **contract ≤6 s board / ≤7 s app** |
| Free latency | p50 ≈ N + 1.1 s; p95 ≈ N + 3.9 s board / N + 4.6 s app; **≈11–15 s at N = 10 s**, ≈6–10 s at N = 5 s; N cap ≈10.4 s (15 s contract) / ≈15.4 s (20 s) |
| Polling-only app latency | +4–7 s; app free p95 ≈18.6–21.6 s at N = 10 s |
| Timers | Lease TTL 15 s; renewal ≤5 s (not stored as events); board stale 15 s; MQTT expiry 30 s; keep-alive 10 s; edge heartbeat 10 s; **app Live ≤15 s / Delayed 15–30 s / Not live >30 s** (60 s superseded); liberal override ≤10 min or next sensor decision; conservative overrides end of day |
| State machine | OCCUPIED on 2 of the last 3 samples; starting N = 10 s |
| M1b target | ≤0.28 per 1,000 known-occupied bay-hours (two-witness), ≤0.56 (camera-only); Gate A soak ≥10,800 (≥5,400) bay-hours |
| Launch promise | Effectively ≤1/500 under Tier 1 (≈1.8 wrong "free" per six-day week); ≤1/1,000 needs Tier 2 |
| Live-audit timing | ~120 camera-only frees/day → 1,497 in ≈2.5 weeks; 2,995 in ≈20 weekdays once all bays are two-witness; a 16-bay class → ~6 months |
| Correlation | 1/1,000 needs ρ ≤≈0.09 (1/500: ≤≈0.19); reported, not gated |
| Trial power | 240–960 free events → ≤1/80–1/300 |
| Turnover sensitivity | One 30-day replay reaches 2,995 only at ≥1.42 departures/bay/weekday |
| Per-camera floor | ≥60 clean audited frees per camera's bays at Gate B |
| 2W margin | Random-walk term 5 places (600 crossings at 1%), 7 at 3%, plus a bias term p_in·n_in |
| 2W cost per place | ≈706–1,681 (≈2,115 with contingency), ex-GST, labour excluded |
| 2W Gate 1 | Grey ≤5% of stall-hours over the day, ≤10% in the 08:30–10:30 peak |
| Peak window | 08:30–10:30 (contract, Gate 1, aisle-occlusion reporting) |
| Accuracy example | 98.75% (97.5% if arrivals lag) |
| Board | 6 s read at ≤17 km/h (conservative) / ≤30 km/h (MUTCD); bands MANY / FEW / FULL; ≈70 W average, ≈613 kWh/yr, ≈₹2.8–5.5k/yr |
| Campus VM | ₹600/month incl. IT staff share; power alone ≈₹263 |
| Edge power | Rack 50–75 W + 200–400 W of basement cameras (estimate) |
| Retention | bay_state 90 days; other raw events 13–24 months; aggregates indefinite; system/access logs 180 days; acceptance recordings/crops ≤30 days |
| Accessible bays | ~8 of 96 (2 per 25); 96 → ~92 if marked at 3.6 m |
| Fisheye | 12–16 units at UC's mount height; ≈₹1.5–2.0 L generic 5 MP |
| Atomic items | 61 (46 + 15) |
| Imagery | Three term-time weekdays after UC opened, plus 2024-05-17 (a Friday, probably summer break) |
| Working week | 0.9 wrong frees per six-day week (0.75 per five-day week) at 1/1,000 |
| Sensor-bay wording | "≤16 grade-C bays that cameras see poorly or not at all (ceiling 16–26)" everywhere |

## Hunk-size disclosure

All inserted subsections are under 600 words. Five ordinary replacement hunks exceeded the 250-word guide (about 280–430 words each), because each rewrote a whole table block or paragraph that several findings touched:
- phase-table rows 0–2;
- the break-even paragraph;
- checklist rows 15–19;
- the first Appendix B block (a STRUCTURAL Section column);
- the 8-bay trial paragraph.

No content outside the findings was changed in those hunks.

## STRUCTURAL items left undone

- **I23:** moving "What changed" and the statistics to appendices, and collapsing Appendix A (declined).
- **W13:** a full RACI matrix and Gantt chart (replaced by a dated table and an ordered approval list). Procurement lead times are still unknown.
- **I11:** the CONTEXT.md update, which is outside the report.
- **I12:** anchor links for every in-text pointer (only the key ones were linked).
