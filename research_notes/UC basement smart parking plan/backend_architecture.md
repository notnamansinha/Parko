# Backend, Realtime Delivery & Hosting for AU Campus Live Parking (research notes, 2026-11-27)

> Scope note (coordinator update, 2026-11-27): **no number plates will be read.** Events are anonymous: entry/exit by vehicle type + direction + level, per-bay occupied/free changes, zone counts, all timestamped. The admin/guard side is now only **manual override/corrections + system health**. The "restricted plate-level data" angle is dropped, and the privacy section below reflects that.
>
> Currency used throughout: **US$1 = ₹93.5** (mid-market around 18 Nov 2026: HDFC Sky reported 93.27 in early trade on 18 Nov 2026, and a mid-market page showed ~93.5) and **€1 ≈ ₹104** (sources range from 102.5 to 106 in Nov 2026, so treat this as ±2%). Sources: [HDFC Sky, 18 Nov 2026](https://hdfcsky.com/news/rupee-rises-24-paise-to-93-27-against-us-dollar-in-early-trade-november-18-2026); [therighttrader mid-market](https://therighttrader.com/convert/1-usd-to-inr); [exchange-rates.org EUR/INR 105.08 on 6 Nov 2026](https://www.exchange-rates.org/Rate/EUR/INR); [bestexchangerates EUR/INR 102.47 on 19 Nov 2026](https://bestexchangerates.com/rates/EUR/INR/?amount=50&side=ccy2).

---

## Q0. Workload sizing: real headcount, load assumptions, and what drives cost

### Takeaway
Ahmedabad University is much smaller than the brief's upper bound: about **3,800 students and about 175 full-time faculty**, so roughly 4–5k people including staff. Realistic peak concurrency is in the hundreds, not tens of thousands. The 20,000-user figure is still useful as a stress/design ceiling. For every managed realtime service, cost is driven by **messages delivered = events published × concurrent subscribers**, not by event volume alone.

### Cited Findings
- The official AU "About Ahmedabad" page lists **3,785 students, 175 full-time faculty, 29 programmes** — [ahduni.edu.in](https://ahduni.edu.in/media/). Careers360 gives about 3,500 students and 175 faculty — [Careers360](https://www.careers360.com/university/ahmedabad-university-ahmedabad). A university-linked 2023-24 profile gives 3,918 students and 177 sanctioned faculty posts (source attribution unclear in search results) — [education.gov.in compendium](https://education.gov.in/sites/upload_files/mhrd/files/ebook/universirt-compendium/gujrat/Ahmedabad-University.pdf).
- AU also publishes a Dec 2025 factsheet and an NIRF 2026 report with enrolment data. The factsheet PDF returned HTTP 403 to automated fetch — [factsheet_dec15_2025.pdf](https://ahduni.edu.in/site/assets/files/13697/factsheet_dec15_2025.pdf); [NIRF 2026 report](https://ahduni.edu.in/site/assets/files/7300/nirf_2026_overall_report-ahmedabad_university_1.pdf).
- Supabase bills each Broadcast message once for the sender plus once per subscribed client that receives it (4 listeners → 5 messages). Database-change events are counted per listening client — [Supabase: Manage Realtime Messages usage](https://supabase.com/docs/guides/platform/manage-your-usage/realtime-messages).
- Pusher counts REST API publishes plus every message delivered to every connected client (1 publish to 50 subscribers = 51 messages) — [Pusher/Bird docs](https://docs.bird.com/pusher/channels/channels/limits/how-is-my-message-count-calculated-in-channels); [Comparably FAQ summary](https://www.comparably.com/companies/pusher-com/faqs).
- Firestore charges one read each time a document in a listener's result set is added or updated, per listener — [Firebase: Firestore billing](https://firebase.google.com/docs/firestore/pricing).

### Inferences (labelled assumptions used in all cost estimates)
- **A1 Population:** campus about 5,000 (3,785 students + 175 FT faculty + an assumed ~1,000 staff/visiting faculty). The design ceiling is 20,000, per the brief. Multi-campus is a hypothetical 10 sites / ~15k people expected, 20k concurrent stress.
- **A2 Vehicle movements:** 1,500 per site per day (assumed for a 2-level basement dominated by 2-wheelers, with about 2 turnovers per space), 40% of them in 08:00–10:00.
- **A3 Client-visible messages published:** 2 per movement (ramp/zone count change, then bay/level settle; derived counts are merged into one delta) → **3,000 per site per day**: 1,200 in the peak window and 1,800 across the 12-hour off-peak.
- **A4 Message size:** about 300 B per JSON delta including framing. Site snapshot about 10 KB gzipped. 26 active days per month.
- **A5 Concurrency.** Each client subscribes to about 1.5 site channels; subscribers per site = total concurrent × 1.5 / sites.
  - *Expected* (session model: about 60% of people open the app once in a 30-minute burst with ~2-minute sessions; doubled for safety): pilot 300 peak / 40 off-peak; campus 400 / 50; multi 1,500 / 200.
  - *Stress* (brief's ceiling held for the full 2-hour peak): pilot 1,000 / 100; campus 5,000 / 500; multi 20,000 / 2,000.
- **Deliveries per month** = 26 × Σsites (peak msgs × peak subscribers/site + off-peak msgs × off-peak subscribers/site):

| Scale | Expected deliveries/month | Stress deliveries/month | Arithmetic (per day) |
|---|---|---|---|
| Pilot (1 site) | **11.2 M** | **35.9 M** | exp: 1,200×300 + 1,800×40 = 432k; stress: 1,200×1,000 + 1,800×100 = 1.38M |
| Campus (4 sites) | **22.2 M** | **269 M** | exp: 4×(1,200×150 + 1,800×18.75) = 855k; stress: 4×(1,200×1,875 + 1,800×187.5) = 10.35M |
| Multi (10 sites) | **84.2 M** | **1,076 M** | exp: 10×(1,200×225 + 1,800×30) = 3.24M; stress: 10×(1,200×3,000 + 1,800×300) = 41.4M |

- **Delta bandwidth** (deliveries × 300 B): pilot 3.4 / 10.8 GB; campus 6.7 / 80.7 GB; multi 25.3 / 323 GB per month (expected / stress).
- **Snapshot loads** (sessions/day × 10 KB × 26): pilot 3k / 10k sessions → 0.8 / 2.6 GB; campus 6k / 60k → 1.6 / 15.6 GB; multi 18k / 200k → 4.7 / 52 GB.
- **Connection-minutes/month** (peak conc × 120 + off-peak conc × 720, × 26): pilot 1.7M / 5.0M; campus 2.2M / 25M; multi 8.4M / 100M.
- **Edge → cloud:** 3,000 events + 8,640 heartbeats (one every 10 s) per site per day → about 0.35M messages per site per month (pilot 0.35M, campus 1.4M, multi 3.5M). One gateway connection per site = 43,200 connection-minutes per month.
- The event rate is tiny (peak about 0.17 msg/s per site). Any database or broker handles the ingest. **The only meaningful cost variable is fan-out**, so services that bill per delivered message carry stress-case risk, while flat-priced servers do not.

### Gaps
- I could not fetch the official Dec-2025 factsheet or NIRF 2026 (403 or not attempted), so the staff headcount is unknown. The ~1,000 staff figure is an assumption.
- No data on actual UC basement capacity or daily turnover. A2 should be replaced with ramp counts from the pilot.
- There is no measured app-usage curve. A5 is a model, and the pilot should log real concurrency.

---

## Q1. Firebase: Realtime Database vs Cloud Firestore for live listeners

### Takeaway
At AU's real scale both Firebase databases are cheap: ₹0 to a few thousand rupees a month at expected load. Firestore (Mumbai) bills per listener-read and RTDB (Singapore only) bills per GB downloaded, so both scale linearly with concurrency × change rate. Neither Firebase database offers a hard spending cap, RTDB has no Mumbai region, the free Spark plan caps RTDB at 100 connections, and moving off Firebase later means rewriting the realtime layer.

### Cited Findings
- **RTDB pricing (Blaze):** 200K simultaneous connections per database (more with multiple DB instances); 1 GB stored free then $5/GB; 360 MB/day downloaded free then **$1/GB**. Spark: 100 simultaneous connections, 1 GB stored, 10 GB/month downloaded — [Firebase pricing](https://firebase.google.com/pricing).
- **RTDB limits:** 200,000 simultaneous connections per database; about 1,000 writes/s per database (soft); about 100,000 simultaneous responses/s; Spark limited to 100 connections — [Firebase RTDB limits](https://firebase.google.com/docs/database/usage/limits).
- **RTDB locations are only us-central1, europe-west1 and asia-southeast1 (Singapore); asia-south1 (Mumbai) is not supported.** Location can't be changed after creation; multiple RTDB instances need Blaze — [Firebase RTDB locations](https://firebase.google.com/docs/database/locations).
- **Firestore free quota:** 1 GiB stored, 50k reads/day, 20k writes/day, 20k deletes/day, 10 GiB/month egress; per-100k prices are delegated to Google Cloud pricing — [Firebase pricing](https://firebase.google.com/pricing); [Firestore billing docs](https://firebase.google.com/docs/firestore/pricing).
- **Firestore listener billing:** one read each time a document in the result set is added or updated (or leaves the set because it changed). With offline persistence on, a listener disconnected for more than 30 minutes is billed as a brand-new query. With persistence off, every reconnect is billed as a new query — [Firestore billing docs](https://firebase.google.com/docs/firestore/pricing).
- Firestore's pricing page lists Mumbai (asia-south1) as a location. A visible price table shows **$0.03 per 100k reads** for another Asia/Europe region group, and the Mumbai row could not be extracted — [Google Cloud Firestore pricing](https://cloud.google.com/firestore/pricing?hl=uk). Firestore Enterprise edition has "real-time update units" (50K/day free) — [Firebase pricing](https://firebase.google.com/pricing).
- **No hard cap:** budget alerts only email and do not pause services. "Spend caps" exist only for some products (AI Logic, App Hosting, Cloud Functions, Extensions), not Firestore/RTDB. Enforcement isn't instantaneous and overages during the delay are billed — [Firebase spend caps](https://firebase.google.com/docs/projects/billing/spend-caps); [Firebase: avoid surprise bills](https://firebase.google.com/docs/projects/billing/avoid-surprise-bills).
- **Cloud Functions (needed to ingest edge events) are Blaze-only:** 2M invocations/month free then $0.40/M; Blaze includes $300 credit if eligible — [Firebase pricing](https://firebase.google.com/pricing).
- **Hosting:** 10 GB storage and 360 MB/day transfer free; Blaze transfer then $0.15/GB — [Firebase pricing](https://firebase.google.com/pricing).
- **Platform-wide outage risk:** the 12 June 2025 Google Cloud Service Control incident had a total impact of about 7.5 h across dozens of GCP services — [Google Cloud status incident](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW); [ThousandEyes analysis](https://thousandeyes.com/blog/google-cloud-outage-analysis-june-12-2025). (I found no source specifically naming Firebase RTDB/Firestore as affected.)

### Inferences
- **RTDB cost** (GB downloaded = (deltas + snapshots) × 1.3 assumed protocol/TLS overhead, minus ~10.8 GB/month free, × $1):
  - Pilot: 5.4 GB → ₹0 expected; 17.4 GB → 6.6 × $1 = **₹617** stress.
  - Campus: 10.7 GB → **₹0** expected; 125 GB → 114 × $1 = **₹10,696** stress.
  - Multi: 39 GB → **₹2,637** expected; 488 GB → **₹44,571** stress.
- **Firestore cost** (one site-summary document per site, so reads ≈ deliveries; assumed $0.036/100k Mumbai, minus 1.5M free per month):
  - Pilot: **₹327** expected / **₹1,157** stress.
  - Campus: 20.7M × $0.36/M = $7.5 → **₹698** expected; 267.6M → $96 → **₹9,007** stress.
  - Multi: **₹2,785** expected / 1,075M → $387 → **₹36,180** stress.
  - Plus internet egress above 10 GiB (rate not verified).
- **Data-model trap:** if each bay were its own Firestore document, every session would cost about 300 reads per site viewed. At campus stress that is 60k sessions × 1.5 × 300 ≈ 27M reads/day, so keep one compact document per site/level (bitmap of bays) under the 1 MiB doc limit.
- RTDB in Singapore adds an international round trip for every update compared with Mumbai. I found no measured Ahmedabad→Singapore RTT source.
- **Spark (free) is unusable:** RTDB allows 100 connections, and there are no Cloud Functions for ingest.
- **Lock-in:** both use proprietary SDKs and security-rules languages. Edge ingest, listeners and rules would all need rewriting to leave.
- **Fit for "no stale free":** RTDB `.info/connected` and Firestore metadata (`fromCache`) let clients detect staleness, but the application still needs sequence numbers and heartbeats (see Q8).

### Gaps
- The exact Firestore asia-south1 read/write prices could not be extracted (JS-rendered table). Verify in the GCP pricing calculator.
- RTDB's exact metering of protocol/SSL overhead in "GB downloaded" was not confirmed. The 1.3× factor is an assumption.
- No Ahmedabad↔Singapore latency measurement was found.

---

## Q2. Supabase: Realtime (Postgres Changes vs Broadcast vs Presence), quotas, Mumbai, pricing, self-hosting

### Takeaway
Supabase is the closest managed match to the colleague's Postgres-centric design and has a Mumbai region. Use **Broadcast-from-database (triggers)**, not Postgres Changes. Because Supabase bills each delivered message ($2.50/M over 5M on Pro), cost is about ₹4–7k/month at expected campus load but about ₹68k at stress and lakhs at multi-campus stress. Free projects pause after a week of inactivity, so the Free plan can't run production.

### Cited Findings
- **Realtime quotas** (concurrent connections / messages per second):
  - Free: 200 / 100.
  - Pro: 500 / 500.
  - Pro with spend cap off: 10,000 / 2,500.
  - Team: 10,000 / 2,500.
  - Enterprise: 10,000+.
  - All plans: 100 channels per connection. Broadcast payload is 256 KB on Free and 3,000 KB on paid plans. Broadcast replay retention is 72 h.
  - Source: [Supabase Realtime limits](https://supabase.com/docs/guides/realtime/limits).
- **Pricing:**
  - Pro from $25/month: 8 GB DB, 250 GB egress, 100k MAU, **500 peak Realtime connections then $10 per 1,000**, **5M Realtime messages then $2.50/M**.
  - Free: 200 connections, 2M messages, 500 MB DB.
  - Compute: Micro $10, Small $15, Medium $60; Pro includes $10 compute credit.
  - **Free projects pause after 1 week of inactivity.**
  - Source: [Supabase pricing](https://supabase.com/pricing).
- **Message counting:** one broadcast counts once for the sender plus once per receiving subscriber. Realtime egress is metered separately from messages — [Supabase: Realtime messages usage](https://supabase.com/docs/guides/platform/manage-your-usage/realtime-messages); [Realtime egress FAQ](https://supabase.com/docs/guides/troubleshooting/realtime-egress-faq).
- **Mumbai:** ap-south-1 (South Asia, Mumbai) is a selectable specific region. Region choice is a data-location control and can't be changed after creation — [Supabase regions](https://supabase.com/docs/guides/platform/regions).
- **Postgres Changes scaling:**
  - Every change is authorised against each subscriber (100 subscribers = 100 checks) and processed on a single thread, so larger compute doesn't meaningfully help.
  - Benchmarks on Micro with RLS: 500 clients → p95 228 ms; 3,000 clients → 5 changes/s, p95 616 ms. Without RLS, 100,000 clients on Large–16XL → p95 4.95 s.
  - Supabase advises using Broadcast above about 3,000 concurrent subscribers.
  - Source: [Supabase Postgres Changes](https://supabase.com/docs/guides/realtime/postgres-changes).
- **Recommended pattern:** a Postgres trigger calls `realtime.broadcast_changes()`, and clients subscribe to private channels authorised by RLS policies on `realtime.messages`. Supabase calls this "the recommended method for scalability and security" — [Supabase: subscribing to database changes](https://supabase.com/docs/guides/realtime/subscribing-to-database-changes).
- **Reliability record (2025):** a ~4 h platform-wide API connectivity incident on 12 June 2025 — [Supabase status](https://status.supabase.com/incidents/bzrg2nmfmnkq). Realtime cluster-instability incidents in Sep–Oct 2025, including one reported as global — [isdown: realtime global cluster instability](https://isdown.app/status/supabase/incidents/453924-realtime-global-cluster-instability); [isdown: realtime cluster instability](https://isdown.app/status/supabase/incidents/449405-realtime-cluster-instability).

### Inferences
- **Cost** (Pro, Mumbai, Broadcast; messages = deliveries + publishes):
  - Pilot: 11.3M − 5M = 6.3M × $2.5 = $15.8 + $25 → **₹3,812** expected. Stress: 36.0M → $77.4 + $25 + $10 (500 connections over) → **₹10,509**.
  - Campus: 22.5M → $43.9 + $25 → **₹6,440** expected. Stress: 269.4M → $661 + $25 + $45 (4,500 connections over) → **₹68,349**.
  - Multi: 85M → $200 + $25 + $10 + ~$5 (Small compute) → **₹22,440** expected. Stress: 1,077M → $2,680 + $195 + $25 ≈ **₹2.7 lakh**, and 20k connections exceeds even Pro no-cap's 10,000 quota, so it needs Enterprise.
  - The stress case needs **spend cap off** (otherwise hard limits of 500 connections and 500 msg/s).
- **Mitigations if choosing Supabase:**
  - Send live deltas only to clients viewing a site-detail screen; serve the campus overview from a CDN-cached snapshot.
  - Self-host Supabase or just its Realtime server (open source) on a VPS to remove per-message billing. This is the same cost profile as Option B, but with more moving parts.
- Postgres Changes' single-threaded RLS check makes it a poor fit for the 8–10 AM burst. Broadcast avoids it.
- Presence is not needed for a parking board. It should not be enabled, because Presence messages count toward quota.

### Gaps
- Whether the "$10 per 1,000 peak connections" overage is pro-rated or block-rounded was not confirmed. I assumed block-rounded.
- No public postmortems were found for the 2025 Realtime incidents.
- Self-hosted Supabase operational effort was not benchmarked.

---

## Q3. AWS (ap-south-1), Azure Web PubSub, GCP Pub/Sub + Cloud Run

### Takeaway
A pure-AWS serverless design is fully available in Mumbai: IoT Core for edge MQTT, Lambda, DynamoDB, and AppSync Events or API Gateway WebSockets for fan-out. It is robust and cheap at expected load (about ₹1–9k/month), but per-message fan-out pricing ($1/M) makes stress cases cost ₹26k (campus) to ₹1 lakh (multi), and the system has many moving parts for a student team. Azure Web PubSub bills per 1,000-connection unit and looks pricier. I could not make GCP Cloud Run + Pub/Sub a compelling option at this scale.

### Cited Findings
- **AWS IoT Core:** $0.08 per million connection-minutes; $1 per million messages (metered in 5 KB increments, Basic Ingest messages free); rules $0.15/M triggered plus $0.15/M actions; shadow/registry $1.25/M operations. 12-month free tier: 2.25M connection-minutes, 500k messages. New accounts since 15 Jul 2025 can get up to $200 Free Tier credits. **Mumbai-specific rates are not shown** (examples use Ireland/N. Virginia/Canada) — [AWS IoT Core pricing](https://aws.amazon.com/iot-core/pricing/).
- **API Gateway WebSockets:** $1.00 per million messages (32 KB increments), $0.25 per million connection-minutes; free tier 1M messages + 750k connection-minutes for 12 months (US East example) — [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/).
- **AppSync:**
  - GraphQL real-time updates $2.00/M; connection-minutes $0.08/M.
  - **AppSync Events: $1.00 per million operations**, which covers inbound publishes, outbound broadcasts, connections, subscriptions and pings. Connection-minutes $0.08/M. Real-time metered per 5 KB.
  - Free tier (12 months): 250k updates + 600k connection-minutes.
  - Source: [AWS AppSync pricing](https://aws.amazon.com/appsync/pricing/).
- **Lambda:** $0.20 per 1M requests; $0.0000166667 per GB-s (x86, US East example); free 1M requests + 400k GB-s per month — [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/).
- **DynamoDB:** on-demand throughput prices cut 50% (global tables up to 67%) effective 1 Nov 2024, in all regions — [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-dynamo-db-reduces-prices-on-demand-throughput-global-tables); [AWS Database Blog](https://aws.amazon.com/blogs/database/new-amazon-dynamodb-lowers-pricing-for-on-demand-throughput-and-global-tables). Pre-cut us-east-1 rates were $1.25/M write units and $0.25/M read units — [serverless.com](https://www.serverless.com/blog/dynamodb-on-demand-serverless).
- **Lightsail** (relevant as the "cheap AWS" path): 2 GB/2 vCPU $12, 4 GB $24, 8 GB $44 per month with IPv4. **Mumbai bundles get half the transfer allowance.** Managed DB from $15 (1 GB) / $30 HA — [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/).
- **Azure Web PubSub:**
  - Free tier: 20 concurrent connections, 20k messages/day.
  - Standard/Premium: 1,000 connections per unit; first 1,000,000 outbound messages per unit per day free; only outbound messages billed, metered in 2 KB units.
  - Central India appears in the region list. Per-unit $ prices did not render.
  - Sources: [Azure Web PubSub pricing](https://azure.microsoft.com/en-us/pricing/details/web-pubsub/); [Azure billing model](https://learn.microsoft.com/azure/azure-web-pubsub/concept-billing-model).
  - A third-party blog states about $1.61/unit/day (~$49/unit/month), unverified — [EPC Group](https://www.epcgroup.net/azure-web-pubsub-pricing-and-features-real-time-messaging).
- **GCP Cloud Run:** free tier of 180k vCPU-s, 360k GiB-s and 2M requests/month (request-based), or 240k vCPU-s / 450k GiB-s (instance-based). One snapshot shows $0.000024 per vCPU-s and $0.40 per M requests beyond free. Mumbai is listed but its rate wasn't visible — [Cloud Run pricing](https://cloud.google.com/run/pricing).

### Inferences
- **AWS serverless cost.** Pipeline: IoT Core → Rule → Lambda → DynamoDB → AppSync Events broadcast; S3+CloudFront for the PWA/snapshot. Inputs: AppSync ops = deliveries + publishes + 2 per session; DynamoDB at the assumed post-cut $0.625/M writes; US-region unit prices applied to Mumbai.
  - Pilot: $11.5 AppSync + ~$0.8 other → **₹1,150** expected; **₹3,516** stress.
  - Campus: 22.85M ops = $22.85 + 2.2M connection-minutes $0.17 + IoT $1.40 + rules $0.42 + Lambda $0.08 + DynamoDB $0.88 = $25.8 → **₹2,412** expected. Stress: 272.5M ops = $272.5 + $2.0 + $2.8 → **₹25,928**.
  - Multi: $93.9 → **₹8,780** expected. Stress: $1,103 → **₹1,03,112**.
  - First-year cost is near zero thanks to free tiers and $200 credits.
  - Excluded: CloudWatch Logs and CloudFront, which are typically small but unverified.
- **API Gateway WebSockets vs AppSync Events:** API Gateway WebSockets has no native broadcast. A Lambda must call PostToConnection once per client, adding Lambda time per delivery, so AppSync Events is the better AWS fan-out for "one update → many viewers" (inference from the operations model).
- **Azure Web PubSub** (at ~₹4,580 per unit-month from the unverified $49): pilot/campus expected 1 unit → **₹4,580**; campus stress 5 units → **≥₹22,900** plus overage on 5.35M msgs/day; multi stress 20 units → **≥₹91,600** plus overage. The Free tier (20 connections) can't even run the pilot.
- **GCP:** SSE/WebSocket on Cloud Run effectively needs an always-on instance. At the snapshot rate, 1 vCPU × 2.59M s ≈ $62/month before free tier and memory (rough, unverified for Mumbai) → about ₹5–6.5k/month, plus Cloud SQL. That is costlier and more complex than a VPS with no compensating benefit here.

### Gaps
- ap-south-1-specific prices for IoT Core, AppSync, API Gateway, Lambda and DynamoDB were not extracted; I assumed they match US East. Mumbai is sometimes slightly higher, so verify in the AWS Pricing Calculator.
- Azure Web PubSub's official per-unit price and per-million overage didn't render.
- GCP Pub/Sub pricing wasn't retrieved.

---

## Q4. Cloudflare: Workers + Durable Objects (WebSocket hibernation), KV/D1, Pub/Sub, India PoPs

### Takeaway
Cloudflare is the cheapest way to fan out to thousands of browsers: **outgoing WebSocket messages from Durable Objects are free**, hibernation removes idle duration charges, and Workers have no egress fees. A $5/month Workers Paid plan covers even the multi-campus stress case (about ₹470–560/month). Cloudflare also has PoPs in Ahmedabad and Mumbai. Durable Objects hold live state only, not the system of record. Each object has a 1,000 req/s soft limit, so shard by site. Cloudflare Pub/Sub (MQTT) is not a viable edge-ingest option.

### Cited Findings
- **Durable Objects (Workers Paid):**
  - 1M requests/month included, then $0.15/M. WebSocket messages count as requests.
  - 400k GB-s included, then $12.50/M GB-s, billed at 128 MB per object.
  - **Outgoing WebSocket messages and incoming protocol pings are free**; incoming messages are billed at 20:1. Creating a WebSocket connection = 1 request.
  - Hibernatable idle objects accrue no duration charges; `setWebSocketAutoResponse()` incurs no duration.
  - Cloudflare's worked example: 100 objects × 100 hibernatable connections, 1 msg/min per client → about $20.65/month versus $142.95 without hibernation.
  - SQLite storage billing starts in Jan 2026: 25B rows read and 50M rows written included, 5 GB-month included then $0.20/GB.
  - Source: [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/).
- **Durable Objects limits:** soft limit of **1,000 requests/s per object**; received WebSocket messages up to 32 MiB; CPU 30 s per request by default; 10 GB storage per object (Paid); unlimited number of objects. The limits page does not state a per-object WebSocket connection limit — [Durable Objects limits](https://developers.cloudflare.com/durable-objects/platform/limits/).
- **Workers:**
  - Free: 100k requests/day, 10 ms CPU.
  - Paid: **$5/month minimum** including 10M requests (+$0.30/M) and 30M CPU-ms.
  - Static asset requests are free and unlimited. **No bandwidth/egress charges** for Workers, KV or D1.
  - KV paid: 10M reads, 1M writes included. D1 paid: 25B rows read, 50M rows written, 5 GB included.
  - Source: [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/).
- **India footprint:** Cloudflare launched Mumbai, Chennai and New Delhi PoPs in 2015 — [Cloudflare blog](https://blog.cloudflare.com/cloudflare-launches-in-india-with-data-centers-in-mumbai-chennai-and-new-delhi/). **Ahmedabad was added in April 2022** — [Cloudflare blog, new cities April 2022](https://blog.cloudflare.com/new-cities-april-2022-edition). The 2022 total was 12 Indian cities — [same](https://blog.cloudflare.com/new-cities-april-2022-edition).
- **Cloudflare Pub/Sub (MQTT):** docs still describe a private beta — [Cloudflare Pub/Sub docs](https://developers.cloudflare.com/pub-sub). A docs-repo PR states the private beta was shut down on 20 Aug 2025. This is unofficial, weak evidence — [docs PR mirror](https://github.forks.workers.dev/cloudflare/cloudflare-docs/pull/26097).

### Inferences
- **Cost.** Each site gets one Durable Object channel, sharded further by connection bucket if needed. The core publishes each delta once to the site's object, which fans it out for free.
  - Multi stress: requests ≈ 5.2M WebSocket connects + 0.78M publishes + ~0.26M billable incoming (20:1) ≈ 6.3M → 5.3M × $0.15 = $0.80. Worker requests about 10.4M → $0.12. Duration about 780k wakes × 0.05 s × 0.125 GB ≈ 4.9k GB-s, well inside 400k.
  - Total ≈ $5.9 → **₹552/month**. Pilot and campus stay within the $5 minimum → **₹468/month**.
- Workers/CDN can also serve the **snapshot JSON** (cached at the Ahmedabad/Mumbai PoP for 1–2 s). That absorbs the 8–10 AM "everyone opens the app" burst without touching the core server.
- Durable Objects are a fan-out and cache layer. The authoritative event log stays in PostgreSQL (campus or VPS), so the Cloudflare part is replaceable (low lock-in): the client protocol can be plain WebSocket or SSE with seq numbers.
- If the AU network or a site uplink is down, Cloudflare still serves the last snapshot, but it will be stale. The client must show the "as of" timestamp and grey states (Q8).

### Gaps
- No documented per-object maximum WebSocket count. Durable Object fan-out latency to thousands of sockets wasn't benchmarked, so load-test before relying on a single object per site.
- Cloudflare Pub/Sub status was not officially confirmed.
- No current (2026) list of Indian Cloudflare cities was found.

---

## Q5. Self-hosted (campus or cheap VPS): app servers, databases, brokers, and how many SSE/WebSocket clients one small box handles

### Takeaway
A single small server (2–4 vCPU, 4–8 GB) is far beyond what AU needs. Go/epoll WebSocket servers hold 1M connections in about 1 GB RAM, and Centrifugo delivered to 1M connections (about 30M msgs/min, p99 200 ms) on about 10 cores in total. The cheapest serious hosting in or near India is **Lightsail Mumbai or DigitalOcean Bangalore at $12–24/month**. Hetzner Singapore is pricier and further away, and Oracle Always Free is unsafe for production. For the edge broker, **Mosquitto (EPL/EDL) or NanoMQ** suit a single-site local loop. EMQX moved to BSL 1.1 in 2025 (single node free; clustering needs a licence).

### Cited Findings
- **Go WebSocket capacity:** a demo reports more than 1M WebSocket connections with under 1 GB RAM using epoll — [eranyanay/1m-go-websockets](https://github.com/eranyanay/1m-go-websockets/blob/master/README.md). The goroutine-per-connection approach is estimated at about 24 GB for 3M connections — [Kamardin, freeCodeCamp](https://www.freecodecamp.org/news/million-websockets-and-go-cc58418460bb/). nbio reports 1M WebSocket connections at about 1 GB with 100k TPS (1 KB echo) — [lesismal/nbio](https://github.com/lesismal/nbio).
- **Centrifugo:**
  - Benchmark: 1M WebSocket connections, about 28–30M messages/min delivered, p99 latency 200 ms, about 10 CPU cores across nodes plus about 5% per Redis instance (Kubernetes, 2020) — [Centrifugo: million connections](https://centrifugal.dev/blog/2020/02/10/million-connections-with-centrifugo).
  - Supports WebSocket, SSE, HTTP-streaming, WebTransport and gRPC, and clusters via Redis or NATS.
  - Features: history/recovery, delta compression, "map subscriptions" (live key-value state sync), and a PostgreSQL stream broker — [Centrifugo intro](https://centrifugal.dev/docs/getting-started/introduction).
  - A 2026 post covers single-node idle connections from 200k to 1M with PRO tuning — [Centrifugo blog Aug 2026](https://centrifugal.dev/blog/2026/08/17/tuning-idle-connections).
- **SSE capacity evidence is thin:** WSO2's API gateway handled 5,000 concurrent SSE connections at 10 events/s with zero errors — [WSO2 perf results](https://apim.docs.wso2.com/en/4.3.0/install-and-setup/setup/deployment-best-practices/performance-tests-results-async/). I found no rigorous single-server 100k SSE benchmark — [mroth/sse-bench](https://github.com/mroth/sse-bench).
- **SSE browser constraint:** over HTTP/1.x, browsers allow only **6 SSE connections per browser per domain across all tabs** ("Won't fix" in Chrome/Firefox). HTTP/2 negotiates concurrent streams, default 100 — [MDN EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource).
- **MQTT broker benchmarks (vendor-run by EMQX, 2023):**
  - Pub-to-sub latency at 10K connections: Mosquitto p50 361 ms, NanoMQ 82 ms, EMQX 1 ms.
  - Mosquitto plateaued at about 80k msg/s in a high-rate test.
  - Fan-out: NanoMQ 3.16 ms average latency but 6.9 GB memory, versus Mosquitto 5.74 ms and 1 GB.
  - Sources: [EMQX 2023 comparison](https://www.emqx.com/en/blog/open-mqtt-benchmarking-comparison-mqtt-brokers-in-2023); [EMQX: Mosquitto vs NanoMQ](https://www.emqx.com/en/blog/open-mqtt-benchmarking-comparison-mosquitto-vs-nanomq).
  - An independent roundup notes these benchmarks were run by a vendor — [Altoros](https://www.altoroslabs.com/blog/a-collection-of-mqtt-broker-performance-benchmarks-2020-2023/).
- **EMQX licence:** from v5.9.0 (announced 7 May 2025) EMQX is under Business Source License 1.1. Single-node production use is free; clusters need a commercial licence; each version converts to Apache 2.0 after 4 years; it is "source-available", not OSI open source — [EMQX BSL announcement](https://www.emqx.com/en/blog/adopting-business-source-license-to-accelerate-mqtt-and-ai-innovation); [EMQX licence FAQ](https://www.emqx.com/en/content/license-faq).
- **VPS prices:**
  - DigitalOcean Basic: 1 GB $6, 2 GB $12, 4 GB/2 vCPU $24, 8 GB $48; Bangalore is listed as a region (regional pricing not shown) — [DigitalOcean droplet pricing](https://www.digitalocean.com/pricing/droplets).
  - Lightsail: 2 GB $12, 4 GB $24, 8 GB $44; Mumbai transfer allowance halved — [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/).
  - **Hetzner Singapore:** CPX12 (1 vCPU/2 GB) €15.99, CPX22 (2 vCPU/4 GB) €26.99, CPX32 (4/8 GB) €49.49, with only 0.5–2 TB traffic and **€7.40 per extra TB**. EU locations are cheaper (CPX22 €19.99 with 20 TB) but far from India — [Hetzner regular performance](https://www.hetzner.com/cloud/regular-performance/).
- **Oracle Always Free:** idle instances may be reclaimed (95th-percentile CPU below 20% over 7 days), and reclaimed resources are permanently deleted — [Oracle Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm). 2026 reports say A1 limits were halved without announcement — [InfoQ, Jul 2026](https://infoq.com/news/2026/07/oracle-cloud-free-tier-limits/).

### Inferences
- **Sizing:** at stress (campus 5,000, multi 20,000 concurrent) with under 1 msg/s per site, one 4 GB VPS running Centrifugo (Go) easily holds the connections. The colleague's FastAPI can stay as the API/ingest layer, but long-lived fan-out is better in a Go hub (Centrifugo) or a Redis/NATS-backed broadcaster than in Python request handlers. I found no FastAPI/uvicorn SSE concurrency benchmark (see Gaps).
- **Cost:**
  - Lightsail Mumbai: pilot 2 GB $12 → **₹1,122**; campus 4 GB $24 → **₹2,244**, or an HA pair → **₹4,488**; multi 2 × 8 GB $88 → **₹8,228**.
  - Hetzner Singapore CPX22 €26.99 → about ₹2,807, so it is dominated by Lightsail/DigitalOcean India on price, latency and residency.
- **Campus self-host running cost** (assumed: 40 W × 730 h = 29 kWh × ₹9/kWh ≈ ₹263, plus domain ≈ ₹80) is about **₹300–600/month per server**. Capex and edge PCs are covered by the hardware research stream.
  - The real costs are student ops time, IT approvals, power/UPS, and the campus uplink as a single point of failure for off-campus users.
- **Edge broker choice:** with only a handful of clients per site (edge PC, gate board, local dashboard), broker performance differences are irrelevant. Choose on footprint, licence and bridging. Mosquitto or NanoMQ at each site; on the core, Mosquitto, NanoMQ, or NATS (MQTT gateway + JetStream). Avoid EMQX clustering because of BSL licensing.
- **Database:** PostgreSQL 16 is right for the authoritative event log and current-state tables. TimescaleDB is optional; at about 3,000 events/site/day (about 1.1M rows/year/site) plain partitioned Postgres suffices.
- Prefer **SSE over HTTP/2** (or WebSocket) behind Cloudflare/Caddy. Plain HTTP/1.1 SSE breaks when a user opens more than 6 tabs.

### Gaps
- No credible benchmark for FastAPI/Starlette SSE concurrency per worker was found. Load-test (k6/sse-bench) before committing to Python-only fan-out.
- Mosquitto/NanoMQ latency at *low* rates on an ARM/x86 edge box was not benchmarked (vendor tests are at 10k+ connections).
- Oracle's current Always Free limits remain disputed.

---

## Q6. Managed realtime services: Ably, Pusher, PubNub, Centrifugo

### Takeaway
Hosted pub/sub services (Pusher, Ably, Azure Web PubSub) are priced for apps with heavy per-connection or per-message usage. For AU they would cost ₹4.5–9k/month at expected load and ₹47–84k at stress, on top of a core server, for a job that one $5 Cloudflare plan or a self-hosted Centrifugo does. **Centrifugo (self-hosted, Go)** is the strongest "managed-like" building block: it brings recovery, seq/offset handling and SSE/WebSocket transports for free.

### Cited Findings
- **Pusher Channels plans** (price / max concurrent connections / messages per day):

| Plan | Price | Connections | Messages/day |
|---|---|---|---|
| Sandbox | free | 100 | 200k |
| Startup | $49 | 500 | 1M |
| Pro | $99 | 2,000 | 4M |
| Business | $299 | 5,000 | 10M |
| Premium | $499 | 10,000 | 20M |
| Growth | $699 | 15,000 | 40M |
| Plus | $899 | 20,000 | 60M |

  Source: [Pusher Channels pricing](https://pusher.com/channels/pricing/). Each delivery to each subscriber counts as a message — [Pusher/Bird docs](https://docs.bird.com/pusher/channels/channels/limits/how-is-my-message-count-calculated-in-channels).
- **Ably** now bills by monthly active users: Free up to 500 MAU; Pro $29 at 1K MAU; Business $349 at 1K MAU; Enterprise custom. Overage per MAU was not shown — [Ably pricing](https://ably.com/pricing).
- **Centrifugo:** open source, with WebSocket/SSE/HTTP-streaming, history and recovery, Redis/NATS scaling, and a PRO edition — [Centrifugo intro](https://centrifugal.dev/docs/getting-started/introduction); recovery via offset/epoch — [Centrifugo history & recovery](https://centrifugal.dev/docs/server/history_and_recovery).

### Inferences
- **Pusher cost** (messages/day = deliveries + publishes):
  - Pilot: 435k/day, 300 connections → Startup → **₹4,582** expected; stress 1.38M/day, 1,000 connections → Pro → **₹9,257**.
  - Campus: 867k/day, 400 connections → Startup → **₹4,582** (only 13% headroom on the daily cap); stress 10.36M/day, 5,000 connections → exceeds Business's 10M/day → Premium → **₹46,657**.
  - Multi: 3.27M/day, 1,500 connections → Pro → **₹9,257**; stress 41.4M/day, 20,000 connections → Plus → **₹84,057**.
  - Add a core VPS on top (₹1.1–8.2k).
- **Ably:** campus about 5,000 MAU (and 20k at the ceiling) is well past the 1K MAU in the Pro price, so it can't be costed without the overage rate (gap). It is likely at least ₹2.7k/month.
- **Daily message caps** (Pusher) are a stale-state risk: if a plan's quota is hit mid-day, deliveries stop. That violates "no stale free states" unless the client falls back to snapshot polling.

### Gaps
- **PubNub pricing was not researched** (time/tool budget).
- Ably's MAU overage price was not shown on the pricing page.

---

## Q7. Cost comparison at three scales (INR/month), 8 options

### Takeaway
For AU's real size, **flat-priced self-hosting (campus or Mumbai VPS), optionally fronted by Cloudflare's $5 plan, is the cheapest by an order of magnitude at stress load and is insensitive to usage spikes** (about ₹0.8k–9k/month across all scales). Firebase/Firestore and AWS serverless are competitive at *expected* load but grow linearly with concurrency. Supabase, Pusher and Azure are the most expensive at stress.

### Cited Findings
- Unit prices are as cited in Q1–Q6: [Firebase pricing](https://firebase.google.com/pricing); [Supabase pricing](https://supabase.com/pricing); [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/); [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/); [AppSync pricing](https://aws.amazon.com/appsync/pricing/); [IoT Core pricing](https://aws.amazon.com/iot-core/pricing/); [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/); [Pusher pricing](https://pusher.com/channels/pricing/); [Azure Web PubSub billing](https://learn.microsoft.com/azure/azure-web-pubsub/concept-billing-model).

### Inferences
**Recurring cost, INR/month, "expected / stress"** (assumptions A1–A5 in Q0; ₹93.5/US$; excludes edge hardware, gate boards, and GST/taxes):

| # | Option | Pilot (1 site) | Campus (4 sites) | Multi (10+ sites) | Cost driver |
|---|---|---|---|---|---|
| A | **Colleague's stack, campus self-host** (FastAPI + PG16 + SSE, plus edge MQTT; Centrifugo or Redis fan-out) | ~₹300–600 (power + domain; ₹0 cloud) | ~₹600–1,000 (2 servers for HA) | per-campus server or move to B | Flat; ops time; uplink |
| B | **Same stack on Mumbai VPS** (Lightsail/DigitalOcean) | ₹1,122 | ₹2,244 (single) / ₹4,488 (HA pair) | ₹8,228 (2 × 8 GB) | Flat |
| C | **Hybrid: A or B core + Cloudflare Workers/DO fan-out + CDN snapshot** | ₹1,590 (B) or ~₹800–1,100 (A) | ₹2,712 / ₹4,956 (B HA) | ₹8,780 | Flat (+$5) |
| D | Supabase Pro, Mumbai, Broadcast | ₹3,812 / ₹10,509 | ₹6,440 / ₹68,349 | ₹22,440 / ~₹2.7 lakh (Enterprise) | Per delivered message + peak connections |
| E1 | Firebase RTDB (Singapore) + Functions + Hosting | ₹0 / ₹617 | ₹0 / ₹10,696 | ₹2,637 / ₹44,571 | Per GB downloaded |
| E2 | Firestore (Mumbai) + Functions + Hosting | ₹327 / ₹1,157 | ₹698 / ₹9,007 | ₹2,785 / ₹36,180 | Per listener-read (price assumption $0.036/100k) |
| F | AWS serverless Mumbai (IoT Core + Lambda + DynamoDB + AppSync Events + CloudFront) | ₹1,150 / ₹3,516 | ₹2,412 / ₹25,928 | ₹8,780 / ₹1,03,112 | Per delivered op |
| G | Pusher Channels + VPS core (B) | ₹4,582 / ₹9,257 (+₹1,122) | ₹4,582 / ₹46,657 (+₹2,244) | ₹9,257 / ₹84,057 (+₹8,228) | Connection/message tiers |
| (H) | Azure Web PubSub Standard + core (unverified unit price) | ~₹4,580 / ~₹9,160 | ~₹4,580 / ≥₹22,900 + overage | ~₹9,160 / ≥₹91,600 + overage | Per 1,000-connection unit |

- **Worked arithmetic** is shown per option in Q1 (E1, E2), Q2 (D), Q3 (F, H), Q4 (C), Q5 (A, B) and Q6 (G).
- **Sensitivity:**
  - Halving message size has no effect on per-message pricing (Supabase/Pusher/AppSync meter per message up to 5 KB or 32 KB), but halves RTDB/egress costs.
  - Halving concurrency halves D/E/F/G costs and leaves A/B/C unchanged.
- **Cheapest way to cut per-message costs on any platform:** send live deltas only to the site-detail screen, and serve overview counts from a CDN-cached snapshot (polled every 5–10 s or refreshed on focus).
- **Latency (transport only):** all options are well under 1 s at these rates. Supabase Postgres Changes is the exception (p95 228–616 ms at 500–3,000 clients; 4.9 s at 100k).
- **Lock-in ranking (low → high):** A/B (open source everywhere) < C (DO is a thin replaceable layer) < D (Postgres is portable; Realtime is open source) < F (many AWS-specific services) < E (proprietary DB + SDK + rules).

### Gaps
- TCO excludes staff/ops time, GST (18% on most cloud invoices in India — not verified here), backups/snapshots, and monitoring SaaS.
- Firestore Mumbai unit prices and AWS Mumbai unit prices are assumptions (see Q1/Q3).

---

## Q8. Reference architecture patterns: edge-first loop, store-and-forward, idempotency/sequence numbers, snapshot + delta, clock sync, heartbeats

### Takeaway
Correctness ("never show a wrong free") and offline gate boards come from **architecture patterns, not from the choice of cloud**:
- a site-local MQTT loop that drives the gate board;
- an append-only event log with per-site monotonic sequence numbers;
- snapshot + delta delivery with gap detection (Centrifugo's offset/epoch model is a ready implementation);
- durable store-and-forward from edge to core;
- heartbeat-based staleness that turns zones grey, never free.

### Cited Findings
- **Gap detection and recovery reference model (Centrifugo):**
  - Each publication gets an incrementing uint64 **offset** within a stream identified by an **epoch**. On reconnect the client sends its last epoch and offset; if every missed publication is still in history, they are replayed in order and deduplicated (`recovered: true`). Otherwise `recovered: false` and the app must **reload full state** from the database.
  - "History is a cache, not your source of truth."
  - A `cache` recovery mode delivers only the latest publication, suited to dashboards.
  - `force_positioning` periodically checks live clients and disconnects (code 3010) those with possible gaps.
  - Source: [Centrifugo history & recovery](https://centrifugal.dev/docs/server/history_and_recovery).
- **MQTT offline queueing:** brokers queue QoS 1/2 messages for clients that reconnect with clean session = false; QoS 0 is not queued — [NATS docs: MQTT QoS, sessions and retained](https://docs.nats.io/learn/mqtt/qos-sessions-and-retained). For Mosquitto bridges, offline buffering requires `cleansession false`, QoS ≥ 1, `persistence true`, an adequate `max_queued_messages`, and `queue_qos0_messages` / `upgrade_outgoing_qos` if publishers use QoS 0 — [Teltonika community](https://community.teltonika.lt/t/mqtt-bridge-message-caching/17605).
- **Bridge buffering is not bulletproof:** one user reported 33–62% uplink loss after outages despite `cleansession false` and `max_queued_messages 100000` — [ChirpStack support](https://support.chirpstack.io/questions/D1br).
- **Clock sync:** a typical internet-pool chrony client stays within a few milliseconds. With hardware timestamping and PTP-capable switches chrony reached about 2 µs stability — [chrony examples](https://chrony-project.org/examples.html). Plain NTP on a LAN gives roughly 200 µs–1 ms, and PTP with hardware support about 0.2 µs — [LWN](https://lwn.net/Articles/1000434/); [Red Hat](https://redhat.com/en/blog/combining-ptp-ntp-get-best-both-worlds).
- **SSE limits:** 6 connections per domain over HTTP/1.1 and about 100 streams over HTTP/2 — [MDN EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource).
- **Cloud outages happen:** Google Cloud's 12 June 2025 outage lasted about 7.5 h — [ThousandEyes](https://thousandeyes.com/blog/google-cloud-outage-analysis-june-12-2025). Supabase had Realtime cluster incidents in Sep–Oct 2025 — [isdown](https://isdown.app/status/supabase/incidents/453924-realtime-global-cluster-instability).

### Inferences (recommended reference architecture; these are design recommendations, not sourced facts)

**1. Site edge (per site, works with the internet down)**
- Detection PC runs an **occupancy state machine** with the fail-safe rule: a bay goes free only after N consecutive confirmed-empty samples; "unknown" → occupied/grey.
- The state machine publishes **retained** MQTT topics to a **site-local broker** (Mosquitto/NanoMQ), e.g. `au/{site}/{level}/{zone}/state`. The gate board (ESP32/HUB75) subscribes locally, and retained messages give it the current state immediately after a reboot.
- Every event carries `{site_id, edge_id, seq (per-site monotonic, persisted), event_id = site:seq, ts_edge (chrony-synced), type, payload}`.
- The edge writes each event to a **local SQLite outbox before publishing** and deletes it only after the core acknowledges that seq. Don't rely only on broker bridge queues, given the loss reports above.

**2. Edge → core transport**
- An MQTT bridge (QoS 1, persistent session) or HTTPS batch POST with idempotency keys.
- The core does `INSERT … ON CONFLICT (event_id) DO NOTHING`, then applies the event to a `current_state` table **only if seq = last_seq + 1**. If a seq gap appears, it requests a replay from the edge outbox. Out-of-order or duplicate events can never flip a bay to free.

**3. Core**
- PostgreSQL 16: append-only `events` (partitioned by month) + `current_state` + `overrides` (guard corrections as events too, with author and reason) + `health`.
- After each applied event the core:
  - publishes a delta `{site, seq, changes, as_of}` to the fan-out hub (Centrifugo / Redis pub/sub / NATS → SSE/WebSocket, or a Cloudflare Durable Object);
  - writes a **snapshot JSON per site** stamped with seq, served via CDN with a 1–2 s TTL.

**4. Client protocol (snapshot + delta)**
- The PWA fetches the snapshot (seq = N), subscribes from N, applies a delta only if its seq = last + 1, and otherwise refetches the snapshot.
- For SSE, `id: <seq>` enables browser auto-resume via the `Last-Event-ID` header (HTML spec behaviour; verify).

**5. "No stale free" safeguards**
- The server sends a heartbeat on the stream every 10–15 s.
- If a client sees no heartbeat for more than 30 s, it greys the whole UI and shows "last updated hh:mm:ss".
- Each zone carries `health` (camera heartbeat age). Any zone whose camera or edge heartbeat is older than a threshold is published as **"not monitored" (grey)**, never free.
- MQTT Last-Will messages from edge devices mark sites offline (standard MQTT feature; not separately sourced).

**6. Multi-site by design**
- `site_id` in every topic, table key and channel name; one channel per site plus a campus summary.
- Edge software is identical per site, with config-only differences (bay polygons, zones).

**7. Clock sync**
- chrony on every edge PC against a campus NTP server or `in.pool.ntp.org`. Millisecond accuracy is ample for entry/exit timestamps. PTP is unnecessary unless multiple cameras' frames must be fused at sub-ms precision.
- Order events by **seq, not timestamp**.

**8. Latency budget (event → screen, transport only)**
- Edge processing + local MQTT: tens of ms.
- Uplink to Mumbai/campus core + DB commit: tens of ms.
- Fan-out: tens to low hundreds of ms.
- Total is comfortably under 1 s. The dominant latency is the **deliberate "confirmed-free" debounce** in detection (1–2 fps × N frames), which is a detection-stream decision.

### Gaps
- No primary source was fetched for SSE `Last-Event-ID` auto-reconnect semantics or MQTT Last Will. Both are standard but should be confirmed in the HTML spec and the MQTT 3.1.1/5.0 spec.
- No measured Ahmedabad→Mumbai/Singapore RTT data was found.
- Mosquitto's current `max_queued_messages` default was not confirmed from the official man page.

---

## Q9. Auth, roles and privacy (updated for the anonymous, no-plate scope)

### Takeaway
AU email runs on **Google Workspace** (MX records point to Google), so admin/guard sign-in should use Google OpenID Connect, validating the `hd` claim = `ahduni.edu.in` plus a role allowlist. With no plates, the public occupancy feed is anonymous and probably isn't "personal data" under the DPDP Act, so the public app should need **no login at all**. That also keeps student data out of scope. The residual personal data is camera frames at the edge (keep on campus, process in memory) and admin account and audit logs.

### Cited Findings
- **DNS check (run 2026-11-27):**
  - `nslookup -type=mx ahduni.edu.in` → `aspmx.l.google.com` (priority 10), `alt1/alt2.aspmx.l.google.com`, `aspmx2/aspmx3.googlemail.com`, i.e. Google Workspace mail.
  - The SPF record includes `_spf.google.com` (plus Mailjet and Zoho Payroll).
  - TXT records also contain two `MS=ms…` Microsoft 365 domain-verification tokens and several `google-site-verification` tokens.
  - (Primary data from DNS; no URL.)
- **Google OIDC:** Google says to restrict access to a domain by checking the **`hd` claim in the ID token**, not the email domain. The `hd` request parameter only narrows the account picker — [Google OpenID Connect reference](https://developers.google.com/identity/openid-connect/reference); JupyterHub restricts sign-in via the `hd` claim — [JupyterHub oauthenticator](https://www.github.com/jupyterhub/oauthenticator/blob/main/oauthenticator/google.py).
- **DPDP Act s.2(t):** "personal data" means any data about an individual who is identifiable by or in relation to such data — [DPDPA s.2](https://dpdpa.com/dpdpa2023/chapter-1/section2.html); [FPF explainer](https://fpf.org/blog/the-digital-personal-data-protection-act-of-india-explained/).
- **DPDP Rules 2025** were notified on 13 Nov 2025. Cross-border transfer is permitted except to countries restricted by notification, subject to Rule 15 conditions. Most obligations (security safeguards, notices, breach reporting) apply after an 18-month phase-in ending around **13 May 2027** — [India Briefing](https://www.india-briefing.com/news/dpdp-rules-2025-india-data-protection-law-compliance-40769.html); [Hogan Lovells](https://www.hoganlovells.com/en/publications/indias-digital-personal-data-protection-act-2023-brought-into-force-).
- **Rule 6 security safeguards** include encryption, access controls, logging and audits. Breach intimation requires a detailed report within 72 h (secondary sources; numbering inconsistent) — [dpdpa.com Rule 6](https://www.dpdpa.com/dpdparules/rule6.html); [EY](https://www.ey.com/en_in/insights/cybersecurity/transforming-data-privacy-digital-personal-data-protection-rules-2025).
- **Supabase** region choice is "a data-location control, not proof of regulatory compliance" — [Supabase regions](https://supabase.com/docs/guides/platform/regions).

### Inferences
- **Roles:**
  - **public** (anonymous): counts and free-bay map; read-only, CDN-cached.
  - **guard**: SSO plus allowlist; can submit manual corrections, each stored as an override event with author, reason, expiry, and an audit trail.
  - **admin**: manages config/zones and sees health dashboards (camera/edge/board heartbeats).
  - Enforce roles in the API (or Supabase/Postgres RLS if Supabase is chosen). The public stream needs no row-level security because it is anonymous.
- **Microsoft Entra:** the `MS=` TXT tokens suggest the domain is also verified in a Microsoft 365/Entra tenant (e.g., for Office licensing). Mail clearly runs on Google, so **Google OIDC is the safer default**. Confirm with AU IT which IdP they want third-party apps to use.
- **Privacy pitch:** the scope change makes this a genuinely anonymous system (in line with the colleague's original stance).
  - Video never leaves the site edge and frames are discarded in memory.
  - The cloud receives only counts and bay states.
  - Data residency is therefore not a blocker for any option, including RTDB in Singapore. A Mumbai or campus host is still simpler to explain and lower-latency. (Not legal advice; AU's legal/IT office should confirm.)
- **Residual personal data to document:** admin/guard emails and audit logs; web server IP logs (minimise or truncate; avoid third-party analytics); CCTV frames processed transiently at the edge (covered by AU's existing CCTV notice, which IT/security should confirm).

### Gaps
- I did not confirm with AU IT whether third-party SSO (Google OAuth client in AU's Workspace, or Entra app registration) is permitted for student projects.
- The official Gazette text of the DPDP Rules was not read. Rule numbering differs across secondary sources.
- Whether aggregated occupancy derived from CCTV is "processing personal data" at the edge stage under DPDP was not addressed by any source found.

---

## Q10. Free/discounted programs (students/universities) and their risks for a long-lived system

### Takeaway
Student credits (GitHub Pack → DigitalOcean $200, Azure for Students $100/yr, AWS $200 new-account credits, Firebase Blaze $300) can fund the pilot for about a year. They are **tied to an individual student's account and eligibility**, expire, and are subject to supply limits, so a system meant to run for years must sit on a **university-owned billing account**, or on campus hardware or flat-rate plans the university pays for. Free tiers with reclamation (Oracle) or inactivity pausing (Supabase Free) are unsuitable for production.

### Cited Findings
- **GitHub Student Developer Pack:** lists DigitalOcean **$200 credit for 1 year** — [GitHub Education pack](https://education.github.com/pack). DigitalOcean's own page still says $100 — [DigitalOcean GitHub students](https://www.digitalocean.com/github-students). The Pack lists Azure access without a stated $ amount — [GitHub Education pack](https://education.github.com/pack).
- **Azure for Students:** **$100 credit usable within 12 months**, no credit card, renewable yearly while a full-time student aged 18+; unused credit doesn't roll over; limited supply of activations — [Azure for Students](https://azure.microsoft.com/en-us/free/students/); [offer terms MS-AZR-0170P](https://azure.microsoft.com/en-us/offers/ms-azr-0170p/).
- **AWS:** new accounts since 15 Jul 2025 can receive up to **$200 Free Tier credits**; IoT Core, API Gateway and AppSync free tiers last 12 months — [IoT Core pricing](https://aws.amazon.com/iot-core/pricing/); [AppSync pricing](https://aws.amazon.com/appsync/pricing/).
- **Firebase Blaze:** "$300 in free credit if you are eligible" — [Firebase pricing](https://firebase.google.com/pricing).
- **Cloudflare Workers Free:** 100k requests/day; Durable Objects on Free are SQLite-backed only, with daily limits (100k requests, 13k GB-s) and operations failing once exceeded — [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/); [DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/).
- **Supabase Free** projects pause after 1 week of inactivity — [Supabase pricing](https://supabase.com/pricing). **Oracle Always Free** idle instances can be reclaimed and permanently deleted — [Oracle docs](https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm).

### Inferences
- Use credits for **prototyping and load tests**, not as the production billing basis.
- At AU's scale the recurring cost of the recommended options (₹0.5k–9k/month) is small enough for a departmental budget, which removes the dependency on credits.
- **Cloudflare Free "fails closed":** exceeding a daily limit stops operations. For a public burst at 8–10 AM that is a risk, so use the $5 Paid plan for production.

### Gaps
- AWS Educate/Activate and Google Cloud for Education current terms were not retrieved.
- The current GitHub Pack DigitalOcean amount conflicts ($200 vs $100).

---

## Q11. Web app delivery: PWA vs native, push notifications (incl. iOS), offline behaviour

### Takeaway
A **PWA is sufficient and cheaper** than native apps for a read-mostly live map. iOS supports web push only for **Home Screen web apps (iOS 16.4+)** after a user gesture, so push ("UC B-1 2W now has space") is possible but opt-in and secondary. Offline mode must show the last snapshot with a prominent timestamp and greyed states, never live-looking "free" bays.

### Cited Findings
- Apple/WebKit: Home Screen web apps on iOS/iPadOS can request push permission only in response to direct user interaction — [WebKit: Web Push for Web Apps on iOS and iPadOS](https://webkit.org/?p=13878). Web Push is not supported in Safari tabs on iOS, only in Home Screen web apps — [Apple Developer Forums](https://developer.apple.com/forums/thread/732594).
- On iOS 26+, the "Open as Web App" option must stay on when adding to the Home Screen for push to work — [OneSignal docs](https://documentation.onesignal.com/docs/web-push-for-ios).
- Apple reversed its early-2024 plan to remove Home Screen web apps in the EU (secondary source). This is irrelevant for India but shows platform-policy risk — [MobiLoud](https://mobiloud.com/blog/progressive-web-apps-ios); a conflicting outdated claim appears at [MagicBell](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide).
- SSE needs HTTP/2 to avoid the 6-connections-per-domain cap — [MDN EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource).

### Inferences
- **Delivery:** host the PWA's static files on Cloudflare (free static assets) or Firebase Hosting, in any option, so the app shell loads from an Ahmedabad/Mumbai PoP even during the 8–10 AM burst.
- **Offline:** a service worker caches the app shell and the last snapshot. When offline, show "Offline — last updated hh:mm" with all bays rendered grey/neutral.
- **Native apps:** no need unless background geofenced alerts become a requirement. Native doubles build/maintenance effort for a student team.
- **Push:** treat as optional and low priority. Live viewing is the core use case, and push needs per-user subscriptions, which brings back personal data (push endpoints).

### Gaps
- No AU-specific data on the iOS/Android share among students. No measurements of PWA install rates in comparable campus apps.

---

## Summary recommendation for the report writer (inference, built on Q0–Q11)
1. **Recommended stack: Option C (hybrid), which keeps the colleague's core choices.**
   - **Edge:** site-local Mosquitto or NanoMQ broker + SQLite outbox; gate board subscribes locally (offline-safe).
   - **Core:** FastAPI (ingest/API/admin) + PostgreSQL 16 (event log + current state). Run it on campus for the pilot, which matches the colleague's plan and costs ₹0 cloud. Move it to a Mumbai VPS (₹1.1–2.2k/month) or run a campus+VPS pair for HA at campus scale.
   - **Fan-out:** Centrifugo (SSE/WebSocket, with built-in offset/epoch recovery) on the core, or Cloudflare Durable Objects + CDN-cached snapshot JSON ($5/month) to absorb the 8–10 AM burst and keep the public app up when the campus server is down.
   - **Total:** about **₹0.8k–1.6k/month (pilot), ₹2.7k–5k (campus), ₹8–9k (multi)**, flat regardless of usage spikes.
2. **Changes to the colleague's proposal:**
   - add the MQTT edge loop and outbox;
   - add per-site seq numbers + snapshot/delta protocol;
   - serve SSE over HTTP/2;
   - add heartbeat → grey logic;
   - move long-lived fan-out from Python handlers to a Go hub (Centrifugo) or Redis/NATS broadcaster;
   - make the public view login-free;
   - use Google SSO with `hd` check for guard/admin.
3. **Best managed alternative if the team must avoid ops:** Firestore (Mumbai) with one document per site, or Supabase Pro (Mumbai) with Broadcast. Both are cheap at expected load. Set budget alerts plus an automated billing-disable, and deliver deltas only to detail views to contain stress costs. Accept lock-in (Firebase) or per-message billing (Supabase).
4. **Not recommended:** Firebase Spark, Supabase Free, Oracle Always Free (pausing, reclamation, 100-connection cap); Pusher/Azure Web PubSub/Ably (pay per connection tier for capacity AU doesn't need); EMQX clusters (BSL licensing); Hetzner Singapore (dearer and further than Mumbai options); and GCP Cloud Run (an always-on instance costs more than a VPS).
