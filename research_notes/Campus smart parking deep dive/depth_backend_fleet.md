# Backend and realtime choice (re-verified), multi-site data model, and edge-fleet operations — depth notes (L7), 2026-11-28

> **Scope.** These notes close the audit's L7 locus ("Backend verification, data model and edge-fleet operations"). They cover audit_evidence C17, C18, C19, C26, W15 and W16, and audit_coverage E3 and gap rows 5 and 17.
>
> **Conventions.**
> - Every number is tagged **[official]** (vendor pricing or documentation page fetched on 2026-11-28), **[measured]** (my own Globalping measurements, or a published benchmark with a stated method), or **[estimate]** (arithmetic shown, assumptions named).
> - Currency: **US$1 = ₹93.5**. This is the first-round rate, sourced in Nov 2026 ([HDFC Sky, 18 Nov 2026](https://hdfcsky.com/news/rupee-rises-24-paise-to-93-27-against-us-dollar-in-early-trade-november-18-2026)) and not re-verified today.
> - **GST is applied as ×1.18 to every cloud bill** [estimate; basis in Q5].
> - Load model: the first-round A1–A5 model ([backend_architecture.md Q0](../UC%20basement%20smart%20parking%20plan/backend_architecture.md)) is reused unchanged:
>   - 3,000 client-visible messages per site per day;
>   - expected peak concurrency of 300 (pilot) / 400 (campus) / 1,500 (multi);
>   - stress concurrency of 1,000 / 5,000 / 20,000.
>   - The audit (C26) notes that the 20k "stress" came from the brief, not the lead ("idk how many"). It is kept as a ceiling only.
> - The UC capacity revision (≈96 car bays + ≈255–290 2W places) leaves ~1,500 movements per site per day plausible (≈380 places × ~2 turnovers × 2 movements), so the message volume is unchanged.
> - **Tool-budget note:** the shared web-search budget ran out near the end. Items marked "not re-verified" rely on first-round sources. Reddit's `.json`/old.reddit endpoints returned non-JSON (blocked), so Reddit evidence is missing; Hacker News evidence came from the Algolia API.

---

## Q1. Fair re-evaluation of managed BaaS options with verified prices and limits (Firebase RTDB/Firestore, Supabase, PocketBase, Appwrite, Convex)

### Takeaway
At AU's expected load, **Firestore (Mumbai, Standard edition) is the cheapest option of all, at about ₹400–1,300/month incl. GST for 1–4 sites.** It also has the least cloud ops. The first-round report did not reconcile this.

Firestore's real weaknesses are not price at expected load:
- no hard spending cap (the only automatic cap is a "disable billing" switch that can delete resources);
- per-listener billing that grows linearly with concurrency;
- a proprietary SDK and rules;
- every "freshness heartbeat" costs reads per listener.

The other managed options:
- **RTDB** is equally cheap but **cannot be hosted in Mumbai** (Singapore adds ~50 ms RTT, measured).
- **Supabase Pro and Appwrite Pro** bill **$2.50 per million delivered messages**, about 8× Firestore's per-delivery rate, so they are the most expensive serious options. Appwrite Cloud also has **no India region** yet.
- **PocketBase** is the simplest self-host (one binary, SSE realtime, MIT). It is pre-1.0, has a single volunteer maintainer, and documents no replay or ordering guarantee. Its GitHub repo was **archived on 26 Oct 2026** and moved to the maintainer's own forge.
- **Convex Professional** caps at **10,000 concurrent sessions**, so the 20k stress case would need the $2,500/month Business tier. Its regions are not named on the pricing page.

### Cited Findings

**Firebase Realtime Database (RTDB)**
- **Spark (free):** 100 simultaneous connections, 1 GB stored, 10 GB/month downloaded [official] — [Firebase pricing](https://firebase.google.com/pricing).
- **Blaze:**
  - **200K simultaneous connections per database**;
  - 1 GB stored free, then **$5/GB**;
  - 360 MB/day (~10 GB/month) downloaded free, then **$1/GB** [official] — [Firebase pricing](https://firebase.google.com/pricing).
- **RTDB bills "all bytes downloaded… including protocol and encryption overhead"**:
  - about **3.5 KB per TLS handshake**;
  - "tens of bytes" of TLS record header per message;
  - traffic denied by security rules is still billed [official] — [RTDB billing](https://firebase.google.com/docs/database/usage/billing).
  - (The first round's ×1.3 overhead factor is therefore plausible but still an assumption.)
- **RTDB locations:**
  - only **us-central1 (Iowa), europe-west1 (Belgium), asia-southeast1 (Singapore)**;
  - **asia-south1 (Mumbai) is not supported** [official] — [RTDB locations](https://firebase.google.com/docs/database/locations).

**Firestore**
- **Standard edition list prices** (the page-level table):
  - **document reads $0.03 per 100,000**;
  - **writes $0.09 per 100,000**;
  - **deletes $0.01 per 100,000**;
  - 1-year/3-year committed-use discounts lower these to $0.024/$0.018 for reads;
  - free tier: 50,000 reads/day, 20,000 writes/day, 20,000 deletes/day, 1 GiB [official] — [Firestore pricing (uk-locale render)](https://cloud.google.com/firestore/pricing?hl=uk).
  - The page says location-specific rates are in the SKU list. **The Mumbai (asia-south1) row could not be extracted** (JS-rendered; English page returned 73 characters).
- **Firestore egress:**
  - "Worldwide outbound (excluding China and Australia)": **first 10 GiB/month free, then $0.12/GiB** (10–1,024 GiB);
  - Singapore/Tokyo destinations cost $0.14 [official] — [Firestore pricing](https://cloud.google.com/firestore/pricing?hl=uk).
- **Enterprise edition, Mumbai row (from a search snippet only; column headers not captured, so unverified):**
  - **$0.312 / $0.249 / $0.187 per 1,000,000** — [search result for Firestore Enterprise pricing](https://cloud.google.com/firestore/enterprise/pricing?hl=ur);
  - against a $0.30/M us-central1 base [official] — [Firestore Enterprise pricing doc](https://firebase.google.com/docs/firestore/enterprise/pricing.md.txt).
  - This suggests Mumbai ≈ **1.04× us-central1**. I use **$0.0300–0.0312 per 100k reads** as the Mumbai Standard range [estimate].
- **Listener billing:**
  - you are "charged for a read each time a document in the result set" is added or updated;
  - with offline persistence on, a listener disconnected **>30 minutes** is re-billed as a new query;
  - with persistence off, **every reconnect** is a new query [official] — [Firestore billing](https://firebase.google.com/docs/firestore/pricing).
- **Firestore Enterprise:**
  - real-time updates bill **one "real-time update unit" per 4 KiB of the updated document**, at $0.30/M (us-central1);
  - free quota of 50K units/day [official] — [Firestore Enterprise pricing](https://firebase.google.com/docs/firestore/enterprise/pricing.md.txt); [Firebase pricing](https://firebase.google.com/pricing).
  - For documents under 4 KiB, Standard and Enterprise cost the same per update.
- **Firestore limits:**
  - **1 MiB per document**;
  - concurrent-listener and per-document write-rate limits are **not stated** on the quotas page [official] — [Firestore quotas](https://firebase.google.com/docs/firestore/quotas).
- **The "real-time queries at scale" guide:**
  - says fan-out can "serve millions of real-time queries";
  - write splitting "takes a few minutes to add split boundaries";
  - listeners can fall back to polling during rebalancing, write hotspots or server restarts [official] — [Firestore real-time queries at scale](https://firebase.google.com/docs/firestore/real-time_queries_at_scale).

**Firebase billing protection and other services**
- **Budgets do not cap spending.**
  - The Firebase doc says "Budget alerts do not pause services".
  - Spend-cap budgets exist **only** for AI Logic, App Hosting, Cloud Functions and Extensions, **not Firestore or RTDB** [official] — [Avoid surprise bills](https://firebase.google.com/docs/projects/billing/avoid-surprise-bills).
- **The automatic "disable billing" kill-switch is destructive:**
  - it removes billing, "shutting down all resources";
  - "Resources might be irretrievably deleted";
  - it terminates even Free Tier services;
  - notifications lag, so "Following the steps in this example doesn't guarantee that you won't spend more than your budget" [official] — [GCP: disable billing with notifications](https://docs.cloud.google.com/billing/docs/how-to/disable-billing-with-notifications).
- **Other Firebase services on Blaze:**
  - Cloud Functions: 2M invocations/month free, then $0.40/M;
  - Hosting: 10 GB stored and 360 MB/day transfer free, then $0.15/GB;
  - Auth: **50K MAU free, but only 50 MAU for SAML/OIDC** (relevant if AU wants Microsoft Entra sign-in through Firebase);
  - FCM: no cost;
  - "If eligible", **$300 credit** on upgrading to Blaze [official] — [Firebase pricing](https://firebase.google.com/pricing).
- **Gate boards cannot use Firebase locally.**
  - The popular mobizt Firebase-ESP32 library is "deprecated and end of life".
  - Its successor, FirebaseClient, is REST-based, and Firebase notes that Firestore change-listening is not available over REST — [mobizt/Firebase-ESP32](https://github.com/mobizt/Firebase-ESP32); [mobizt/FirebaseClient](https://github.com/mobizt/FirebaseClient).
- **Adversarial (bill shock):** one team reported a "7,000%" RTDB bill increase without a change in usage, after Firebase changed how it accounted bandwidth (single anecdote, unverified) — [Medium: Firebase costs increased by 7,000%](https://medium.com/%40contact_16315/firebase-costs-increased-by-7-000-81dc0a27271d). It matches the official note that overhead bytes are billable (above).

**Supabase**
- **Realtime quotas** (concurrent connections / messages per second):
  - Free: 200 / 100;
  - Pro: 500 / 500;
  - **Pro without spend cap: 10,000 / 2,500**;
  - Team: 10,000 / 2,500.
  - Broadcast replay retention is 72 h, with **25 replay messages per request** [official] — [Supabase Realtime limits](https://supabase.com/docs/guides/realtime/limits).
- **When the message rate is exceeded**, "Connections will be disconnected if your project is generating too many messages per second" [official] — [Supabase Realtime limits](https://supabase.com/docs/guides/realtime/limits).
- **Pricing:**
  - Pro from $25/month, with $10 compute credit;
  - **500 peak Realtime connections included, then $10 per 1,000**;
  - **5M messages included, then $2.50/M**;
  - 250 GB egress, then $0.09/GB;
  - Free projects "are paused after 1 week of inactivity" [official] — [Supabase pricing](https://supabase.com/pricing).
- **Adversarial (missed messages):**
  - Supabase's own troubleshooting says subscriptions can stop "without any explicit error messages" (silent disconnects, e.g. in background tabs);
  - it advises to "treat the Realtime event as a signal to re-fetch state";
  - community reports of intermittent `CHANNEL_ERROR` with no error payload — [Supabase: silent disconnections](https://supabase.com/docs/guides/troubleshooting/realtime-handling-silent-disconnections-in-backgrounded-applications-592794); [Supabase: messages not arriving](https://supabase.com/docs/guides/troubleshooting/realtime-messages-not-arriving); [supabase-js #1734](https://github.com/supabase/supabase-js/issues/1734).
- **Self-hosting:** the Supabase Realtime server is open source (**Apache-2.0**, actively pushed 2026-11-27) [official, GitHub API] — [supabase/realtime](https://github.com/supabase/realtime).

**PocketBase**
- **Scaling and capacity:**
  - scaling is "Only on a single server, aka. vertical";
  - the author claims it "can easily serve 10 000+ persistent realtime connections on a cheap $4 Hetzner CAX11 VPS" (2 vCPU/4 GB; author's claim, no method given);
  - "there are no promises for maintenance and support";
  - it is a volunteer, "intentionally limited scope" project [official] — [PocketBase FAQ](https://pocketbase.io/faq/).
- **Data and backups:** embedded SQLite in WAL mode with no plan to support other databases; Litestream is suggested for replication [official] — [PocketBase FAQ](https://pocketbase.io/faq/).
- **Realtime API:**
  - realtime is "implemented via Server-Sent Events (SSE)", with record-level create/update/delete events;
  - auth is bound at the first subscription call;
  - the server disconnects a client after **5 minutes** without messages (the SDK reconnects);
  - **no replay, missed-event recovery or ordering guarantee is documented** [official] — [PocketBase realtime API](https://pocketbase.io/docs/api-realtime/).
- **Repository status:**
  - "full backward compatibility is not guaranteed before reaching v1.0.0" [official] — [GitHub pocketbase/pocketbase](https://github.com/pocketbase/pocketbase).
  - The **GitHub repo is archived** (`archived: true`, last push 2026-10-26; last GitHub release **v0.40.6 on 2026-10-23**, plus a v0.22.57 security backport) [measured, GitHub API] — [api.github.com/repos/pocketbase/pocketbase](https://api.github.com/repos/pocketbase/pocketbase).
  - The pocketbase.io site now links to a self-hosted forge (`ganigeorgiev.com/pocketbase/...`) and shows **v0.42.3** [measured, curl of site] — [pocketbase.io](https://pocketbase.io/).
  - The benchmarks repo carries the same archive/moved notice — [pocketbase/benchmarks](https://github.com/pocketbase/benchmarks).
  - Third-party directories wrongly read this as "no longer maintained" — [openalternative](https://openalternative.co/pocketbase).
- **Forum evidence (HN, Nov 2025 thread, 671 points):**
  - "Some breaking changes from time to time, but generally very solid" — [HN](https://news.ycombinator.com/item?id=46076856);
  - only one release (0.23.0) needed manual migrations, and the developer backports security fixes — [HN](https://news.ycombinator.com/item?id=46075853);
  - one user runs ~5 instances on a $10 Hetzner box "serving thousands of users a day" — [HN](https://news.ycombinator.com/item?id=46077451);
  - SQLite backup "had me more stressed than I'd prefer" — [HN](https://news.ycombinator.com/item?id=46077337).
  - The author in 2022: PocketBase is "designed to be deployed only on a single server" — [HN](https://news.ycombinator.com/item?id=32014538).
- **Adversarial (production problems):** SSE behind proxies needs `proxy_buffering off` and long read timeouts; one Railway user hit "Invalid realtime client" when the proxy split the SSE GET and the subscribe POST across processes (unresolved) — [Railway forum](https://station.railway.com/questions/pocket-base-realtime-sse-returns-invalid-f8bd0ea8); [PocketBase nginx discussion #5122](https://github.com/pocketbase/pocketbase/discussions/5122).

**Appwrite**
- **Plans** (concurrent realtime connections / messages per month):
  - Free 250 / 2M;
  - **Start from $10/month** (India-eligible offer) 350 / 3.5M;
  - **Pro from $25/month** 500 / 6M.
  - Overage: **$5 per 1,000 connections and $2.50 per 1M messages**.
  - Free projects are "paused after 1 week of inactivity" [official] — [Appwrite pricing (md)](https://appwrite.io/pricing.md).
  - At limits on Free: "Your project will freeze, and Appwrite Console will continue running in read-only mode" [official] — [Appwrite pricing](https://appwrite.io/pricing).
- **Billing enforcement:** Appwrite began **enforcing realtime billing on 30 Apr 2026** (from search summary of changelog) — [Appwrite changelog 2026-03-19](https://appwrite.io/changelog/entry/2026-03-19).
- **Regions:** **Singapore went live 29 Oct 2025**; **Bangalore is listed "coming soon"/TBD** (search summary) — [Appwrite changelog 2025-10-29](https://appwrite.io/changelog/entry/2025-10-29); [Appwrite regions](https://appwrite.io/docs/products/network/regions).
- **Licence:** Appwrite is BSD-3-Clause and active (pushed 2026-11-27) [measured, GitHub API] — [appwrite/appwrite](https://github.com/appwrite/appwrite).

**Convex**
- **Plans:**
  - Free/Starter $0: **1,000 concurrent sessions**, 1M function calls;
  - **Professional $25/developer/month: 10,000 concurrent sessions**, 25M function calls, then $2/M;
  - **Business/Enterprise "$2,500 monthly minimum"**;
  - egress $0.12–0.132/GB;
  - regions are only described as "Selectable data region" [official] — [Convex pricing](https://www.convex.dev/pricing).
- **Self-hosting:**
  - Convex documents self-hosting of its open-source backend ("same fully up-to-date code" as cloud);
  - a competitor describes the licence as FSL-1.1 (source-available, secondary claim) — [Convex self-hosting docs](https://docs.convex.dev/self-hosting); [Appwrite vs Convex](https://appwrite.io/alternative-to/convex.md).

### Inferences
- **Firestore is genuinely cheaper than the recommended self-host at expected load.** The audit is right (E3, C17). For 1–4 sites, Firestore costs ≈ ₹400–1,300/month incl. GST (Q5) versus ₹1,324/month for a 2 GB Mumbai VPS. Firestore also needs **no cloud server**:
  - Cloud Functions are **not** required for ingest. The edge box can write with the Admin SDK or REST, using a service account.
  - A scheduled watchdog function (within the 2M free invocations) can flip site health to stale.
  - The first-round claim that Functions are "needed to ingest" was wrong (audit C17).
- **What Firestore's model gets right for "no stale free":**
  - A listener converges to the **latest document state**. It is a state-sync model, not an event stream, so there are no "gaps" to recover. Intermediate states may be skipped, which is harmless for occupancy.
  - `fromCache`/metadata lets a client tell when it is offline.
- **What it gets wrong:**
  - Freshness has to be signalled by writing a heartbeat document, and every listener pays a read per heartbeat (≈ ₹70–1,000/month at expected–campus-stress, Q5).
  - The **30-minute re-query rule** charges again after phones sleep.
  - **Per-bay documents would multiply reads ~100–300×.** Keep one compact document per level and one tiny heartbeat document per site.
- **RTDB:** the cost profile is similar, with a cheaper bandwidth model, but Singapore-only. Measured RTT is ~72 ms from Ahmedabad versus ~19 ms to Mumbai (Q4). Transport latency still stays far under the detection debounce, so latency is not disqualifying; data location and lock-in are bigger concerns.
- **Supabase and Appwrite charge per delivered message at $2.50/M**, about 8× Firestore's ~$0.31/M per listener-read. At AU's fan-out-dominated load they are the costliest serious options (Q5).
  - Appwrite Cloud's nearest region is Singapore.
  - Supabase's documented silent-disconnect behaviour means the app must still implement heartbeats plus refetch, so the managed realtime buys little correctness.
  - Self-hosting Supabase removes per-message cost but brings many containers. A Hacker News commenter in the PocketBase thread called self-hosted Supabase "hungrier with many more moving parts" ([HN](https://news.ycombinator.com/item?id=46077785)).
- **PocketBase is the right tool for a single-site, single-team prototype.** It gives auth (Google OAuth2), an admin UI, REST and SSE in one binary for ~₹770–1,300/month on a VPS. For a **multi-year, multi-site university system that must outlive students**, its weaknesses are governance, not performance:
  - pre-1.0 breaking changes;
  - a single volunteer maintainer;
  - the October 2026 move off GitHub to a personal forge, which lowers discoverability and adds supply-chain friction for an open-source campus repo;
  - no documented replay or ordering.
  - Per its own docs, its SSE throughput is ample for AU's ~0.17 events/s and ≤5k connections.
- **Convex** would need Business ($2,500/month minimum ≈ ₹2.76 lakh incl. GST) for the 20k stress case, which is disqualifying under that ceiling. Its region and its billing of subscription re-runs are unverified.

### Gaps
- The **Firestore asia-south1 Standard SKU price** was not extractable from any Google page. Every render was JS-gated, and the Billing Catalog API needs a key. The ±4% uncertainty changes totals by under ₹50/month at expected load.
- Whether Appwrite counts each **fan-out delivery** as a message (as Supabase does) was not confirmed. I assumed yes.
- Convex's **region list** and how **reactive-query re-executions** are billed (per client or shared) were not verified.
- Reddit could not be queried (blocked), so there is no r/Firebase or r/selfhosted anecdote corpus.

---

## Q2. Realtime layers: Centrifugo, Cloudflare Workers + Durable Objects, plain Go/Node SSE hub, MQTT-over-WebSockets to browsers, Ably/Pusher

### Takeaway
- **Centrifugo (Apache-2.0, v6.10.3, Nov 2026)** has the strongest built-in correctness semantics: offset/epoch recovery, a "never partial" rule, a cache-recovery mode built for state snapshots, and forced positioning.
  - Its default in-memory engine forgets history on restart. That is safe only because clients then get `recovered:false` and reload the snapshot.
- **Cloudflare Durable Objects** is the cheapest fan-out ($5/month; **outgoing WebSocket messages are free**). It is a do-it-yourself protocol with forced-update disconnects.
- **A plain SSE hub** gets native resume from the HTML spec (`Last-Event-ID`). It is about 100–200 lines of code that the team owns.
- **MQTT-over-WebSockets directly to browsers** is the only option that puts the **app and the gate board on the same protocol and the same retained state**. That resolves audit C19 (two sources of truth). The cost is exposing a broker publicly (read-only anonymous ACL) and unproven Mosquitto behaviour at 5–20k WebSocket clients.
- **Ably/Pusher** remain overpriced for this load (first round; not re-verified).

### Cited Findings
- **Centrifugo recovery semantics** [official] — [Centrifugo history & recovery](https://centrifugal.dev/docs/server/history_and_recovery):
  - an incrementing uint64 offset within an epoch;
  - on resubscribe, missed publications are returned in order or `recovered:false`, and it "never delivers a partial recovery";
  - "History is a cache, not your source of truth";
  - `force_positioning` disconnects possibly-gapped clients with code 3010;
  - `force_recovery_mode: "cache"` delivers only the latest publication, suited to state snapshots (pair with `history_size: 1`), and SSE can use `auto_cache_recover`;
  - engines: Memory (lost on restart), Redis (Stream), PostgreSQL;
  - `recovery_max_publication_limit` defaults to 300.
- **Adversarial (Centrifugo):**
  - with the Memory engine, "all history is cleared" on restart and numbering restarts; clients get `recovered:false`;
  - with Redis but no AOF fsync, sequences can be lost after a Redis restart.
  - No production incident postmortems were found (search summary of docs) — [Centrifugo engines](https://centrifugal.dev/docs/server/engines); [Centrifugo design](https://centrifugal.dev/docs/getting-started/design).
- **Centrifugo status:** active, **Apache-2.0**, latest release **v6.10.3 (2026-11-08)** [measured, GitHub API] — [centrifugal/centrifugo](https://github.com/centrifugal/centrifugo).
- **Durable Objects pricing (Workers Paid)** [official] — [DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/):
  - 1M requests/month included, then $0.15/M;
  - 400,000 GB-s included, then $12.50/M GB-s;
  - "There is no charge for outgoing WebSocket messages";
  - incoming messages are billed 20:1;
  - hibernation-eligible idle objects are not billed for duration;
  - a Workers Free plan exists, but "further operations… will fail with an error" past its daily limits.
- **Durable Objects WebSockets** [official] — [DO WebSockets best practices](https://developers.cloudflare.com/durable-objects/best-practices/websockets/):
  - a DO can "connect thousands of clients per instance" (no exact maximum stated);
  - "Sending many small messages can overwhelm a single Durable Object" (batch 10–100 per frame);
  - forced code updates disconnect WebSockets, while hibernated connections survive deploys.
- **Cloudflare Pub/Sub (MQTT)** is still documented as private beta and is not usable for ingest (first round, not re-verified) — [Cloudflare Pub/Sub](https://developers.cloudflare.com/pub-sub).
- **SSE resume is native in browsers.** The `id:` field sets the last event ID; on reconnect the user agent sends a `Last-Event-ID` header; `retry:` sets the reconnect delay; a non-200 or wrong Content-Type "fail[s] the connection" with no retry; authors should send "a comment line… every 15 seconds or so" to defeat proxy idle timeouts [official] — [WHATWG HTML §9.2 Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- **Mosquitto** [official] — [mosquitto.conf(5)](https://mosquitto.org/man/mosquitto-conf-5.html):
  - supports a `protocol websockets` listener ("MQTT tunnelled over WebSockets");
  - `per_listener_settings` / `listener_allow_anonymous` allow anonymous access on one listener only;
  - an `acl_file` can grant anonymous users `read`-only topics;
  - `max_queued_messages` defaults to 1000;
  - bridges default to `cleansession false`;
  - persistence defaults to off.
- **HiveMQ Community Edition** supports "MQTT over TCP, TLS, WebSocket and Secure WebSocket transport", has a Java extension SDK for auth/authz, is Apache-2.0 and active (2026-11-26); clustering is not mentioned — [HiveMQ CE](https://github.com/hivemq/hivemq-community-edition); [GitHub API](https://api.github.com/repos/hivemq/hivemq-community-edition).
- **NanoMQ** is MIT and active (2026-11-27) [measured, GitHub API] — [nanomq/nanomq](https://github.com/nanomq/nanomq).
- **EMQX** moved to BSL 1.1 from v5.9.0: single node free, clusters need a licence (first round, not re-verified) — [EMQX BSL announcement](https://www.emqx.com/en/blog/adopting-business-source-license-to-accelerate-mqtt-and-ai-innovation).
- **Vendor-run MQTT benchmark** (EMQX, 2023): Mosquitto p50 361 ms at 10K connections versus NanoMQ 82 ms and EMQX 1 ms (first round; vendor-run, treat with caution) — [EMQX 2023 comparison](https://www.emqx.com/en/blog/open-mqtt-benchmarking-comparison-mqtt-brokers-in-2023).
- **Pusher Channels** (first round, not re-verified): Startup $49 for 500 connections / 1M messages/day, up to Plus $899 for 20k / 60M/day, with every delivery counted — [Pusher pricing](https://pusher.com/channels/pricing/).
- **Ably** bills by MAU: Free 500 MAU, Pro $29 at 1K MAU (first round, not re-verified) — [Ably pricing](https://ably.com/pricing).

### Inferences
- **Correctness ranking for "never show a stale free"** (protocol layer only; the edge state machine does the real work):
  1. **Centrifugo** (offset/epoch, cache recovery, positioning, built-in pings).
  2. **MQTT-WS** (retained topic = authoritative latest state on every subscribe; Last-Will = liveness).
  3. **Firestore/RTDB** (state-sync convergence and connection metadata, but freshness costs reads).
  4. **Plain SSE hub** (native `Last-Event-ID`, but the replay buffer and heartbeats are do-it-yourself).
  5. **DO** (everything do-it-yourself).
  6. **Supabase Broadcast** (event = "signal to refetch"; limited replay).
  7. **PocketBase** (no documented recovery or ordering).
- **Centrifugo's memory engine is acceptable.** On restart every client gets `recovered:false` and reloads the site snapshot from Postgres/CDN. That is exactly the "reload, never guess" behaviour required. Redis is unnecessary for one node.
- **MQTT-WS direct to browsers** is attractive for unifying board and app. The broker the public hits should be a **core-side broker**, bridged from the sites, never a site broker. It needs:
  - anonymous read-only `public/#` ACL;
  - TLS (WSS) behind Cloudflare.
  - Do not adopt it on day one. Browser MQTT clients are heavier than `EventSource`, Mosquitto's high-connection-count behaviour is unproven (vendor data suggests high latency at 10k), and Centrifugo gives the same state semantics with better tooling. **Keep it as the documented fallback** if Centrifugo or Python become a maintenance problem.
- **Durable Objects** are the right "burst absorber" only if pilot logs show thousands of concurrent viewers. One DO per site, with the core publishing each delta once, costs $5/month at any AU scale (Q5).

### Gaps
- No **per-object WebSocket cap** or measured fan-out latency for Durable Objects.
- No independent **Mosquitto/NanoMQ WebSocket benchmark at 5–20k browser clients**.
- Ably/Pusher/PubNub prices were not re-verified this round.

---

## Q3. Real concurrency benchmarks: SSE/WebSocket clients per small VPS (Go, Node, Python/FastAPI), Centrifugo published numbers, and a load-test plan

### Takeaway
There is **still no rigorous public FastAPI/uvicorn SSE concurrency benchmark**. Blog figures of ~4–5k connections per worker have no method. Go-based hubs have solid numbers:
- **Centrifugo's own 2026 single-node test** measured **~27 KB RAM and ~4.7 µs/s CPU per idle connection with default settings**. That puts AU's 20k stress case at **~0.5–0.6 GB RAM and <0.1 core** on one node [estimate from measured per-connection figures].
- **PocketBase's author claims 10k+ SSE clients on a 2 vCPU/4 GB ARM VPS.**
- **AU's realistic load (hundreds) is 2–3 orders of magnitude below any of these.**

Long-lived fan-out therefore belongs in a Go process (Centrifugo or PocketBase), not in Python request handlers, unless a load test proves Python fine. The load test below is the gate.

### Cited Findings
- **Centrifugo single-node idle-connection test** [measured by vendor, method stated] — [Centrifugo blog, 17 Aug 2026](https://centrifugal.dev/blog/2026/08/17/tuning-idle-connections):
  - hardware: 16 vCPU AMD EPYC-Genoa, 30 GB RAM;
  - **default settings at 200,000 WebSocket connections: ~0.94 cores, ~5.4 GB RSS (~27 KB per connection)**;
  - with five PRO-only options: ~10.9 KB per connection, and 1M connections on ~2.33 cores, ~11.3 GB plus ~4 KB per socket of kernel memory;
  - "the default configuration simply cannot hold a million connections on this machine".
- **Centrifugo 2020 cluster benchmark:** 1M WebSocket connections, ~28–30M messages/min, p99 200 ms, ~10 cores across nodes on Kubernetes (first round, not re-verified) — [Centrifugo: million connections](https://centrifugal.dev/blog/2020/02/10/million-connections-with-centrifugo).
- **Go epoll demo:** more than 1M WebSocket connections in under 1 GB (demo, not production) (first round) — [eranyanay/1m-go-websockets](https://github.com/eranyanay/1m-go-websockets/blob/master/README.md).
- **PocketBase author claim:** "10 000+ persistent realtime connections" on a Hetzner CAX11 (2 vCPU ARM, 4 GB) — [PocketBase FAQ](https://pocketbase.io/faq/). The public benchmarks repo covers CRUD on CAX11 and CX53 but has **no realtime results** — [pocketbase/benchmarks](https://github.com/pocketbase/benchmarks).
- **FastAPI/uvicorn SSE:** only unverified blog claims (≈5,000 per uvicorn worker; 4,200 FastAPI versus 11,800 Litestar), none with a published method — [markaicode](https://markaicode.com/usecases/uvicorn-use-cases-production-workflows/); [dailyaiworld](https://dailyaiworld.com/blogs/fastapi-vs-litestar-async-llm-streaming-pydantic-serialization-showdown). The `rexxars/sse-broadcast-benchmark` repo has implementations (Go, Node, Python/Twisted, etc.) but **no published results** — [rexxars/sse-broadcast-benchmark](https://github.com/rexxars/sse-broadcast-benchmark). `mroth/sse-bench` is unfinished — [mroth/sse-bench](https://github.com/mroth/sse-bench).
- **WSO2 API gateway:** 5,000 concurrent SSE connections at 10 events/s with zero errors (gateway, not FastAPI) (first round) — [WSO2 perf results](https://apim.docs.wso2.com/en/4.3.0/install-and-setup/setup/deployment-best-practices/performance-tests-results-async/).
- **Browsers allow only 6 SSE connections per domain over HTTP/1.1**; HTTP/2 negotiates about 100 streams, so serve SSE over HTTP/2 (first round) — [MDN EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource).

### Inferences
- **Sizing [estimate]:**
  - Centrifugo with defaults at 27 KB/connection: 5,000 connections ≈ 132 MB and 20,000 ≈ 527 MB, plus ~4 KB/socket kernel (~80 MB).
  - Idle CPU ≈ 20,000 × 4.7 µs/s ≈ 0.09 core.
  - Broadcast work at ≤0.2 msg/s per site is negligible.
  - **A 2 GB Mumbai VPS running Postgres + FastAPI + Centrifugo holds the stress case**, so the first round's "4 GB for campus" is conservative.
- **Load-test plan (must run before the pilot goes public).** Tools:
  - k6 with an SSE extension, or a small Go client (bombardier-style) holding N EventSource connections;
  - one publisher at 1 msg/s per site (5× the real peak) plus a 10 msg/s burst for 60 s.
- **Steps:**
  - **Ramp:** 100 → 1,000 → 5,000 → 20,000 connections through Cloudflare (proxy and, separately, Tunnel) to the 2 GB VPS.
  - **Pass criteria:** p95 publish→client delivery < 500 ms at 5,000; < 1 s at 20,000; 0 undetected sequence gaps (every gap triggers a snapshot refetch, and refetches < 0.1% of deliveries); VPS RAM < 70%, CPU < 50%.
  - **Restart storm:** kill Centrifugo while connected with 5,000 clients. All clients must show grey within 30 s, resync from the snapshot within 60 s, and the snapshot endpoint (CDN-cached for 1–2 s) must hold.
  - **24-hour soak** through Cloudflare Tunnel with 15 s heartbeats: zero 524s, fewer than 1 reconnect per client per hour (median).
  - **Python check:** repeat the ramp with FastAPI serving SSE directly. If it passes 5,000 with the same criteria, Centrifugo becomes optional for the pilot.

### Gaps
- No independent, reproducible SSE benchmark for FastAPI, Node or Go on a 1–2 vCPU VPS exists in public sources. The plan above produces AU's own number.
- No published Durable Objects fan-out latency data.

---

## Q4. Measured network RTT from Ahmedabad to Mumbai, Singapore and Cloudflare

### Takeaway
I measured latency myself from an Ahmedabad probe via the Globalping network (Airtel broadband probe, AS24560, run 2026-11-28 00:41–00:43 IST):
- **AWS Mumbai (ap-south-1): ~19.5 ms avg ping** (mtr 14.6 ms);
- **Google's Firestore front end: ~18.9 ms**;
- **Cloudflare 1.1.1.1: ~18 ms avg (13 ms min), served from Cloudflare's Mumbai colo (BOM), not Ahmedabad**;
- **AWS Singapore: ~71.9 ms**.

**Hosting in Singapore (RTDB, Appwrite Cloud) costs ~+50 ms per round trip** versus Mumbai. That is irrelevant next to the deliberate multi-second "confirmed-free" debounce, but it is a free win to avoid. A campus-hosted core gives near-LAN latency for on-campus users and the gate board.

### Cited Findings
All measurements [measured] were made through the public Globalping API (results retrievable for a limited time by ID at `https://api.globalping.io/v1/measurements/<id>`). The Ahmedabad probe is a single Bharti Airtel broadband probe (AS24560), measured off-peak (~00:42 IST).

| From → To | Target (resolved IP) | Packets | min / avg / max (ms) | Measurement ID |
|---|---|---|---|---|
| Ahmedabad (Airtel) → **AWS Mumbai** ap-south-1 | dynamodb.ap-south-1.amazonaws.com (35.71.100.128) | 10 | **19.0 / 19.5 / 20.1**, 0% loss | 27SQiPDGKcNT30MAm00021aBj |
| Ahmedabad (Airtel) → AWS Mumbai (mtr, 16 hops) | 35.71.100.0 | 5 | avg **14.6** at final hop | 25kN84kqHbCOOPXqz00021aBk |
| Ahmedabad (Airtel) → **AWS Singapore** ap-southeast-1 | dynamodb.ap-southeast-1.amazonaws.com (35.71.118.100) | 16 | **69.1 / 71.9 / 99.9** | 2ccmzbfLY7DZ1onV500021aBk |
| Ahmedabad (Airtel) → **Google front end for Firestore** | firestore.googleapis.com (192.179.20.95) | 16 | **17.8 / 18.9 / 19.8** | 2gFvOfxj4qcHuLV2m00021aBk |
| Ahmedabad (Airtel) → **Cloudflare** anycast | 1.1.1.1 | 16 | **13.0 / 18.1 / 82.1** | 2uXyQMZ4OJDKoRMrD00021aBk |
| Ahmedabad (Airtel) → Cloudflare HTTPS `/cdn-cgi/trace` | www.cloudflare.com | 1 | TCP connect **21 ms**, TLS 32 ms, TTFB 23 ms; **`colo=BOM`** | 2BtxZ1UeR9bx6AeKX00021aBk |
| Thane (Reliance Jio) → AWS Mumbai | dynamodb.ap-south-1 | 16 | 6.4 / 14.0 / 62.5 | 2GlJ2dXcArRYnK9bR00021aBk |
| Thane (Reliance Jio) → AWS Singapore | dynamodb.ap-southeast-1 | 16 | 60.8 / 67.4 / 142.0 | 2QkPv4Ws35AhUKcW200021aBk |
| AWS Mumbai probe → AWS Singapore (baseline) | dynamodb.ap-southeast-1 | 16 | 59.6 / 59.7 / 59.8 | 2ZdkdIy6jxXWVteFp00021aBl |

Related sources:
- Globalping lists **only one probe in Ahmedabad** among ~106 Indian probes (Airtel AS24560); there are none on Jio or ACT in Ahmedabad [measured] — [Globalping probes API](https://api.globalping.io/v1/probes).
- Server-to-server references (secondary): WonderNetwork Mumbai→Singapore 53.12 ms avg; New Delhi→Mumbai 26.65 ms; Azure Central India→Southeast Asia P50 53 ms (30-day window ending 30 Jul 2026) — [techplained India cloud latency](https://www.techplained.com/india-cloud-latency).
- **Cloudflare has had an Ahmedabad PoP since April 2022** (first round) — [Cloudflare new cities April 2022](https://blog.cloudflare.com/new-cities-april-2022-edition). The Airtel probe was nevertheless served by **BOM** (above), so do not assume Ahmedabad-local edge caching for every ISP.
- An Ahmedabad access-network latency average of ~30 ms broadband / ~50 ms mobile is reported by a speed-test aggregator (secondary, method unclear) — [speedgeo Ahmedabad](https://www.speedgeo.net/statistics/india/ahmedabad).

### Inferences
- **Latency budget** (transport only, Mumbai core) [estimate]:
  - edge → Mumbai ingest ≈ ½ RTT (~10 ms) + DB commit (~5 ms) + fan-out (~10–50 ms) + Mumbai → phone ≈ ½ RTT (~10–25 ms on mobile);
  - **≈ 40–100 ms**, against a **detection debounce of seconds**.
  - Singapore adds ≈ 50 ms; a campus host saves ≈ 20 ms for campus users.
  - **Latency does not discriminate between Mumbai-hosted options.** It mildly penalises Singapore-only services.
- **Gate-board latency is LAN-local** (site MQTT) in every option, so it is a few ms and independent of the backend.
- The Firestore figure measures Google's front end. The asia-south1 backend sits behind Google's network, so true end-to-end listener latency will be somewhat higher. It is not measured here.

### Gaps
- **One ISP, one off-peak run.** No Jio or Vi mobile measurement from Ahmedabad (no probe), and no campus-network (AU uplink) measurement. Run `mtr` from the AU network and from a Jio/Airtel phone hotspot at 09:00 IST during the pilot.
- Ahmedabad → DigitalOcean Bangalore could not be measured (the DO speedtest hostnames did not resolve, and the reverse ping to the residential probe was blocked).

---

## Q5. Cost at pilot / campus / multi-site with verified prices, GST and ops labour — and a scored comparison

### Takeaway
Including GST and a realistic payload/heartbeat model:

| Scale | Firestore | Self-hosted Mumbai VPS core | Supabase/Appwrite Pro |
|---|---|---|---|
| Pilot | **≈ ₹0.4–0.6k/month** | **≈ ₹1.3k** | **≈ ₹4.2–4.5k** |
| Campus | **≈ ₹0.8–1.3k** | ≈ ₹1.3k | — |
| Multi-site | ≈ ₹3.6–5.3k | ≈ ₹2.6k | — |

- Under the 20k stress ceiling Firestore rises to ≈ ₹48–70k/month, while the VPS stays ≈ ₹4.9–9.7k and Cloudflare DO adds ≈ ₹0.55k.
- The **cash difference at expected load is only ≈ ₹0.6–1k/month (≈ ₹7–12k/year) in Firebase's favour.** That is the same order as **2–3 student-hours of ops per month**.
- **Cost alone does not decide this.** Ops ownership, the stress-case tail, lock-in and the single-authority design do.

### Cited Findings
- **Unit prices** [official]:
  - Firestore reads $0.03/100k (Mumbai ≈ $0.0312, estimate), free 50k/day, egress $0.12/GiB after 10 GiB — [Firestore pricing](https://cloud.google.com/firestore/pricing?hl=uk);
  - RTDB $1/GB downloaded after ~10 GB — [Firebase pricing](https://firebase.google.com/pricing);
  - Supabase $25 + $2.50/M messages over 5M + $10 per 1k connections over 500 — [Supabase pricing](https://supabase.com/pricing);
  - Appwrite $25 + $2.50/M over 6M + $5 per 1k connections over 500 — [Appwrite pricing](https://appwrite.io/pricing.md);
  - Convex $25/developer and a $2,500 Business minimum — [Convex pricing](https://www.convex.dev/pricing);
  - Cloudflare DO: $5 plan, outgoing WebSocket free — [DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/).
- **Lightsail (Linux, with IPv4)** [official] — [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/):
  - **$7 (1 GB/2 vCPU), $12 (2 GB), $24 (4 GB), $44 (8 GB)**;
  - **Mumbai bundles get half the transfer allowance** (still ≥1.5 TB at $12);
  - managed DB from $15.
- **GST** [official / secondary]:
  - AWS India charges **18% GST** (CGST 9% + SGST 9% in Delhi, **IGST 18% elsewhere**) — [AWS India tax help](https://aws.amazon.com/tax-help/india);
  - for foreign OIDAR suppliers, GST-registered Indian recipients pay **18% IGST under reverse charge**, and for unregistered recipients the foreign supplier charges it (secondary) — [India Briefing: GST on SaaS/cloud](https://www.india-briefing.com/news/gst-compliance-for-saas-and-cloud-computing-in-india-explained-39021.html);
  - DigitalOcean publishes an India tax page — [DigitalOcean India tax](https://docs.digitalocean.com/platform/billing/taxes/ind/).
- **First-round figures reused** (re-taxed here, not re-verified): Supabase and RTDB arithmetic, Pusher tiers, campus power ≈ ₹263/month (40 W × 730 h × ₹9/kWh) — [first-round notes Q1–Q7](../UC%20basement%20smart%20parking%20plan/backend_architecture.md).

### Inferences

**Firestore model [estimate]:**
- reads = deliveries + session snapshots − 1.5M free (assumes one compact document per level, one listener-read per update);
- egress = deliveries × document size (0.5 KB compact to 2 KB full site document, since Firestore pushes the changed document) − 10 GiB free, × $0.12;
- plus a 1/min heartbeat document read by every listener.
- Example, campus expected: (22.2M + 0.16M − 1.5M) × $0.312/M = $6.51 → ₹609 → ₹718 incl. GST. Egress 44 GB at 2 KB → 34 × $0.12 = $4.13 → ₹455. Heartbeat 2.5M reads → ₹87. **Total ₹820 (0.5 KB documents) to ₹1,260 (2 KB documents).**

**Recurring ₹/month incl. 18% GST** ("expected / stress"; excludes edge hardware and boards, which are identical across options):

| # | Option | Pilot (1 site) | Campus (4 sites) | Multi (10 sites) | Driver |
|---|---|---|---|---|---|
| 1 | **Self-hosted core on Mumbai VPS** (FastAPI + PG16 + Centrifugo OSS) behind Cloudflare free proxy | **1,324 / 1,324** (2 GB) | **1,324 / 2,648** (2→4 GB) | 2,648 / 4,855–9,709 (4 GB → 8 GB or 2×8 GB HA) | Flat |
| 2 | Same core on **campus VM** + Cloudflare Tunnel | ~263 power (₹0 cash if IT absorbs) | ~263–526 | per-campus | Flat; uplink is SPOF for off-campus users |
| 3 | **Firestore Standard, asia-south1** (no server; edge writes via Admin SDK) | **≈ 400–570 / 1,500–2,200** | **≈ 820–1,260 / 11,900–17,200** | ≈ 3,600–5,300 / 48,000–69,500 | Per listener-read + egress |
| 4 | Firebase RTDB (Singapore) | 0 / 728 | 0 / 12,621 | 3,112 / 52,594 | Per GB incl. overhead |
| 5 | Supabase Pro Mumbai, Broadcast | 4,498 / 12,401 | 7,599 / 80,652 | 26,479 / ~3.2 lakh (needs Enterprise >10k) | Per message + connections |
| 6 | **PocketBase on Mumbai VPS** | 772–1,324 / 1,324 | 1,324 / 2,648 | 2,648 / 4,855 (one node only) | Flat |
| 7 | Appwrite Pro (Singapore region) | 4,214 / 11,579 | 7,313 / 78,145 | 25,095 / 3.09 lakh | Per message + connections |
| 8 | Convex Professional (1 developer) | ≈ 2,758 + usage | ≈ 2,758 + usage | stress 20k > 10k cap → **Business ≥ ₹2.76 lakh** | Seats + function calls |
| 9 | **Cloudflare Workers + DO fan-out** (added to #1 or #2) | +552 | +552 | +552 / +651 | Flat $5 |
| 10 | Plain Go/Node SSE hub on VPS | as #1 | as #1 | as #1 | Flat |
| 11 | MQTT-over-WS broker on VPS | as #1 | as #1 | as #1 (Mosquitto at 20k unproven) | Flat |
| 12 | Pusher + VPS (not re-verified) | 5,407 + 1,324 | 5,407 / 55,055 + 1,324–2,648 | 10,923 / 99,187 + VPS | Tiered caps |

**Ops-labour shadow cost [estimate]** (student hours are unpaid, but after graduation someone is paid). Illustrative rate ₹400/h; no source, sensitivity only.

| Option | Setup (one-off) | Steady state (hours/month) |
|---|---|---|
| Firestore | ~20 h (rules, Admin-SDK ingest, watchdog function, budget alerts) | ~1 h (≈ ₹400) |
| PocketBase VPS | ~20 h | ~1.5–2 h (OS patching, Litestream check) |
| Self-hosted core VPS | ~40–60 h (Docker Compose, Caddy, Postgres backups, Centrifugo) | ~2–4 h (≈ ₹800–1,600) |
| Campus VM | as self-hosted core, plus IT liaison | as self-hosted core |

- The **edge fleet** (4+ Linux boxes, brokers, cameras, boards) costs **~4–8 h/month in every option** (Q9). That dilutes the managed-service ops advantage to ~1–3 h/month.
- **Combined cash + labour at expected load:** Firestore wins by roughly ₹1–2k/month. Under stress, or a viral week, the self-hosted core wins by ₹10–60k/month.

**Scoring matrix** (1–5, 5 = best; "board" means how naturally the option shares state with an offline ESP32 board — every option still needs the site-local MQTT loop):

| Option | Latency | Correctness (order/gap/stale) | Board/app single protocol | Ops (5 = least) | Lock-in (5 = least) | Cost pilot | Cost campus | Cost stress/multi | Longevity after students |
|---|---|---|---|---|---|---|---|---|---|
| 1 Self-host core, Mumbai VPS + Centrifugo | 5 | 5 | 3 (MQTT at edge, SSE to app) | 3 | 5 | 4 | 4 | 5 | 4 if IT/staff owns the VM |
| 2 Same on campus VM + Tunnel | 5 | 5 | 3 | 2 | 5 | 5 | 5 | 4 | 3 (IT dependence, uplink) |
| 3 Firestore asia-south1 | 5 | 4 | 2 | 5 | 2 | 5 | 5 | 2 | 4 if the university owns billing |
| 4 RTDB Singapore | 4 | 4 | 2 | 5 | 2 | 5 | 5 | 2 | 4 |
| 5 Supabase Pro | 5 | 3 | 1 | 4 | 4 | 2 | 2 | 1 | 4 |
| 5b Supabase self-host | 5 | 3 | 1 | 1 | 4 | 4 | 4 | 4 | 2 |
| 6 PocketBase VPS | 5 | 2 | 1 | 4 | 4 | 5 | 4 | 4 | 2 (pre-1.0, single maintainer, off GitHub) |
| 7 Appwrite Cloud | 4 | 3 | 1 | 4 | 4 | 2 | 2 | 1 | 3 |
| 8 Convex | ? (region unverified) | 4 (vendor claim, unverified) | 1 | 4 | 3 | 4 | 3 | 1 | 3 |
| 9 CF Workers + DO | 5 (BOM) | 3 (DIY) | 1 | 3 | 3 | 5 | 5 | 5 | 4 |
| 10 Go/Node SSE hub | 5 | 3–4 | 1 | 3 | 5 | 4 | 4 | 5 | 3 (custom code) |
| 11 MQTT-WS to browsers | 5 | 4 | **5** | 3 | 5 | 4 | 4 | 3 | 4 |
| 12 Ably/Pusher | 4 | 4 | 1 | 5 | 2 | 1 | 1 | 1 | 3 |

### Gaps
- Firestore Mumbai SKU (±4%).
- Appwrite fan-out counting.
- Convex subscription billing.
- Whether AU is GST-registered (so reverse charge applies), and whether any input credit is available. Given educational exemptions it is probably not available, so treat GST as a real cost (assumption).
- Backup object-storage prices (R2/B2/S3) not verified; likely < ₹100/month at a few GB.

---

## Q6. Reconciliation: if Firebase or PocketBase is cheaper or simpler, when is it the right choice and when not?

### Takeaway
**Firebase (Firestore, Mumbai) is the right choice** when:
- nobody at AU will own a Linux VM;
- concurrency logs confirm hundreds of viewers, not thousands;
- the team accepts Google-specific code for the cloud half.

**It is the wrong choice** when:
- the system must have a bounded worst-case bill (no hard cap, and the only kill-switch can delete resources);
- the project must be reproducible by others as open source without a Google account;
- override/reconciliation logic needs SQL and a single server-side authority.

**PocketBase is right** for a fast single-site prototype or a hackathon demo. It is **wrong as the multi-year system of record** because of governance (pre-1.0, single maintainer, archived on GitHub and moved) and because it documents no replay or ordering guarantees.

The **first-round report's mistake** was to recommend Option C without admitting that Firestore is cheaper at expected load, and to give Firebase no credit for:
- zero servers;
- Google sign-in that matches AU's Workspace;
- free Hosting and FCM;
- offline caching;
- state-sync semantics.

### Cited Findings
- **Firestore strengths:**
  - state-sync listeners with offline persistence and metadata (billing semantics confirm cached listeners) — [Firestore billing](https://firebase.google.com/docs/firestore/pricing);
  - Hosting/Auth/FCM free tiers — [Firebase pricing](https://firebase.google.com/pricing);
  - fan-out designed for "millions of real-time queries" — [Firestore real-time at scale](https://firebase.google.com/docs/firestore/real-time_queries_at_scale).
- **Firestore risks:**
  - "Budget alerts do not pause services" — [Avoid surprise bills](https://firebase.google.com/docs/projects/billing/avoid-surprise-bills);
  - the kill-switch: "Resources might be irretrievably deleted" — [GCP disable billing](https://docs.cloud.google.com/billing/docs/how-to/disable-billing-with-notifications);
  - billing accounting can change (anecdote) — [Medium 7,000%](https://medium.com/%40contact_16315/firebase-costs-increased-by-7-000-81dc0a27271d);
  - the ESP32 client library is end-of-life and REST-only — [mobizt/Firebase-ESP32](https://github.com/mobizt/Firebase-ESP32).
- **PocketBase:** strengths — [PocketBase FAQ](https://pocketbase.io/faq/); risks — [GitHub API](https://api.github.com/repos/pocketbase/pocketbase); [PocketBase repo notice](https://github.com/pocketbase/pocketbase). Forum: "very solid" with occasional breaking changes — [HN](https://news.ycombinator.com/item?id=46076856).

### Inferences — decision rules
- **Choose Firestore if ALL of these hold:**
  1. AU IT refuses a VM **and** no faculty/staff member will own a ₹1.3k/month VPS and its patching.
  2. Pilot logs show peak concurrency < ~1,500, so Firestore stays below ~₹5k/month.
  3. A university-owned Google Cloud billing account exists, with budget alerts at ₹2k/₹5k/₹10k routed to a staff mailbox (not a student).
  4. The design uses one compact document per level plus one heartbeat document per site, and keeps the overview from a CDN-cached snapshot (Firebase Hosting or Cloudflare).
- **How Firestore satisfies "no stale free":**
  - the edge writes level documents with `seq` and `as_of`;
  - a scheduled function (every 1 min) flips `health=stale` if `edge_last_seen` > 30 s;
  - clients grey any level whose `as_of` heartbeat document is older than 90 s, or when the SDK reports `fromCache`.
  - **Do not** wire the billing kill-switch to production; it deletes resources.
- **Do not choose Firestore if any of these hold:**
  - the lead insists on a hard monthly ceiling;
  - the open-source repo must run without Google;
  - analytics, reconciliation or override logic is to live in SQL;
  - you expect sustained thousands of viewers (cost becomes linear: ≈ ₹12–17k/month at the 5k campus stress).
- **Choose PocketBase only if** the team wants a one-binary prototype for UC alone. Keep the event schema (Q8) independent so the data can move to Postgres. If it is used, pin a version, run Litestream, and mirror the source tarball, given the forge move.
- **Why the committed position (Q10) still favours the self-hosted core:**
  1. The edge fleet already forces Linux/Docker skills, so one more box (the core) adds ~1–3 h/month, not a new competence.
  2. The single-authority design (Q7) needs a server that relays overrides back to the edge and runs watchdogs. In Firebase that becomes Functions + rules + listeners on the edge, i.e. the same logic in a proprietary runtime.
  3. Flat cost removes the tail risk.
  4. Open-source reproducibility.
  5. **This is a close call.** The cash difference is ~₹10k/year. If the ownership precondition fails, Firestore is the better engineering choice, not a compromise.

### Gaps
- No AU IT statement yet on VM or ownership, which is the deciding input.
- No pilot concurrency logs yet.

---

## Q7. Campus hosting realities, the fallback if IT refuses inbound access, and one consistent day-one topology (audit C18, C19, W16)

### Takeaway
Indian universities typically:
- route subdomain and static-public-IP requests through a **faculty sponsor**;
- treat inbound public exposure as an exception;
- log outbound traffic through a proxy.

Plan for **outbound-only** connectivity:
- **Cloudflare Tunnel** (no inbound listener or public IP) for the public app if the core lives on campus;
- **Tailscale or WireGuard** for admin access to edge boxes;
- **MQTT-over-TLS on 443 / WSS or HTTPS** for edge→core uplinks in case non-standard ports are blocked.

Cloudflare Tunnel buffers responses unless the origin sends `Content-Type: text/event-stream`, and Cloudflare's proxy read timeout is **125 s**. SSE therefore works through it with heartbeats every ≤15–30 s.

**Day-one topology:** one core (Mumbai VPS by default, campus VM if IT offers one) behind Cloudflare; Centrifugo for deltas; a CDN-cached snapshot; Durable Objects not used until logs justify them. **The edge state machine is the only writer of occupancy**, so board and app can disagree only on freshness, never on value.

### Cited Findings
- **IIT Delhi (example of Indian campus IT practice):**
  - subdomain hosting requests "cannot be processed if it is sent by a non-faculty" — [IIT Delhi CSC virtual web hosting](https://csc.iitd.ac.in/services-web-services-virtual-web-hosting.php);
  - "static external IP addresses may be allocated to specific servers" only on special request, and Internet access goes through a logged transparent proxy — [IIT Delhi CSC network policy](https://csc.iitd.ac.in/services-misc-network-policy.php).
- **Similar IT-policy documents** exist at IIT Mandi and others (no student-server process found) — [IIT Mandi IT Policy](https://dcs.iitmandi.ac.in/pdf/IT_Policy.pdf).
- **Cloudflare Tunnel:**
  - connects origins "without a publicly routable IP address";
  - "Cloudflare Tunnel does not use an inbound listener on your origin";
  - multiple `cloudflared` replicas per tunnel are supported [official] — [Cloudflare Tunnel docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/).
- **Tunnel buffering:** "Proxied traffic through Cloudflare Tunnel is buffered by default" unless the origin sends `Content-Type: text/event-stream`. Long-lived connections can last up to eight hours [official] — [Tunnel common errors](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/troubleshoot-tunnels/common-errors).
- **Cloudflare connection limits** [official] — [Cloudflare connection limits](https://developers.cloudflare.com/fundamentals/reference/connection-limits/):
  - **Proxy Read Timeout 125 s** (error 524; configurable on Enterprise only);
  - Proxy Idle Timeout 900 s;
  - client idle HTTP/2 400 s;
  - with Tunnel, "the shorter timeout takes precedence".
- **Adversarial (SSE behind Cloudflare):** developers report streams dying after ~100–125 s of silence and proxies (nginx) buffering SSE unless `proxy_buffering off` is set; the fix is keepalive comments every 20–30 s — [levelup: the 125-second silence](https://levelup.gitconnected.com/the-125-second-silence-why-your-ai-stream-dies-behind-cloudflare-40f776d9e055); [Render community: SSE and Cloudflare](https://community.render.com/t/server-sent-events-and-cloudflare/3238); [niels-nijens/cloudflared-sse-test](https://github.com/niels-nijens/cloudflared-sse-test).
- **WHATWG** recommends a comment line "every 15 seconds or so" for proxies — [HTML SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- **Tailscale:**
  - Personal plan $0, up to 6 users, 50 tagged resources, but "only suitable for non-commercial use";
  - Standard **$8/user/month**;
  - "special pricing for eligible… educational institutions" (on application) [official] — [Tailscale pricing](https://tailscale.com/pricing).

### Inferences
- **Ask IT (via the faculty sponsor), in this order:**
  1. a VM on the campus server farm with outbound HTTPS and permission to run `cloudflared`;
  2. a subdomain (e.g. `parking.ahduni.edu.in`) CNAMEd to Cloudflare;
  3. a camera VLAN feed to the edge box.
  - If (1) is refused, use a **Mumbai VPS** billed to a university account. If (2) is refused, use a project domain (~₹1k/year; not verified).
- **Uplink protocol:** the edge uses **MQTT over WSS on 443** (Mosquitto bridge supports WebSockets on the core side) **or HTTPS batch POST with idempotency keys**. Both survive transparent proxies that may block 1883/8883 (inference from the IIT Delhi proxy policy).
- **One day-one topology** (resolves audit C18):

```mermaid
flowchart LR
  subgraph SITE["Each site (UC first) — works with internet down"]
    CAM[Cameras on isolated VLAN] -->|RTSP read-only| EDGE[Edge box: detector + bay state machine]
    EDGE --> OUTBOX[(SQLite outbox, per-site seq)]
    EDGE -->|retained state, LWT| MQ[Site Mosquitto]
    MQ -->|read-only ACL| BOARD[Gate board ESP32]
    MQ --> GUARDLOCAL[Optional local guard screen]
  end
  OUTBOX -->|MQTT-WSS 443 or HTTPS batch, outbound only| CORE
  subgraph CORE["Core (Mumbai VPS 2 GB, or campus VM via cloudflared)"]
    API[FastAPI ingest/API/admin] --> PG[(PostgreSQL 16: events, current_state, overrides, health)]
    API -->|publish delta per site| CF[Centrifugo OSS: SSE + WS, cache recovery]
    API --> SNAP[Snapshot JSON per site, seq-stamped]
    WD[Watchdog: heartbeat > 30 s → site stale]
  end
  CORE -->|commands: overrides, config SHA| MQ
  CFN[Cloudflare proxy, free plan; DO reserved for bursts] --> CF
  CFN --> SNAP
  PWA[Public PWA, no login] --> CFN
  ADMIN[Guard/Admin, Google OIDC hd=ahduni.edu.in] --> CFN
```

- **Single source of truth (resolves audit C19).**
  - The **edge state machine is the only component that writes occupancy state.**
  - A guard override is a **command** (core → site broker → edge). The edge applies it (with author, reason and expiry), emits it as a normal sequenced event, and republishes the retained state. Board and app therefore both show edge-sequenced state.
  - Ramp-count reconciliation is also computed at the edge.
  - The core only stores, relays, derives campus totals and runs watchdogs.
  - If the uplink fails, the board keeps showing live local state while the app greys after 30 s. They differ in freshness, never in value.
  - If the edge itself dies, Last-Will blanks the board within keepalive × 1.5 and the core watchdog greys the app.
- **Cloudflare settings:**
  - send `Content-Type: text/event-stream` and `Cache-Control: no-cache`;
  - SSE heartbeat every **15 s** (≪ 125 s);
  - set the HTTP/2 origin in `cloudflared`;
  - snapshot JSON `Cache-Control: max-age=1, stale-while-revalidate=1` so Cloudflare absorbs the 8–10 AM burst;
  - **do not cache the SSE path.**
  - Run the 24-hour soak (Q3) before go-live.

### Gaps
- **AU's actual IT policy is unknown.** No AU IT policy document was found. The IIT Delhi example is indicative only.
- The **official price of Cloudflare Tunnel** was not stated on the fetched pages. It is commonly used on Cloudflare's free plan, but that was not verified this round.
- Whether AU's network blocks outbound 8883 is unknown; test on site.

---

## Q8. Multi-site data model and event schema (site → level → zone → bay; classes; sources and health; confidence/unknown; seq and idempotency; snapshot + delta; retention; time)

### Takeaway
Use a small relational model in PostgreSQL that **borrows concepts from APDS and DATEX II without adopting either wholesale**:
- a static "table" (places and capacity) separated from dynamic "status";
- an explicit **unknown** occupancy;
- capacity per vehicle class.

Every event carries `(site, edge, epoch, seq)`, which makes it idempotent and orderable. A bay's displayed state is one of **OCCUPIED, PENDING_FREE (displayed as occupied), FREE, UNKNOWN (grey) and NOT_MONITORED (grey)**. Raw anonymous events cost ≈1.1M rows/site/year. Keep 13–24 months raw and 15-minute aggregates indefinitely.

### Cited Findings
- **APDS** [official/secondary] — [APDS v3 release note](https://www.parking-mobility.org/?p=2707); [parkingdata/spec](https://github.com/parkingdata/spec); [European Parking Association: APDS](https://europeanparking.eu/parking-alliance/):
  - is a free, consensus-built international parking data specification covering Place, Right, Rate, Quote, **Occupancy**, Session and Observation;
  - version 4.1 has an OpenAPI 3.1 spec;
  - the core model is published as **ISO/TS 5206-1**;
  - occupancy level can use user-defined lists.
- **DATEX II (CEN/TS 16157-6) parking publications** [official/secondary] — [DATEX II truck-parking profile](https://docs.datex2.eu/recommended-profiles/rrp/truck-parking/); [DATEX II Parking Publication light](https://docs.datex2.eu/downloads/parkinglight.html); [Flemish UC21](https://mobilidata-documentation.wegenenverkeer.be/docs/doc/UseCases/UC21):
  - split static **ParkingTablePublication** from dynamic **ParkingStatusPublication** (with FacilityStatus, PlaceStatus, Occupancy);
  - a German rest-area feed publishes vehicle counts and occupancy %, updated on change but at most once a minute, and marks occupancy **unknown** when it cannot be determined;
  - a Flemish use case allows qualitative occupancy when exact counts are impossible.
- **Ordering and idempotency patterns:**
  - Centrifugo-style offset + epoch, and "reload full state" on any gap — [Centrifugo recovery](https://centrifugal.dev/docs/server/history_and_recovery);
  - SSE `id:` / `Last-Event-ID` — [WHATWG SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- **Clock sync:** a chrony internet-pool client stays within a few ms (first round) — [chrony examples](https://chrony-project.org/examples.html).
- **First-round volume:** ~3,000 events per site per day (≈1.1M rows/site/year) — [first-round Q0/Q5](../UC%20basement%20smart%20parking%20plan/backend_architecture.md).

### Inferences

**ERD (PostgreSQL 16; all timestamps `timestamptz` stored in UTC, displayed in Asia/Kolkata):**

```mermaid
erDiagram
  SITE ||--o{ LEVEL : has
  LEVEL ||--o{ ZONE : has
  ZONE ||--o{ BAY : "has (only if kind=bay_exact)"
  ZONE ||--o{ CAPACITY_RULE : "capacity by class, time-versioned"
  SITE ||--o{ DEVICE : "edge box, gate board, camera, ESP32 sensor"
  DEVICE ||--o{ SENSOR_SOURCE : provides
  SENSOR_SOURCE ||--o{ COVERAGE : "seen/partial/not_seen per bay or zone"
  SITE ||--o{ EVENT : "append-only, partitioned monthly"
  BAY ||--|| BAY_STATE : "current (materialised)"
  ZONE ||--|| ZONE_STATE : "current count per class"
  SITE ||--|| SITE_WATERMARK : "epoch + last_applied_seq per edge"
  SITE ||--o{ OVERRIDE : "guard commands (also events)"
  SITE ||--o{ CONFIG_VERSION : "git SHA applied"
```

**Key columns:**
- **site:** `site_id` (slug `uc`, `gict-a`, `gict-b`, `bk-hl`, `sas`), `name`, `kind` (basement | open_ground | surface_lot), `lat`, `lon`, `tz` = 'Asia/Kolkata', `public` (bool), `status`.
- **level:** `level_id` (`uc-b1`), `site_id`, `code` (B1), `ordinal` (−1), `display_name`.
- **zone:** `zone_id` (`uc-b1-c2`), `level_id`, `kind` (bay_exact | row_count | area_count | ramp), `vehicle_class` (2W | 4W | mixed), `display_order`, `floorplan_geom` (GeoJSON in floor-plan coordinates).
- **bay:** `bay_id` (`uc-b1-c2-07`), `zone_id`, `vehicle_class`, `reserved_for` (faculty | accessible | none), `floorplan_geom`, `active`.
- **capacity_rule:** `zone_id`, `vehicle_class`, `capacity`, `valid_from`, `valid_to`. Handles repainting and temporary closures.
- **device:** `device_id`, `site_id`, `role` (edge | board | camera | bay_sensor), `hw_model`, `fw_version`, `config_sha`, `last_seen`, `ip_mgmt`.
- **sensor_source:** `source_id` (`cam-uc-b1-03`), `device_id`, `kind` (camera | ultrasonic | ramp_line | manual), `stream_secret_ref` (never the credential itself).
- **coverage:** `source_id`, `subject_id`, `quality` (seen | partial | not_seen), `surveyed_at`. Drives NOT_MONITORED.
- **event:** see below. PK `event_id`; UNIQUE (`site_id`, `edge_id`, `epoch`, `seq`).
- **bay_state / zone_state:**
  - `state` (OCCUPIED | PENDING_FREE | FREE | UNKNOWN | NOT_MONITORED), `confidence` 0–1, `since`, `last_event_id`, `as_of`;
  - for zones: `occupied_by_class`, `free_display` = `capacity` − `occupied` − `unknown_count`, so unknown counts against free.
- **override:** `override_id`, `subject_id`, `set_state`, `reason`, `author_email`, `created_at`, `expires_at`, `applied_event_id`. Authors are staff only.
- **site_watermark:** `site_id`, `edge_id`, `epoch`, `last_applied_seq`, `last_heartbeat_at`, `health` (ok | degraded | stale).

**Event envelope (JSON, schema-versioned; the same envelope on MQTT, HTTPS batch and in Postgres):**

```json
{
  "v": 1,
  "event_id": "uc:edge-uc-1:7:104233",
  "site": "uc", "edge": "edge-uc-1", "epoch": 7, "seq": 104233,
  "ts_edge": "2026-11-28T03:44:03.412Z",
  "type": "bay_state",
  "subject": "uc-b1-c2-07",
  "state": "FREE", "prev": "PENDING_FREE",
  "confidence": 0.97,
  "evidence": {"window_s": 20, "frames": 12, "sources": ["cam-uc-b1-03"]},
  "config_sha": "a1b2c3d"
}
```

**Event types:**
- `bay_state`;
- `zone_count` {class, occupied, unknown};
- `ramp_cross` {line, class, direction};
- `heartbeat` {uptime_s, fps_per_cam, cams_ok/total, cpu_temp, chrony_offset_ms};
- `source_health` {source, status};
- `override_applied`;
- `config_applied` {sha};
- `snapshot` (full site state, emitted on boot or epoch change).

**Rules:**
- **Idempotency:** `INSERT … ON CONFLICT (event_id) DO NOTHING`.
- **Ordering:**
  - apply only if `seq = last_applied_seq + 1` within the same `epoch`;
  - on a gap, request replay from the edge outbox;
  - on a new `epoch` (outbox recreated or box reflashed), require a `snapshot` event and rebuild that site's state;
  - **never order by `ts_edge`.**
- **Heartbeats** are not stored as events at 10 s cadence. Update `site_watermark.last_heartbeat_at` and store only **health transitions** as events.
- **Snapshot + delta:**
  - the snapshot is `{site, epoch, seq, as_of, levels[…]}`, CDN-cached 1–2 s;
  - deltas carry `seq`;
  - the client applies a delta only if `seq = last + 1`, and otherwise refetches;
  - Centrifugo channel per site (`site:uc`) with cache recovery mode;
  - a campus-summary channel for the overview.
- **Retention [estimate]:** ≈3,000 events × 365 ≈ 1.1M rows/site/year × ~0.5 KB with indexes ≈ **0.55 GB/site/year** (≈2.2 GB/year for 4 sites).
  - Keep raw events 13–24 months, in monthly partitions dropped by cron.
  - Keep 15-minute `zone_occupancy_agg` (site, zone, class, min/avg/max occupied) indefinitely for planning.
  - Publish this retention policy. It is anonymous data, but say so.
- **Time:**
  - store UTC, render IST (UTC+05:30; India observes no DST — standard fact, not sourced this round);
  - chrony on edge boxes (campus NTP if offered, else `in.pool.ntp.org`), SNTP on ESP32s;
  - export the chrony offset in heartbeats and alert above 500 ms;
  - core ingest stamps `ts_ingest`, and edge timestamps that skew > 5 s from ingest are flagged, not trusted.
- **Standards stance:**
  - map the internal model to an **APDS Place/Occupancy export** and a **DATEX II ParkingStatus-like JSON** only if a city or national feed is ever requested;
  - the static/dynamic split and UNKNOWN state are already compatible.

### Gaps
- APDS data-dictionary field names were not read (the documents are request-only), and the DATEX II XSD element names were not extracted. The mapping above is conceptual.

---

## Q9. Edge-fleet operations for 4+ sites (OS images, Compose vs k3s, remote access, OTA for boxes and ESP32, config-as-code, monitoring, backups, security, handover)

### Takeaway
For 4–10 edge boxes, use **Docker Compose with pinned image digests, updated by a pull-based script or Ansible** (not Watchtower, which was **archived Dec 2025**, and not k3s). Alternatives are **balenaCloud's free tier ("first ten devices are always free")** if a dashboard and delta-OTA matter, or Mender (open source).

The rest of the fleet setup:
- **Remote access:** WireGuard on the core VPS (₹0), or Tailscale on a university-owned account. The free Personal plan is "only suitable for non-commercial use" and tied to individuals, which is risky for handover.
- **ESP32 boards:** ESP-IDF OTA with **app rollback** (`CONFIG_APP_ROLLBACK_ENABLE`), pulling firmware from the site edge box so updates work offline.
- **Config-as-code:** bay polygons, zones and capacities in Git, validated in CI and applied by SHA.
- **Monitoring:**
  - Prometheus/Grafana on the core, plus **Uptime Kuma push monitors** for heartbeats (alerts to email/Telegram);
  - application-level "heartbeat → grey" stays in the product, separate from ops alerting.
- **Security:**
  - cameras on an isolated VLAN with no internet;
  - the edge dual-homed;
  - secrets never in the (public) repo;
  - outbound-only uplinks.
- **Handover:** a university-owned GitHub org, billing, domain, Cloudflare and VPN, plus a runbook and semester checklist.

### Cited Findings
- **Watchtower** (`containrrr/watchtower`) is **archived** (`archived: true`, last push 2025-12-17) [measured, GitHub API] — [containrrr/watchtower](https://github.com/containrrr/watchtower).
- **Mender** is active (pushed 2026-11-26) — [mendersoftware/mender](https://github.com/mendersoftware/mender).
- **Uptime Kuma** is active (MIT, 94.9k stars, pushed 2026-11-27) [measured, GitHub API] — [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma).
- **balenaCloud** [official] — [balena pricing](https://www.balena.io/pricing):
  - "Your first ten devices are always free";
  - Prototype **$159/month** (30 devices; +$3/device);
  - Pilot $329 (60);
  - openBalena is "Free and open source software to manage IoT devices";
  - x86-64 secure boot on Free, ARM64 secure boot only on Pilot+.
- **Tailscale** [official] — [Tailscale pricing](https://tailscale.com/pricing):
  - Personal free (6 users, 50 tagged resources, ACLs) but non-commercial;
  - Standard $8/user/month;
  - $1/month per extra tagged resource;
  - education pricing on application.
- **ESP-IDF OTA** (v3.3–v5 docs; check the current release for exact API names) [official] — [ESP-IDF OTA docs](https://docs.espressif.com/projects/esp-idf/en/release-v5.0/esp32c2/api-reference/system/ota.html); [Espressif OTA framework blog](https://developer.espressif.com/blog/ota-updates-framework/):
  - `CONFIG_APP_ROLLBACK_ENABLE` makes a new image a trial until `esp_ota_mark_app_valid_cancel_rollback()`, otherwise it rolls back on reboot;
  - anti-rollback via eFuse security version (`CONFIG_APP_ANTI_ROLLBACK`);
  - `esp_https_ota` takes an HTTPS URL plus a server certificate.
- **Uptime Kuma** monitor types include HTTP(s), TCP, keyword, JSON query, WebSocket, ping, DNS, **Push** and Docker containers; "90+ notification services"; Docker Compose deploy; NFS unsupported for data [official] — [Uptime Kuma README](https://github.com/louislam/uptime-kuma).
- **Camera VLAN isolation practice** (practitioner guidance, not a formal standard):
  - one-way trust where the NVR/edge reaches cameras but cameras can't reach the internet or LAN;
  - allow only RTSP 554 / HTTP(S) to the recorder;
  - provide a **local NTP** source, or ONVIF auth and timestamps drift;
  - use a VPN rather than exposing cameras — [cctvblog: VLAN for camera isolation](https://cctvblog.mataroa.blog/blog/vlan-for-camera-isolation-network-security-best-practice/); [GL.iNet: isolate IoT cameras](https://www.gl-inet.com/blog/how-to-isolate-your-iot-cameras-esstial-tips-on-securing-your-network/).
- **Mosquitto** per-listener ACLs and read-only access (for board credentials) — [mosquitto.conf](https://mosquitto.org/man/mosquitto-conf-5.html).
- **PocketBase backups** (if chosen): Litestream suggested — [PocketBase FAQ](https://pocketbase.io/faq/).

### Inferences — fleet design and runbook skeleton
- **OS image:**
  - x86 mini-PC: Ubuntu Server LTS with `unattended-upgrades` (security only), Docker Engine and the Compose plugin; Jetson: vendor JetPack image.
  - Build a "golden" install script (cloud-init/Ansible) in the repo so a new box is reproducible in under 1 hour.
  - Full-disk encryption is optional; disable password SSH; Tailscale/WireGuard only.
- **Compose vs k3s:**
  - each box runs ~4 containers (detector, state-machine/outbox, Mosquitto, node_exporter/cAdvisor). Compose is sufficient.
  - k3s adds a control plane per box with no scheduling benefit for single-node sites (inference; no source fetched).
  - Revisit only if a central campus GPU server replaces per-site boxes.
- **Updates:**
  - CI (GitHub Actions) builds multi-arch images tagged by Git SHA;
  - `deploy.yml` (Ansible) or a systemd timer on each box runs `git pull` of `sites/<site>/compose.yml` (pinned digests), `docker compose pull && up -d`, a health check, and **auto-rollback to the previous digest** if the health endpoint fails for 2 minutes;
  - stage: UC box first, others 24 h later.
  - balenaCloud free (≤10 devices) is a valid alternative but ties boxes to balenaOS. Check Jetson model support on balena.io/devices first.
- **ESP32 boards:**
  - firmware served from the **site edge box** (`https://edge-uc.local/fw/board-<sha>.bin`, signed), so OTA works offline;
  - rollback enabled; the board self-test (Wi-Fi, MQTT subscribe, panel draw) calls mark-valid;
  - versions reported in heartbeats.
- **Config-as-code (repo layout):**
  - `sites/uc/site.yaml` (levels, zones, classes, capacities, coverage);
  - `sites/uc/cameras/cam-uc-b1-03.yaml` (RTSP secret *reference*, reference-frame hash, bay polygons in image pixels);
  - `sites/uc/floorplan.geojson`.
  - CI validates against JSON Schema, checks that every bay has ≥1 source or is marked NOT_MONITORED, and renders polygon overlays as PR artefacts for human review.
  - The edge emits `config_applied {sha}`.
  - A **camera-shift detector** (reference-frame similarity below a threshold) raises `source_health=degraded`, which turns those bays UNKNOWN (grey) and opens a "re-polygon" task.
- **Monitoring and alerting:**
  - Prometheus + Grafana on the core (node_exporter on edges via VPN);
  - Uptime Kuma push monitor per edge (every 60 s), per board (via the edge) and for the public URL, with alerts to a **shared staff mailbox plus a team Telegram group**.
  - Alerts: edge heartbeat > 2 min; any camera down > 5 min; chrony offset > 500 ms; disk > 80%; outbox backlog > 1,000; error rate on ingest; SSE connections anomaly.
  - Application-level grey states are independent of alerting, so a monitoring outage cannot cause a stale "free".
- **Backups:**
  - Postgres: nightly `pg_dump` plus WAL archiving (pgBackRest or wal-g) to off-site object storage;
  - monthly restore drill to a scratch VM;
  - config lives in Git;
  - edge outboxes are transient (replayable within retention);
  - board firmware artefacts are kept in CI releases.
- **Security:**
  - camera VLAN with no internet, local NTP, and only the edge box allowed to RTSP;
  - edge dual-homed (camera VLAN plus management) with IP forwarding off;
  - boards on their own SSID/VLAN with **read-only** MQTT credentials;
  - per-device MQTT credentials;
  - secrets via `sops`/`age` or Docker secrets, **never in the open-source repo** (also redact the colleague's PDF screenshot that shows a number plate);
  - outbound-only uplinks;
  - admin UI behind Google OIDC with the `hd` check plus an allowlist;
  - Cloudflare WAF/rate-limit on the public endpoints.
- **Handover (survives graduation):**
  - All accounts owned by a **faculty/IT role account**, never a student: GitHub org, cloud billing, domain/DNS, Cloudflare, VPN admin, Google OAuth client. At least two staff admins.
  - `RUNBOOK.md`: add a site; replace an edge box; re-polygon a camera; rotate RTSP/MQTT secrets; restore Postgres; "board shows dashes"; "app all grey"; "uplink down"; IT contacts.
  - A semester handover checklist with a 1-hour live drill.
  - An `ARCHITECTURE.md` with the diagrams from Q7/Q8.
  - On-call rota during exam/peak weeks.
  - Quarterly DR drill.
- **Fleet ops time [estimate]:** ~4–8 h/month for 4 sites (updates, one camera incident, monitoring review), shared by two people. This dominates backend ops in every option.

### Gaps
- No primary k3s or Compose resource benchmarks fetched.
- balena support for the specific edge hardware (Jetson Orin vs N100) was not checked.
- Object-storage prices not verified.
- No AU network/VLAN facts (camera count, switch capability). Needs IT input.

---

## Q10. Committed position (recommended stack, runner-up, when to switch, confidence, what would overturn it)

### Takeaway
**Recommended:**
- the **site-local loop** (edge state machine + SQLite outbox + Mosquitto retained topics → gate board);
- a **single self-hosted core**: FastAPI + PostgreSQL 16 + **Centrifugo OSS** in Docker Compose, on a **2 GB Mumbai VPS (≈ ₹1.3k/month incl. GST)** or a campus VM via Cloudflare Tunnel if IT offers one;
- behind **Cloudflare's free proxy**, with a 1–2 s CDN-cached snapshot;
- a no-login PWA, and Google OIDC (`hd=ahduni.edu.in`) for guards and admins.

**Runner-up:** **Firestore Standard (asia-south1)** with the same edge loop, which is cheaper at expected load (≈ ₹0.4–1.3k/month) and has fewer cloud ops.

**Confidence: medium (~60–65%).** The choice hinges on who owns a Linux VM after the students leave, not on price or latency. Both are within ~₹1k/month and ~50 ms of each other at AU's real scale.

### Cited Findings
- **Price and limit facts:** Q1, Q5 — [Firestore pricing](https://cloud.google.com/firestore/pricing?hl=uk), [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/), [Supabase pricing](https://supabase.com/pricing), [Appwrite pricing](https://appwrite.io/pricing.md), [Convex pricing](https://www.convex.dev/pricing), [DO pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/).
- **Correctness semantics:** [Centrifugo recovery](https://centrifugal.dev/docs/server/history_and_recovery); [WHATWG SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html).
- **No hard cap on Firebase:** [Avoid surprise bills](https://firebase.google.com/docs/projects/billing/avoid-surprise-bills); [GCP disable billing](https://docs.cloud.google.com/billing/docs/how-to/disable-billing-with-notifications).
- **Measured RTT:** Q4 (Globalping IDs listed there).
- **PocketBase governance:** [GitHub API](https://api.github.com/repos/pocketbase/pocketbase).
- **Watchtower archived:** [GitHub API](https://api.github.com/repos/containrrr/watchtower).

### Inferences
- **Why this stack wins on the lead's criteria:**
  - **Precision:** the edge-only state writer, seq/epoch, Centrifugo cache recovery and heartbeat → grey make "no stale free" testable.
  - **Least latency:** measured ~15–20 ms to Mumbai; transport ≈ 40–100 ms end to end, against seconds of debounce.
  - **Scalability:** 27 KB per connection means 20k viewers fit in 2 GB. Durable Objects ($5) are a drop-in burst layer.
  - **Cheapest worst case:** flat ₹1.3–2.6k/month for 1–4 sites at any load.
  - **Open-source reproducible:** Apache, MIT and PostgreSQL licences, with no vendor account needed.
  - **Multi-site:** `site_id` everywhere, one Centrifugo channel per site, config-as-code per site.
- **Runner-up details (Firestore):**
  - one compact document per level plus a heartbeat document per site;
  - edge writes via the Admin SDK;
  - a scheduled watchdog function;
  - budget alerts at ₹2k/₹5k/₹10k to a staff mailbox, **no kill-switch on production**;
  - Firebase Hosting or Cloudflare for the PWA and snapshot.
- **Switch to Firestore if:**
  - (a) AU IT refuses a VM **and** no staff member will own a VPS by the end of the pilot; or
  - (b) measured core ops exceed ~6 h/month for two consecutive months while pilot logs show peak concurrency < 1,500.
- **Switch back from Firestore** (or never adopt it) if:
  - Firestore spend exceeds ₹5k/month for two months;
  - a hard budget ceiling is mandated;
  - SQL analytics or overrides become central.
- **Add Durable Objects** in front of Centrifugo if peak concurrent viewers exceed ~5,000 or the VPS CPU exceeds 50% in load tests.
- **Fall back to MQTT-over-WSS to browsers** (a core-side broker, read-only anonymous ACL) if the team wants one protocol for boards and apps and the load test passes at 5k.
- **Not recommended (reasons in Q1/Q5):**
  - Supabase Pro and Appwrite Cloud (per-message cost; Appwrite has no India region);
  - Convex (10k session cap → $2,500/month tier for stress; region unverified);
  - PocketBase as the long-term system of record (governance, no replay semantics);
  - RTDB (Singapore only);
  - Pusher/Ably (tiered caps);
  - Watchtower (archived);
  - EMQX clustering (BSL).
- **What would overturn the recommendation:**
  1. AU IT offers a managed VM **with** a staff owner, which strengthens it; or offers nothing and no owner, which flips it to Firestore.
  2. The load test shows FastAPI + Centrifugo on 2 GB failing below 5k connections, which means a bigger VPS or Durable Objects (cost still ≤ ₹5k).
  3. The verified Firestore asia-south1 SKU is materially higher than $0.03/100k, which widens the self-host advantage, or Google adds a hard spend cap for Firestore, which narrows it.
  4. Pilot logs show sustained > 5k concurrent viewers, which strengthens self-host plus Durable Objects.
  5. A Centrifugo licence change: it is Apache-2.0 OSS with a separate PRO edition today. The fallback is a plain Go SSE hub with `Last-Event-ID`, since the protocol is standard.

### Gaps
- **The deciding input (AU IT's hosting policy and a named staff owner) is still unknown.** Ask the IT office via the faculty sponsor before the pilot.
- Firestore asia-south1 Standard SKU not verified.
- No AU-network RTT or pilot concurrency data yet.
- No Reddit evidence (blocked).
